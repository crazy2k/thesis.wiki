The [[HelenOS booting process]] article gives a high-level description of the booting process. At the end of the article, all CPUs need no more special configuration: They are ready to start running threads. To signal that, they must call the `scheduler()` function. The same is going to happen when a running thread consumes all its timeslice and consequently gets preempted; `scheduler()` will have to be called to schedule a new thread on that processor. So, what happens when `scheduler()` is invoked?

The `scheduler()` function is defined in `kernel/generic/src/proc/scheduler.c`. This function's caller expects that the following takes place:

1. The context of the current running thread (if any) is saved.
2. Another runnable thread is chosen, somehow.
3. The chosen thread's context is restored and consequently the thread gets to run.

# Context saving

The very first thing the `scheduler()` function does is disable interrupts. Then, the THE structure is inspected in order to see whether a thread was running. If that's the case, this thread's lock is taken, some accounting (related to CPU cycles) is done and this thread's context is saved. The macro `context_save()` (defined in `kernel/generic/include/context.h`) is invoked for that matter, and an architecture-dependent function is called to do the actual job which involves, basically, saving all important registers, including the program counter and stack pointer registers. Note that, since a function ends up being called, the registers that need to be saved, besides the program counter, are those that are required by the C function calling convention, and not necessarily all registers available.

After `context_save()` returns, the context is saved and, if macro `context_restore()` was invoked with this context as an argument, execution would resume immediately after the call to `context_save()`. An interesting trick is used here to make sure the `context_save()` caller and the restored thread go different paths: `context_save()` returns `1`, and `context_restore()` returns `0`. That way, it's easy to check whether we're the code that saved the context and now needs to advance with the scheduling procedure (that is, choose a new thread and restore its context) or we're the recently restored thread that just needs to keep running. Thus, code in `scheduler()` checks for `context_save()`'s return value and, if it's a `0`, it does some accounting, releases the thread's lock, restores interrupts and returns, making code after the `scheduler()` call run. If it's a `1`, however, scheduling procedure resumes.

# The need of a new stack

Let's keep assuming a thread was running before the call to `scheduler()`; the other case is, for example, when the CPU finished booting and wants to run its first thread, but this case, we shall see, is less interesting. After the call to `context_save()`, if we get a `1` as the return value, we're in position to proceed to the next step, that is, choose a new thread to run. But there's something we have to take care of before that.

Even though the thread's context has already been saved, we still can ruin the thread's, supposedly frozen, state: The stack we're using in our scheduler code now is the same we want to preserve for the thread. Yes, if we just keep pushing data into the stack, we're not going to touch old pushed values, but it's hard to guarantee that given that the compiler might be trying to be too smart and might touch portions of the stack we want to leave untouched. On top of that, the opposite phenomenon can occur: Imagine that our scheduler code gets blocked and the old thread gets to run; the thread may modify the stack and break our code. Therefore, before doing anything else, we need to switch to a new, different stack.

# Finding the best thread

Once with the new stack, if there's a current thread, its state is checked and appropriate action is taken depending on its state; for example, if the thread was running, it's marked as ready. When that is done, it's time to choose the thread we want to run next. The function that takes care of this is `find_best_thread()`.

The algorithm in `find_best_thread()` does as follows:

1. If there are no ready threads in the current CPU, then the CPU goes to sleep. When an interrupt occurs, this code will wake up and loop, that is, it will check again whether there are ready threads in the current CPU. Whenever a ready threads appears, code proceeds to the next item.
2. CPU runqueues are inspected, one at a time, and from the highest priority (runqueue 0) to the lowest (runqueue `RQ_COUNT - 1`). The first thread from the highest priority runqueue that has available threads is chosen to run. Once the thread is chosen, it's assigned a timeslice whose length is inversely proportional to its priority.
3. The thread is returned.

When the thread is returned by `find_best_thread()`, the thread's priority is read and the `relink_rq()` function is called with that priority, let's call it `pri`, as an argument. `relink_rq()` is in charge of elevating the priority of all the threads whose priority is lower than `pri`. This, of course, involves moving the threads to the appropriate runqueues. After that, the thread's context is restored and it resumes/starts running.