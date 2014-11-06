The idea with this page is to explore all possible thesis topics. Initially, I'll go wide, instead of deep. I want to know which broad areas I am and which ones I am not interested in enough to make a thesis about.

## Summary

Topic                        | Promising | Not promising
:----------------------------|:---------:|:------------:
**Process Management**       |           |
Improve interproc. isolation | x         |
**Filesystem**               |           |
Improve VFS                  | x         |
**Disk**                     |           |
Implement LVM                | x         |
**FUSE**                     |           | x
**Memory**                   |           |
Implement RCU-variants       |           | x
Improve RCU scalability      |           | x
**Networking**               |           | x
**Testing**                  |           |
Add test cases               |           | x
Continous integration        |           | x
Improve/extend testing fw    | x         |
**Graphics**                 |           | x
**Audio**                    |           | x
**NUMA**                     |           |
Support for other NUMA archs | x         |
Improve NUMA support         | x         |
Port existing frameworks     | x         |
**Applications**             |           |
QEMU                         |           |
Bazaar                       |           |
DOSBox                       |           |
Improve userspace debugging  | x         |
**Misc.**                    |           |
GCC stuff                    |           | x
PAE on IA-32                 | x         |
Service manager              | x
Graceful system shutdown     | x


## "Possible further work" after reading theses

For this, I haven't read the whole theses; that would take too much time in this stage (remember wide over deep). Instead, I only read the last part which usually talks specifically about possible further work. Some ideas are mine and some are proposed by the theses' authors.

### Bachelor theses

* [HelenOS Installer](https://docs.google.com/viewer?url=http%3A%2F%2Fwww.helenos.org%2Fdoc%2Ftheses%2Fdt-thesis.pdf), 2014: Implement LVM.
* [Improved VFS design for HelenOS](https://docs.google.com/viewer?url=http%3A%2F%2Fwww.helenos.org%2Fdoc%2Ftheses%2Fjzr-thesis.pdf), 2013: Author talks about HelenOS having flaws related to inter-process isolation. And says that after those are fixed, the implemented services could be used secure user accounts and secure environments for applications. So, two possible things to work on: HelenOS' flaws in inter-process isolation, and improvements on the VFS.

### Master theses

* [HelenOS VFS-FUSE connector](http://docs.google.com/viewer?url=http%3A%2F%2Fwww.helenos.org%2Fdoc%2Ftheses%2Fzb-thesis.pdf), 2014: It's not clear whether there's anything else FUSE-related to work on.
* [Read-Copy-Update for HelenOS](http://docs.google.com/viewer?url=http%3A%2F%2Fwww.helenos.org%2Fdoc%2Ftheses%2Fah-thesis.pdf), 2013: Implement RCU-variants for specific cases. Implement hierarchical locking to make RCU's write-side more scalable.
* [IPv6 for HelenOS](http://docs.google.com/viewer?url=http%3A%2F%2Fwww.helenos.org%2Fdoc%2Ftheses%2Fas-thesis.pdf), 2013: Some IPv6 features are still missing and, according to the author, should not be very complicated to implement.
* [Testing Framework for HelenOS](http://docs.google.com/viewer?url=http%3A%2F%2Fwww.helenos.org%2Fdoc%2Ftheses%2Fms-mthesis.pdf), 2013: Add test cases. Implement continous integration process. Improve or extend testing framework.
* [HelenOS sound subsystem](http://docs.google.com/viewer?url=http%3A%2F%2Fwww.helenos.org%2Fdoc%2Ftheses%2Fjve-thesis.pdf), 2013: Attack specific problems and missing features of the audio system. Port or create user applications. 
* [Graphics stack for HelenOS](http://docs.google.com/viewer?url=http%3A%2F%2Fwww.helenos.org%2Fdoc%2Ftheses%2Fpk-thesis.pdf), 2013: Improvement to the graphics driver (direct rendering, acceleration), graphics library and  widget toolkit. Desktop environment. Platform specific improvements. Porting of existing libraries and toolkits.  
* [Support for NUMA hardware in HelenOS](http://docs.google.com/viewer?url=http%3A%2F%2Fwww.helenos.org%2Fdoc%2Ftheses%2Fvh-thesis.pdf), 2011: Add support for NUMA architectures other than Intel/AMD. Work on different features that would make NUMA support better. Port existing parallel programming frameworks. 

## Interesting tickets

The following is a list of interesting tickets in [HelenOS' trac](http://trac.helenos.org/). Probably none of them is big or interesting enough for a thesis, but they can give me ideas for a proper topic.

* [Ticket #402: Port QEMU to HelenOS](http://trac.helenos.org/ticket/402): Interesting, but if I choose this, I think most of my work would be focused on QEMU rather than on HelenOS.
* [Ticket #573: Port Bazaar to HelenOS](http://trac.helenos.org/ticket/573)
* [Ticket #526: Port DOSBox to HelenOS](http://trac.helenos.org/ticket/526)
* [Ticket #313: Enhancement of user space debugging and observability features](http://trac.helenos.org/ticket/313): Interesting.
* [Ticket #574: Add \*-helenos-\* target to GCC](http://trac.helenos.org/ticket/574): Looks a bit boring.
* [Ticket #11: Support PAE on ia32](http://trac.helenos.org/ticket/11): This ticket is quite old. Is it still valid? Looks interesting, and having seen how neatly organized everything is in HelenOS, it isn't that scary.
* [Ticket #525: Service manager](http://trac.helenos.org/ticket/525): Interesting, but seems too much on the userspace side.
* [Ticket #414: Graceful system shutdown](http://trac.helenos.org/ticket/414): Interesting.