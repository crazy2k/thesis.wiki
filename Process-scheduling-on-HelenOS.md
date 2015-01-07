The [[HelenOS booting process]] article gives a high-level description of the booting process. At the end of the article, all CPUs need no more special configuration: They are ready to start running threads. To signal that, they must call the `scheduler()` function. The same is going to happen when a running thread consumes all its timeslice and consequently gets preempted; `scheduler()` will have to be called to schedule a new thread on that processor. So, what happens when `scheduler()` is invoked?

The `scheduler()` function is defined in `kernel/generic/src/proc/scheduler.c`. This function's caller expects that the following takes place:

1. The context of the current running thread (if any) is saved
2. Another runnable thread is chosen somehow
3. The chosen thread's context is restored and consequently the thread gets to run

The very first thing this function does is disable interrupts. Then, the THE structure is inspected in order to see if a thread was running. If that's the case, this thread's lock is taken, some accounting (related to CPU cycles) is done and this thread's context is saved. The macro `context_save()` (defined in `kernel/generic/include/context.h`) is invoked for that matter, and an architecture-dependent function is called to do the actual job which involves, basically, saving all important registers, including the program counter and stack pointer registers.