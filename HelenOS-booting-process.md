This document is a high-level description of HelenOS booting process for the x86 architecture. This is not part of the official documentation nor is it error-free. It's just a bunch of semi-ordered notes I've written while reading parts of HelenOS source code, in the persuit of getting more familiar with the project. That being my goal, I chose an architecture I feel somewhat comfortable with and, whenever I had to make a choice as to what code path to follow, I intentionally chose the simplest.

***

The first part of the booting process is very architecture-dependent. As an example, we'll assume we're on x86, and out bootloader is GRUB.

After HelenOS option is chosen in GRUB's list, control goes to code in `kernel/arch/ia32/src/boot/multiboot.S` (assuming a GRUB version that uses Multiboot and not Multiboot2), specifically to the `multiboot_image_start` label, as dictated by the `entry_addr` field in the Multiboot header in that same file (see [The layout of Multiboot header](http://www.gnu.org/software/grub/manual/multiboot/multiboot.html#Header-layout)).

When the Multiboot-compliant GRUB makes the jump to our code, our machine has a certain state (as defined in [section 3.2 Machine state in the specification](http://www.gnu.org/software/grub/manual/multiboot/multiboot.html#Machine-state); for example, some general-purpose registers are set to specific values and machine is in protected mode). So, the first thing code under `multiboot_image_start` does is set up a new, clearly defined state. It starts by clearing the interrupt and direction flags in `EFLAGS` and then initializes `esp` and the GDT and IDT registers with values used in bootstrapping. After that, the code sets all segment registers to the same value, a selector pointing to the kernel data descriptor (indexed by `KDATA_DES`) in the GDT, except for the code segment register, which is set to a selector pointing to the kernel text descriptor (indexed by `KTEXT_DES`) via a jump.

Once that is done, `cpuid` instruction is used to check whether the processor supports Page Size Extension (PSE). Depending on that, a different routine is called to create and fill the page directory and page tables and then enable paging. With paging enabled, stack is prepared in order to start calling C functions with specific parameters. The first function is `arch_pre_main()` (located in `kernel/arch/ia32/src/ia32.c`), which does x86-specific initialization (mainly, parse multiboot information and extract whatever is necessary). After that, everything's ready to call function `main_bsp()` (in `kernel/generic/src/main/main.c`).

That function is where all architecture-dependent bootstrapping code jumps to, so the following, except when noted otherwise, is architecture-independent. The "bsp" in `main_bsp()` stands for "bootstrapping  processor". The bootstrapping processor is the processor that somehow was selected to run first and thus it's the one that's been running since boot-up; if this is a multiprocessor system then all other processors are still to be brought up. The `main_bsp()` function is in charge of calculating the address for a new stack and then switch to it.

When the switch is done, code in function `main_bsp_separated_stack()` starts executing. Here, the first thing that is done is initialize the THE structure. This structure is located at the base address of every kernel stack and contains information such as whether preemption is enabled and what are the current CPU, thread, task and address space. After this, kernel version is printed, some information is logged and then all kernel subsystems are initialized (by calling each subsystem's `<subsystem>_init()` function). The following are some of the most notable and are initialized in the order they are listed:

1. Kernel console (if configured)
2. Exception handling
3. Memory management
4. Slab allocator for cpucache (not sure what this is)
5. CPU
6. Scheduler
7. Task
8. Thread
9. IPC

Right after that, a task named "kernel", whose associated address space is the kernel space, is created and then a thread belonging to that task is created too. This thread's name is "kinit" and will be in charge of running the `kinit()` function. After the "kinit" thread is created, its state is switched to `Ready` (via de `thread_ready()` function) and the `scheduler()` function is called. This call to the `scheduler()` function means the first processor, the bootstrap processor, needs no more set up: It's ready to run its first thread which will be, of course, the "kinit" thread.

As we said earlier, the "kinit" thread runs the `kinit()` function. This function does some higher-level kernel initialization, which includes, if SMP is configured, bringing up all the other processors, the application processors. For this, the "kmp" thread is created, marked as wired to the first processor and finally marked ready. The "kinit" thread then blocks waiting for this newly-created thread to exit. The "kmp" thread, which runs the `kmp()` function, does all the necessary previous work to bring up all the application processors, and then brings them up, one at a time. Each of these processors will run, as the very first thing, code in `kernel/arch/ia32/src/smp/ap.S` which will end up calling the `main_ap()` function which, in turn, will end up calling `main_ap_separated_stack()`. These functions will do some necessary initialization for the CPU they are running on and finally call `scheduler()` too.

After all threads have called the `scheduler()` function, we have a fully functional system.