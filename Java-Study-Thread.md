# 1 什么是线程安全
当多个线程访问某个类时，不管运行时环境采用何种调度方式或者这些线程如何交替执行，并且在主调代码中不需要任何额外的同步或协同，这个类都能表现出正确的行为，那么就称这个类时线程安全的。

在线程安全的类中封装了必要的同步机制，因此客户端无须进一步采取同步措施。

无状态类对象一定是线程安全的。无状态类：既不包含任何域，也不包含任何对其他类中域的引用。无状态类对象在计算过程中的临时状态仅存在于线程栈上的局部变量中，并且只能由正在执行的线程访问。

# 2 原子性
在java.util.concurrent.atomic包中包含了一些原子变量类（eg. AtomicBoolean/AtomicInteger/AtomicLong），用于实现在数值和对象引用上的原子状态转换。

原子量虽然可以保证单个变量在某一个操作过程的安全，但无法保证你整个代码块，或者整个程序的安全性。因此，通常还应该使用锁等同步机制来控制整个程序的安全性

# 3 内置锁
Java提供一种内置的锁机制来支持原子性：同步代码块。同步代码块包括两部分：一个作为锁的对象应用（this），一个作为由这个锁保护的代码块由synchronized来修饰。

Java中每个对象都有一个内置锁。
 
当程序运行到**非静态的**synchronized同步方法上时，自动获得与正在执行代码类的当前实例（this实例）有关的锁。获得一个对象的锁也称为获取锁、锁定对象、在对象上锁定或在对象上同步。
 
当程序运行到synchronized同步方法或代码块时该对象锁才起作用。
 
一个对象只有一个锁。所以，如果一个线程获得该锁，就没有其他线程可以获得锁，直到第一个线程释放（或返回）锁。这也意味着任何其他线程都不能进入该对象上的synchronized方法或代码块，直到该锁被释放。
 
释放锁是指持锁线程退出了synchronized同步方法或代码块。

同步方法也可以改写为非同步方法，但功能完全一样的，例如：

    public synchronized int getX() {
        return x++;
    }
与
    
    public int getX() {
        synchronized (this) {
            return x;
        }
    }
效果是完全一样的。

要同步静态方法，需要一个用于整个类对象的锁，这个对象是就是这个类（XXX.class）。例如：

    public static synchronized int setName(String name) {
        Xxx.name = name;
    }

等价于

    public static int setName(String name) {
        synchronized(Xxx.class) {
            Xxx.name = name;
        }
    }

