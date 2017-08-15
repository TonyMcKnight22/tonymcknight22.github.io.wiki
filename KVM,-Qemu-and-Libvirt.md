# 1 General
KVM (Kernel Virtual Machine) is a Linux kernel module that allows a user space program to utilize the hardware virtualization features of various processors. Today, it supports recent Intel and AMD processors (x86 and x86_64), PPC 440, PPC 970, S/390, ARM (Cortex A15, AArch64), and MIPS32 processors.

QEMU can make use of KVM when running a target architecture that is the same as the host architecture. For instance, when running qemu-system-x86 on an x86 compatible processor, you can take advantage of the KVM acceleration - giving you benefit for your host and your guest system.

To use KVM pass --enable-kvm to QEMU.

The KVM project used to maintain a fork of QEMU called qemu-kvm. All feature differences have been merged into QEMU upstream and the development of the fork suspended.
This modified QEMU is called qemu-kvm, which can interact with KVM modules directly and safely execute instructions from the VM directly on the CPU without using dynamic translations. In short, we use qemu-kvm binary to run the KVM-based virtual machines.

The libvirt manages qemu-kvm and qemu-kvm runs the KVM virtual machines.
The qemu-kvm binary is now deprecated and all of the codes in that are now merged with the qemu-system-x86_64 binary.

# 2 KVM
KVM exposes a device file called /dev/kvm to applications to make use of the ioctls() provided. QEMU(qemu-kvm) makes use of this device file to talk with KVM and to create, initialize, and manage the kernel mode context of virtual machines.
Previously, we mentioned that the QEMU-KVM user space hosts the virtual machine's physical address space within the user mode address space of QEMU-KVM, which includes memory-mapped I/O. KVM helps to achieve that. There are more things achieved with the help of KVM. Below are some of those.

• Emulation of certain I/O devices, for example (via "mmio") the per-CPU local APIC and the system-wide IOAPIC.

• Emulation of certain "privileged" (R/W of system registers CR0, CR3 and CR4) instructions.

• The facilitation to run guest code via VMENTRY and handling of "intercepted events" at VMEXIT.

• "Injection" of events such as virtual interrupts and page faults into the flow of execution of the virtual machine and so on are also achieved with the help of KVM.

KVM is a virtualization feature in the Linux kernel that lets a program such as QEMU safely execute guest code directly on the host CPU. This is only possible when the target architecture is supported by the host CPU.

The KVM or kernel-based virtual machine is not a full hypervisor; however, with the help of QEMU and emulators (a slightly modified QEMU for I/O device emulation and BIOS), it can become one. KVM needs hardware virtualization capable processors to operate. Using these capabilities, KVM turns the standard Linux kernel into a hypervisor.

KVM loads the kvm-intel.ko (if the vmx flag is present) or kvm-amd.ko (if the svm flag is present) modules. This turns the Linux kernel into a hypervisor, thus achieving virtualization. 

# 3 Qemu (Quick Emulator)
• Qemu as an Emulator: just like Simics. In this mode, QEMU emulates CPUs through dynamic binary translation techniques and provides a set of device models.The binary translator that does this job is known as Tiny Code Generator (TCG); it's a Just-In-Time compiler.

• Qemu as a virtualizer: This is the mode where QEMU executes the guest code directly on the host CPU, thus achieving native performance. 

In any mode (either as a virtualizer or emulator), QEMU DOES NOT ONLY emulate the processor, it also emulates different peripherals, such as disks, networks, VGA, PCI, serial and parallel ports, USB, and so on. Apart from this I/O device emulation, when working with KVM, QEMU-KVM creates and initializes virtual machines. It also initializes different posix threads for each virtual CPU (refer to the following figure) of a guest. Also, it provides a framework to emulate the virtual machine's physical address space within the user mode address space of QEMU-KVM:

![](https://github.com/TonyMcKnight22/tonymcknight22.github.io/blob/master/wikiimages/Qemu.as.a.Virtualizer.png)

To execute the guest code in the physical CPU, QEMU makes use of posix threads. That said, the guest virtual CPUs are executed in the host kernel as posix threads. This itself brings lots of advantages, as these are just some processes for the host kernel in a high-level view. From another angle, the user space part of the KVM hypervisor is provided by QEMU. QEMU runs the guest code via the KVM kernel module. When working with KVM, QEMU also does I/O emulation, I/O device setup, live migration, and so on.

QEMU opens the device file (/dev/kvm) exposed by the KVM kernel module and executes ioctls() on it. To conclude, KVM makes use of QEMU to become a complete hypervisor, and KVM is an accelerator or enabler of the hardware virtualization extensions (VMX or SVM) provided by the processor to be tightly coupled with the CPU architecture. Indirectly, this conveys that virtual systems also have to use the same architecture to make use of hardware virtualization extensions/capabilities.

QEMU-KVM is a multithreaded, event-driven (with a big lock) application. The important threads are:

• Main thread

• Worker threads for virtual disk I/O backend

• One thread for each virtual CPU

![](https://github.com/TonyMcKnight22/tonymcknight22.github.io/blob/master/wikiimages/KVM.Guest.png)

# 4 Libvirt
The goal of the libvirt library is to provide a common and stable layer to manage VMs running on a hypervisor. In short, as a management layer it is responsible for providing the API that does management tasks such as virtual machine provision, creation, modification, monitoring, control, migration, and so on.

![](https://github.com/TonyMcKnight22/tonymcknight22.github.io/blob/master/wikiimages/Libvirt.Overview.png)

![](https://github.com/TonyMcKnight22/tonymcknight22.github.io/blob/master/wikiimages/Libvirt.with.Remote.Connection.png)

Libvirt spawns the QEMU-KVM process and QEMU talks to the KVM kernel modules. In short, QEMU talks to the KVM via different ioctl() to the/dev/kvm device file exposed by the KVM kernel module. To create a VM (for example: virsh create), all libvirt does is to spawn a QEMU process, which in turns creates the virtual machine. Please note that a separate QEMU-KVM process is launched for each virtual machine by libvirtd. The properties of virtual machines (the number of CPUs, memory size, and I/O device configuration) are defined in separate XML files, which are located in the /etc/libvirt/qemu directory. libvirtd uses the details from these XML files to derive the argument list that is passed to the QEMU-KVM process. The libvirt clients issue requests via the AF_UNIX socket /var/run/libvirt/libvirt-sock on which libvirtd is listening.

![](https://github.com/TonyMcKnight22/tonymcknight22.github.io/blob/master/wikiimages/the.connection.of.libvirt.qemu-kvm.and.kvm.png)
