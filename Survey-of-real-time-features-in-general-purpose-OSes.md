# POSIX real-time extension

Beginning with POSIX.1b, a series of extensions were added to the standard to address the needs of real-time applications. Compliance with all real-time features described in POSIX (even a recent version of the standard [\[I10031\]](#references)), however, does not imply the operating system qualifies as *hard* real-time, since the API provides no way for an application to be guaranteed strict response times.

Some of the most important extensions are:

* **Asynchronous I/O**: This allows for an application not to stall waiting on some I/O request. For example, function `lio_listio()` makes it possible for an application to request many I/O operations and continue processing. When all requests are satisfied, the application is notified via a signal.
* **Memory locking**: Functions like `mlock()` and `mlockall()` allow a process to disable paging for specific memory regions and for all memory the process has access to, respectively. This, among other applications, helps make response time of some time-critical processes more predictable.
* **Timers**: Old functions that had microsecond resolution or worse now provide nanosecond resolution. Some examples are `clock_gettime()`, `clock_settime()` and `nanosleep()`.
* **Real-time signals**: Real-time signals have some additional features compared to traditional signals:
 * There's much more user-defined signals now (traditional signals provided only two)
 * Real-time signals are queued. With traditional signals, if a signal was pending and more instances of the same signal were sent to a process, only the first was delivered.
 * Real-time signals can now carry data which the signal handler in the process can retrieve.
 * Real-time signals have a well-defined order of delivery: Lowest-numbered signal is delivered first.
* **Semaphores**: In addition to kernel-based semaphores, which involve system calls for every operation, there are now user-based semaphores that allow for highly concurrent processes to synchronize with much less overhead: Operations are done in userspace except when a process has to block; depending on the application, this can happen rarely.
* **Special scheduling policies**: Perhaps the most important addition, since these policies bring to UNIX systems the reasonable predictability needed for many real-time applications.
 * `SCHED_FIFO`: Processes with this policy are placed in a list, which corresponds to the process' priority level, ordered by waiting time. The runnable process in the highest-priority list with the highest waiting time is executed at any time, and it's executed until it voluntarily blocks or is preempted by a higher-priority process that becomes runnable.
 * `SCHED_RR`: This policy is very similar to `SCHED_FIFO`. There's a list of processes for each priority level, and the same rules regarding preemption apply, with one difference: Processes have a timeslice or quantum to run and, if they use it all, they're preempted and the next process in the list gets to run. In other words, every per-priority-level list works like the typical round-robin algorithm.

# Linux

The Linux scheduling algorithm can be summarized in the following pseudocode:

    for c in scheduling_classes:
        p = c.pick_next_process()
        if p:
            return p

Scheduling classes are iterated in decreasing priority order. Priority order today is:

1. **Stop scheduling class** (`kernel/sched/stop_task.c`)
2. **Deadline scheduling class** (`kernel/sched/deadline.c`)
3. **Real-time scheduling class** (`kernel/sched/rt.c`)
4. **Completely Fair Scheduling class** (`kernel/sched/fair.c`)
5. **Idle scheduling class** (`kernel/sched/idle_task.c`)

The Stop scheduling class is a special scheduling class that allows for a function to run on a single CPU in the context of a task with the highest possible priority, that is, it can't be preempted and it preempts any other task. Apparently, this class is used, for example, for the "stop machine" mechanism, which allows for a function to run on one processor while all other processors are stopped; pretty much turning a multiprocessor machine into a uniprocessor machine. There are a number of applications for this including CPU hotplugging, modules unloading and, at least in the past, tracing [\[VIDSMT\]](#references).

The Deadline scheduling class implements an Earliest Deadline First + Constant Bandwidth Server algorithm. EDF is a very common scheduling algorithm in real-time systems which, as its name says, executes the task whose deadline's expiration is nearer [\[EDF\]](#references). The combination with the CBS algorithm allows to isolate the behaviour of tasks between each other [\[LDOCDL\]](#references).

The Real-time scheduling class implements the `SCHED_FIFO` and `SCHED_RR` scheduling policies, as described in POSIX real-time extension. SUSv3 requires 32 priority levels for these policies, but Linux provides 99 (from 1 to 99) priority levels [\[TLPI\]](#references).

The Completely Fair Scheduling class implements `SCHED_NORMAL` (aliased as `SCHED_OTHER` in userspace, for POSIX compliance), `SCHED_BATCH` and `SCHED_IDLE` policies. `SCHED_NORMAL` processes are scheduled by the default scheduler, the Completely Fair Scheduler, which replaced the so-called O(1) Scheduler in version 2.6.23. The `SCHED_BATCH` policy is similar to the default policy but is intended for batch-style processes, and `SCHED_IDLE` is similar too but is intended for low-priority jobs. Neither of these policies was thought for real-time processes.

Finally, the Idle scheduling class is a simple, special class for the per-CPU idle tasks which execute when there aren't any runnable processes.

# Solaris

Solaris threads model used to separate the notions of kernel threads (unit of scheduling), lightweight processes (LWPs; the execution context for a user thread) and user threads (a thread and its state within a user process). Beginning with version 8, Solaris introduced a simpler threads model in which there is a one-to-one relationship between the three; in other words, every user thread is associated with only one LWP, and every LWP is assigned a unique kernel thread [\[SOLINT\]](#references).

As for the scheduling of threads, Solaris implements a global priority model with 170 possible priority values. Lower-priority threads are preempted by higher-priority runnable threads; preemption is possible even in kernel-space. The priority space is partitioned by different scheduling classes:

1. **Interrupt class** (prio. 160-169): Used only by interrupt threads, making them have priority over all other threads in the system.
2. **Real-time class** (prio. 100-159): Fixed-priority, fixed-quantum scheduling.
3. **System class** (prio. 60-99): Used for system threads. Threads run until they block or complete (no quantum).
4. **Fixed-priority class** (prio. 0-59): Priority remains fixed throughout the life of the thread.
5. **Fair-share class** (prio. 0-59): Threads in this class are not scheduled according to priority, but based on share (CPU resources) allocation and CPU utilization.
6. **Interactive class** (prio. 0-59): This class, used by the desktop windowing system, allows boosting the priority of threads relevant to the window under focus.
7. **Timeshare class** (prio. 0-59): Default class. Changes priorities dynamically according to recent processor usage.

For real-time applications, the real-time class is obviously a good fit, since threads there have the highest priority (except for threads in the interrupt class, but that class is exclusive for interrupt threads); they even preempt system threads. A thread in the fixed-priority class may also achieve reasonable real-time performance, given a certain system load.

# References

| Ref. | Title |
| ---- | ----- |
| [VIDSMT] | [Removing Stop Machine From The Tracing Infrastructure](http://video.linux.com/videos/removing-stop-machine-from-the-tracing-infrastructure) |
| [EDF]    | ["Earliest deadline first" article on Wikipedia](http://en.wikipedia.org/wiki/Earliest_deadline_first_scheduling) |
| [LDOCDL] | [Linux tree: /Documentation/scheduler/sched-deadline.txt](https://github.com/torvalds/linux/blob/master/Documentation/scheduler/sched-deadline.txt) |
| [SOLINT] | Richard McDougall, Jim Mauro. Solaris Internals, Second Edition. Prentice Hall. |
| [I10031] | [IEEE Std 1003.1, 2013 Edition](http://pubs.opengroup.org/onlinepubs/9699919799/) |
| [TLPI] | Michael Kerrisk. The Linux Programming Interface. No Starch Press |