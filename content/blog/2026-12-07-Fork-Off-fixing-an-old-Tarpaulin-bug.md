+++
title = "Fork Off: fixing an old Tarpaulin bug"
date = "2026-12-07"
path = "2026/12/07/fork-off-fixing-an-old-tarpaulin-bug"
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
and this among some other reasons is why I haven't yet changed the default on x86(-64) Linux.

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
all the currently pending events (or `waitpid` hits certain events). 
When there's no events pending it will return `0`, but without `WNOHANG` it would hang forever if all the threads were stopped.
Of course another event could come between me getting the `0` and handling all the events, but I just won't know about them until the next batch.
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
experience tend to have wild variance in times for the same CI job so we can assume the instances might be
saturated with other jobs. Irregardless of this assumption to try and recreate the running environment I 
ran the Rust bullseye docker image with 0.25 CPU and then ran Tarpaulin with 4 test threads.

```
podman run --security-opt seccomp=unconfined --cpus="0.25" -it -v $PWD:/app:Z rust:1-bullseye /bin/bash
```

```
export RUST_TEST_THREADS=4
while cargo tarpaulin --engine ptrace --follow-exec --dump-traces --include-tests --skip-clean; do rm *json; done
```

Sure enough running this I get a failure after around 5-10 runs on average. I triggered a few just in 
case there was anything unclear in what could be the cause.

# Debugging

To debug this we go back to an old friend [tarpaulin-viewer](https://github.com/xd009642/tarpaulin-viewer) a
Qt app to visualise the dumped traces from Tarpaulin. In Tarpaulin-viewer each horizontal line is a 
thread or process ID and events are blocks placed on the line. Anything that creates a new process or thread
ID is shown as a branch. The dotted vertical lines show our batch boundaries.

Scrolling over to the fork and screenshotting a subset showing the failure we get:

![failing_fork](/assets/20261207/failing_fork.png)

And then for the passing case we get:

![passing_fork](/assets/20261207/passing_fork.png)

Because ptrace is started with options to stop on forks etc we get a SIGSTOP as the first stop on the
forked process which is continued from. In the passing case this SIGSTOP comes in the same batch as the
ptrace fork event in the parent process. In the failing case the forked child is continued, hits a breakpoint 
which is continued and then the fork event arrives 2 batches after the child first appears.

Looking at this it seems like a clear concurrency issue, the fork event is received after we get a ptrace event for
the child. But when we handle the child we don't know where it came from, because we haven't received the FORK event
giving us the details. But why would this cause a SIGILL?

The first thing to note, when forking a process the child will inherit the breakpoints installed in the parent process.
For each process being executed Tarpaulin maintains a map going from the process PID to the breakpoints we've derived for it. 
When fork events come in Tarpaulin will make sure the child refers to the parents breakpoint map. 
As all events are processed before responding to them when the fork event comes the child is associated with the current breakpoints and 
is then continued from it's `SIGSTOP` and free to hit breakpoints.  This means if the fork event comes before we hit a breakpoint in the 
child it will respond correctly. 
However, if it isn't available before the first breakpoint is hit we don't know we actually have a breakpoint there and we
just try to continue as we can't restore an instruction we don't know and get a SIGILL from a misaligned instruction. 

Trying to continue is potentially the wrong behaviour. Generally speaking, if something is going wrong the test process
may crash and we'll get diagnostics to report to the user. But this is something I'll have to examine more going forwards.
There is also some more complexity and edgecases to this and even now this is a slightly simplified explanation just
to aid understanding of this specific issue. I think one thing that was in my thoughts when I first implemented this was what if
a user test issued a sigtrap and there wasn't a breakpoint present. But whether that's an issue in practice remains to be seen.

It should also be noted if the fork event came in the same batch but after the childs breakpoint, I think the old Tarpaulin code
wouldn't have worked either. But I don't recall seeing that in a failing trace. Possibly because of how little compute I
gave Tarpaulin when recreating the issue.

# Fixing the Issue

To fix the issue there's two approaches to weigh up.

1. Ignoring the child and leaving it stopped until we get an event that explains who sired it.
2. Using `/proc/` to identify the parent and handling the child immediately.

I went from the 2nd approach as it seemed the cleanest to implement and should in theory give better performance. No need
to keep a list of stalled PID+TIDs from previous iterations and trying to handle them at some indeterminable point in the
future.

To solve this I add a function to get the ppid (parent pid), and if we don't find a parent in the process map where
I keep track of pids and their parent/child relationships I call this function to fill in a parent.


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
        // The fix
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

# Making Tests Better

Well this is fine and dandy, but this was a place where the tests were flaky. Ideally, behaviour like this we 
would be able to catch every CI run the issue exists in and problematic interleavings could be tested more easily.
And now it's time to talk about Deterministic Simulation Testing (DST). Nowadays it's a more well-known about method
in part thanks to companies like Antithesis (you can read their blog about it [here](https://antithesis.com/docs/resources/deterministic_simulation_testing/)).

My general idea is that the ptrace events and their interleavings should be able to be specified in code and
then run the Tarpaulin ptrace state-machine through those events to find issues. This involves mocking everything
that touches the file system or posix during ptrace. Taking all those functions we get this mock trait:

```rust
pub trait EventSource {
    // tracing init calls
    fn request_trace(&self) -> nix::Result<()>;
    fn get_offset(&self, pid: Pid, config: &Config) -> u64;
    fn trace_children(&self, pid: Pid) -> nix::Result<()>;

    // wait calls
    fn waitpid(&self, pid: Pid, options: Option<WaitPidFlag>) -> nix::Result<WaitStatus>;
    fn next_events(&self, wait_queue: &mut Vec<WaitStatus>) -> Result<Option<TestState>, RunError>;

    // ptrace calls
    fn get_event_data(&self, pid: Pid) -> nix::Result<c_long>;
    fn continue_pid(&self, pid: Pid, signal: Option<Signal>) -> nix::Result<()>;
    fn single_step(&self, pid: Pid) -> nix::Result<()>;
    fn detach_child(&self, pid: Pid) -> nix::Result<()>;
    fn current_instruction_pointer(&self, pid: Pid) -> nix::Result<c_long>;
    fn set_current_instruction_pointer(&self, pid: Pid, addr: u64) -> nix::Result<c_long>;
    fn write_address(&self, pid: Pid, addr: u64, data: c_long) -> nix::Result<()>;
    fn read_address(&self, pid: Pid, addr: u64) -> nix::Result<c_long>;

    // proc fs related calls
    fn get_tids(&self, pid: Pid) -> Box<dyn Iterator<Item = Pid> + '_>;
    fn get_ppid(&self, pid: Pid) -> Option<Pid>;
}
```

This trait is very close to the syscalls that were littered throughout my ptrace state machine and that
makes it very easy to just replace the statemachine syscalls with calls to these methods on a trait object.
Then I make a `pub struct PtraceEventSource;` implement the trait and put the relevant syscalls in
and refactor the code to use it. Most implementations are pretty much oneliners like so:

```rust
fn trace_children(&self, pid: Pid) -> nix::Result<()> {
    trace_children(pid)
}
```

Some are helper functions I had just moved into the trait implementation. The hard part now
is that I have to create a `MockEventSource` where I can:

1. Specify the ordering of events and interleavings 
2. Have the mocked calls respond in roughly the same way
3. Identify when invariants are violate

The implementation of this is quite a lot to go through, but suffice to say it aims to 
recreate representative behaviour of ptrace as Tarpaulin uses it. Not a fully accurate 
recreation of what ptrace will do with arbitrary outputs.

The API for this is a bit rough still. For example the test to make sure we still get
the parent when the event doesn't happen in time is as follows:

```rust
#[test]
fn delayed_fork_child_breakpoint_resolves_parent_via_ppid() {
    // When we add a process it's all the steps for that process from the start of execution
    // meaning you have to mentally realign them. During initial delays the pid may not yet
    // exist.
    let source = MockEventSource::build()
        .process(100)
        .signal(Signal::SIGTRAP)
        .breakpoint(1000)
        .delay()
        .delay()
        .delay()
        .delay()
        .fork_child(101)
        .exit(0)
        .process(101)
        .parent(100)
        .delay()
        .delay()
        .signal(Signal::SIGSTOP)
        .breakpoint(1000)
        .exit(0)
        .finish();

    let result = LinuxSimulation::new(100, source).with_trace(1000, 5).run();

    assert_eq!(result.covered_hits(1000), 2);
    assert!(
        result
            .actions()
            .contains(&TraceAction::SetInstructionPointer(
                Pid::from_raw(101),
                1000
            )),
        "child breakpoint was not processed through the parent trace state"
    );
}
```
The simulation builder describes each PIDs sequence of events at once, so after the call to `.process(101)` the 
calls there are from time 0 and aligned with process `100`. 
This is easier to visualiser as a block diagram - and I did sketch it out as one when writing the test. 

{{ fork_timeline() }}

One alternative I'm considering, is using an external file based on
Tarpaulin's debug trace file to seed a simulation. Then I can just load a bunch of
datafiles and have less-ugly tests. But I often can avoid writing these tests, giving
a failing debug trace file an agent can easily minimise it to an MRE and use that to
generate a test. But still I'd rather they were more ergonomic, I've written a number
myself and it takes a bit of work to understand the timelines.

The way it checks this is the fork event is delayed. Then since we don't yet have any breakpoints associated with the child
we can see if it moves the child's instruction pointer back to execute it. If it does then we know it's found the parent pid.
With the version of the code without the fix the child just gets continued and we don't see the instruction pointer changed.

One caveat to the "deterministic" part of the simulation testing. Parts of Tarpaulin do use `HashMap`
internally where iteration order isn't deterministic. But these parts are a small blast radius and
shouldn't impact the correctness of the tests. I'm hoping that invariant isn't broken in future, but
maybe if I add more complex tests I might have to revisit that.

# Further Work

Future work will be around making the simulation tests like these easier to write and also recreate via
output from `cargo tarpaulin --dump-traces`. This might involve making the simulator more accurate to how
ptrace works. Next year I plan on taking some time to more thoroughly review the ptrace code in Tarpaulin
and I'll see how these tests evolve during that work.

For everyone else I hope this was somewhat educational, either about ptrace or deterministic simulation
testing and how it can help you better recreate those weird edgecases consistently when you test things.
