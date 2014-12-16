# POSIX real-time extension

# Linux

The Linux scheduling algorithm can be summarized in the following pseudocode:

    for c in scheduling_classes:
        p = c.pick_next_process()
        if p:
            return p

Scheduling classes are iterated in decreasing priority order. Priority order today is:

1. Stop scheduling class (`kernel/sched/stop_task.c`)
2. Deadline scheduling class (`kernel/sched/deadline.c`)
3. Real-time scheduling class
4. CFS scheduling class
5. Idle scheduling class

The Stop scheduling class is a special scheduling class that allows for a function to run on a single CPU in the context of a task with the highest possible priority, that is, it can't be preempted and it preempts any other task. Apparently, this class is used, for example, for the "stop machine" mechanism, which allows for a function to run on one processor while all other processors are stopped; pretty much turning a multiprocessor machine into a uniprocessor machine. There are a number of applications for this including CPU hotplugging, modules unloading and, at least in the past, tracing [\[VIDSMT\]](#references).

The Deadline scheduling class implements an Earliest Deadline First + Constant Bandwidth Server algorithm. EDF is a very common scheduling algorithm in real-time systems which, as its name says, executes the task whose deadline's expiration is nearer [\[EDF\]](#references).

The Real-time scheduling class implements the SCHED_RR and SCHED_FIFO scheduling policies, as described in POSIX real-time extension. 

# References

| Ref. | Title |
| ---- | ----- |
| [VIDSMT] | [Removing Stop Machine From The Tracing Infrastructure](http://video.linux.com/videos/removing-stop-machine-from-the-tracing-infrastructure) |
| [EDF]    | ["Earliest deadline first" article on Wikipedia](http://en.wikipedia.org/wiki/Earliest_deadline_first_scheduling)