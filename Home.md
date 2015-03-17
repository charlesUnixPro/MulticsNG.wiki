Welcome to the MulticsNG wiki.

My thoughts on a path to create a Next Generation Multics implementation.

The execution efficiency and correctness of Multics was highly dependent on specialized hardware, such has:

* Rings (ring alarm, ring brackets)
* Tags in indirect address references     
* segments; specifically the segment number as a handle.

Looking at the memory models of current popular architectures, I have convinced myself that they are unsuitable for an efficient, robust implementation of Multics segments.

As an alternative, I want to explore the option of taking an existing processor architecture and modifying it to support Multics style segments. I have tentatively selected the OR1200 architecture; it is open source and synthesizable, and emulators are available.

The OR1200 is a 32 or 64 bit RISC processor. I propose adding registers to emulate the PR registers of the DPS8/M, an 'append unit' to process the contents of the extending addressing, and the needed instructions to manage the registers and append unit. (Not unlike the transition of the GE-635 to GE-645.)

