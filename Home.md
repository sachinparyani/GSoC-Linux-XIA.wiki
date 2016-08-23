Welcome to the GSoC-Linux-XIA wiki!

[Linux XIA](https://github.com/AltraMayor/XIA-for-Linux/wiki) makes use of a hash table data structure for implementing the Forwarding Information Base(FIB) of various principals.

This project deals with replacement of the existing naive hash table with a [relativistic hash table] (https://www.usenix.org/legacy/event/atc11/tech/final_files/Triplett.pdf). I have bridged the gap between the FIB of Linux XIA and the existing code of relativistic hash table.

The relativistic hash table version of the Linux XIA FIB can be found [here](https://github.com/sachinparyani/GSoC-Linux-XIA/blob/master/rhashtable_fib.c)

