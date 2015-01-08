The [[HelenOS booting process]] article gives a high-level description of the booting process. At the end of the article, all CPUs need no more special configuration: They are ready to start running threads. To signal that, they must call the `scheduler()` function. The same is going to happen when a running thread consumes all its timeslice and consequently gets preempted; `scheduler()` will have to be called to schedule a new thread on that processor. So, what happens when `scheduler()` is invoked?

The `scheduler()` function is defined in `kernel/generic/src/proc/scheduler.c`. This function's caller expects that the following takes place:

1. The context of the current running thread (if any) is saved.
2. Another runnable thread is chosen, somehow.
3. The chosen thread's context is restored and consequently the thread gets to run.

# Context saving

The very first thing the `scheduler()` function does is disable interrupts. Then, the THE structure is inspected in order to see whether a thread was running. If that's the case, this thread's lock is taken, some accounting (related to CPU cycles) is done and this thread's context is saved. The macro `context_save()` (defined in `kernel/generic/include/context.h`) is invoked for that matter, and an architecture-dependent function is called to do the actual job which involves, basically, saving all important registers, including the program counter and stack pointer registers. Note that, since a function ends up being called, the registers that need to be saved, besides the program counter, are those that are required by the C function calling convention, and not necessarily all registers available.

After `context_save()` returns, the context is saved and, if macro `context_restore()` was invoked with this context as an argument, execution would resume immediately after the call to `context_save()`. An interesting trick is used here to make sure the `context_save()` caller and the restored thread go different paths: `context_save()` returns `1`, and `context_restore()` returns `0`. That way, it's easy to check whether we're the code that saved the context and now needs to advance with the scheduling procedure (that is, choose a new thread and restore its context) or we're the recently restored thread that just needs to keep running. Thus, code in `scheduler()` checks for `context_save()`'s return value and, if it's a `0`, it does some accounting, releases the thread's lock, restores interrupts and returns, making code after the `scheduler()` call run. If it's a `1`, however, scheduling procedure resumes.

# The need of a new stack

Let's keep assuming a thread was running before the call to `scheduler()`; the other case is, for example, when the CPU finished booting and wants to run its first thread, but this case, we shall see, is less interesting. After the call to `context_save()`, if we get a `1` as the return value, we're in position to proceed to the next step, that is, choose a new thread to run. A function called `find_best_thread()` is in charge of this.

The algorithm to find the best thread to run may vary, but it will likely always involve analyzing some of the current CPU's characteristics; more specifically, the CPU's runqueue. Suppose that, in the middle of its work, the `find_best_thread()` function blocks. If the current thread is not wired to the current CPU, a load-balancing thread could move it to another, less loaded CPU. Now, suppose the thread resumes execution in this new CPU; the calculations it has already done 