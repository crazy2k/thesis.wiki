Probably the main difference between real-time and non-real-time operating systems is the strict requirements of their users when it comes to asynchronous events servicing. These events usually signal the system via I/O interrupts. Since our analysis is centered on the behavior of the system upon the occurrence of events, it's important to know exactly what happens since the very moment the event occurs until the system takes appropriate action.

As expected, many parts of this process are architecture-dependent. In the following description, we will try to be as generic as possible but, in case a step involves actions that depend on the architecture, of the many that HelenOS currently supports, we will use Intel's IA-32 architecture as reference.

Once an event occurs, the following takes place:

1. **Hardware signals the interrupt controller which, in turn, signals the processor.** The processor looks into the interrupt vector table (set up by the system) for the interrupt handler for this specific interrupt.
2. **The processor gives control to the interrupt handler.** This step usually involves, in the best case scenario, a push of some data to the current stack so that previous processor state can be restored after interrupt is handled. In x86, it's the CPU flags, the instruction pointer and the code segment register. In the worst case scenario, for example, when the handler has to be executed at a different privilege level, this step may involve a stack switch before the aforementioned pushes and even some pushes to the stack with additional error codes.
3. **Interrupt handler gets executed.** All interrupt handlers are basically the same in HelenOS, since dispatching to the appropriate *exception handler* (that's how the specific handlers are called in HelenOS) is done at a later time. In x86, interrupt handlers do the following:
 * Save general purpose registers and segment registers
 * Change data segment registers to kernel data segment selector
 * Call the `exc_dispatch()` function