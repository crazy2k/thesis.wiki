The idea with this page is to explore all possible thesis topics. Initially, I'll go wide, instead of deep. I want to know which broad areas I am and which ones I am not interested in enough to make a thesis about.

# Summary

The list of possible topics has shrinked to the following.

## Improve userspace debugging; DTrace-like instrumentation and observability

    - Not as interesting as the other two still alive

## ~~FUSE~~
FUSE is described as a userspace filesystem framework. The original implementation consists of a kernel modulo, a userspace library and a mount utility.

    + Not the first thesis on FUSE (there's prev. experience in the topic so thesis can go faster)
    - I don't find the topic extremely interesting

## Service manager and Graceful system shutdown

A service manager is needed to make services start/stop in a neat and efficient way. Also, shutdown should be done better than how it's done today (pretty much just killing everything without notification nor proper cleanups). I think these topics can be merged into one.

    + I find it interesting

## Real-time HelenOS

    + Interesting
    + I'd probably learn relevant stuff
    - Sounds hard (lots of hair-pulling moments)
    - Probably involves touching lots of parts of the system

## ~~Port HelenOS to Raspberry Pi or BeagleBoard-xM~~

This one was easy. I won't be in Buenos Aires for some time, and I don't want my thesis to stall because of a broken piece of hardware I can't replace easily.

***

Here's the old list of possible topics:

* **Process Management**
 * ~~Improve interproc. isolation~~
* **Filesystem**
 * ~~Improve VFS~~
* **Disk**
 * ~~Implement LVM~~
* **FUSE**
* **Memory**
 * ~~Implement RCU-variants~~
 * ~~Improve RCU scalability~~
* ~~**Networking**~~
* **Testing**
 * ~~Add test cases~~
 * ~~Continous integration~~
 * ~~Improve/extend testing framework~~
* ~~**Graphics**~~
* ~~**Audio**~~
* ~~**NUMA**~~
 * ~~Support for other NUMA archs~~
 * ~~Improve NUMA support~~
 * ~~Port existing frameworks~~
* **Applications**
 * ~~QEMU~~
 * ~~Bazaar~~
 * ~~DOSBox~~
 * Improve userspace debugging
* **Misc.**
 * ~~GCC stuff~~
 * ~~PAE on IA-32~~
 * Port HelenOS to Raspberry Pi or BeagleBoard-xM
 * Service manager
 * Graceful system shutdown
 * ~~Green HelenOS~~
 * Real-time HelenOS
 * ~~Port ZFS to HelenOS~~
 * ~~HelenOS as a development platform~~
 * DTrace-like instrumentation and observability
 * ~~Multi-instance VFS, file system namespaces~~
 * ~~User space scheduling, user space paging, user space driven SMP initialization~~

# "Possible further work" after reading theses

For this, I haven't read the whole theses; that would take too much time in this stage (remember wide over deep). Instead, I only read the last part which usually talks specifically about possible further work. Some ideas are mine and some are proposed by the theses' authors.

## Bachelor theses

* [HelenOS Installer](https://docs.google.com/viewer?url=http%3A%2F%2Fwww.helenos.org%2Fdoc%2Ftheses%2Fdt-thesis.pdf), 2014: Implement LVM.
* [Improved VFS design for HelenOS](https://docs.google.com/viewer?url=http%3A%2F%2Fwww.helenos.org%2Fdoc%2Ftheses%2Fjzr-thesis.pdf), 2013: Author talks about HelenOS having flaws related to inter-process isolation. And says that after those are fixed, the implemented services could be used secure user accounts and secure environments for applications. So, two possible things to work on: HelenOS' flaws in inter-process isolation, and improvements on the VFS.

## Master theses

* [HelenOS VFS-FUSE connector](http://docs.google.com/viewer?url=http%3A%2F%2Fwww.helenos.org%2Fdoc%2Ftheses%2Fzb-thesis.pdf), 2014: It's not clear whether there's anything else FUSE-related to work on.
* [Read-Copy-Update for HelenOS](http://docs.google.com/viewer?url=http%3A%2F%2Fwww.helenos.org%2Fdoc%2Ftheses%2Fah-thesis.pdf), 2013: Implement RCU-variants for specific cases. Implement hierarchical locking to make RCU's write-side more scalable.
* [IPv6 for HelenOS](http://docs.google.com/viewer?url=http%3A%2F%2Fwww.helenos.org%2Fdoc%2Ftheses%2Fas-thesis.pdf), 2013: Some IPv6 features are still missing and, according to the author, should not be very complicated to implement.
* [Testing Framework for HelenOS](http://docs.google.com/viewer?url=http%3A%2F%2Fwww.helenos.org%2Fdoc%2Ftheses%2Fms-mthesis.pdf), 2013: Add test cases. Implement continous integration process. Improve or extend testing framework.
* [HelenOS sound subsystem](http://docs.google.com/viewer?url=http%3A%2F%2Fwww.helenos.org%2Fdoc%2Ftheses%2Fjve-thesis.pdf), 2013: Attack specific problems and missing features of the audio system. Port or create user applications. 
* [Graphics stack for HelenOS](http://docs.google.com/viewer?url=http%3A%2F%2Fwww.helenos.org%2Fdoc%2Ftheses%2Fpk-thesis.pdf), 2013: Improvement to the graphics driver (direct rendering, acceleration), graphics library and  widget toolkit. Desktop environment. Platform specific improvements. Porting of existing libraries and toolkits.  
* [Support for NUMA hardware in HelenOS](http://docs.google.com/viewer?url=http%3A%2F%2Fwww.helenos.org%2Fdoc%2Ftheses%2Fvh-thesis.pdf), 2011: Add support for NUMA architectures other than Intel/AMD. Work on different features that would make NUMA support better. Port existing parallel programming frameworks. 

# Interesting tickets

The following is a list of interesting tickets in [HelenOS' trac](http://trac.helenos.org/). Probably none of them is big or interesting enough for a thesis, but they can give me ideas for a proper topic.

* [Ticket #402: Port QEMU to HelenOS](http://trac.helenos.org/ticket/402): Interesting, but if I choose this, I think most of my work would be focused on QEMU rather than on HelenOS.
* [Ticket #573: Port Bazaar to HelenOS](http://trac.helenos.org/ticket/573)
* [Ticket #526: Port DOSBox to HelenOS](http://trac.helenos.org/ticket/526)
* [Ticket #313: Enhancement of user space debugging and observability features](http://trac.helenos.org/ticket/313): Interesting.
* [Ticket #574: Add \*-helenos-\* target to GCC](http://trac.helenos.org/ticket/574): Looks a bit boring.
* [Ticket #11: Support PAE on ia32](http://trac.helenos.org/ticket/11): This ticket is quite old. Is it still valid? Looks interesting, and having seen how neatly organized everything is in HelenOS, it isn't that scary.
* [Ticket #525: Service manager](http://trac.helenos.org/ticket/525): Interesting, but seems too much on the userspace side.
* [Ticket #414: Graceful system shutdown](http://trac.helenos.org/ticket/414): Interesting.

# Contemplated platforms

* [Raspberry Pi](http://trac.helenos.org/wiki/ContemplatedPlatforms#RaspberryPi): This was the only platform that caught my attention, mainly because it's easy to get one of those, but I don't know if there's anything interesting in porting HelenOS to these. (Same may apply to [BeagleBoard-xM](http://trac.helenos.org/wiki/ContemplatedPlatforms#BeagleBoard-xM).)

# Contemplated features

* [Green HelenOS](http://trac.helenos.org/wiki/ContemplatedFeatures#GreenHelenOS): It would be nice to have that in HelenOS, but I don't find it so interesting.
* [Real-time HelenOS](http://trac.helenos.org/wiki/ContemplatedFeatures#Real-timeHelenOS): A bit scary, but interesting.
* [Port ZFS to HelenOS](http://trac.helenos.org/wiki/ContemplatedFeatures#PortZFStoHelenOS): Doesn't sound interesting.
* [HelenOS as a development platform](http://trac.helenos.org/wiki/ContemplatedFeatures#HelenOSasadevelopmentplatform): Too much on the userspace side to me.
* [Other particular topics](http://trac.helenos.org/wiki/ContemplatedFeatures#Otherparticulartopics)
 * DTrace-like instrumentation and observability: Definitely interesting.
 * Multi-instance VFS, file system namespaces: Sounds good, but someone else is working on VFS and that makes it less attractive.
 * User space scheduling, user space paging, user space driven SMP initialization: How much of this is already done? Sounds good, but not so interesting.