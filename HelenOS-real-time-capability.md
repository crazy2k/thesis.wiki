What "real-time" features does HelenOS provide? How does it compare to other operating systems? In short, how good is HelenOS as a real-time operating system?

Real-time operating systems usually have unique requirements in five general areas [MOR92][STA11]:

* Determinism
* Responsiveness
* User control
* Reliability
* Fail-soft operation

In the following pages, we are going to describe each of these and see how HelenOS responds to the requirements.

# Determinism

An important requirement for real-time operating systems is determinism, that is, their ability to perform operations within very specific time constraints. In theory, determinism can be taken to the extent that the system performs the same operation in the same amount of time, every time: This is called a fully deterministic system. Of course, this is, in practice, a very difficult (if not impossible) requirement to comply with, and usually an upper bound, which can be hard to respect too, is enough.

A more thorough analysis can be found in the bibliography, but the importance of determinism for a real-time operating system can be summarized as follows: How else, if it can't assure how much time its own operations will take, can the operating system assure some task will be scheduled according to its time constraints?

STA11:"One useful measure of the ability of an operating system to function deterministically is the maximum delay from the arrival of a high-priority device interrupt to when servicing begins. In non-real-time operating systems, this delay may be in the range of tens to hundreds of milliseconds, while in real-time operating systems that delay may have an upper bound of anywhere from a few microseconds to a  millisecond."

# Responsiveness

# User control

# Reliability

# Fail-soft operation

***

[MOR92] Kevin D. Morgan. 1992. The RTOS difference. BYTE 17, 8 (August 1992), 161-172.

[STA11] William Stallings. 2011. Operating systems: internals and design principles, 7 ed. (2011)