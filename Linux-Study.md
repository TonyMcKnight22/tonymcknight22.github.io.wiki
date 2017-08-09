# 1 用户空间和内核空间
![](https://github.com/TonyMcKnight22/tonymcknight22.github.io/blob/master/wikiimages/A.Process.Virtual.Memory.png)

![](https://github.com/TonyMcKnight22/tonymcknight22.github.io/blob/master/wikiimages/Linux.Components.Based.on.UserSpace.and.CoreSpace.png)

# 2 进程上下文
当一个程序执行了系统调用或者触发某个异常，此时就会陷入内核空间，内核此时代表进程执行，并处于进程上下文中。

进程上下文, 就是进程运行时的环境。具体来说就是各个变量和数据，包括所有的寄存器变量、进程打开的文件、内存信息等。

进程上下文分为三个部分，用户级上下文、寄存器上下文以及系统级上下文：
* 用户级上下文: 正文、数据、用户堆栈以及共享存储区；
* 寄存器上下文: 通用寄存器、程序寄存器(IP)、处理器状态寄存器(EFLAGS)、栈指针(ESP)；
* 系统级上下文: 进程控制块task_struct、内存管理信息(mm_struct、vm_area_struct、pgd、pte)、内核栈。

当发生进程调度时，进行进程切换就是上下文切换(context switch)。操作系统必须对上面提到的全部信息进行切换，新调度的进程才能运行。而系统调用进行的模式切换(mode switch)。模式切换与进程切换比较起来，容易很多，而且节省时间，因为模式切换最主要的任务只是切换进程寄存器上下文的切换。

程序在执行过程中通常有用户态和内核态两种状态，CPU对处于内核态根据上下文环境进一步细分，因此有了下面三种状态：
* 内核态，运行于进程上下文，内核代表进程运行于内核空间。
* 内核态，运行于中断上下文，内核代表硬件运行于内核空间。
* 用户态，运行于用户空间。

进程上下文中主要执行的是异常处理程序和**内核线程**。

>摘录Linux注释的内容如下：
Process Context
-------------------------------------------
>One of the most important parts of a process is the executing program code. This code is read in from an executable file and executed within the program's address space. Normal program execution occurs in user-space. **When a program executes a system call or triggers an exception, it enters kernel-space. At this point, the kernel is said to be "executing on behalf of the process" and is in process context.** When in process context, the current macro is valid[7]. Upon exiting the kernel, the process resumes execution in user-space, unless a higher-priority process has become runnable in the interim(过渡期), in which case the scheduler is invoked to select the higher priority process.

>Other than process context there is interrupt context, In interrupt context, the system is not running on behalf of a process, but is executing an interrupt handler. There is no process tied to interrupt handlers and consequently no process context.

>System calls and exception handlers are well-defined interfaces into the kernel. A process can begin executing in kernel-space only through one of these interfaces -- all access to the kernel is through these interfaces.

-------------------------------------------

# 3 中断上下文
硬件通过触发中断信号，导致内核调用中断处理程序或软中断，进入内核空间。这个过程中，硬件的一些变量和参数也要传递给内核，内核通过这些参数进行中断处理。

中断上下文, 可以看作就是硬件传递过来的这些参数和内核需要保存的一些其他环境（主要是当前被打断执行的进程环境）。

因为中断上下文是和特定进程无关的，它是内核代表硬件运行在内核空间，所以在中断上下文无法访问用户空间的虚拟地址。

运行于进程上下文的内核代码是可抢占的，但中断上下文则会一直运行至结束，不会被抢占。 

>摘录Linux注释的内容如下：
Interrupt Context
-------------------------------------------
>**When executing an interrupt handler or bottom half, the kernel is in interrupt context.** Recall that process context is the mode of operation the kernel is in while it is executing on behalf of a process -- for example, executing a system call or running a kernel thread. In process context, the current macro points to the associated task. Furthermore, because a process is coupled to the kernel in process context(因为进程是以进程上文的形式连接到内核中的), **process context can sleep or otherwise invoke the scheduler.**

>Interrupt context, on the other hand, is not associated with a process. The current macro is not relevant (although it points to the interrupted process). Without a backing process(由于没有进程的背景),**interrupt context cannot sleep **-- how would it ever reschedule?(否则怎么再对它重新调度?) **Therefore, you cannot call certain functions from interrupt context. If a function sleeps, you cannot use it from your interrupt handler -- this limits the functions that one can call from an interrupt handler.(这是对什么样的函数可以在中断处理程序中使用的限制)**

>Interrupt context is time critical because the interrupt handler interrupts other code. Code should be quick and simple. Busy looping is discouraged. This is a very important point; **always keep in mind that your interrupt handler has interrupted other code (possibly even another interrupt handler on a different line!).** Because of this asynchronous nature, it is imperative(必须) that all interrupt handlers be as quick and as simple as possible. As much as possible, work should be pushed out from the interrupt handler and performed in a bottom half, which runs at a more convenient time.

>The setup of an interrupt handler's stacks is a configuration option. Historically, interrupt handlers did not receive(拥有) their own stacks. Instead, they would share the stack of the process that they interrupted[1]. The kernel stack is two pages in size; typically, that is 8KB on 32-bit architectures and 16KB on 64-bit architectures. Because in this setup interrupt handlers share the stack, they must be exceptionally frugal(必须非常节省) with what data they allocate there. Of course, the kernel stack is limited to begin with, so all kernel code should be cautious. 

>A process is always running. When nothing else is schedulable, the idle task runs. 

-------------------------------------------

# 4 系统调用的典型实现（Linux）
Linux 的系统调用通过 int 0x80 实现，用系统调用号来区分入口函数。操作系统实现系统调用的基本过程是：

    1)应用程序调用库函数（API）；
    2)API 将系统调用号存入 EAX，然后通过中断调用使系统进入内核态；
    3)内核中的中断处理函数根据系统调用号，调用对应的内核函数（系统调用）；
    4)系统调用完成相应功能，将返回值存入 EAX，返回到中断处理函数；
    5)中断处理函数返回到 API 中；
    6)API 将 EAX 返回给应用程序。

应用程序调用系统调用的过程是：

    1)把系统调用的编号存入 EAX；
    2)把函数参数存入其它通用寄存器；
    3)触发 0x80 号中断（int 0x80）。


* 1.1
+ 1.2
- 1.3


***
> test

## 1.1
### 1.1.1