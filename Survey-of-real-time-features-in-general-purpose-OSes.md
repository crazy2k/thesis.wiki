# Linux

The Linux scheduling algorithm can be summarized in the following pseudocode:

    for c in scheduling_classes:
        p = c.pick_next_process()
        if p:
            return p

Scheduling classes are iterated in decreasing priority order. Priority order today is:

1. Stop scheduling class
2. Deadline scheduling class
3. Real-time scheduling class 
4. CFS scheduling class 
5. Idle scheduling class 

The Stop scheduling class is a special scheduling class that allows for a function to run on a CPU in the context of a task with the highest possible priority, that is, it can't be preempted and it preempts any other task. 