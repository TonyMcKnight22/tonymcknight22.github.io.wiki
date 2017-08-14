# 1 General
KVM (Kernel Virtual Machine) is a Linux kernel module that allows a user space program to utilize the hardware virtualization features of various processors. Today, it supports recent Intel and AMD processors (x86 and x86_64), PPC 440, PPC 970, S/390, ARM (Cortex A15, AArch64), and MIPS32 processors.

QEMU can make use of KVM when running a target architecture that is the same as the host architecture. For instance, when running qemu-system-x86 on an x86 compatible processor, you can take advantage of the KVM acceleration - giving you benefit for your host and your guest system.
To use KVM pass --enable-kvm to QEMU.

The KVM project used to maintain a fork of QEMU called qemu-kvm. All feature differences have been merged into QEMU upstream and the development of the fork suspended.
This modified QEMU is called qemu-kvm, which can interact with KVM modules directly and safely execute instructions from the VM directly on the CPU without using dynamic translations. In short, we use qemu-kvm binary to run the KVM-based virtual machines.

libvirt manages qemu-kvm and qemu-kvm runs the KVM virtual machines.
The qemu-kvm binary is now deprecated and all of the codes in that are now merged with the qemu-system-x86_64 binary.