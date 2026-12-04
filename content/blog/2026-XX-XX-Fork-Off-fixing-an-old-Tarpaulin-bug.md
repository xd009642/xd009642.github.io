+++
title = "Fork Off: fixing an old Tarpaulin bug"
date = "2026-10-29"
path = "2026/10/29/fork-off-fixing-an-old-tarpaulin-bug"
+++

For a while when using ptrace in Tarpaulin, there's been potentially intermittent failures with
tests that spawn other processes or fork a process. These are mainly observed in CI and users
often can't recreate them. Typically, changing other parts of the Tarpaulin run configuration would
result in the issue going away completely and then it became easy to kick the can down the
road. Indeed it happened in my Tarpaulin tests as well, but not that often maybe 1 in 50
runs initially. But at the start of 2026 it became a lot more common - there might be conclusions to draw about
Github Actions from this but I'm not the one to make them.

In the last 6 years Tarpaulin has had the LLVM coverage instrumentation as an alternative engine
for coverage. In the guidance when you raise an issue it suggests switching to it if you face issues,
and because of this a lot of people were able to get around this issue in some way. Although for
_reasons_ the accuracy of coverage when using syscalls like fork with LLVM coverage can be worse
and this among some other reasons is why I haven't yet changed the default.

This default may change in future as it's clearly in the best interest of the majority of users. I've
just been loathe to potentially break some existing users workflows by moving them to a coverage gathering
method that can't work for their projects.

# What is Ptrace?

I don't want to go too into the weeds on ptrace, but some level of explanation is required here.

Ptrace is a Unix system call for process tracing, it allows you to: attach to other processes, read
and write to their memory, send signals to them, intercept signals and syscalls. It's also the foundation
behind debuggers like GDB and tools like strace. It also kinda sucks. Although, there are some resources
that can help like [the strace docs](https://github.com/bnoordhuis/strace/blob/master/README-linux-ptrace).

One of the main reasons that it's annoying to use is that the process your tracing runs independently,
and you will be mutating it when it stops and signals to you and restarting it. This means doing things
like changing program counters, stepping forwards. 

For an example of an issue if I call `waitpid` on my traced process and it tells me I've stopped because of a `SIGTRAP`. 
I then look at the address and find my corresponding breakpoint and what the original instruction was.
I can then disable the breakpoint by overwriting the `INT3` instruction with the original instruction
data. Update the program counter register so that it's on the original instruction and can execute it to
run the instruction without the breakpoint present. If I do this by stepping I can then re-enable the breakpoint and continue
or just continue to leave it disabled.

This gets harder with multithreaded code. When each thread hits a breakpoint only it stops, the others keep
running. This means while you're disabling the breakpoint and moving the program counter backwards another
test thread could leap over the deactivated breakpoint. Or the other thread could stop on the breakpoint, but
when you respond to it the breakpoint instruction isn't there. You've got the difficulties of multithreading
without the safe semantics that Rust typically offers.

Because of this when `waitpid` returns an event, I call it multiple times in a loop with `WNOHANG` until I have a list of
all the currently pending events. When there's no events it will return `0`, but without `WNOHANG` it would hang forever.
Of course another event could come between me getting the `0` and handling all the events, but I just won't know about them.
Once I have a list of events, I then set about handling changes they all need and continuing/stepping them all at the end
as needed. I do this to make sure that any changes I make to breakpoints are all applied before starting a thread
and they all stay consistent with each other.

Now, if you throw in forks and process execs, now you have even more things to handle - if you choose to have ptrace respond to them. 
You can just choose to ignore those events, but as users sometimes spawn their own code I have to follow them.
And then sometimes those processes will use signals to communicate to each other, and these should be forwarded (some signals like segfaults Tarpaulin
will swallow and report as errors). This gives you all of fun of race conditions where the only way to avoid them
is just "get gud". 

# The issue

Sometimes, when running in CI we get a `SIGILL` from the test running on a forked process. This suggests that
it's down to continuing on a breakpoint without properly disabling it and stepping the program counter backwards
to reexecute the instruction.

When a process forks in ptrace we get all the changes to the instructions (so our breakpoints added) in
the child process. We also get a event stop in the parent to let us know the process has forked and what the
PID is. Plus the child's first event will be a `SIGSTOP` so we can continue it after it's started and
we've done some setup.

With a flaky test though, the first thing to do should be to recreate it. Searching online I found some
sources that said Github Actions Runners get 4 vCPU for open-source project. Github Actions runners in my
experience tend to have wild variance in times for the same CI job so we can assume the instances are often
fairly saturated with other jobs. To try and recreate the running environment I've ran the Rust bullseye docker
image with 0.25 CPU and then ran Tarpaulin with 4 test threads.

```
podman run --security-opt seccomp=unconfined --cpus="0.25" -it -v $PWD:/app:Z rust:1-bullseye /bin/bash
```

```
EXPORT RUST_TEST_THREADS=4
while cargo tarpaulin --engine ptrace --follow-exec --dump-traces --include-tests --skip-clean; do rm *json; done
```

Sure enough running this I get a failure after around 5-10 runs on average. I triggered a few just in 
case there was anything unclear in what could be the cause.

# Debugging

To debug this we go back to an old friend [tarpaulin-viewer](https://github.com/xd009642/tarpaulin-viewer) a
Qt app to visualise the dumped traces from Tarpaulin. In tarpaulin-viewer each horizontal line is a 
thread or process ID and events are blocks placed on the line. Anything that creates a new process or thread
ID is shown as a branch.

Scrolling over to the fork and screenshotting a subset showing the failure we get:

![failing_fork](/assets/2026XXXX/failing_fork.png)

And then for the passing case we get:

![passing_fork](/assets/2026XXXX/passing_fork.png)

Because ptrace is started with options to stop on forks etc we get a SIGSTOP as the first stop on the
forked process which is continued from. In the passing case this SIGSTOP comes the same time as the
ptrace fork event in the parent process. In the failing case the forked child is continued, hits a breakpoint 
which is continued and then the fork event arrives.

Looking at this it seems like a clear concurrency issue, the fork event is delivered after we get a ptrace event for
the child. But when we handle the child we don't know where it came from, because we haven't received the FORK event
giving us the details. But why would this cause a SIGILL?

For each process being executed Tarpaulin maintains a map going from the process PID to the breakpoints we've
derived for it. Knowing the state of the program and the breakpoints is important. When things like fork events
come in or process spawns Tarpaulin will initialise the breakpoints for this process and add them into the map
so it can run as expected. As all events are processed before responding to them when the fork event comes and
the breakpoint map is initialised this is then used to continue the child process. This means if the fork event
comes in the same step as the initial child SIGSTOP or the first breakpoint hit it will respond correctly. However,
if it isn't available before the first breakpoint is hit we don't know we actually have a breakpoint there and we
just try to continue getting the SIGILL from a misaligned instruction. 

Trying to continue is potentially the wrong behaviour. Generally speaking, if something is going wrong the test process
will crash and we'll get diagnostics to report to the user. But this is something I'll have to examine more going forwards.

# Fixing the Issue

To fix the issue there's two approaches to weigh up.

1. Ignoring the child and leaving it stopped until we get an event that explains who sired it.
2. Using `/proc/` to identify the parent and handling the child immediately.

I went from the 2nd approach as it seemed the cleanest to implement and should in theory give better performance. No need
to keep a list of stalled PID+TIDs from previous iterations and trying to handle them at some indeterminable point in the
future.


```rust

fn get_parent(&self, pid: Pid) -> Option<Pid> {
    self.pid_map.get(&pid).copied().or_else(|| {
        let mut parent_pid = None;
        'outer: for k in self.processes.keys() {
            for tid in self.event_source.get_tids(*k) {
                if tid == pid {
                    parent_pid = Some(*k);
                    break 'outer;
                }
            }
        }
        if parent_pid.is_none() {
            parent_pid = self.get_ppid(pid);
        }
        parent_pid
    })
}

fn get_ppid(&self, pid: Pid) -> Option<Pid> {
    let proc = Process::new(pid.as_raw()).ok()?;
    if let Ok(status) = proc.status() {
        info!("Found potential parent");
        let pid = Pid::from_raw(status.ppid);
        Some(pid)
    } else {
        None
    }
}
```
