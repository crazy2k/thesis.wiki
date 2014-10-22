This document is a high-level description of HelenOS booting process for the x86 architecture. This is not part of the official documentation nor is it error-free. It's just a bunch of semi-ordered notes I've written while reading parts of HelenOS source code, in the persuit of getting more familiar with the project. That being my goal, I chose an architecture I feel somewhat comfortable with and, whenever I had to make a choice as to what code path to follow, I intentionally chose the simplest.

***

After HelenOS option is chosen in GRUB's list, control goes to code in `kernel/arch/ia32/src/boot/multiboot.S` (assuming a GRUB version that uses Multiboot and not Multiboot2), specifically to the `multiboot_image_start` label.