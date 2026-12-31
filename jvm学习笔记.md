# 一.JVM 定义

![](jvm学习笔记.assets/bcda5b405dbab02c26978e0ee96f667c.png)

1.**JVM** 全称 **Java Virtual Machine**，即 Java 虚拟机，本身既是一款软件，也是一套规范，只要遵循这套规范，任何人都能开发一套 JVM。我们编写的任何 Java 程序最终归根结底都是要运行在 JVM 上的，所以说他的作用就是用来运行 Java 程序的。其负责解释和执行字节码，管理内存，确保安全，支持多线程和提供性能监控工具，以及确保程序的跨平台运行。

2.JVM 具备如下特点：

- JVM 是 Java 程序能够实现**跨平台性**的基石。我们知道 C\C++ 程序，要想在不同的操作系统上运行，就要将 C/C++ 程序编译成对应操作系统上能够执行的字节码，这就导致同一份程序要想在不同的操作系统上运行，就要多次编译成各个操作系统能够执行的字节码文件。但是 Java 程序不同，它只需要编译一次就能放在不同的操作系统上运行，这得益于 JVM，因为 JVM 它屏蔽掉了不同的操作系统之间的差异性，简单来说，它对程序提供了**同一个入口**，程序进去之后，无需关心出口在哪里、怎么出去，这使得 Java 程序只需要编译一次，生成一份二进制的字节码文件，然后放在 JVM 上，就能在不同的操作系统上运行了，不同的操作系统你安装不同的 JVM 就行了，省去了重复编译的过程。
- **自动内存管理**：JVM 具有垃圾回收机制。C/C++ 中如果一块对象的内存空间不再使用了，就得手动释放该内存，以防止内存泄露的问题。但是 Java 无需操心，因为 JVM 会自动地将不再使用的内存空间释放掉，无需我们手动释放，从而避免因遗忘导致内存泄露问题。

3.与另外两个概念作比较：

- **JRE**：Java 运行时环境，他包括了 JVM + Java 的一些核心类库，比如日期类，数学类等等，简单来说，你 Java 程序要是想运行，就得放在 JRE 上，只有 JVM 是不行的，他相当于一个修车店，你店里没有图纸，扳手，工具，螺丝，你也没办法修车，就是这个道理。
- **JDK**：Java 的开发工具包，他包括了 JRE + 编译器、调试器这些工具，你要是不仅仅只是想跑 Java 程序，还想开发，比如写代码，调试代码，编译，就得使用 JDK，JRE 只能确保去运行代码，而做不到编译、调试。

![](jvm学习笔记.assets/屏幕截图 2026-04-23 173509.png)













# 二.学习路线

1.一份 Java 程序，从编写代码，到编译，再到运行其实是经历了不同的阶段。比如：写完的代码是如何被编译成字节码的，编译完成之后又有哪些细节。程序运行时，内存结构又是怎样的。代码又是如何被执行的，以及不再使用的内存又是如何被回收的等等。

以下就是接下来需要学习的东西：

需要声名的是，目前市面上主流的虚拟机有很多种，如：OpenJ9 JVM、GraalVM、 HotSpot JVM 等，而我的笔记中探讨的主要是 HotSpot 虚拟机.

![](jvm学习笔记.assets/屏幕截图 2026-04-27 110237.png)











# 三.JVM 内存结构

1.Java 程序在经过编译之后会形成字节码文件，运行的时候就会将字节码载进入到 JVM 的内存中，而 JVM 将内存结构分为五个部分：`方法区`，`堆`，`虚拟机栈`，`程序计数器`，`本地方法栈`，每个部分对应着不同的功能。

先来看看`程序计数器`的作用



## 1.程序计数器

![](jvm学习笔记.assets/屏幕截图 2026-04-27 111559.png)

1.Java 源代码在经过**编译**之后，会形成一份**二进制字节码文件**，而每一条字节码底层都对应着一条条的 **JVM 指令**，特点是无论是在Windows，Linux，还是在 Mac，这些 JVM 指令都是一样的。但是此时的 JVM 指令还无法被 CPU 执行，因为 CPU 它只认识 0、1 二进制的机器码，他压根看不懂这些字母指令，所以想要运行，另一个东西派上用场了：`解释器`。

2.**执行引擎**当中的**解释器**就是用来把每一条 JVM 指令翻译成 CPU 能够看得懂的，能够执行的机器码，也就是 0、1 二进制数字。所以一条 Java 代码的执行流程，需要经过编译，形成二进制字节码，字节码中的 JVM 指令再经过解释器，被翻译成机器码，最终交给 CPU 执行。

3.而执行指令的时候，最大的问题是：底层怎么知道当前已经执行到哪了？或者接下来又要执行哪条指令？如果没有一个能够记录执行过程的工具，那就乱套了，而程序计数器的作用就是用来**记录程序到底执行到哪一步了。**



4.**程序计数器**，也叫**程序地址计数器**

- 作用：**存储当前线程正在执行的 JVM 指令地址，并供执行引擎以此为基础去计算下一条要执行的 JVM 指令的执行地址。其物理实现通过 CPU 的寄存器实现**，**执行速度极快**。

  

5.**程序计数器的特点：**

- **线程私有**：每一个正在运行的线程都会分配一个专属于自己的程序计数器，各线程的程序计数器之间，**互相独立，互不干扰**。比如：线程一正在执行如下代码，当他执行到第二条指令时，恰好时间片用完了，那他就会暂停运行，此时程序计数器中会记录它暂停的位置，也就是正在执行的指令的地址。当线程一在再次分配到时间片之后，回过头来，就会接着这个指令继续向下运行。
- **内存占用极小**：程序计数器占用的内存空间微乎其微，PC 寄存器只记录当前线程正在执行的字节码指令的地址，其就是一个数字而已，根本占不了多大内存空间。
- **不会发生内存溢出**：JVM 规范明确规定：程序计数器是唯一不会抛出 OutOfMemoryError （内存溢出）的区域，因为无论程序运行多久，这块区域永远只存储一个数字，内存永远是够用的，占用不满的。

6.**工作流程：**

看如下字节码文件，可以看到，JVM 指令前面都对应着一个数字，这个数字其实就可以理解为该指令的内存地址。**初始时**，程序计数器里存放的是第一条指令 `getstatic` 的地址 0。解释器根据这个地址取到 `getstatic` 指令并开始执行。**在执行 `getstatic` 的过程中**，解释器会同时计算出下一条指令 `astore_1` 的地址（也就是 3），并**立即将程序计数器更新为 3**。当 `getstatic` 执行完毕后，解释器回到程序计数器当中，此时里面已经是地址 3，于是根据这个地址取到下一条指令 `astore_1`，然后执行。执行 `astore_1` 时同样如此：在它执行过程中，又会计算它的下一条指令 `aload_1` 的地址 4 ，并更新到程序计数器中。等到 `astore_1` 执行完，解释器再次读取程序计数器（此时已经是 4）获取下一条指令。如此往复。

```java
地址		jvm指令				Java 源代码
0: getstatic     #20       // PrintStream out = System.out;
3: astore_1                // --
4: aload_1                 // out.println(1);
5: iconst_1                // --
6: invokevirtual #26       // --
9: aload_1                 // out.println(2);
10: iconst_2               // --
11: invokevirtual #26      // --
14: aload_1                // out.println(3);
15: iconst_3               // --
16: invokevirtual #26      // --
19: aload_1                // out.println(4);
20: iconst_4               // --
21: invokevirtual #26      // --
24: aload_1                // out.println(5);
25: iconst_5               // --
26: invokevirtual #26      // --
29: return
```













## 2.虚拟机栈

![](jvm学习笔记.assets/屏幕截图 2026-04-27 165235.png)

1.**虚拟机栈**：每个线程在执行的时候，肯定也需要分配所需的内存空间，这就是虚拟机栈，每个线程启动之后，JVM 就会为其分配一块总的栈内存。而栈是**线程私有**的，生命周期与线程的生命周期相同，每个线程都有自己的栈，其对外不可见，而栈中的数据都是以**栈帧(stack Frame)的格式存在**。

2.**栈帧**：线程在执行代码的时候，肯定会调用很多方法，这些方法肯定也需要分配自己所需的内存空间，而这部分内存空间就是栈帧，栈帧也是线程私有的。栈帧是一个内存区块，是一个数据集，维系着方法执行过程中的**各种数据信息**，每个方法从调用到执行完成对应一个栈帧。一个栈内存中可以有多个栈帧，每次方法调用时都会创建一个新的栈帧。

3.JVM 对栈的操作只有两个，就是对栈帧的压栈和出栈，**遵循“先进后出” 、"后进先出”原则**。

先调用的方法对应的栈帧会被压入栈底，后调用的方法的栈帧会存在栈顶。

![](jvm学习笔记.assets/图片清晰化与去水印-1778481624217-7.png)



**栈帧的结构：**

1.**局部变量表**：存放方法参数 ，方法内定义的的局部变量，对象引用（对象本身在堆内存中，所以存放的是引用），基本数据类型的值。

2.**返回地址**：方法执行完成之后，返回到调用方法的位置。

3.**动态链接**：**动态链接负责在运行时把常量池中的符号引用，解析为内存中的直接引用，让方法能真正被调用。**

4.**操作数栈**：用于存放计算过程中的中间结果、操作数。方法执行时，算术运算、方法参数传递等都通过它进行

**活动栈帧**：在一条活动线程中，一个时间点上，只会有一个活动的栈帧，即：当前正在执行的方法的栈帧。

![](jvm学习笔记.assets/7bb9905b5b6a4288a9400193a45463e0.png)





- ## 垃圾回收是否涉及栈内存？

栈帧的生命周期与方法调用的生命周期是一致的，调用了方法就创建一个栈帧，并压入栈；方法执行结束，无论执行是否正常完成，栈帧自动出栈释放，当所有的栈帧都出栈，线程结束，栈内存也就释放掉了，所以不涉及垃圾回收。



- ## 栈内存越大越好吗?

线程启动，JVM 会为其分配固定大小的栈内存，默认大小为：Linux、Mac 都是 1024KB，即 1M，Windows 是取决于其虚拟内存。我们可以通过 `-Xss 大小`来指定栈内存大小。但是并不是越大越好，如果栈内存过大，一是会限制线程数量，因为物理内存是有限的，每个线程分配的栈内存越大，那能创建的线程数量就越少。其次，大多数情况方法调用的嵌套的数量也不超过几十层，远达不到栈内存的大小，设置的过大会造成栈内存的剩余浪费，一般采用系统默认的大小就行了。



- ## 方法内的局部变量是否线程安全？

在讨论局部变量是否线程安全之前，先说说局部变量的分类，局部变量分为两种：基本数据类型、引用数据类型。

而是否线程安全取决于，局部变量的数据类型，以及如果该变量是引用数据类型，其是否发生了**逃逸**。



### 逃逸分析

接下来说说**逃逸**：

未逃逸的情况：该局部变量只作用于该方法的范围内。

```java
public void safeMethod() {
    int localVar = 0;           // 基本类型，在栈上
    StringBuilder sb = new StringBuilder();  // 对象引用在栈上，对象在堆
    
    for (int i = 0; i < 10; i++) {
        localVar += i;
        sb.append(i);
    }
    
    // 对象引用没有返回，也没有传给其他线程
}
```

逃逸指的是：

**1.该局部变量是一个引用类型变量，其引用作为返回值返回给了调用者。**

```java
public List<String> unsafeMethod() {
    List<String> list = new ArrayList<>();  // 局部变量
    list.add("hello");
    return list;   // ❌ 逃逸：返回给调用者，可能被多个线程共享
}
```

**2.该引用传给了新的线程并供其使用。**

```java
public void unsafeMethod() {
    StringBuilder sb = new StringBuilder();
    new Thread(() -> {
        sb.append("world");   // ❌ 逃逸：传给了新的线程供其使用
    }).start();
}
```

**3.该引用赋值给了方法外部的应用数据类型的成员变量。**

```java
public class UnsafeClass {
    private List<String> sharedList;
    
    public void unsafeMethod() {
        List<String> localList = new ArrayList<>();
        this.sharedList = localList;   // ❌ 逃逸：赋值给共享成员变量
    }
}
```

基本数据类型的变量（int、long 等等）就算是发生了逃逸也没关系，因为基本数据类型是**按值传递**的。逃逸出去的只是这个值，不是共享的内存地址。

而引用数据类型就不一定了，引用类型逃逸时，传递的是 **指向堆对象的引用**，如果该引用被多个线程持有，就会共享内存当中的同一个对象，如果并发修改就会线程不安全。

所以局部变量是否安全取决于：

(1) 对于**基本数据类型**来说，局部变量存在于其方法对应的栈帧中，而栈、栈帧都是线程私有的，对外不可见，其他线程无法访问该栈帧中的局部变量，所以不会存在线程之间共享数据的问题，而且就算局部变量发生了逃逸，也没事，因为只是传递值的副本，不涉及共享内存的问题。

(2) 对于**引用数据类型**来说，如果局部变量的引用**未发生逃逸**，则该局部变量是线程安全的；但若发生逃逸，如果不是 String 这种线程安全的对象，则可能发生线程安全问题。







### 栈内存溢出

**栈内存溢出**：如果某个栈内存的空间已经被占满，当线程再想要调用方法的时候，就没有剩余的空间能够再压入栈帧，这时就会抛出 **StackOverflowError** 异常。

导致栈内存溢出的原因：



**1.栈帧过多导致栈内存溢出**

而造成栈帧过多的原因有两个：

（1）**方法调用链过长**：比如A调用B，B调用C，C调用D，....，连续调用几千层，导致压入了大量的栈帧，而不能及时的释放。

（2）**递归调用过深**：没有正确的设置递归调用的终止条件或者压根没设置，导致递归过深，或者无限递归，也会压入大量的栈帧。

![](jvm学习笔记.assets/屏幕截图 2026-04-27 225615.png)



**2.单个栈帧过大导致栈内存溢出**

单个栈帧过大，直接占用了整个栈：

但是这种情况是非常少见的，因为一个栈的大小默认通常是1M，而一个栈帧的大小也不足1KB，要想一个栈帧就占满了整个栈内存，除非一个方法内部有上千个局部变量，但这显然是不可能的，谁写一个方法定义1000多个局部变量啊。

![](jvm学习笔记.assets/屏幕截图 2026-04-27 231408.png)







### 线程运行诊断

**1.问题一：CPU 占用率过高**

首先先上传一个 Java 程序到虚拟机的 LInux 系统上，该程序会让 CPU 直接满载。

![](jvm学习笔记.assets/屏幕截图 2026-04-28 181136.png)

```java
import java.lang.management.ManagementFactory;

public class SingleHighCpu {
    
    public static void main(String[] args) {
        String pid = ManagementFactory.getRuntimeMXBean().getName().split("@")[0];
        System.out.println("Single High CPU Demo Started, PID: " + pid);
        System.out.println("只有一个线程会占用高CPU，其他线程正常");
        
        // 线程1：高CPU占用（死循环计算）
        Thread highCpuThread = new Thread(new Runnable() {
            @Override
            public void run() {
                System.out.println("[高CPU线程] Thread-HighCPU 启动，将持续占用CPU");
                long x = 0;
                while (true) {
                    x++;
                    if (x == Long.MAX_VALUE) {
                        x = 0;
                    }
                    // 持续进行数学运算，保持CPU高占用
                    Math.sin(x);
                    Math.cos(x);
                    Math.tan(x);
                }
            }
        }, "Thread-HighCPU");
        highCpuThread.start();
        
        // 线程2：低CPU占用（每秒只工作一次）
        Thread lowCpuThread1 = new Thread(new Runnable() {
            @Override
            public void run() {
                System.out.println("[低CPU线程] Thread-LowCPU-1 启动，每秒工作一次");
                while (true) {
                    try {
                        Thread.sleep(1000); // 睡眠1秒
                        // 短暂工作
                        System.out.println("Thread-LowCPU-1 执行短暂任务 - " + System.currentTimeMillis());
                        Thread.sleep(100); // 模拟工作
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
                }
            }
        }, "Thread-LowCPU-1");
        lowCpuThread1.start();
        
        // 线程3：低CPU占用（每2秒工作一次）
        Thread lowCpuThread2 = new Thread(new Runnable() {
            @Override
            public void run() {
                System.out.println("[低CPU线程] Thread-LowCPU-2 启动，每2秒工作一次");
                while (true) {
                    try {
                        Thread.sleep(2000); // 睡眠2秒
                        // 短暂工作
                        System.out.println("Thread-LowCPU-2 执行短暂任务 - " + System.currentTimeMillis());
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
                }
            }
        }, "Thread-LowCPU-2");
        lowCpuThread2.start();
        
        // 线程4：极低CPU占用（每5秒打印一次）
        Thread lowCpuThread3 = new Thread(new Runnable() {
            @Override
            public void run() {
                System.out.println("[低CPU线程] Thread-LowCPU-3 启动，每5秒打印一次");
                int count = 0;
                while (true) {
                    try {
                        Thread.sleep(5000); // 睡眠5秒
                        count++;
                        System.out.println("Thread-LowCPU-3 心跳计数: " + count);
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
                }
            }
        }, "Thread-LowCPU-3");
        lowCpuThread3.start();
        
        // 主线程也很空闲
        System.out.println("主线程进入空闲状态，每秒打印一次");
        while (true) {
            try {
                Thread.sleep(1000);
                System.out.println("主线程运行中... (其他线程状态正常)");
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }
}
```

我们编译并且运行它：可以看到程序已经启动了，并且显示CPU已经满载了，占用率高达100%

![](jvm学习笔记.assets/屏幕截图 2026-04-28 181604.png)



现在排查该 Java 程序是否对 CPU 占用过高，以及是哪个 Java 线程对 CPU 占用过高，排查方式：



**方式一：使用Linux命令**

- **首先，使用 `top -c `指令找到高 CPU 的进程。**

显示是我们上传的Java程序导致运行CPU满载，该进程id为：62825。

![](jvm学习笔记.assets/屏幕截图 2026-04-28 181640.png)

- **之后使用 `ps -mp <PID> -o THREAD,tid,time,rss,size,%mem --sort=-%cpu `指令进一步列出该进程下的线程CPU排序。**

显示是 628356 线程导致CPU满载的。

![](jvm学习笔记.assets/屏幕截图 2026-04-28 181727.png)





**方式二：使用 jstack**

jstack 是 jdk 提供的一个命令行工具。

`jstack+进程id`，可以列出当前进程内的每个线程的具体执行情况。

![](jvm学习笔记.assets/屏幕截图 2026-04-28 183448-1777375940377-22.png)







**问题二：线程始终无法结束运行**

以下是一段会产生死锁问题的程序

![](jvm学习笔记.assets/屏幕截图 2026-04-28 184427.png)

我们编译并运行它：可以看到程序始终无法结束，因为产生了死锁。

![](jvm学习笔记.assets/屏幕截图 2026-04-28 185248.png)

我们使用 jstack 查看一下这个程序：

在日志的底部，他显示程序产生了死锁，并告诉了我们死锁产生的位置.

![](jvm学习笔记.assets/屏幕截图 2026-04-28 185238.png)

也就是对应着程序的这两个位置：

![](jvm学习笔记.assets/屏幕截图 2026-04-28 184427-1777373830196-17.png)







## 3.本地方法栈

![](jvm学习笔记.assets/屏幕截图 2026-04-28 185816.png)

1.**本地方法栈**与**虚拟机栈**其实非常类似，是 JVM 中两个相互独立的栈，其主要区别在于服务的对象不同。虚拟机栈服务的是我们自己定义的或者 Java 类库中的 Java 代码写的方法，也就是 Java 方法，其调用时会分配虚拟机栈，并创建栈帧。

2.**而本地方法栈**服务的对象是**本地方法**，也就是非 Java 代码写的方法，常见的比如说 Object 类中的 clone 方法、hashCode 方法等等，这些本地方法被`native`关键字所修饰，其底层在外部使用 C/C++ 代码编写，通常能够与底层的操作系统或硬件直接进行交互。

3.当调用本地方法的时候，JVM 会为其创建一个栈帧，并将其压入到**本地方法栈**中，而本地方法栈也像虚拟机栈一样，是线程私有的，互相独立，对外不可见；每个栈帧也拥有自己的局部变量，操作数栈，返回地址，动态链接这些数据。

4.当本地方法栈的内存不足以存储新的栈帧时，会发生本地方法栈的内存溢出，抛出 **StackOverflowError** 错误。这种错误通常是由于本地方法中存在大量的局部变量导致栈帧过大、或递归调用过深及方法调用链过长导致栈帧过多导致的。解决这种问题通常需要优化代码，减少栈帧的创建。







## 4.堆

![](jvm学习笔记.assets/屏幕截图 2026-04-28 192815.png)

1.**堆（Heap）**

通过 **new 关键字创建的对象，数组**，都是在堆当中存储的，而堆是 JVM 当中内存占比最大的一块区域。

特点:

- 堆中的数据是线程共享的，比如：同一个对象能够被多个引用同时引用，所以需要考虑数据的线程安全问题。
- 堆是有**垃圾回收机制**的，垃圾回收能够回收堆中**已经不再被引用的对象**，从而**释放内存空间**







### 堆内存溢出

1.每当创建对象或者数组的时候，JVM 中的堆都会为其分配一块堆内存空间。但是，堆的可用空间毕竟是有限的，如果**程序需要分配新对象或数组，但堆内存已经不够用了**，这时候就会抛出 **OutOfMemoryError:java heap space** ，也就是堆内存溢出异常。

例子：

```java
public class HeapOOMDemo {
    private static final Logger log = LoggerFactory.getLogger(HeapOOMDemo.class);

    public static void main(String[] args) {
        List<byte[]> list = new ArrayList<>();
        int count = 0;
        try {
            while (true) {
                // 每次分配 1MB 的 byte 数组
                byte[] bigObject = new byte[1024 * 1024];
                list.add(bigObject);  // 让对象一直被引用，GC 无法回收
                count++;
                System.out.println("已创建 " + count + " 个 1MB 对象");
            }
        } catch (OutOfMemoryError e) {
            System.err.println("堆内存溢出！已创建对象数量：" + count);
            throw e;
        }
    }
}
```

![](jvm学习笔记.assets/屏幕截图 2026-05-06 165325.png)



2.**修改最大堆大小**：可以通过`-Xmx：最大堆大小`指令来设置堆的最大小。

这里我们设置为512M。

```java
-Xmx512m
```

![](jvm学习笔记.assets/屏幕截图 2026-05-06 170949.png)

![屏幕截图 2026-05-06 170957](jvm学习笔记.assets/屏幕截图 2026-05-06 170957.png)

可以看到，这次只创建了255个对象就发生了堆内存溢出，明显少于第一次。







### 堆内存诊断

1.诊断工具

- #### jps 可以查看当前系统中正在运行的 Java 进程有哪些

- #### jhsdb jmap 工具

  - #### jhsdb jmap 是 JDK 自带的一个监测命令，可以查看某个Java进程的某个时刻的堆内存占用情况。

  - 使用方式：

  ```java
  jhsdb jmap --heap --pid 进程id // 可以查看某个进程的堆内存占用情况
  ```

- #### jconsole 工具

  - #### 一种图形界面的，多功能的监测工具，可以实现连续监测

例子：

先准备一段程序：

```java
public class Demo1_4 {
    public static void main(String[] args) throws InterruptedException {
        System.out.println("begin...");
        Thread.sleep(30000);
        byte[] array = new byte[1024 * 1024 * 10]; // 10 Mb
        System.out.println("分配...");
        Thread.sleep(30000);
        array = null;
        System.gc(); // 触发垃圾回收
        System.out.println("gc...");
        Thread.sleep(10000000L);
    }
}
```





**使用 jps 和 jhsdb jmap 查看和监测某个线程的堆内存占用情况：**

![](jvm学习笔记.assets/屏幕截图 2026-05-06 213805.png)

刚刚new出来的对象会进入堆中的 Eden Space 区域，在对象创建出来之后，可以看到该区域已经占用了16M：

![](jvm学习笔记.assets/屏幕截图 2026-05-06 214038.png)

过了一会垃圾回收之后，该区域变为了0：

![](jvm学习笔记.assets/屏幕截图 2026-05-06 214115.png)





**使用 jconsole 监测：**

![](jvm学习笔记.assets/屏幕截图 2026-05-06 214914.png)







**案例：**

如果某个程序在经历过多次GC之后，内存占用依然很高，就需要使用特定的工具进行排查：

例如：有这样一段程序：

```java
public class Demo1_13 {

    public static void main(String[] args) throws InterruptedException {
        List<Student> students = new ArrayList<>();
        for (int i = 0; i < 200; i++) {
            students.add(new Student());
        }
        Thread.sleep( millis: 1000000000L);
    }
}
class Student {
    private byte[] big = new byte[1024*1024];
}
```

先不看这段程序，就假如现在完全对这段程序未知：

先使用 jps 和 jhsdb jmap 进行监测：可以看到老年代占用了200多M

![](jvm学习笔记.assets/屏幕截图 2026-05-06 220501.png)

现在使用 jconsole 进行一次垃圾回收：

占用确实下降了，但是还是占用了200多m

![](jvm学习笔记.assets/屏幕截图 2026-05-06 220912.png)

![](jvm学习笔记.assets/屏幕截图 2026-05-06 221150.png)

这个时候就需要进一步的进行排查，需要更好用的工具。



- #### jvisualvm 

  - #### 也是一种可视化的监测工具

具体有点麻烦，就不演示了...







## 5.方法区

![](jvm学习笔记.assets/新对话.png)

1.当我们通过 new 关键字来创建某个类的实例的时候，例如 Student 类的对象，那底层是怎样知道我们创建的是哪个类的实列，又是怎样知道这个类中具体又有哪些属性及方法的，如果没有一个东西用来记录类的这些信息，肯定就乱套了，那用来记录这些东西的又是什么呢？答案是：方法区。

2.方法区和堆相似的地方在于，方法区也是线程共享的，它就像是**类的说明书**，用来存储与类结构相关的一些信息，**包括类的字段名称、数据类型，静态变量，方法数据，常量池，以及成员方法和构造器的代码部分**。

3.**当这个类被加载到 JVM 后，方法区中会有：**

```
方法区（Metaspace）
├── 类名: Student
├── 父类: Object
├── 字段列表:
│   ├── name (类型: java.lang.String, 修饰符: private)
│   └── id (类型: int, 修饰符: private)
├── 方法列表:
│   ├── getName (返回值: String, 无参数)
│   ├── setName (返回值: void, 参数: String)
│   └── 构造器 (Student)
├── 方法字节码:
│   ├── getName: aload_0, getfield #2, areturn
│   └── setName: aload_0, aload_1, putfield #2, return
└── 运行时常量池
```

4.方法区会在虚拟机启动的时候被创建，在 JVM 规范当中，说方法区在**逻辑上**实际上是属于**堆**的一部分，但是他并**不强制方法区一定在堆中**，物理上可以独立实现，虚拟机的生产厂商嫌麻烦的话，可能会不遵从这个规范。比如说：在 JDK7 及以前，HotSpot 对方法区的实现是叫做**永久代**，就是使用了堆内存的一部分作为方法区，而 JDK8 之后移除了永久代，换成了**元空间**，不再使用堆内存了，而是使用操作系统的**本地内存**。

5.方法区的特点：

- 共享性：各个线程共享方法区中的资源。
- 创建和内存空间：方法区会在 JVM 启动的时候被创建，并且像堆内存一样，其物理内存空间可以是不连续的。
- 溢出问题：方法区的大小决定了系统能够保存多少个类的信息。如果系统定义了太多的类，就会导致方法区溢出，虚拟机将抛出内存溢出错误，包括 `java.lang.OutOfMemoryError: PermGen space` （永久代）或 `java.lang.OutOfMemoryError: Metaspace`（元空间）。

6.**HotSpot 虚拟机的演变：**

JDK6：永久代。方法区在堆中实现，字符串常量池在永久代中的常量池中。

![](jvm学习笔记.assets/去除图片水印.png)

JDK8：**永久代移除 ，变为元空间**，**使用本地内存**，其中有个需要注意的点是，**字符串常量池从方法区转移到了堆中**（JDK7之后），因为由于 StringTable 存在于方法区，当 Java 程序中大量生成较大的字符串对象的时候，而方法区的空间又较小，就可能造成方法区 OOM。

![](jvm学习笔记.assets/去除图片水印 (2).png)









### 方法区内存溢出

1.**方法区内存溢出**是指当方法区中存储的类信息过多，超过了其内存上限时，JVM 抛出的内存错误。

2.方法区的大小决定了系统能够保存多少个类的结构信息。如果系统定义了太多的类，方法区就会存储大量的类信息，导致方法区内存溢出，虚拟机将抛出内存溢出错误，例如 `java.lang.OutOfMemoryError: PermGen space`（永久代） 或 `java.lang.OutOfMemoryError: Metaspace`（元空间）。

例子：

- **ByteBuddy** 每次 `.load()` 都会动态生成并加载一个新类
- 每个新类的元数据（类名、方法表、字段信息等）都会占用**元空间（Metaspace）**内存
- 循环永不停止 → 元空间被填满 → `OutOfMemoryError: Metaspace`

```java
public class MetaspaceOOMWithByteBuddy {
    public static void main(String[] args) throws Exception {
        while (true) {
            new ByteBuddy()
                .subclass(Object.class)
                .name("DynamicClass" + System.nanoTime())
                .make()
                .load(MetaspaceOOMWithByteBuddy.class.getClassLoader(), 
                      ClassLoadingStrategy.Default.INJECTION)
                .getLoaded();
        }
    }
}
```

3.开始测试，测试的是 jdk8 之后的元空间的内存溢出，这里有个细节，因为 jdk8 之后的元空间使用的是**本地内存**来存储类的信息，而本地内存又比较大，以我电脑为例子，我的是32G的运行内存，比较大，不容易发生内存溢出，所以需要手动的设置一下元空间的默认大小，调小一些，方便测试：

使用指令`-XX:MaxMetaspaceSize=10m`设置元空间的最大大小，这里设置为10M。

![](jvm学习笔记.assets/屏幕截图 2026-05-07 172033.png)

3.运行代码，可以看到抛出了 java.lang.OutOfMemoryError: Metaspace 异常：

![](jvm学习笔记.assets/屏幕截图 2026-05-07 172203.png)









### 常量池

1.在了解什么是常量池之前，我们先研究一下这段程序，他能有助于我们更好的了解常量池是什么？有什么用？

以这段 HelloWorld 代码为例，在程序运行之前，我们都知道 Java 程序会被编译为字节码文件，也就是 .class 文件，而这个字节码文件主要包含了该类的三部分信息，分别是：**类的基本信息，常量池，类的方法定义（其中包含虚拟机指令）**。

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
```

我们将该程序的字节码文件进行反编译进行查看，使用`javap -v`指令：

- #### 第一部分为类的**基本信息**：可以看到该类的访问修饰符，父类，接口，类名等信息。

![](jvm学习笔记.assets/屏幕截图 2026-05-07 222206.png)

- #### 第二部分是**常量池**：可以看到有一堆东西，先不讨论有什么作用，一会就会用到。

![](jvm学习笔记.assets/屏幕截图 2026-05-07 223455.png)

- #### 第三部分是**类的方法定义**：其中包含了很多的虚拟机指令。

![](jvm学习笔记.assets/屏幕截图 2026-05-07 222454.png)

这一条条的虚拟机指令就是需要被执行的指令，而具体是怎样执行的呢？

可以看到 getstatic 指令，后面有一个 #7，这其实是一个常量池的下标，意味着它需要从 #7 这个地方去获取一个静态变量，而 #7 又在哪呢？

这个时候就需要回到常量池当中看看了，可以看到常量池当中有一个 #7，而他又需要从#8、#9这两个地方来获取数据，#8、#9又需要从#10、#11、#12来获取，最终一点点往下扒，才知道他要获取 java.lang.System下的一个变量 out，它的类型是 java.io.PrintStream。

![](jvm学习笔记.assets/屏幕截图 2026-05-07 223455-1778164937063-6.png)

**这个时候就明白了，常量池的作用：就是一个用来记录类中所有编译期常量和引用的有序集合，它相当于类的“资源通讯录”，会记录两类数据，通过它就能找到数据的字面量（字符串、final 常量值）以及符号引用（类名、方法名、字段名、描述符）。**

字节码指令不直接写具体的类名、方法名，只存一个**索引号**（如 `#7`），通过这个索引去常量池里找到真正的目标，就相当于一个桥梁。









### 运行时常量池

1.刚刚我们了解到，常量池就是一个类的资源通讯录，会记录类中数据的字面量以及符号引用。

2.它存在的阶段是编译时期，也就是 Java 程序被编译为.class字节码文件这段时期。但此时还不知道类、方法、字段实际存放的内存地址。而当程序真正运行起来的时候，他肯定需要被放到内存当中，当该类被加载的时候，常量池信息就会放入运行时常量池当中，并且符号地址变为真实的内存地址。

简而言之：

**常量池是编译时期的“符号清单”，存的是名字；当类被加载到内存后，这个清单被挪到方法区，变成了运行时常量池，并且 JVM 会在这个“地址簿”上，把大部分符号“翻译”成真实的内存地址（直接引用），方便程序运行时快速找到目标。**









### StringTable

1.StringTable 字符串常量池是 JVM 中用于**优化字符串内容内存占用的一种核心机制**，**是 JVM 在堆内存中专门为字符串对象开辟的一块特殊区域，用于存放不可变的字符串对象**，核心目标就是**复用相同内容的字符串对象**，相同内容的字符串对象在内存当中只保留一份，并且能够被多个引用共享访问，从而减少内存的开销，提升性能。

**先来看看字符串常量池与常量池的关系**：

以这段代码为例：分别创建三个字符串对象。

```java
public class Demo {
    public static void main(String[] args) {
        String s1 = "a";
        String s2 = "b";
        String s3 = "ab";
    }
}
```

将该程序进行编译，得到其字节码文件，先看看他的 main 方法的信息：

他需要到常量池中的#7、#9、#11的位置加载数据。

![](jvm学习笔记.assets/屏幕截图 2026-05-08 155344.png)

![](jvm学习笔记.assets/屏幕截图 2026-05-08 155826.png)

2.当程序运行时，常量池中的信息就会被加载到运行时常量池中，但此时的“a”，“b”，“ab”这些字面量还并没有变成 Java 中的字符串对象，依然还只是常量池中的符号。

3.只有当真正的执行字节码指令的时候，比如：执行`ldc   #7`尝试加载常量池中 #7 位置的数据，也就是字面量“a”的时候，

.JVM 会先去**堆**中的 **StringTable（字符串常量池）** 中查找，当前这个字符串对象的引用是不是已经在 StringTable 中了，StringTable 本质上是一个**哈希表结构** ：`Hashtable<oop, oop>`，这个 oop 是指向 `java.lang.String` 对象的指针，里面存放指向堆中对象的**引用**，**而不是对象本身**，Key 和 Value **都是指向同一个 String 对象的引用**。

它会将字符串，作为 key 放入到字符串常量池中，比如“a”作为 key 存到哈希表中，这个key 就是内存地址（引用）。存的时候通过哈希函数计算哈希值，拿着哈希值计算桶下标，并遍历链表，看看是否已经存了这个引用，如果没有，JVM 就在堆中**先创建**这个 String “a”对象，然后再将其引用存入到字符串常量池中。

如果有，就不会重复存储，也不会重复创建对象，达到了去重的目的。

```java
┌─────────────────────────────────────────┐
│              堆内存（Heap）              │
│  ┌───────────────────────────────────┐  │
│  │     StringTable（哈希表结构）      │  │
│  │  ┌─────┬─────────┐                │  │
│  │  │ key │ value   │                │  │
│  │  ├─────┼─────────┤                │  │
│  │  │"abc"│ ────────┼──→ 堆中的String对象│
│  │  │"def"│ ────────┼──→ 堆中的String对象│
│  │  └─────┴─────────┘                │  │
│  └───────────────────────────────────┘  │
│                                         │
│  ┌──────────────┐  ┌──────────────┐     │
│  │ String对象   │  │ String对象    │     │
│  │ value: "abc" │  │ value: "def" │     │
│  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────┘
```

4.需要注意的是，每个字符串的引用并不是一开始就放到了字符串常量池当中，而是等真正执行到字节码指令并加载它的时候，才创建字符串对象，并将引用放入到字符串常量池当中，这本质上属于一种懒惰加载的模式。

而且如果通过 **new String( ) 形式创建字符串对象的话，该对象是不能被自动放入到字符串常量池中的**。

比如：new String(a) 创建了一个新的字符串对象 a，只会在堆中创建该对象，而该对象的引用不会被放入到字符串常量池中。无论常量池中先前是否已经存在相同的该字面量的字符串对象的引用，这个 a 的字符串对象的引用都不会存入字符串常量池中。

而**使用字面量的形式创建字符串对象的时候**，如：Stirng s1 = ”a“，或者 Sting s2 = ”a“ + "b"，才会考虑放入到 StringTable 中，因为这些字符串对象都有一个特点，那就是在编译时期就能确定，将来要创建的字符串对象的字面量的值，或者说能够计算出最终结果。

总结：

> **new String() 形式**：
>
> - 该对象**不能被自动放入**字符串常量池
> - 只在堆中创建对象，引用**不会**存入 StringTable
> - **无论常量池中先前是否已存在**相同内容的引用，都不存入
>
> **字面量形式**：
>
> - `String s1 = "a"` 或 `String s2 = "a" + "b"` 等
> - **会考虑放入** StringTable
> - 核心特征：**编译时期就能确定**字符串的值，或能计算出最终结果









- #### **例子1：字符串变量的拼接。**

如果一个字符串对象，是**由两个字符串变量拼接**而来的，比如下面的 s4，那他是怎样工作的？

```java
public class Demo {
    public static void main(String[] args) {
        String s1 = "a";
        String s2 = "b";
        String s4 = s1 + s2;
    }
}
```

先来看看他的字节码文件：

首先它调用了 StringBuilder 的构造方法，new StringBuilder( )，创建了一个 StringBuilder 的对象。

![](jvm学习笔记.assets/屏幕截图 2026-05-09 171912.png)

然后加载 s1，之后调用了 StringBuilder 的 append 方法，将字符串 a 拼接到 StringBuilder 的对象上。

之后是加载字符串 b，也拼接到 StringBuilder 对象上。

![](jvm学习笔记.assets/屏幕截图 2026-05-09 171912-1778318675211-2.png)

最终调用 toString( ) 方法，返回一个新的 String 对象。

![](jvm学习笔记.assets/屏幕截图 2026-05-09 171912-1778318925333-4.png)

这是 toStirng 方法，实际上是创建了一个新的字符串对象。

![](jvm学习笔记.assets/屏幕截图 2026-05-09 173025.png)

所以真正的执行流程是：**new StringBuilder( ).append(a).append(b).toStirng( )**

| 步骤 | 指令                  | 说明                    |
| :--- | :-------------------- | :---------------------- |
| 1    | `new StringBuilder()` | 创建 StringBuilder 对象 |
| 2    | `append(s1)`          | 追加 "a"                |
| 3    | `append(s2)`          | 追加 "b"                |
| 4    | `toString()`          | 返回新的 String 对象    |

所以进行比较：s3在 StingTable中已已经存入了 ”ab“ 的引用，而 s4 是在堆中又新创建了一个 ”ab“ 对象，所以是两个不同的字符串对象。

```java
public class Demo {
    public static void main(String[] args) {
        String s1 = "a";
        String s2 = "b";
        String s3 = "ab";
        String s4 = s1 + s2;
        System.out.println(s3 == s4); // false
    }
}
```









- #### 例子2：编译期的优化

如果以字面量的形式拼接两个字符串，如：

```java
public class Demo {
    public static void main(String[] args) {
        String s1 = "a";
        String s2 = "b";
        String s3 = "ab";
        String s4 = s1 + s2;
        String s5 = "a" + 'b';
        System.out.println(s3 == s5); // true
        System.out.println(s4 == s5); // false
    }
}
```

因为是使用字面量的形式进行拼接，所以会存入到字符串常量池中，而此时”ab“的引用已经存入到 StringTable 中了，所以 s5 和 s3 共享同一个字符串对象，而 s5 则指向另一个新的字符串对象。所以 s3 与 s5 相等，而 s4 不等于 s5。

这属于编译期间的优化，因为使用字面量进行拼接，在编译期间就能确定具体的值，之后就不可能再变化了，所以才考虑放放入到 StirngTable 中。









### StringTable 特性

1. **懒惰加载**：常量池中的字符串仅仅是符号，当加载到运行时常量池中，第一次用到时才变为 Java 对象。
2. **共享机制**：相同内容的字符串只存一份，减少内存占用。
3. **变量拼接**：使用 StringBuilder，在堆中创建全新对象，不入池。
4. **字面量拼接**：编译期优化为最终常量，入池共享。
5. **手动入池**：intern() 方法可主动将引用放入 StringTable。
6. **new String() 不入池**：无论表中是否有相同内容，都不自动存入。









### intern( )

1.针对 StringTable 的第五条特性 intern 进行分析：

如果一个字符串对象是由两个字符串变量拼接而来，刚才分析过，他只存在于堆中，无法进入 StringTable，享受字符串常量池的共享机制

但是该对象通过调用 intern( ) 方法，就能够将其引用放入字符串常量池中。



2.**使用方法：**

intern() 方法用于**在运行时将字符串引用添加到内部的字符串池中，并返回字符串池中的引用**。（jdk 7+）

**返回值规则：**

- 如果字符串常量池**已存在**该字符串的引用：返回池中已有字符串的引用。
- 如果字符串常量池**不存在**该字符串的引用：将当前堆中的字符串引用存入常量池（而非创建新对象），并返回该引用。

```java
public class Demo {
    public static void main(String[] args) {
        String s1 = new String("a") + new String("b");
        s1.intern(); // 加入字符串常量池
        String s2 = "ab"; // 直接从字符串常量池中获取
        System.out.println(s1 == s2); // true
    }
}
```

```java
public class Demo {
    public static void main(String[] args) {
        String s1 = new String("a") + new String("b");
        String s2 = "ab";
        String s3 = s1.intern(); // 因为s2在字符串常量池中，s1就会加入失败，所以s3指向s2的引用，
        System.out.println(s1 == s2); // false
        System.out.println(s3 == s2); // true
    }
}
```



3.**jdk 6 的 intern 方法有所不同：**

**JDK 6 的 `intern()` 方法：**

如果该字符引用已经在串池当中，则直接返回。

但是如果发现该字符串的引用不在串池当中，会：

1. 先复制该字符串对象的内容
2. 在**永久代（方法区）** 中创建一个全新的字符串对象。
3. 将这个新对象的引用放入字符串常量池（StringTable）。
4. 此时，串池当中的引用**指向的是永久代中的新的字符串对象，而不是堆中的对象。**

**结果**就是堆中和永久代中有两个内容相同、但地址不同的字符串对象。

例子1：

因为此时 ”ab“ 的引用已经在串池中了，所以 s2 、x 共享同一个引用，而 s 指向全新的对象。

```java
public class Demo23 {

    // ["ab", "a", "b"]
    public static void main(String[] args) {

        String x = "ab";
        String s = new String(original: "a") + new String(original: "b");

        // 堆  new String("a")   new String("b")   new String("ab")
        String s2 = s.intern(); // 将这个字符串对象尝试放入串池，如果有则并不会放入，如果没有则放入串池， 会把串池中的对象返回

        System.out.println( s2 == x); // true
        System.out.println( s == x ); // false
    }
}
```

例子2：

调用 intern 会在永久代中创建一个新的 ”ab“ 对象，并将该对象的引用放入到串池当中，此时 s2 指向永久代中的这个新对象，而 x 会直接复用该引用，也是指向永久代中的这个新对象。

所以 s2、x 相等，而 s 仍指向堆中的对象

```java
public class Demo23 {

    public static void main(String[] args) {

        String s = new String(original: "a") + new String(original: "b");

        String s2 = s.intern(); 
        String x = "ab";

        System.out.println( s2 == x); // true
        System.out.println( s == x ); // false
    }
}
```









### StringTable 面试题

```java
public class Demo1_21 {

    public static void main(String[] args) {
        String s1 = "a";
        String s2 = "b";
        String s3 = "a" + "b";
        String s4 = s1 + s2;
        String s5 = "ab";
        String s6 = s4.intern();

        // 问题1：
        System.out.println(s3 == s4); 
        System.out.println(s3 == s5);
        System.out.println(s3 == s6);

        String x2 = new String("c") + new String("d");
        String x1 = "cd";
        x2.intern();

        // 问题2：如果将 x1和x2调换位置会怎样
        System.out.println(x1 == x2); // false
    }
}
```

1. System.out.println(s3 == s4);  为 false

   s3 是字面量拼接，能直接复用串池中的 ”ab“ 引用；s4 值字符串变量拼接，在堆中创建一个新的 ”ab“ 对象，s3 和 s4 指向两个不同的 ”ab“ 对象。

   

2. System.out.println(s3 == s5); 为true

   s5 通过字面量直接创建，也是复用了串池中的 ”ab“ 的引用，和 s3 一样。

   

3. String s6 = s4.intern(); 为true

   通过 s4 调用 intern，尝试将 s4 的 ”ab“ 对象放入串池，但是此时串池中已经存在了 ”ab“ 对象的引用，s1、s2、s3 都共享同一个 ”ab“ 对象，所以返回该对象的引用，s6 也指向该对象。

   

4. System.out.println(x1 == x2); 为false

   x2 在堆中创建一个新的对象，x1在串池中，x2 加入串池会失败，因为此时串池已经存在了 ”cd“，所以是两个对象

   

5. 如果调换位置，也就是先x2.intern(); 再 String x1 = "cd";

   因为先调用 intern，所以 ”cd“ 对象的引用先会进入串池，之后创建 x1 就直接复用串池中的引用，指向同一个 ”cd“ 对象。









### StringTable 位置

1.StringTable 的位置根据 jdk 版本的版本不同，存在的位置也不同。

在 jdk 6 中，StringTable 是常量池的一部分，与之存储在永久代（方法区）中。

![](jvm学习笔记.assets/去除图片水印-1778397869650-1.png)

2.到了 jdk 7+ 之后，StringTable 从永久代转移到了堆中。原因在于：永久代的空间本身小且有限，默认也就几十MB，而且垃圾回收的效率很低，因为采用的 Full GC，由于字符串对象使用频率是非常高的，这就导致频繁的创建大量的临时字符串对象，占用大量的永久代的内存空间，而且得不到及时的回收，最终导致内存溢出。

3.而转移到堆中就能有效的减少内存溢出，原因在于：

- 1.堆的内存空间是很大的。
- 2.堆内存采用 Minor GC，回收效率非常高，能够快速清除临时的字符串对象。

![](jvm学习笔记.assets/去除图片水印 (2)-1778397942805-3.png)





例子1：在 jdk 8+ 的环境下运行，因为字符串常量池已经被转移到了堆中，所以当发生内存溢出的时候，肯定是堆内存溢出，抛出**OutOfMemoryError:java heap space** 异常。

这里需要手动的设置堆的最大大小，设置为 10M，-Xmx10M

```java
public class Demo1_6 {

    public static void main(String[] args) throws InterruptedException {
        List<String> list = new ArrayList<>();
        int i = 0;
        try {
            for (int j = 0; j < 260000; j++) {
                list.add(String.valueOf(j).intern());
                i++;
            }
        } catch (Throwable e) {
            e.printStackTrace();
        } finally {
            System.out.println(i);
        }
    }
}
```

![](jvm学习笔记.assets/屏幕截图 2026-05-10 155559.png)











### StringTable 垃圾回收

先来看这样一段代码：先在虚拟机设置添加一下几条指令：

-Xmx10m ：该指令设置堆内存最大大小

-XX:+PrintStringTableStatistics ：这个能够打印字符串常量池的信息

-XX:+PrintGCDetails -verbose:gc ：这个能够打印垃圾回收的相关信息

```java
/**
 * 演示 StringTable 垃圾回收
 * -Xmx10m -XX:+PrintStringTableStatistics -XX:+PrintGCDetails -verbose:gc
 */
public class Demo1_7 {

    public static void main(String[] args) throws InterruptedException {
        int i = 0;
        try {

        } catch (Throwable e) {
            e.printStackTrace();
        } finally {
            System.out.println(i);
        }
    }
}
```

字符串常量池的底层结构是一个哈希表，可以看到默认有65536个桶位，字符串常量池中字符串的个数有2698个，后面还显示了它占用的字节数。

刚开始没有垃圾回收，只打印了一些堆的信息。

![](jvm学习笔记.assets/屏幕截图 2026-05-10 161306.png)

现在创建一百个字符串对象，并把他们加入到串池中：

```java
public class Demo1_7 {

    public static void main(String[] args) throws InterruptedException {
        int i = 0;
        try {
            for (int j = 0; j < 100; j++) {
                String.valueOf(j).intern();
                i++;
            }
        } catch (Throwable e) {
            e.printStackTrace();
        } finally {
            System.out.println(i);
        }
    }
}
```

可以看到串池中添加了将近100个：

![](jvm学习笔记.assets/屏幕截图 2026-05-10 162229.png)

但是因为添加的还是比较少，不足以触发垃圾回收，现在将创建的字符串对象个数调大，增加到50000个，这个时候，内存占用就比较紧张了，就会触发垃圾回收：

可以看到触发了垃圾回收，而且最终串池中也不足50000个：

![](jvm学习笔记.assets/屏幕截图 2026-05-10 162758.png)

![](jvm学习笔记.assets/屏幕截图 2026-05-10 162836.png)









### StringTable 性能调优

1.StringTable 底层是一个哈希表**，桶位越多，发生哈希碰撞的概率就越小，性能就越高，反之则越低。而 StringTable 性能调优主要就是调整桶位的多少。**

通过指令 `-XX:StringTableSize=1009`能够调整桶位大小。

先来看这样一个文件，Test 文件内部一共有400000个单词：

![](jvm学习笔记.assets/屏幕截图 2026-05-10 164509.png)

我们编写一个程序，去读取这400000个单词，每读取一个单词，就将其加入到字符串常量池当中：

```java
public class ReadTestFile {
    public static void main(String[] args) {
        String fileName = "Test";
        
        long startTime = System.currentTimeMillis();
        int count = 0;
        
        try (BufferedReader reader = new BufferedReader(new FileReader(fileName))) {
            String line;
            while ((line = reader.readLine()) != null) {
                // 将字符串放入字符串常量池
                line.intern();
                count++;
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
        
        long endTime = System.currentTimeMillis();
        long duration = endTime - startTime;

        System.out.println("花费时间: " + duration + " 毫秒");
    }
}

```

为其设置好虚拟机参数：

-Xmx500m 堆内存设置为500m

-XX:+PrintStringTableStatistics 打印字符串常来池的信息

-XX:StringTableSize=200000 设置桶位为200000个

<img src="jvm学习笔记.assets/屏幕截图 2026-05-10 165500.png" style="zoom:67%;" />

运行：可以看到只花费了136ms，桶位有20多万个。由于我们要创建40万个数据对象，这样平均下来每个桶位只会发生一次哈希碰撞，存2个数据，效率就比较高。

![](jvm学习笔记.assets/屏幕截图 2026-05-10 171604-1778404631362-13.png)

如果将桶位调整为10000个，这样平均下来每个桶位40个数据，哈希碰撞的概率就很高，每次都要查询遍历桶位上上的链表，效率就比较低了，花费时间自然就长了。

![](jvm学习笔记.assets/屏幕截图 2026-05-10 171946.png)



2.StirngTable 的设计初衷就是用来减少内存占用的，将相同字符内容的字符串对象只保留一份，并且共享使用。

可以想象这样一个场景，假如说有一亿个用户，现在要创建他们的地址的字符串对象。但是实际上，很多用户的地址都是重复内容的，比如：北京市海淀区15街道，如果没有字符串常量池，那不好意思，只能创建一亿个字符串对象，而其中有绝大部分都是内容相同的，很浪费内存的占用。但是如果有字符串常量池的话，那就可以使用它的共享机制，相同内容的字符串对象只会在堆中保留一份，从而被共享使用，避免了重复创建带来的资源浪费。













## 6.直接内存

1.**直接内存（Direct Memory）是操作系统本地内存中的一块区域，不属于 JVM 的内存结构，不是 JVM 当中的任何一个内存区域。**

直接内存具备以下特点：

- 常用于 NIO 操作时，用于数据缓冲区。
- 分配回收的成本高，但是读写性能极高。
- 不受 JVM 的内存回收管理。

​	



现在解释一下为何直接内存的读写性能极高。



2.**先来看看传统的 IO 读写：**

首先要知道的是，Java 本身是不具备磁盘读写能力的，它要想读写文件，就必须依靠本地的操作系统的函数，也就是本地方法，当调用本地方法时，CPU 的运行状态就会从用户态变为内核态。

读取的时候，会预先在本地系统内存当中划分开一块缓存区域，将文件从磁盘读到内存中，由于文件是比较大的，而内存本身空间有限，所以不可能一次性就读取全部文件，而是利用缓冲区分批次读取，此时文件是处于系统内存中的。

但是我们的 Java 程序使用的是 JVM 内存区域，无法直接操作本地内存，自然无法读写该文件。而它会在**堆内存中**再划分一块缓冲区域**，然后再将本地缓存区中的文件分批读取到 Java 缓冲区中**，这时候我们的 Java 程序就能对其进行读写了，因为此时的文件处于 JVM 的内存中。

![](jvm学习笔记.assets/屏幕截图 2026-05-10 224005.png)

正因为需要读取两次，进行一次数据的复制，所以传统的 IO 性能不高。

![](jvm学习笔记.assets/0bc38d2aa9683a8c38c42832b0297866.png)



3.**再来看看使用直接内存：**

当使用直接内存进行 IO 操作的时候，会在操作系统层面划分一块缓冲区域，与传统的 IO 不同的是，该内存区域对 Java 程序和操作系统都是可见的，Java 程序能够直接对该区域进行读写操作。

![](jvm学习笔记.assets/屏幕截图 2026-05-10 224005-1778425381230-4.png)

所以读取的时候就只需要读取一次即可，省去了一次复制的操作，性能就很高。

![](jvm学习笔记.assets/47fb7ad32554f27b41a9d7771c98b6c8.png)









### 使用方式

`ByteBuffer.allocateDirect(1024 * 1024)`在操作系统中创建一块 1MB 大小的直接内存。

```java
ByteBuffer buffer = ByteBuffer.allocateDirect(1024 * 1024); // 分配1KB直接内存
```



进行测试：同样对上面提到的那个单词文本进行读操作。文件内部包含了80万个单词。

```java
public class DirectMemoryRead {
    public static void main(String[] args) {
        String filePath = "C:\\Users\\zhangzhl7\\IdeaProjects\\JVMDemo\\Test";
        
        long startTime = System.nanoTime();

        // 获得文件通道，用于读写文件
        try (FileChannel channel = FileChannel.open(Paths.get(filePath), StandardOpenOption.READ)) {
            // 分配直接内存缓冲区
            ByteBuffer buffer = ByteBuffer.allocateDirect(8192);
            StringBuilder content = new StringBuilder();
            int wordCount = 0;
            
            while (channel.read(buffer) != -1) {
                buffer.flip();
                // 将字节转换为字符串
                byte[] bytes = new byte[buffer.remaining()];
                buffer.get(bytes);
                content.append(new String(bytes));
                buffer.clear();
            }
            
            // 统计单词数
            String[] words = content.toString().split("\\s+");
            wordCount = words.length;
            
            long endTime = System.nanoTime();
            long duration = (endTime - startTime) / 1_000_000;
            
            System.out.println("=== 直接内存读取结果 ===");
            System.out.println("单词总数: " + wordCount);
            System.out.println("耗时: " + duration + " ms");
            
        } catch (IOException e) {
            System.err.println("读取文件失败: " + e.getMessage());
        }
    }
}
```

可以看到，耗时仅仅只有109ms。

![](jvm学习笔记.assets/屏幕截图 2026-05-11 112145.png)

**再来看看传统的 IO：**

```java
public class TraditionalIORead {
    public static void main(String[] args) {
        String filePath = "C:\\Users\\zhangzhl7\\IdeaProjects\\JVMDemo\\Test";
        
        long startTime = System.nanoTime();
        
        try (BufferedReader reader = Files.newBufferedReader(Paths.get(filePath))) {
            String line;
            int wordCount = 0;
            
            while ((line = reader.readLine()) != null) {
                // 统计单词数（按空格分割）
                wordCount += line.split("\\s+").length;
            }
            
            long endTime = System.nanoTime();
            long duration = (endTime - startTime) / 1_000_000; // 转换为毫秒
            
            System.out.println("=== 传统IO读取结果 ===");
            System.out.println("单词总数: " + wordCount);
            System.out.println("耗时: " + duration + " ms");
            
        } catch (IOException e) {
            System.err.println("读取文件失败: " + e.getMessage());
        }
    }
}
```

耗时 233ms，性能将近差了1倍：

![](jvm学习笔记.assets/屏幕截图 2026-05-11 112339.png)











### 直接内存溢出

1.直接内存本身不受 JVM 的 GC 管理，如果频繁地创建直接内存，而又不及时释放，就会导致直接内存内存溢出的问题，此时会抛出`java.lang.OutOfMemoryError: Direct buffer memory`的异常。

例子：

每创建一块直接内存就将其放入到LIst中，避免ByteBuffer对象被垃圾回收。虽然 GC 不回收直接内存，但buffer对象本身在堆中可能被回收。

```java
import java.nio.ByteBuffer;

public class DirectMemoryOOM {
    public static void main(String[] args) {
        // 不断分配直接内存，不释放
        List<ByteBuffer> buffers = new ArrayList<>();
        
        while (true) {
            // 每次分配10MB直接内存
            ByteBuffer buffer = ByteBuffer.allocateDirect(10 * 1024 * 1024);
            buffers.add(buffer);
            System.out.println("已分配 " + buffers.size() * 10 + " MB 直接内存");
        }
    }
}
```

运行可以看到抛出了 java.lang.OutOfMemoryError: Direct buffer memory 的异常。

![](jvm学习笔记.assets/屏幕截图 2026-05-11 114306.png)



也可以通过`-XX:MaxDirectMemorySize=100M    # 最大100MB`指令来设置直接内存的最大上限。

![](jvm学习笔记.assets/屏幕截图 2026-05-11 114943.png)

再次运行，这次分配了100MB的直接内存就造成了直接内存的内存溢出。

![](jvm学习笔记.assets/屏幕截图 2026-05-11 115107.png)











### 直接内存释放

上面提到过，直接内存本身不受到 JVM 的内存回收管理，那他的底层又是怎样进行内存释放的呢？

来看这样一段案例：本案例能能够展示直接内存的使用和释放情况

```java
public class Demo1_26 {
    static int _1Gb = 1024 * 1024 * 1024;

    public static void main(String[] args) throws IOException {
        ByteBuffer byteBuffer = ByteBuffer.allocateDirect(_1Gb);
        System.out.println("分配完毕...");
        System.in.read();
        System.out.println("开始释放...");
        byteBuffer = null;
        System.gc();
        System.in.read();
    }
}
```

该程序首先分配了1GB的直接内存，由于 Java 工具无法直接看到本地内存，所以我们通过 windows 的任务管理器进行查看：

程序运行前，可以看到该程序没有占用任何的内存空间：

![](jvm学习笔记.assets/屏幕截图 2026-05-11 120137.png)

启动程序，可以看到该程序的线程占用了 1GB 的内存空间。

![](jvm学习笔记.assets/屏幕截图 2026-05-11 124418.png)

当程序结束运行，该内存空间又被释放了。

![](jvm学习笔记.assets/屏幕截图 2026-05-11 124432-1778479616872-5.png)

可以看到，虽然直接内存不受 JVM 的内存回收管理，但是它依然能进行内存的回收，那它的底层是怎样实现的呢？











### Unsafe 类

1.搞清楚 ByteBuffer 的原理之前，先来看看 Java 当中的一个非常重要且底层的类：**Unsafe**。

2.ByteBuffer 底层实现分配和释放内存，依靠的是 Java 当中的一个非常底层的类 **Unsafe** 类，Unsafe 类能够干一些直接分配和释放内存的操作，主要提供一些用于执行低级别、不安全操作的方法，如直接访问系统内存资源、自主管理内存资源等，这些方法在提升 Java 运行效率、增强 Java 语言底层资源操作能力方面起到了很大的作用。

3.由于 Unsafe 类的对象不能直接获取，需要使用反射的操作获取他的 Unsafe 对象实例。

4.获取到 Unsafe 的对象之后就能进行分配和释放内存的操作。

**分配内存：**

```java
//分配新的本地空间，返回值是该内存空间的地址
public native long allocateMemory(long bytes);

//将内存设置为指定值
public native void setMemory(Object o, long offset, long bytes, byte value);
```

**释放内存：**

```java
//清除内存
public native void freeMemory(long address);
```



例子：

依靠 Unsafe 的操作，该程序一运行，会分配一块 1GB 的内存区域，结束运行就会释放。而分配和释放内存都是我们手动实现的。

```java
public class Demo1_27 {
    static int _1Gb = 1024 * 1024 * 1024;

    public static void main(String[] args) throws IOException {
        Unsafe unsafe = getUnsafe();
        // 分配 1GB 大小的内存空间
        long base = unsafe.allocateMemory(_1Gb);
        unsafe.setMemory(base, _1Gb, (byte) 0);
        System.in.read();

        // 手动释放内存
        unsafe.freeMemory(base);
        System.in.read();
    }

    public static Unsafe getUnsafe() {
        try {
            Field f = Unsafe.class.getDeclaredField(name: "theUnsafe");
            f.setAccessible(true);
            Unsafe unsafe = (Unsafe) f.get(null);
            return unsafe;
        } catch (NoSuchFieldException | IllegalAccessException e) {
            throw new RuntimeException(e);
        }
    }
}
```

运行：可以看到，该进程分配了一块内存区域，大小是 1GB 左右。

![](jvm学习笔记.assets/屏幕截图 2026-05-11 144721.png)

结束运行，内存被释放掉了。

![](jvm学习笔记.assets/屏幕截图 2026-05-11 144736.png)

虽然没有依靠 JVM 的内存回收管理，但是依靠 Unsafe 类的底层操作，依然能够实现内存的分配和释放操作。











### 内存分配释放原理

1.掌握 `Unsafe` 底层操作后，就能彻底看懂**直接内存自动释放**的核心原理。

2.我们来看看 ByteBuffer 的底层源码。

3.当调用 `ByteBuffer buffer = ByteBuffer.allocateDirect(8192);`分配一块内存空间的时候，底层本质是调用了他的一个子类：**DirectByteBuffer** 的构造方法。

```java
public static ByteBuffer allocateDirect(int capacity) {
    return new DirectByteBuffer(capacity);
}
```

4.我们进入到这个构造器当中进行查看：

可以看到，在该构造方法的内部直接就是调用了 Unsfae 的 `allocateMemory`和`setMemory`完成了内存的手动分配。

![](jvm学习笔记.assets/屏幕截图 2026-05-11 150257.png)

5.而释放内存的操作又是在哪呢？

关键点就在于`cleaner = Cleaner.create(this, new Deallocator(base, size, cap));`这行代码。

Cleaner.create( ) 能够接收一个监听对象和任务对象。

Cleaner 是 Java 当中的一种虚引用类型（后续会讲到），它的特点是：当它关联的或者说监听的对象，被垃圾回收时，会自动的执行它内部的一个 clean 方法，而 clean 方法会执行这个任务对象中的 run 方法。

![](jvm学习笔记.assets/屏幕截图 2026-05-11 152630.png)

6.我们看看传入的任务对象` new Deallocator(base, size, cap)`中的代码：

可以看到该任务对象实现了 Runnable 接口，重写了 Run 方法，在该 Run 方法的内部也是直接手动调用了 `Unsafe.freeMemory()`进行内存的释放。当我们的 ByteBuffer 对象被垃圾回的时候，就会自动的执行这个 run 方法，进行内存释放。

![](jvm学习笔记.assets/屏幕截图 2026-05-11 152916.png)

原理就是：

Cleaner + Deallocator 释放内存：

`Cleaner` 属于**虚引用（PhantomReference）** 类型：

- `Cleaner.create(监听对象, 任务对象)` 绑定当前 `DirectByteBuffer` 对象与 `Deallocator` 任务；
- 当被监听的 `DirectByteBuffer` 对象**失去引用、被 JVM GC 回收**时；
- `Cleaner` 会自动触发内部 `clean()` 方法，进而执行任务对象的 `run()` 方法。

`Deallocator` 实现了 `Runnable` 接口，重写 `run()` 方法：

- 内部直接调用 **Unsafe.freeMemory( )** 手动释放堆外内存；

- 同时通过 `Bits.unreserveMemory` 归还 JVM 直接内存额度。

  

7.这也就是为什么，虽然直接内存不会受到 JVM 的内存回收管理，但是当对象 GC 之后，直接内存也能被自动释放掉的原因，正因如此，c才能够减少内存泄漏的风险。







### 禁用显式回收

1.Java 提供了一个方法 `System.gc()`，该方法是一种显示的执行垃圾回收的操作，当我们的代码中写了`System.gc()`的时候，就会进行一次垃圾回收，采用 Full GC 的机制进行回收，但是由于 Full GC 的效率比较低且影响性能，所以进行 JVM 调优的时候通常会用到一个指令

`-XX:+DisableExplicitGC`禁用显示回收。

测试：我们创建这样一段代码，并添加 `-XX:+DisableExplicitGC` JVM 指令禁用显示回收。

```java
public class Demo1_26 {
    static int _1Gb = 1024 * 1024 * 1024;

    /*
     * -XX:+DisableExplicitGC 显式的
     */
    public static void main(String[] args) throws IOException {
        ByteBuffer byteBuffer = ByteBuffer.allocateDirect(_1Gb);
        System.out.println("分配完毕...");
        System.in.read();
        System.out.println("开始释放...");
        byteBuffer = null;
        System.gc(); // 显式的垃圾回收, Full GC
        System.in.read();
    }
}
```

运行程序，该程序被分配了 1GB 的运行内存。

![](jvm学习笔记.assets/屏幕截图 2026-05-11 161411.png)

此时我们显示的进行垃圾回收，可以看到，该进程的内存空间并没有被释放，因为我们禁用了显示垃圾回收，所以 ByteBuffer 对象并没有被垃圾回收，而它关联的直接也就不会被自动释放掉。

![](jvm学习笔记.assets/屏幕截图 2026-05-11 161432.png)

这就带来了一个问题：显示回收被禁用了，而内存空间又很充裕，对象只能等到被真正垃圾回收的时候，直接内存才能得以释放，在此期间，直接内存会一直得不到释放。











# 四.GC 垃圾回收

1.GC 全称 `Garbage Collection`，是指程序把不用的内存空间视为垃圾并回收掉的整套动作，从而有效的避免内存泄露的问题。

2.我们知道，Java 程序在运行的时候，当一块内存区域不再使用的时候，会被自动释放掉，靠的就是 GC 垃圾回收器。

2.Java 程序运行时内存有许多区域。对于**程序计数器、虚拟机栈、本地方法栈**这三部分区域而言，其内存区域的生命周期与线程有关，随线程而生，随线程而灭，所以这三个区域的内存分配与回收具有确定性，当方法结束或者线程结束时，内存就自然跟着线程回收了。因此有关内存的分配和回收关注的为 JVM 的 **堆** 与 **方法区** 这两个区域。

2.GC 要做的有两件事：

1. 找到内存空间里的垃圾； 
2.  回收垃圾，让程序能再次利用这部分空间。

3.所以重点在于，GC 需要判断哪些对象已经是垃圾了。





## 1.判断垃圾的算法

判断一个对象是否已经成为垃圾，需要被回收，有两种主流算法：**引用计数法、可达性分析算法**。





### 引用计数法

1.原理是：每个对象内部维护一个计数器，记录当该对象被引用的次数。当该对象被一个变量引用，就将引用计数+1，被几个变量引用，引用数就加几。当变量不再引用该对象时，引用数就-1。当其引用数为0时，就认为该对象不再被使用了，可以作为垃圾回收掉了。

2.但是引用计数法有一个**致命的缺陷**：无法解决**循环引用**的问题。

3.循环引用指的是：**两个或多个对象在其内部相互持有对对方的引用，形成一个闭环**，导致各自的引用计数永远不为 0，即使它们已经不被任何外部变量引用，但是垃圾回收器依然认为其不可被回收，极可能导致内存泄漏的问题。

4.所以引用计数法的特点就是实现起来非常简单，维护一个引用计数器即可；但缺点同样明显：无法解决循环引用的问题。

![](jvm学习笔记.assets/图片横向扩展 (1).png)

4循环引用的例子：

```java
class A {
    B b; // 创建类B引用
}
class B {
    A a; // 创建类A引用
}

A a = new A(); // 创建A的对象，a引用引用该对象，引用计数为1
B b = new B(); // 创建B的对象，b引用引用该对象，引用计数为1
a.b = b; // 类A中的b引用也引用该类B对象，所以类B对象的引用计数为2
b.a = a; // 类B中的a引用也引用该类A对象，所以类A对象的引用计数为2

a = null; // 外部变量不在引用该对象，引用计数-1，理论上应该回收，但是引用计数还为1，无法被回收
b = null; // 同理
```

正因如此，JVM 并没有采用有引用计数法。











### 可达性分析算法

1.JVM 中的垃圾回收器采用**可达性算法**来探索所有存活的对象。

2.可达性分析算法的**原理**：

- 首先会扫描堆中的所有对象，JVM 会确定所有活跃的 GC Roots 对象。
- 然后判断是否能沿着 GC Roots 根对象为起点的引用链找到该对象。
- 如果能找到，代表该对象可达，不会被垃圾回收。
- 如果该对象到 GC Roots 没有任何的引用链相连，代表该对象不可达，不再被使用了，需要被回收。

3.**GC Roots** 是 JVM 确定当前绝对不能被回收的对象的引用集合(如方法区中类静态属性引用的对象 )，它是 **一组明确的“根入口”集合**，**从它们出发能到达的对象都是存活对象。**垃圾回收时，JVM 首先要找到所有的 GC Roots，只有找到这种对象的引用，后面的搜寻过程才有意义。

![](jvm学习笔记.assets/07fd64bba8abd6650e7d59f8ce7d305e.png)

![](jvm学习笔记.assets/v2-9151253857905ea84df68e0fdca29864_1440w.png)









### GC Roots

1.GC Roots 是 JVM 确定当前肯定不能被回收的对象的引用（地址变量），它是 一组明确的“根入口”集合，通过这些引用找到堆中的存活对象，再通过对象内部的引用继续遍历，寻找其他被间接引用的对象，最终标记所有存活对象。无法通过这个链条到达的对象就是垃圾。

2.**能被视为 GC Roots 的对象：分为三大类：**

（1）**第一类：正在运行的**

- **虚拟机栈内引用的对象**：

  当某个线程正在进行方法调用，方法内部的局部变量引用了堆中的某个对象

  `void method() { Object obj = new Object(); }` →`obj` 就是 GC Root。

  因为正在进行方法调用，所以该对象肯定正在使用着，肯定不能被回收。

  

- **活跃线程**

  线程本身也是 GC Root，`Thread.currentThread()`。

  线程本身是“活”的，它内部执行的代码肯定需要对象
  
  


- **同步监视器**

  被 `synchronized` 持有的对象，synchronized(lock) { ... } 中的 `lock`是 GC Root。

  

（2）**第二类：永远存在的**

- **静态属性引用的对象**

  方法区中存储的某个类的静态变量引用了堆中的某个对象

  `static List cache = new ArrayList();` → `cache` 是 GC Root。

  静态变量是属于类级别的，类只要存在，该变量就一直存在，所以引用的对象就应该一直存在。

  

- **常量引用的对象**

  方法区中常量池里的某个静态常量引用了堆中的某个对象

  `static final String NAME = "hello";`→ `NAME ` 是 GC Root。

  常量池里的引用（如 `static final`），比静态变量更“持久”。
  
  

（3）**第三类：外部进来的**

- **JNI 引用**

   Native 方法中引用了某个对象，该对象也是 GC Root。

  C/C++ 代码中引用的 Java 对象，JVM 管不着，但必须保留。




看一个例子：

t 是栈中的一个局部变量，是一个 GC Root，t.student 是通过`t` 这个 GC Root **可达**的引用，s 也引用了同一个 Student，s 也是 GC Root。

```java
class Teacher {
    Student student;
}

class Student {
    String name;
}

Teacher t = new Teacher();      // t 是局部变量 → GC Root
t.student = new Student();      // student 被 t 引用
Student s = t.student;          // s 也引用同一个 student

t = null;  // 此时 t 不再是 GC Root，但 s 仍然是
```










- #### 3.一个经典真题（理解“GC Roots 不全在堆中”）

> 问：**GC Roots 一定在堆中吗？**

答：**不是**。

- GC Roots 只是 **指向堆中对象的引用**，这些引用本身可以存在于：
  - 栈内存（局部变量）
  - 方法区（静态变量、常量）
  - 本地方法栈（JNI）

> 更准确说法：**GC Roots 是“根引用”的存储位置集合，不是堆中的对象本身。**











## 2.五种引用

1.Java 为了确保程序的稳定、高效运行，提供了一套精细的内存管理机制，并依靠垃圾自动回收器回收不再被使用的对象占用的内存。为了更好地配合垃圾回收器工作，Java定义了**五种引用类型**，**引用**的类型决定了对象如何被垃圾回收器（GC）管理，分别是：**强引用、软引用、弱引用、虚引用、终结器引用**（与`finalize()`方法相关，但并非一种独立的引用类型）。

2.需要注意的是，通常我们不会将`finalize()`方法视为一种引用类型，而是将其视为对象生命周期中的一个环节。然而，为了完整性，我们会在末尾简要讨论`finalize()`方法。









### 强引用

1.强引用是 Java 中最为普遍的引用类型，例如 `Object obj = new Object()`，**通过 `new` 关键字创建的对象，默认是被强引用的**。`obj`就是一个强引用。

2.**强引用的特点：**

- 只要强引用**引用了某个对象，并且该引用处于 GC Roots 的可达链上。**
- 无论内存空间多么紧张，垃圾回收器都不会回收该对象，**JVM 宁愿抛出 OutOfMemoryError 内存溢出的错误也不会回收它**。
- 只有当该强引用**所指向的对象，不再被任何 GC Root 可达**时，如显示的将强引用释放`obj=null`、或者方法调用结束，`obj`从栈中自动弹出释放时，垃圾回收器才考虑回收该对象。
- 当对象变得不可达时，**对象不会立即被释放**，**而是变为“可回收”状态**。
- **等待下一次 GC 动作发生时，由垃圾回收器统一、自动地回收该对象**。

3.这也就是强引用强的地方所在，**只要对象还被强引用（且从 GC Roots 可达），GC 就绝对不敢动它 —— 哪怕内存已经爆了。**

4.代码示例：

```java
public class StrongReferenceDemo {
    public static void main(String[] args) {
        // 创建强引用
        Object strongRef = new Object();
        
        // 即使手动触发垃圾回收，strongRef指向的对象也不会被回收
        System.gc();
        
        // 只有当strongRef = null 后，对象才可能被回收
        strongRef = null;
        System.gc();
    }
}
```



例如：A1~A4都是被强引用的，并且处于 GC Root 的可达链上，GC 就无法回收他们。

![](jvm学习笔记.assets/屏幕截图 2026-05-12 145538.png)

当A1不再被任何强引用所引用，就能在下一次 GC 时被垃圾回收。

![](jvm学习笔记.assets/屏幕截图 2026-05-12 150340.png)







### 软引用

1.软引用的强度要弱于强引用，通过 `java.lang.ref.SoftReference` 类实现。

2.**软引用的特点**：

- 当某个对象**不再被强引用所直接引用**，而是被软引用所引用时，

- 被软引用引用的对象，在内存空间充足的时候，GC 不会回收该对象。
- 但当内存空间非常紧张，即将要发生内存溢出之前，GC 会尝试回收该对象。

3.**回收的流程**：

- 当内存紧张，垃圾回收器会扫描到所有软引用对象，但此时还不会立即回收对象。
- 会先做一次清理，**回收所有不可达的强引用对象**，先释放掉一部分内存空间，释放之后，JVM 尝试给新对象分配内存空间。
- 如果内存仍然不足，才会触发软引用的**二次清理**，将所有软引用的对象回收。
- 软引用本身（Reference 对象）会被放入关联的 `ReferenceQueue`，即引用队列。

4.软引用用于描述**“有用但不是必须”**的对象，内存充足就保留该对象，不足时就说拜拜。

5.代码示例：

```java
// 创建软引用
Object obj = new Object();
SoftReference<Object> softRef = new SoftReference<>(obj);
obj = null;  // 创建软引用后，必须显式切断原有的强引用（obj = null），否则对象依然被强引用保护，软引用永远不会触发回收。

// 获取对象
Object cached = softRef.get();  // 可能返回 null（如果已被回收）
```



例如：A2对象不再被任何强引用直接引用，只是被软引用。

![](jvm学习笔记.assets/屏幕截图 2026-05-12 153808.png)

当内存不足时，会先进行一次强引用对象的回收，如果内存还是不足，A2会被回收，其引用进入引用队列。

![](jvm学习笔记.assets/屏幕截图 2026-05-12 154447-1778572823790-6.png)









### 弱引用

1.弱引用的强度要弱于软引用，通过 `java.lang.ref.WeakReference` 类实现。

2.**弱引用的特点**：

- 当某个对象**不再被强引用所直接引用**，而是被弱引用所引用时，

- 只要发生垃圾回收，不管内存是否充足，引用对象都会被回收。
- 弱引用本身（Reference 对象）会被放入关联的 `ReferenceQueue`。

3.弱引用用于描述**“非必需”**的对象，只要 GC 发生，对象就会被回收，**不管内存够不够**。

4.代码示例：

```java
// 创建弱引用
Object obj = new Object();
WeakReference<Object> weakRef = new WeakReference<>(obj);
obj = null;  // 切断强引用，只保留弱引用

// 获取对象
Object cached = weakRef.get();  // 可能返回 null（GC 后）
```

例如：A3对象不再被任何强引用直接引用，只是被弱引用。

![](jvm学习笔记.assets/屏幕截图 2026-05-12 160910-1778573762705-11.png)

当GC时，A3会被回收，其引用进入引用队列。

![屏幕截图 2026-05-12 160930](jvm学习笔记.assets/屏幕截图 2026-05-12 160930-1778573762705-10.png)









### 虚引用

1.虚引用是 Java 中最弱的引用，通过 `java.lang.ref.PhantomReference` 类实现。

2.**虚引用的特点**：

- `get()` 方法**永远返回 null**，**无法通过虚引用获取它指向的对象**，只能知道它被回收了。

- 它的唯一作用是在对象被回收时收到一个系统通知，主要用于**追踪对象被回收的时刻**。

  就像是虚引用引用了一辆被扣留的汽车，虽然是我的我却没办法开，而且报废的时候他还通知我我还得给他办手续。

- 虚引用必须与 `ReferenceQueue` 引用队列联合使用。当 GC 准备回收一个对象时，如果发现它还有虚引用，则会在回收对象的内存之后，把这个虚引用加入到与之关联的 `ReferenceQueue` 中。

- 之后通知，对象已回收，可以做后置清理。

3.代码示例：

```java
// 创建虚引用（必须配合 ReferenceQueue）
ReferenceQueue<Object> queue = new ReferenceQueue<>();
PhantomReference<Object> phantomRef = new PhantomReference<>(new Object(), queue);

// 无法获取对象
Object obj = phantomRef.get();  // 永远返回 null 
```



4.使用场景：

直接内存（Direct Memory）回收。

比如我们通过创建 ByteBuffer 的对象来分配一块直接内存。

![](jvm学习笔记.assets/屏幕截图 2026-05-12 164757.png)

而NIO 的 `ByteBuffer.allocateDirect()` 分配的是操作系统的本地内存，JVM 能够回收 ByteBuffer 对象，但是无法自动回收直接内存。

之前我们了解过，直接内存的自动释放，靠的是 Java 当中的一种虚引用类型 Cleaner。`Cleaner` 内部就是利用了**虚引用** + **ReferenceQueue**。当 `DirectByteBuffer` 对象被 GC 回收时，其虚引用 Cleaner 就会进入 ReferenceQueue。

而引用队列中会有一个线程，定期的检查队列当中是否有新进入的 Cleaner，有就会触发它内部的清理任务 clean 方法（前面在讲解直接内存的释放原理的时候提到过），释放直接内存，从而避免了内存泄露的风险。

![](jvm学习笔记.assets/屏幕截图 2026-05-12 164902.png)



5.所以四种引用的强度

![](jvm学习笔记.assets/xwatermark.com_20260512171814188.jpg)











### 终结器引用

1.终结器引用是 JVM 内部用来实现 `finalize()` 机制的一种引用类型，强度介于**软/弱引用**与**虚引用**之间，Java API 中没有对应的 `FinalReference` 类，它不属于 `java.lang.ref` 包中直接暴露给应用程序的类（不像 `SoftReference`、`WeakReference`、`PhantomReference` 可以直接 new 对象）。

2.**终结器引用的特点**：

- 所有类的父类 Object 类中提供了一个`finalize( )`方法，是一个 protected 方法，没有方法体，每个Java类都隐式继承了这个方法，主要用于在对象被垃圾回收器回收之前执行一些清理工作，例如资源的释放等等，所以它的执行时机是在 GC 之前的。
- 当一个类重写了 `finalize()` 方法，且其对象变得“不可达”时，GC 会创建一个**终结器引用**引用该对象，并把该引用放入一个由 JVM 管理的**终结器引用队列**（`Finalizer` 队列）。它其实并不是供我们开发者所使用的一种引用，它是 GC 实现 `finalize()` 机制的一部分。
- 创建引用后，此时对象**不会被立即回收**，在`Finalizer` 队列中有一个独立的**终结器线程**（`Finalizer` 线程）会轮询该队列，检查是否有新加入的终结器引用，如果有，就通过每个引用逐一调用其对象的 `finalize()` 方法，进行回收。

![](jvm学习笔记.assets/屏幕截图 2026-05-12 173441.png)

3.但是由于其性能极差、 执行时机不确定、可能使得对象复活，导致内存泄漏，以及 未捕获的异常会被忽略，导致对象处于腐坏状态等问题，**从 Java 9 开始已废弃 `finalize()` 方法**，因此，在实际开发中我们通常说 Java 有**四大引用**（强、软、弱、虚）。实际开发中应视为**无用的反模式**，用 `try-with-resources` 或 `Cleaner` 替代。









## 3.引用的应用



### 软引用

1.我们知道，软引用引用的对象，会在内存非常紧张，如果进行垃圾回收之后内存仍然不足的时候，就会被垃圾回收。

2.**使用场景**：所以，软引用常被用作描述那些**有用但并非一定要存在的数据**，所以**适用于在内存资源有限，需要释放资源的场景**。

3.比如：我当前的代码，模拟加载网页的图片，每加载一张图片，对应着代码中创建一个字节数组。我们模拟加载5张，每次都会创建一个4M大小的字节数组。为了限制堆内存的大小，我将堆内存的大小设置为20M。

![](jvm学习笔记.assets/屏幕截图 2026-05-13 181638.png)

先来看看，使用传统的强引用的方式会造成什么样的问题：

```java
public class Demo2_3 {

    private static final int _4MB = 4 * 1024 * 1024;

    public static void main(String[] args) throws IOException {
        List<byte[]> list = new ArrayList<>();
        for (int i = 0; i < 5; i++) {
            // 将其引用添加到列表中，使其一直存活
            list.add(new byte[_4MB]);
        }
        
        System.in.read();
    }
}
```

运行程序：可以看到抛出了 OOM，发生了堆内存溢出。原因很简单，事实上当创建第四个字节数组的时候，堆内存就已经很紧张了，算上list引用和所有的数组，差不多已经到了20M大小，剩余的空间肯定不够分配给第五个 byte 数组，但又因为每个 byte 数组被强引用所引用，就导致即使内存紧张发生了垃圾回收，强引用的数组依然不会被回收，还是会存在堆里。

![](jvm学习笔记.assets/屏幕截图 2026-05-13 181757.png)



4.但是其实我们可以这样做，每个图片没必要让它一直存在，内存紧张进行垃圾回收时，可以先把他释放掉。完全可以等再次用到它的时候，再加载到内存。这正是**有用但并非一定存在的特性**，正好对应了**软引用**的特性。



5.对此我们使用**软引用**对其优化:

我们可以先创建一个软引用对象 SoftReference，让 list 引用它，然后再让软引用引用字节数组。

list (强引用) → SoftReference 对象 (软引用) → byte[] 数组

```java
public class Demo2_3 {

    private static final int _4MB = 4 * 1024 * 1024;

    public static void main(String[] args) throws IOException {

        List<SoftReference<byte[]>> list = new ArrayList<>();
        for (int i = 0; i < 5; i++) {
            // 使用软引用引用该数组
            SoftReference<byte[]> ref = new SoftReference<>(new byte[_4MB]);
            System.out.println(ref.get());
            list.add(ref);
            System.out.println(list.size());
        }
        System.out.println("循环结束：" + list.size());
        for (SoftReference<byte[]> ref : list) {
            System.out.println(ref.get());
        }
    }
}
```

运行：可以看到，这次并没有造成内存溢出的问题，原因在于，当创建完第四个数组后，由于内存紧张了，不足以再次创建数组的时候，进行了一次垃圾回收，垃圾回收器将前四个软引用数组进行回收了，从而分配出了新的空间。

这也是为什么，当再次打印 list 中软引用引用的数组的时候，前四个数组元素是 null 的原因。

![](jvm学习笔记.assets/屏幕截图 2026-05-13 183503.png)



6.虽然软引用引用的数组被清理掉了，但软引用对象依然还是存在的，而软引用对象本身呢也是占用空间的，所以我们希望，当数组或对象被回收时，其软引用对象也进行回收，可以通过引用队列实现。









### 引用队列

1.**引用队列** 是配合软引用、弱引用、虚引用使用的一种机制，用于**监听引用对象所引用的对象或者数组何时被垃圾回收**。

2.**使用方式：**

需要创建引用队列，泛型为引用的对象的数据类型

```java
ReferenceQueue<byte[]> referenceQueue = new ReferenceQueue<>();
```

创建引用对象时，将引用对象与引用队列关联，当软引用引用的对象被 GC 之后，该软引用就会自动加入到引用队列当中。

```java
SoftReference<byte[]> ref = new SoftReference<>(new byte[_4MB], referenceQueue);
```

获取引用队列头部的引用对象，最先放入队列的就位于头部，遵循先进先出原则。

```java
Reference<? extends byte[]> poll = referenceQueue.poll();
```

2.**优化**：

我们将引用对象加入到引用队列中，这样当引用对象引用的对象或数组被 GC 之后，该引用对象会自动加入到引用队列中，从而便于我们后续对引用对象进行回收。回收的时候，我们取出对头的引用对象，如果该对象不为空，就将其移除队列，从而被释放，直到队中的元素为空时。

```java
public class Demo2_3 {

    private static final int _4MB = 4 * 1024 * 1024;

    public static void main(String[] args) throws IOException {

        List<SoftReference<byte[]>> list = new ArrayList<>();

        // 创建引用队列
        ReferenceQueue<byte[]> referenceQueue = new ReferenceQueue<>();

        for (int i = 0; i < 5; i++) {
            // 将该软引用对象于引用队列相关联
            SoftReference<byte[]> ref = new SoftReference<>(new byte[_4MB], referenceQueue);
            System.out.println(ref.get());
            list.add(ref);
            System.out.println(list.size());
        }
        System.out.println("循环结束：" + list.size());

        // 获取队列头的引用对象
        Reference<? extends byte[]> poll = referenceQueue.poll();
        // 引用对象不为空时，从列表中移除该引用对象，继续获取队列头的引用对象
        while (poll != null) {
            list.remove(poll);
            poll = referenceQueue.poll();
        }

        for (SoftReference<byte[]> ref : list) {
            System.out.println(ref.get());
        }
    }
}
```

可以看到，前四个引用对象，在垃圾回收之后，已经从列表中移除了。

![](jvm学习笔记.assets/屏幕截图 2026-05-13 190737.png)









## 4.垃圾回收算法

1.在“判断垃圾的算法”这一章节中，我们了解到，JVM 采用**可达性分析算法**来确定哪些对象可以视为垃圾。

2.而垃圾回收的核心任务就是是：**判断哪些对象是垃圾，并回收它们占用的内存**。

3.那确定了对象为垃圾之后，如何进行回收呢？主要有三种基础算法。







### 标记-清除算法

1.标记清除算法由两阶段构成：标记阶段、清除阶段。

2.先来看看**标记阶段**：

在标记阶段，垃圾回收器首先会扫描堆中的所有对象，找到所有的 GC Roots 对象，并判断每个对象是否在 GC Roots 的可达链上，也就是我们前面分析过的可达性分析算法，来判断该对象是否为垃圾需要被回收。

如果处于可达链上，该对象就是活动对象，不能被回收，垃圾回收器就会为所有的活动对象打上一个标记（在对象对象头的 Mark Word 中进行标记，这里不用太深究），用于后续的清理操作。

![](jvm学习笔记.assets/v2-233f22396b8f7fe4f3705c31c6ea7cf2_1440w.png)

3.再来看看**清除阶段**：

在清除阶段中，垃圾回收器 Collector 会再次遍历整个堆，看看哪些对象是没有打上标记的，回收没有打上标记的对象(即垃圾)，使其能再次得到利用。

而这个回收，并不是真实物理上的将这块内存中的二进制对象数据彻底清除，它是一种**逻辑清除**，只是把该内存标记为“可用”，会把对象所占用内存的起始、结束的地址给记录下来，并将该内存区域连接到一个被称为“空闲链表”的单向链表上，**而该内存块里面原来的01二进制数据，依然原封不动地躺在该内存区域里。**

当应用程序创建新对象时，就先会到这个空闲链表中，看看有没一块区域的内存大小能够容纳要创建的对象，如果有，**新对象就会将这块内存里原先的数据覆盖**，达到复用的效果。

![](jvm学习笔记.assets/v2-dbf97813f6c0d6d9060ec80ac4ad33ca_r.png)

4.**标记清除算法的特点**

- **优点**：实现简单，很容易在基本的 GC 标记清除法基础上改进，或者容易和其他算法组合形成新的GC算法。

- ##### **缺点**：使用过程中会逐渐产生被细化的分块，造成内存碎片化。

  因为空闲链表中连接的都是不同区域的内存空间，所以其在物理空间上是不连续的。如果恰好我要分配一个较大的数组，虽然所有的空闲区的总和能够满足其大小，但是由于其非连续性，导致每个单独的内存块空间大小都无法满足要求，结果就是所有的空闲内存都得不到复用。如果将来很长一段时间都是这种情况：空闲区块的大小无法满足分配需求，就会造成越来越多的内存碎片。







### 标记-整理算法

1.标记整理算法由两阶段构成：标记阶段、**整理阶段**。

2.**标记阶段**：与标记-清除算法相同，遍历堆中的所有对象，并标记所有活动对象。

3.**整理阶段：**

把所有的活动对象进行位置迁移，所有活动对象都向**堆内存的起始端进行移动**，而所有空闲区就像被挤到了另一端一般，使得原先分散的，不连续的空闲区变得连续紧凑起来。

这里有个细节，空闲区中的对象数据同标记-清除算法一样，不会被真正的释放掉，依然会保存在内存区中，等到下次分配新对象的内存时，新对象的数据会覆盖掉旧数据，达到复用的效果。

![](jvm学习笔记.assets/屏幕截图 2026-05-14 150550.png)

4.**标记整理算法的特点**

- 优点：能够解决内存碎片化的问题。而且分配速度很快，给新对象分配内存时，直接复用空闲内存区中的一整块连续区域，而无需像标记清除算法那样，遍历整个空闲链表
- 缺点：性能较慢，在移动对象的过程中，需要遍历所有活动对象，计算其在内存当中新的地址，并更新所有的引用。







### 标记-复制算法

1.标记-复制算法将内存空间分为两个模块：From 空间、To 空间。

2.From 空间内存储所有的对象，To 空间初始时什么也不存储。

![](jvm学习笔记.assets/v2-acf620b5bd8032a91c5ae5c1e4c93bbd_r.png)

3.**标记阶段**：与标记-清除、标记-整理算法相同，遍历堆中的所有对象，并标记所有活动对象。

![](jvm学习笔记.assets/v2-acf620b5bd8032a91c5ae5c1e4c93bbd_r-1778744403071-5.png)

4**.复制阶段**：

将 From 空间内存活对象**复制**到To空间，按顺序紧凑排列。

![](jvm学习笔记.assets/v2-6469a551d384890d4fe46145fc67f4d4_r.png)

之后将整个From空间标记为空闲（逻辑清除，数据残留）。

![](jvm学习笔记.assets/清除From空间元素.png)

最后将 From 空间和 To 空间进行交换。

![](jvm学习笔记.assets/清除From空间元素-1778745159274-9.png)

5.标记复制算法的特点：

优点：无内存碎片，性能高。

缺点：**内存浪费** ，永远有一半空间闲置（50%利用率）。





## 5.分代回收机制

1.由于每种垃圾回收的算法都有着各自不同的特点，所以 JVM 在进行垃圾回收的时候，并不是只采用某个单独的算法，而是综合的使用，对于不同的内存区域，以及不同的对象采用不同的垃圾回收机制，从而更高效的回收垃圾。

2.而 JVM 采用的是**分代回收算法**，这个算法并没有新思想，只是根据对象存活周期的不同将内存划分为几块，对于不同区域的对象，GC 采用不同的垃圾回收算法回收对象。所以重点在于，该对象位于堆的哪部分区域中。

3.先来看看**堆内存的结构**：

我们知道有些对象的生命周期是比较长的，需要长时间存活不能被回收；而有的对象即用即弃，用完就要被回收。为了放方便管理，就需要将其放置于不同的区域中。

JVM 根据对象的存活周期的不同，将堆内存划分为了两块区域：**新生代、老年代。**

其中新生代又细分两大区域：**伊甸园 Eden、Survivor 区。**

而 Survivor 区又包含两部分：**幸存区 From（S0）、幸存区 To（S1）。**

4.正如他们的名字一样，新生代用来存储刚刚创建或者说创建不久的对象；老年代，则用来存储存活时间已经很长的对象。

![](jvm学习笔记.assets/屏幕截图 2026-05-14 183255.png)

接下来我们来对每个不同的区域进行分析。





### 新生代 （Minor GC）

新生代细分为三部分：**伊甸园 Eden、幸存区 From（S0）、幸存区 To（S1）。**

1.**伊甸园**是新生代中**最大的一块区域**，占了新生代80%的区域，也是绝大多数Java对象**诞生的地方**。它是新对象的分配区，当通过 new 创建了一个对象，该对象会先进入伊甸园中。

![](jvm学习笔记.assets/屏幕截图 2026-05-14 185200.png)

2.随着伊甸园中空间的占用，当不足以再给新的对象分配内存时，**就会触发一次垃圾回收**。而在 JVM 中，GC 分为两种：**Minor GC（回收频繁但快）、Full GC（偶尔但慢）**。而**新生代**采用的是 **Minor GC**，**老年代**采用 **Full GC**。

3.Minor GC 会引发 stop the world，**先暂停其他的用户线程，等垃圾回收之后，用户线程才恢复运行。**

4.回收时，先使用可**达性分析算法**，标记所有的**活动对象**。标记完成后，采用**标记-复制算法**回收非活动对象。

5.将**伊甸园**和**幸存区 From**（此时是第一次进行 Minor GC ，所以幸存区 From 还是空的） 中的**活动对象**复制到**幸存区 To** 中，并且幸存对象的分代年龄+1（初始时对象的分代年龄为0）。

![](jvm学习笔记.assets/屏幕截图 2026-05-14 190315.png)

6.复制成功后，原先伊甸园中的垃圾对象就会被逻辑释放掉，然后**幸存区 From 和幸存区 To 进行一个交换**。

![](jvm学习笔记.assets/屏幕截图 2026-05-14 190716.png)

7.之后伊甸园中就有新的空间分配给新对象了。

![](jvm学习笔记.assets/屏幕截图 2026-05-14 190937.png)

这就是第一次垃圾回收的过程。



但随着对象分配的越来越多，伊甸园的内存空间又不够分配给新的对象了，这时就触发了**第二次垃圾回收**。

1.回收时也是先找到活动对象，再进行复制，只不过这次，**伊甸园**和**幸存区 From** 中都存在活动对象，所以都需要复制到**幸存区 To** 中，分代年龄+1。原先已经存在于幸存区 From 中的活动对象，如果此时还是存活的，分代年龄就来到了2。

![](jvm学习笔记.assets/屏幕截图 2026-05-14 194028.png)

2.之后回收伊甸园中的非活动对象，并进行幸存区的交换。这时伊甸园就有新的空间分配给对象了。

![](jvm学习笔记.assets/屏幕截图 2026-05-14 193029.png)







### 老年代 （Full GC）

**1.老年代**是堆内存中存放**长期存活对象**的区域，约占堆内存的 **2/3**（默认），是GC调优的**重点关注对象**。

2.**幸存区**当中的活动对象，实际上并不会一直待在幸存区中。在经过多轮 Minor GC 之后，当其分代年龄超过了**最大晋升年龄**时，就会进入到老年代中。最大晋升年龄默认为**15**，也就是说新生代中的活动对象，熬过了15轮 Minor GC，就认为他是一个长期存活的对象了，不能再将他放在新生代中了，放着也是占空间，因为回收不了他，所以干脆将他放入到老年代中，让他长期存活。

![](jvm学习笔记.assets/屏幕截图 2026-05-14 194419.png)

3.但随着分配的对象越来越多，导致新生代和老年代都被占满了，就没有足够的空间分配给新对象。

![](jvm学习笔记.assets/屏幕截图 2026-05-14 194452-1778765902714-20.png)

4.此时就又会触发垃圾回收，先进行一次新生代的 Minor GC。如果回收之后，还是没有足够的内存空间分配给新对象，就会触发一次老年代的垃圾回收 **Full GC**，而 **Full GC 也会引发 stop the world**。Full GC，会扫描整个堆，包括新生代 + 老年代 + 元空间，采用**标记-整理（移动所有存活对象）**。

![](jvm学习笔记.assets/屏幕截图 2026-05-14 194452-1778767106193-23.png)













## 6.GC 分析



### 相关 VM 参数

| 含义                              | 参数                                                         |
| --------------------------------- | ------------------------------------------------------------ |
| **堆**初始大小（初始值）          | -Xms                                                         |
| **堆**最大大小（最大值）          | -Xmx 或 -XX:MaxHeapSize=size                                 |
| **新生代**大小                    | -Xmn 或 (-XX:NewSize=size + -XX:MaxNewSize=size)             |
| **幸存区**比例（动态）            | -XX:InitialSurvivorRatio=ratio 和 -XX:+UseAdaptiveSizePolicy |
| **幸存区**比例（固定）            | -XX:SurvivorRatio=ratio                                      |
| **晋升**阈值                      | -XX:MaxTenuringThreshold=threshold                           |
| **晋升**详情                      | -XX:+PrintTenuringDistribution                               |
| **GC** 详细信息                   | -XX:+PrintGCDetails                                          |
| GC 简易信息                       | -XX:+PrintGC                                                 |
| **FullGC** 前先做一次 **MinorGC** | -XX:+ScavengeBeforeFullGC                                    |











### 案例1：GC分析

1.我们为以下程序添加 VM 参数：

- - **`-Xms20M`**

    JVM **初始堆内存大小** = 20MB

  - **`-Xmx20M`**

    JVM **最大堆内存大小** = 20MB

  - **`-Xmn10M`**

    **新生代内存大小** = 10MB

  - `-XX:+UseSerialGC`

    启用 Serial 串行垃圾回收器

  - `-XX:+PrintGCDetails`

    打印详细的 GC 日志

  - `-verbose:gc`

    开启 GC 日志输出

  

```java
public class Demo2_1 {
    private static final int _512KB = 512 * 1024;
    private static final int _1MB = 1024 * 1024;
    private static final int _6MB = 6 * 1024 * 1024;
    private static final int _7MB = 7 * 1024 * 1024;
    private static final int _8MB = 8 * 1024 * 1024;

    // -Xms20M -Xmx20M -Xmn10M -XX:+UseSerialGC -XX:+PrintGCDetails -verbose:gc
    public static void main(String[] args) {
        
    }
}
```

3.运行程序，我们没有创建任何的对象，先看看堆中的信息。

可以看到：堆内存的大小20MB，以及使用情况；新生代、老年代、元空间的信息，以及新生代里面的伊甸园、From、To的使用情况。

虽然我们没有创建对象，但是由于系统需要加载一些其他的对象，所以伊甸园被占用了一些空间。

![](jvm学习笔记.assets/屏幕截图 2026-05-14 221527-1778768866586-26.png)



4.现在，我们创建一个字节数组，大小为7MB。由于伊甸园的最大大小为8MB，而且已经使用了35%，所以不够分配这7MB的数组，肯定会进行一次 Minor GC。

```java
public class Demo2_1 {
    private static final int _512KB = 512 * 1024;
    private static final int _1MB = 1024 * 1024;
    private static final int _6MB = 6 * 1024 * 1024;
    private static final int _7MB = 7 * 1024 * 1024;
    private static final int _8MB = 8 * 1024 * 1024;

    // -Xms20M -Xmx20M -Xmn10M -XX:+UseSerialGC -XX:+PrintGCDetails -verbose:gc
    public static void main(String[] args) {
        List<byte[]> list = new ArrayList<>();
        list.add(new byte[_7MB]);
    }
}
```

5.可以看到，发生了一次 Minor GC，新生代前后内存的占用情况。伊甸园使用了90%，可见创建的数组确实是进入到了伊甸园中。

![](jvm学习笔记.assets/屏幕截图 2026-05-14 224739.png)



6.再放入512k的数组。前面我们知道，放入7MB的数组，伊甸园的差不多还剩下1MB左右的内存，所以肯定能容纳下这个512k大小的数组。就只发生了一次 Minor GC。

![](jvm学习笔记.assets/屏幕截图 2026-05-14 225855.png)



7.如果再放入一个512k大小的数组，伊甸园的内存肯定就不够了，所以肯定会触发第二次 Minor GC。

8.可以看到，确实触发了第二次的 Minor GC，伊甸园的占用也变小了。而且老年代的占用也变高了，主要是因为，那个7MB的数组占用比较大，进行垃圾回收时，To 区域的1MB的内存大小根本装不下它，就导致内存还是不够分配，所以直接晋升到了老年代，而没有等达到晋升阈值在晋升。

![](jvm学习笔记.assets/屏幕截图 2026-05-14 230700.png)









### 案例2：大对象OOM

1.在案例一的基础上，我们直接创建一个8MB的大数组，由于伊甸园的8MB的内存大小已经不够分配给这个大数组了，如果我么依然创建，看看会发生什么？

```java
public class Demo2_1 {
    private static final int _512KB = 512 * 1024;
    private static final int _1MB = 1024 * 1024;
    private static final int _6MB = 6 * 1024 * 1024;
    private static final int _7MB = 7 * 1024 * 1024;
    private static final int _8MB = 8 * 1024 * 1024;

    // -Xms20M -Xmx20M -Xmn10M -XX:+UseSerialGC -XX:+PrintGCDetails -verbose:gc
    public static void main(String[] args) {
        List<byte[]> list = new ArrayList<>();
        list.add(new byte[_8MB]);
    }
}
```

2.运行程序，可以看到，并没有发生任何的垃圾回收，但是老年代上来直接被占用了80%，也就是8MB，而伊甸园却只有35%，仿佛我们新新创建的数组压根就没进入伊甸园中，这是为什么呢？

3.原因在于，这个8MB的数组已经超过了伊甸园的总容量，即使执行垃圾回收，From 和 To 也都放不下它，JVM 计算认为新生代已经无法容纳该对象了，他会看看老年代的容量够不够，如果满足分配要求，那就干最**直接将该对象晋升到老年代**，存储到老年代中，并且**不会触发垃圾回收**。

由于我们的老年代的大小为10MB，嫩巩固容纳的下这个数组，所以这个数组在创建的时候就直接晋升为老年代了。

![](jvm学习笔记.assets/屏幕截图 2026-05-14 232818-1778772595398-32.png)

**4.如果我们再创建一次，又会发生什么呢？**

毫无疑问，抛出 OOM，因为新生代和老年代都容纳不下他了。

但是在抛出 OOM 之前，会进行一次**自救**操作，先进性一次 Minor GC，如果发现不行，再进行一次 Full GC，但是由于我们的数组一直被引用着，也就无法被回收，导致内存不够，最终抛出 OOM。

![](jvm学习笔记.assets/屏幕截图 2026-05-14 234218.png)









## 7.垃圾回收器

垃圾回收器负责执行回收垃圾的操作，垃圾回收器可以分为以下几种：

1.**串行**垃圾回收器

- **单线程**执行回收操作
- 适用于**堆内存较小**，**单核心** CPU 数的电脑



2.**吞吐量优先**垃圾回收器

- 多线程
- 堆内存较大、多核 CPU
- 让总的暂停时间 Stop The World 短



3.**响应时间优先**垃圾回收器

- 多线程
- 堆内存较大、多核 CPU
- 让单次的暂停时间 Stop The World 短









### 串行 Serial

1.**串行**垃圾回收器使用**单线程**执行垃圾回收操作，执行效率比较高。但是，因为使用的是单线程模式，无法使用多核处理器的优势，所以此收集器适合单核心处理器。

2.通过`-XX:+UseSerialGC` VM指令，启用串行垃圾回收器。

3.串行垃圾回收器由两部分组成，分别是：`Serial` + `SerialOld` 

- `Serial `负责回收**新生代**，触发 Moinor GC 时，采用**标记-复制**算法
- `SerialOld`负责回收**老年代**，触发 Full GC 时，采用**标记-整理**算法

4.回收流程：

假设有多个线程正在运行，内存区域不足，触发了 GC，所有的线程先到达一个安全点（比如刚进行方法调用，或者循环跳转等），之后同时阻塞，**由一个单线程执行 GC**，GC 完成后所有线程恢复运行。

**注意**：这个单线程并不是新创建的，而是 JVM 在启动时就已经预先创建好的一批专门用于执行 GC 的线程，只不过用不到时处于休眠状态。

**安全点**：让其他线程都在这个点停下来，以免垃圾回收时移动对象地址，使得其他线程找不到被移动的对象。

![](jvm学习笔记.assets/提取图片文字 (2).png)









### 吞吐量优先 Parallel

1.**Paralle**，**吞吐量优先垃圾回收器**使用多线程**并行**执行回收操作，目的是最大化减小总的 STW 暂停时间。

2.JDK 8 及之前版本，JVM 默认采用吞吐量优先垃圾回收器。

3.相关指令：

Parallel 回收器是**分代收集**的，新生代和老年代各有一套回收器：

`-XX:+UseParallelGC`：**Parallel Scavenge**，用于**新生代并行**回收的垃圾器，采用**标记-复制**算法。

`-XX:+UseParallelOldGC`：**Parallel Old**，用于**老年代并行**回收的垃圾器，采用**标记-整理**算法。

`-XX:ParallelGCThreads`：指定垃圾回收**线程数**，默认采用 CPU 核心数。

`-XX:+UseAdaptiveSizePolicy`：**自适应调优开关**，让 JVM 自动调整**新生代大小**、**Eden/Survivor 比例**、**晋升年龄等参数**。

`-XX:GCTimeRatio=ratio`：用来调整吞吐量，即垃圾回收时间与程序运行时间的占比。ratio 默认为 99。吞吐量越高，代表**GC总时间越短**，程序运行时间越长，但**单次暂停时间可能较长**。

- 吞吐量计算公式：吞吐量 = GCTimeRatio / (GCTimeRatio + 1)

- 比如：ratio 默认采用 99，吞吐量 = 99 / (99 + 1`) = 99%，那暂停时间就是 1%。
- 假设程序运行时间为100min，那垃圾回收时间 = 100 * 1% = 1min。如果达不到，会通过动态的调整堆的大小，一般是增大堆内存，降低 GC 的次数，从而减少总的垃圾回收时间，提高吞吐量。

`-XX:MaxGCPauseMillis=ms`：指定 GC **最大暂停时间**，默认 200ms。



4.parallel 并行，指的是，多个垃圾回收器可以并行的运行，占用不同的 CPU 核心。但是在此期间，所有用户线程全部暂停，只有垃圾回收线程在运行。

5.需要注意的是：`MaxGCPauseMillis` 和 `GCTimeRatio` 是**互斥目标**。

- 若降低 MaxGCPauseMillis，调整方向是**缩小堆内存**，能存的对象就变少了，致使能存的垃圾对象也变少了，使 GC 更快完成，暂停时间更短。但清理的频率也同样变高了，使得总的清理时间变长了。

- 若**提高吞吐量**，调整方向是增大堆内存，这样能存的对象就多了，自然而然就不不需要频繁的清理，使 GC 次数更少，总 GC 时间更短，**提高吞吐量**。但同样垃圾对象存的也多了，虽然清理的频率变少，但是单次清理花的时间却变多了。

- 若同时设置，JVM 会优先尽量满足暂停时间，可能导致吞吐量目标无法达成。

  

6.**回收流程：**

假设有多个线程正在运行，内存区域不足，触发了 GC，所有的线程先到达一个安全点，之后同时阻塞，并由多个线程并行执行回收操作，GC 完成后所有线程恢复运行。

![](jvm学习笔记.assets/提取图片文字-1778945252760-4.png)











### 响应时间优先

**响应时间优先垃圾回收器**是一类以**最小化 GC 停顿时间**为设计目标的垃圾回收器，追求让应用在 GC 时依然保持流畅响应。

它具体有多个实现，随着 JDK 版本的不同，实现方式也有所不同。











#### CMS

1**.CMS** 垃圾回收器是**响应时间优先垃圾回收器**的一种实现，是一款使用**多线程并发**执行**老年代**垃圾回收操作的垃圾器，追求让**单次 GC 的 STW** 停顿时间尽可能的短，适合**交互式应用**。它是早期 JDK 1.4 - JDK 8 的代表。

2.**特点**：

- **并发**执行回收操作：
  - 在吞吐量优先回收器中，采用**并行**回收，回收期间所有的用户线程都会阻塞。
  
  - 但响应时间优先回收器，采用**并发**回收，所谓并发，指的是用户线程在**大部分的 GC** 期间都不会阻塞，能够与回收线程并发运行。
  
    

3.**相关指令：**

`-XX:+UseConcMarkSweepGC`：**UseConcMarkSweepGC（CMS）**用于**老年代并发回收**的垃圾器，采用**标记-清除**算法。

`-XX:+UseParNewGC`：**UseParNewGC** 用于**新生代并行回收**的垃圾器，注意是并行！采用**标记-复制**算法。

`-XX:ParallelGCThreads=n`：并行 GC 线程数，默认值是CPU核心数。

`-XX:ConcGCThreads=threads`：并发 GC 线程数，默认值是 **ParallelGCThreads** 的 1/4。

`-XX:CMSInitiatingOccupancyFraction=percent`：这个参数用于设置 **CMS 垃圾回收器的触发时机**，即：**老年代内存占用达到多少百分比时，开始执行 CMS 并发回收**。早期默认`65`，JDK 8 默认 92，即只要老年代内存占用率达到 65％ 的时候就要开始清理，留下35％的空间给新产生的浮动垃圾。

`-XX:+CMSScavengeBeforeRemark`：在重新标记阶段，有可能新生代的对象会引用老年代中的对象，重新标记时需要扫描整个堆中对象，做可达性分析，只要新生代的引用存在，不管有没有必要，都会通过新生代引用找到老年代，但这其实对性能影响有些大。因为新生代对象很多，且很多要作为垃圾被回收。可达性分析又会通过新生代引用去找老年代，但是就算找到了老年代，这些新生代还是要被回收，也就是说，本来没有必要查找老年代。所以在重新标记之前，进行一次 Minor GC，把新生代先回收了，就不会存在新生代引用老年代，然后去查找老年代了。



4.注意：当 CMS 执行并发回收操作存在失败的情况，如：对象晋升速度 > CMS 回收速度、或内存碎片严重导致无法分配大对象。若失败，会降级使用**串行垃圾回收器`SerialOld`**，导致 STW 直线上升，这也是 CMS 存在的一个最大问题。



5.**CMS 老年代回收流程**：

​	假设有多个线程正在运行，当**老年代内存不足**时，注意是老年代，触发了 GC，所有的用户线程先到达安全点，之后同时阻塞，CMS 开始进行回收操作，后续分为以下几个阶段。

（1）**阶段一：初始标记**

- 初始标记阶段开始，所有的用户线程会先被阻塞 (STW)，但是阻塞时间极短，线程阻塞期间，会扫描堆中所有的 **GC Roots 对象**，并标记 GC Roots **直接可达**的对象。
- 比如：对象A、对象B、对象C、对象D、对象E，存活：A、C、E，但直接可达的只有 A、C，只会对 A、C 标记。

（2）**阶段二：并发标记**

- 初始标记完成后，所有的**用户线程恢复运行**，与回收线程并发运行。回收线程此次会遍历所有对象，将 GC Roots **间接引用的对象**也做标记，从而找到所有的存活对象。
- 但由于用户线程与回收线程是**并发执行**的，可能导致在标记期间，部分线程修改了对对象的引用，这时就需要进行修正。

（3）**阶段三：重新标记**

- 重新标记阶段，用户线程**再次被阻塞 (STW)**，回收线程扫描并发期间被修改的对象，补充标记遗漏的对象。

（4）**阶段四：并发清除**

- 标记完成后，用户线程恢复运行，与回收线程并发执行，回收线程回收未标记的对象，并将空闲内存块加入空闲队列中。

所以 CMS 只会在初始标记、重新标记阶段产生 STW。

![](jvm学习笔记.assets/提取图片文字 (1).png)









## 8.G1垃圾回收器

1.**G1，全称：Garbage First** ，是**响应时间优先垃圾回收器**的一种实现，是一款使用**多线程并发**执行**整堆回收**（不分代物理隔离，使用 Region）的垃圾回收器，追求**可预测的停顿时间**，适合**大堆内存（4GB+）的交互式应用**。它是 JDK 9+ 的**默认**垃圾回收器。

2.特点：

与传统回收器（如ParNew+CMS）将内存划分为连续的新生代、老年代不同，G1采用分区（Region） 模型，彻底改变了内存管理方式：

- 综合了`parallel`和`CMS`的优点，同时注重高吞吐量和低延迟，默认的暂停目标时间是200ms。

- 采用 **Region 化管理**，将堆内存划分为多个大小相等的 Region（1~32MB），每个 Region 可以是 Eden、Survivor、Old 或 Humongous（大对象）。

- 整体使用**标记-整理**算法，避免内存碎片。回收时 Region 之间用**标记-复制**算法。

  

2.相关 VM 指令：
`-XX:+UseG1GC`：启用 G1 垃圾回收器，JDK 9+ 默认，JDK 8 需显式。

`-XX:G1HeapRegionSize=16m` ：指定 Region 大小（1-32MB），默认自动 16MB。

`XX:MaxGCPauseMillis=200`  ：指定目标停顿时间（毫秒），默认 200ms。



### G1 垃圾回收阶段

**G1 的回收阶段分为：**

- **Young Collection：仅回收新生代**
- **Young Collection + Concurrent Mark：并发标记**
- **Mixed Collection：混合回收，回收新生代 + 部分老年代**。

![](jvm学习笔记.assets/图片变清晰.png)







### Young Collection

**Young Collection** 是 G1 垃圾回收器中的**新生代回收**，当 Eden Region 被填满时触发。

1.G1 将堆内存划分为多个 Region，每个 Region 都可以作为  Eden、Survivor、Old 或 Humongous（大对象）。G1 启动时会划定一批 Region 作为 Eden，划出少量 Region 作为 Survivor，剩余 Region 全部作为 Old。

2.新创建的对象就会被分配到伊甸园 Eden 中。

![](jvm学习笔记.assets/图片变清晰-1779006662785-5.png)

3.但随着对象的创建，Eden 区域的总空间逐渐被占满，就会触发一次新生代的垃圾回收，回收时**产生 STW**，暂停所有的用户线程。

4.回收时，扫描所有 GC Roots，标记所有的存活对象，采用**标记-复制算法**将存活对象复制到**新的 Survivor Region** 区域，存活对象的分代年龄+1，并释放（逻辑释放）原来的 Eden Region，等待被再次分配。G1 中 Survivor Region 的数量是**动态变化**的，不一定只有 1 个。当存活对象较多时，G1 会分配**多个 Survivor Region** 来容纳。

![](jvm学习笔记.assets/图片变清晰 (1).png)

5.随着对象的分配，当 Eden 区域再次要被占满时，就又触发一次垃圾回收，这次会将 Eden Region 与 Survivor Region 中的存活对象，一起复制到一个新的 Survivor Region 中，与之前也是一样，分代年龄+1，并释放原 Eden 与 Survivor 。

6.对于那些**分代年龄达到最大晋升年龄**的存活对象则会被晋升到**Old Region**。

![](jvm学习笔记.assets/图片变清晰 (2).png)











### Young Collection + CM

1.我们知道，当 Eden Region 内存空间被占满时，会触发 Young GC，但这是一次普通的 Young GC，会找到所有的存活对象，并进行回收，全程处于 STW。

2.而当**新生代+老年代**的占用比例达到一个阈值时（默认为堆内存的45%），下一次的 Young GC，则会触发**带有并发标记的 Young GC（Young Collection + Concurrent Mark）。**

`-XX:InitiatingHeapOccupancyPercent=45`：指定堆占用率，默认为 45%，堆占用率达到 **45%** 时，触发并发标记。



3.**带有并发标记的 Young GC 的执行流程：**

（1）**阶段一：初始标记** + **Young GC**

先暂停所有用户线程，扫描 GC Roots，标记 Eden+Survivor 中 GCRoots **直接可达**的对象。

**初始标记**完成后进行一次普通的 Young GC，将 Eden Region 与 Survivor Region 中的非存活对象进行回收，复制存活对象，晋升年龄+1，满足晋升条件就晋升，并清空原 Region，整个过程**产生 STW**。



（2）**阶段 2：并发标记（Young GC 结束后）**

在进行 Young GC 后，会进行并发标记。标记时用户线程与回收线程并发运行，**不会产生 STW**。回收线程从**初始标记的存活对象出发**，找到并标记**所有存活对象**。包括新生代+老年代的所有存活对象。并发标记阶段**只标记，不回收任何对象**。真正的老年代回收在后续的 **Mixed GC**（筛选回收）阶段进行。

该阶段完成后，Eden 、Survivor 、Old 区域所有的存活对象都被标记出来。

![](jvm学习笔记.assets/屏幕截图 2026-05-17 175817.png)









### Mixed Collection

1.当并发标记完成后，会再次进行一次**最终标记**，最终标记阶段，用户线程**再次被阻塞 (STW)**，回收线程扫描并发期间**用户线程修改对象引用导致的变化**，补充标记遗漏的对象，保证标记完整性，为 Mixed Collection 的筛选回收提供准确的标记信息。

2.当完成最终标记之后，G1 就要执行最重要的**混合回收 Mixed Collection** 了。

3.Mixed Collection **同时回收新生代和部分老年代**，**优先选择回收价值最高的 Old Region 进行回收**，回收时采用**标记-复制**算法。

4.**回收流程**：

（1）对于**所有的**新生代区域：Eden、Survivor ，采用**标记-复制**算法进行回收。

（2）但对于老年代，只回收**一部分回收价值最高**的老年代区域，注意，只是一部分，并非所有！

- 回收之前，会计算并统计每个 Old Region 的**回收价值**，回收价值取决于该 Region 中的垃圾数量、预估的回收耗时。

- 回收价值 = 垃圾占比 / 预估回收耗时 ，垃圾占比 = 非存活对象大小 / Region大小  。

- 并按照**回收价值**对每个 Region 从高到底进行排序，简单来说，就是尽可能选出那些垃圾多，回收耗时短的区域。

- 排好序之后，就会从高到低的选择头部的一部分进行回收操作。选择多少区域，取决于回收这些区域的总耗时，总耗时需要控制在最大目标停顿时间`MaxGCPauseMillis`之内。比如说：

  ```
  最大目标停顿时间：200ms
  │  Region 1 (30ms)  ✅ 选  30ms                                   
  │  Region 2 (35ms)  ✅ 选  65ms  
  │  Region 3 (40ms)  ✅ 选  105ms                                   
  │  Region 4 (45ms)  ✅ 选  150ms                                   
  │  Region 5 (50ms)  ✅ 选  ← 累计 200ms，刚好                   
  │  Region 6 (55ms)  ❌ 不选，255ms会超时                       
  │  Region 7 (60ms)  ❌ 不选         
  ```

- 确定好回收的 Region 之后，采用**标记-复制**算法，同时**也会产生 STW**，将选中的 Old Region 中的存活对象复制到其他 Region ，清空并释放原 Region。

- 所以**最终标记、拷贝存活都会产生 STW。**

![](jvm学习笔记.assets/屏幕截图 2026-05-17 210617.png)

5.这也就是为什么叫 Garbage First，因为总是优先回收**垃圾最多**（回收价值最高）的 Region。











### Full GC

1.对于 SerialGC 和 ParallelGC。

SerialGC

- 新生代内存不足发生的垃圾收集 - minor gc
- 老年代内存不足发生的垃圾收集 - full gc

ParallelGC

- 新生代内存不足发生的垃圾收集 - minor gc
- 老年代内存不足发生的垃圾收集 - full gc



2.但对于 CMS 和 G1 有所不同。

CMS

- 新生代内存不足发生的垃圾收集 - minor gc
- 老年代内存不足
  - CMS GC 回收速度 > 对象晋升速度，还是并发收集。
  - CMS GC 回收速度 < 对象晋升速度，发生 Full GC。

G1

- 新生代内存不足发生的垃圾收集 - minor gc

- 老年代内存不足

  - Mixed Collection 回收速度 > 对象分配速度，发生的是 **Mixed Collection**，并不是 Full GC，STW 也更短。

  - Mixed Collection 回收速度 < 对象分配速度，并发收集失败，会降级为串行收集，才会发生 Full GC，产生长时间的 STW。

    

2.完整对比表

| GC 回收器    | 新生代不足          | 老年代不足（正常）               | 老年代不足（异常/降级）        |
| :----------- | :------------------ | :------------------------------- | :----------------------------- |
| **Serial**   | Minor GC            | **Full GC**                      | -                              |
| **Parallel** | Minor GC            | **Full GC**                      | -                              |
| **CMS**      | Minor GC (ParNew)   | **CMS GC**（并发）               | **Full GC**（降级 Serial Old） |
| **G1**       | Minor GC (Young GC) | **Mixed Collection**（STW 可控） | **Full GC**（降级 Serial Old） |

















### Young GC 跨代引用

1.**跨代引用**指的是**老年代的对象引用了新生代的对象**，或**新生代的对象引用了老年代的对象**，导致同一个引用跨越了两个代区。

![](jvm学习笔记.assets/不同GC的垃圾收集情况.png)

2.而跨代引用会带来一个**问题**：在 Minor GC 时无法准确判断**"仅被跨代引用的新生代对象"是否是存活**。

来看看为什么：

（1）假设现在有这样一个场景，新生代中有部分存活对象，这些对象可以是被 GC Root1 直接或间接引用的（如 A、D对象），也可以是被老年代中的存活对象直接或间接引用（如 B 对象），这些对象本质上都是在 GC Roots 可达链上，都是存活对象，需要先确定这一点。

![](jvm学习笔记.assets/不同GC的垃圾收集情况-1779113904599-3-1779186922554-1.png)

（2）现在触发了一次仅局限于新生代的垃圾回收 **Minor GC**，**先找到 GC Roots，然后从这些根出发，扫描对象**，而 MInor GC 的特点是**仅扫描新生代的对象**，也就是说他只会扫描 A、C、D，右边的老年代对它完全不可见。

（3）正常情况，通过 GC Root1 我们找到了它直接引用的对象A，并顺着找到了间接引用的D，可以确定他俩都是存活对象。

（4）但问题就出现在，我 MInor GC 只会扫描新生代，而老年代中有哪些存活对象对于 MInor GC 来说都是未知的，它压根不会去扫描老年代的对象，看看有哪些是存活对象，即使对象B处于 GC Root2 的可达链上，是一个存活对象，我 MInor GC 也不知道。

（5）而对象C又只被对象B跨代引用，新生代中没有任何对象引用它，这就导致，在 Minor GC 的视角里，对象C确确实实是被B引用着的，但是B是否存活？不知道。就导致对象C也无法确定是否存活。

（6）所以，跨代引用**制造了一个“信息黑洞”**，导致 Minor GC 能看到“有老年代对象在引用某个年轻代对象”这个事实，但**看不到“这个老年代对象本身是否还存活”这个关键信息**，从而**无法确定该年轻代对象是否存活。**

![](jvm学习笔记.assets/不同GC的垃圾收集情况-1779115750985-5.png)

（7）那肯定需要规避这种问题，得想办法知道，跨代引用的这个老年代对象到底是否存活？

（8）**朴素的做法**：每次 Minor GC 时扫描整个老年代，顺着每个老年代对象的引用链向下找，找出所有指向年轻代的跨代引用。但老年代通常比年轻代大得多，差不多占堆的 2/3，扫描整个老年代会带来巨大的性能开销，使 Minor GC 无法做到“快速”，违背分代设计的初衷。

（9）因此，需要一种机制，**只记录那些可能包含跨代引用的老年代区域**，在 Minor GC 时只需扫描这些区域，而不必扫描整个老年代。

（10）典型实现：**卡表**











### Card Table 卡表

1.为了解决 MInor GC 的跨代引用的问题，引入了卡表，**卡表（Card Table）是“记忆集”的一种常见实现**。

2.**记忆集（Remembered Set）**：是一种数据结构，用于记录从非收集区域（如老年代）指向收集区域（如年轻代）的跨代引用。

- 引用源头，老年代中哪个对象、哪个区域发出了引用
- 引用目标，年轻代中被引用的对象
- 记录**跨代引用关系**，源头 → 目标

3.记忆集非常重要，没有记忆集的情况下，Minor GC 只能通过扫描整个老年代，找到那些跨代引用，判断跨代引用中的老年代对象是否存活，从而判定新生代的生死，性能差，违背了 Minor GC 的设计初衷。

4.有记忆集，Minor GC 通过记忆集快速找到这些跨代引用，它只扫描记忆集记录的区域，就能找到所有的跨代引用，无需扫描整个老年代。



5.**卡表**：

卡表是记忆集的一种“实现”，JVM 用卡表这个具体方案来实现记忆集的功能，但他实际上并没有真正的记录每一个跨代引用。往下看就知道了。

- **卡表原理：**

（1）将**老年代**的内存区再次**进行细分**，划分为一个个空间大小相同的区域，每个区域称为**卡页**，每个卡页大小为 **512B**，并且用一个**卡表（字节数组）**，每个元素对应一个卡页，来标记每个卡页是否为“**脏**”卡。

```java
┌─────────────────────────────────────────────────────────────┐
│                         老年代                               |
├──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┤
│卡页0 │卡页1 │卡页2 │卡页3 │卡页4 │卡页5 │卡页6 │卡页7 │  (每个卡页 512B)
└──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┘
   │      │      │      │      │      │      │      │
   ▼      ▼      ▼      ▼      ▼      ▼      ▼      ▼
┌─────────────────────────────────────────────────────────────┐
│                      卡表 (byte[])                           |
├──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┤
│  0   │  1   │  0   │  0   │  1   │  0   │  0   │  0   │
└──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┘
 干净    脏    干净    干净    脏    干净    干净    干净
```

![](jvm学习笔记.assets/屏幕截图 2026-05-18 153401.png)

（2）所谓赃卡指的是，若某个**卡页**内部存在某些**老年代对象跨代引用了新生代中的对象**，那它就是赃卡，并通过卡表，将它所在的**卡页**，标记为**赃卡**。

**注意**：卡表实际上**并没有真正"记录"哪些对象存在跨代引用**，而是用一种模糊的方式，**标记"这个区域有嫌疑"**。它牺牲了精确性，换来了极低的记录开销和可接受的扫描代价，因为将来 MInor GC 的时候，只需要扫描赃卡区域就行了，不需要扫描整个老年代。

![](jvm学习笔记.assets/屏幕截图 2026-05-19 211934.png)

（3）标记流程：**写屏障**

每当老年代对象的引用被修改，指向了一个年轻代对象时。写屏障会立刻计算出这个老年代对象所在的卡页索引，并将卡表中对应的位置标记为 `1`（脏）。它只负责“划区域标记”，绝不记录具体的对象地址。

（4）执行 Minor GC 时，会遍历卡表（字节数组），找出所有值为 `1` 的脏卡页。进入这些被标记的脏卡页内部，遍历其中的**每一个对象**，找出那些真正持有跨代引用的老年代对象。将这些找到的对象，作为临时的 GC Roots，用于标记年轻代中的存活对象。GC 完成后，可以选择性地将脏标记清理为 `0`，为下一次 GC 做准备。









### Remark 重新标记

1.前面在分析 G1 和 CMS 垃圾器的时候，都提到了他们回收时都有一个**重新标记**阶段，接下来详细分析一下。

2.先来理解下图，图中黑色方块代表已经处理完成的对象，其还被直接或间接引用着，表示结束时会被保留的存活对象。灰色是正在处理的，处理完成后也会变为黑色，最终存活。白色1、2是还未处理的，由于1还被引用着，最终处理完也会变为黑色。而2没有被引用，到结束还是白色。最终便可以根据他们的颜色，是黑还是白，选择是否回收该对象。这也叫做“**三色标记法**”。

![](jvm学习笔记.assets/屏幕截图 2026-05-19 220950-1779200232803-6.png)



3.先来看看**并发标记**阶段

（1）初始时，B正在处理，C还未处理。

![](jvm学习笔记.assets/屏幕截图 2026-05-19 222205.png)

（2）现在B处理完了，被标记为黑色，该去处理C了。

![](jvm学习笔记.assets/屏幕截图 2026-05-19 222236.png)

（3）但由于是并发标记阶段，用户线程不会受到阻塞，就在快要处理C之前，用户线程断开了B对C的引用，结果就是C被标记为白色。

![](jvm学习笔记.assets/屏幕截图 2026-05-19 222723.png)

等并发标记结束后，由于C还是白色，就会作为垃圾被回收掉。但这只是理想情况。

（4）还没等并发标记阶段结束，又有用户线程修改了对C的引用，让A引用了C。

这时候就出问题了，因为C之前已经被处理过了，认为已经是白色了，而A又是黑色，将来不会被回收，所以整个并发标记结束后，C就被落下了，明明C还被A引用着，但它是白色，这也叫做“漏标”，发生了严重的事故。

![](jvm学习笔记.assets/屏幕截图 2026-05-19 223745.png)



4.这个时候，**Remark 重新标记**阶段就派上用场了，他能解决**漏标**问题。

（1）在并发标记阶段，当对象的引用发生了变化时，JVM 就会为其加入一个**写屏障**。

写屏障：是一种**内存保护机制**，用于在程序修改对象的引用关系时，保证垃圾回收器能够及时捕捉到这些变化。它通过**在每次引用更新时插入一段额外的代码逻辑**，确保在并发标记垃圾回收的过程中，垃圾回收器不会漏掉任何重要的引用。

比如：刚才提到的A引用了C，那就会为其加入一个写屏障，插入一段额外的代码。

![](jvm学习笔记.assets/屏幕截图 2026-05-19 231028.png)

（2）将C加入到一个队列当中，并将其标记为灰色，代表正在处理。

![](jvm学习笔记.assets/屏幕截图 2026-05-19 231211.png)

（3）当整个并发标记阶段结束之后，进入重新标记阶段，产生 STW，暂停所有的的用户线程，重新标记的线程就会取出队列中的对象，再次进行检查，如果发现他是灰色的，就需要对他做进一步的处理，发现C还被强引用着，就将他标记为黑色。这样，C最终不会被落下当作垃圾了。

![](jvm学习笔记.assets/屏幕截图 2026-05-19 231906.png)













### JDK 8u20 字符串去重

1.在 JDK 8 及之前，String 字符串的真实内容都是保存在其内部的 **char[] 数组中**（或 JDK 9+ 的 `byte[]`），当我们通过 new 创建了两个字符串的时候，其内容保存在两个不同的char[] 数组中。如下：

```java
// 应用中常见场景：大量重复字符串
String s1 = new String("abc");  // char1['a','b','c']
String s2 = new String("abc");  // char2['a','b','c']
```

2.因为是 new 出来的两个字符串对象，所以其引用也就**无法进入字符串常量池**中，享受串池的共享机制。

3.那如果创建大量这种相同字符内容的字符串对象，还是相当浪费内存的。

4.当然可以使用 **intern** 方法，将其引用加入字符串常量池，达到复用的效果，这是一种方案。

5.其实还有一种隐藏的方案，我们接触的很少，但他确实存在，而且是 G1 回收器自动帮我们做的，那就是**字符串去重**的功能。



6.**去重的工作流程**：

（1）将所有新分配的字符串对象放入一个队列当中。

（2）当发生垃圾回收时，如 Young GC 或 混合GC 时，G1就会并发的检查，该队列当中**是否存在字符内容重复的对象**。
（3）如果重复：

- 如果发现两个 String 的 c**har 数组内容完全相同**，如 char1，char2。

- **让其中一个 String 指向另一个 String 的 char 数组**，如：s1 指向 char2，，这样虽然还是两个不同的对象，但内部的数组确是同一个，达到共享的效果。

- 原来的 char 数组变得不可达，被后续 GC 回收。

  

7.注意：与 **intern** 不同的是，

- intern 去重的字符串对象，让两个引用共享同一个对象。
- 而字符串去重关注的是对象内部的 char[] 数组，去重的是数组。

6.可以通过 `-XX:+UseStringDeduplication` VM 指令打开字符串去重的功能，默认是打开的。









### JDK 8u40 并发标记类卸载

1.在之前的版本当中，只要类被加载，就**无法卸载**了。

2.但有些类实际上在加载之后，使用一段时间就不再使用了，但是由于无法被卸载，就会一直占用内存。

3.从 8u40 版本之后，G1 回收期在垃圾回收的并发标记阶段后，就能知道那些类不在再被使用了，并将其回收掉。而卸载的条件也是比较苛刻的：

- 首先，这个类的所有实列都已经被回收掉。
- 其次，这个类所在的类加载器中的所有类都不再使用了。
- 就卸载其加载的所有类。

4.`-XX:+ClassUnloadingWithConcurrentMark `默认启用。









### JDK 8u60 回收巨型对象

1.当一个对象的**大小大于 Region 的一半**的时候，称之为**巨型对象**。巨型对象在分配时是直接分配在老年代的。

2.巨型对象的回收方式与普通的对象有所区别，G1 **不会对巨型对象进行拷贝复制**，因为它太大了。

3.回收时巨型对象会被**优先考虑**，因为回收一个巨型对象 Region 的**成本极低**（无需复制），但能**立即释放连续的大块内存**。

4.G1 会跟踪老年代所有的 incoming 引用，即老年代对象对其他对象的引用，当巨型对象被老年代对象的 incoming 引用为0时，就可以被新生代的 Young GC 垃圾回收被处理，虽然他在老年代，却可以被 Young GC 回收。

![](jvm学习笔记.assets/屏幕截图 2026-05-20 205741.png)









### JDK 9 并发标记起始时间的调整

1.在 G1 中，当**垃圾回收的速度 < 对象分配的速度**，会发生**并发回收失败**的情况，退化为串行回收，进而采用 **Full GC** 回收垃圾。而 Full GC的回收成本是极高的，会产生长时间的 STW。

2.为了避免这种情况，我们应该让回收器**尽早地**触发并发回收，而不是等到整个堆都占满了，再进行回收，因为这样很可能造成，回收的速度赶不上分配的速度，因为都占满了，肯定需要回收很多垃圾。



3.为了让他尽早的触发回收，就需要调整触发阈值。

JDK 9 之前需要使用 `-XX:InitiatingHeapOccupancyPercent=45`：指定堆占用率，默认为 45%，堆占用率达到 **45%** 时，触发并发标记。

JDK 9 可以动态调整：

- `-XX:InitiatingHeapOccupancyPercent` 用来设置初始值。
- 后续会进行数据采样并动态调整。
- 总会添加一个安全的空档空间。









# 五.GC 垃圾回收调优

**预备知识**

- 掌握 GC 相关的 VM 参数，会基本的空间调整。
- 掌握相关工具。
- 明白一点：调优跟应用、环境有关，没有放之四海而皆准的法则。



## 1.调优领域

1.GC 调优是 JVM 调优中最核心、最重要的部分，除了关注 GC 相关，还需关注:

- 内存

- 锁竞争

- CPU 占用

- io

  

## 2.确定目标

根据项目类型的不同，选择合适的回收器：

- 【低延迟】：如 web 应用，选择 CMS、G1、ZGC。
- 【高吞吐量】：如大数据分析，选择 Paralle。



## 3.最快的 GC 是不发生 GC

- 查看 Full GC 前后的内存占用，需要考虑以下几个问题：

  数据是不是太多？

  - 例如，从数据库中直接查询100万条数据，并一股脑加载到内存中，毫无疑问，数据量很庞大。

    

  数据是不是太臃肿？

  - 对象图

    查一个数据，所有字段都查出来，不考虑用到哪个查哪个。

  - 对象大小

    Integer(24B），int (4B），对于某些数据，是否考瘦身？

    

  是否内存泄露？

  - static final hashMap = ...，引用了一堆对象，外部不使用了，但是引用一直在，得不到释放。
  - 非敏感数据，考虑：软、若引用？
  - 第三方缓存：Redis 缓存数据，直接把数据移出堆内存。









## 4.新生代调优

1.在进行内存调优之前，需要先考虑代码本身是否写的有问题，如果没问题，调优才有意义。

2.一般进行内存调优，都先从**新生代调优**入手。



3.先来看看**新生代的特点**：

（1）所有 new 出来的对象都会在伊甸园中分配一块内存，这个分配速度其实**非常快**。

- 这得益于，每个线程都会在**伊甸园**中分配**一块属于自己的私有的缓冲区 TLAB**（全称 thread-local allocation buffer）。

- 当 new 创建对象分配内存的时候，会先检查它私有缓冲区 TLAB 中是否有可用内存，如果有，就在自己的 TLAB 中分配内存。

- 之所以这样做，是因为对象分配其实是有线程安全问题的，由于堆内存是共享区域，多个线程都可以共享访问堆内存，如果多个线程使用同一个伊甸园区分配对象，就会造成线程安全问题。

- 为了解决并发安全问题，JVM 给每个线程分配一个私有的 TLAB，每个线程只在自己的 TLAB 中分配对象。

  

（2）新生代中，**死亡对象的回收代价 **≈ 0。

- 对于新生代中的存活对象，回收代价是会采用**标记-复制**算法，进行保留。

- 而死亡对象，无需额外操作，直接被释放掉了，所以回收代价极小。

  

（3）大部分新生代对象都是**即用即死**。

（4）**MInor GC** 的时间（通常几ms~几十ms）**远远低于 Full GC**（百ms~几s）。



4.**新生代的内存越大越好吗？**

- 如果新生代的内存太小，那能存储的对象就越少，会导致频繁的 MInor GC，虽说 MInor GC 的回收效率高，但频繁触发会导致频繁的 STW。
- 如果新生代的内存太大，就会导致老年代的占比太小，从而更容易触发老年代的 Full GC，而 Full GC 的回收代价是很高的，一次 Full GC 产生的 STW 可是很长的。

官方建议新生代的占比应控制在整个堆内存的25%~50%之间。

![](jvm学习笔记.assets/屏幕截图 2026-05-21 145243.png)



5.虽说理论上太小或太大都不好，但总的原则上，还是**尽量大一些**。

因为需要考虑另一个因素：MIonr GC 采用**标记-复制**算法回收，分为标记、复制这两个阶段，而**复制阶段**是比**标记阶段**更耗时的，因为涉及到对象的拷贝，地址的更新等。而新生代中大部分的对象都是**即用即死**的，最终只有少部分对象会存活下来，只需要拷贝少量的对象，所以新生代设置的大一点，也不会影响太多的拷贝时间。

那到底最大能设置多大呢？

可以根据**并发量**以及**一次产生的对象**进行估算：

新**生代能容纳的所有对象 = 并发量 * 一次请求-响应产生的对象大小。**

比如：有500个用户线程，一个用户线程产生10个对象，500 * 10 = 5000。









## 5.新生代-Survivor调优

1.Survivor 幸存区是新生代中另一个非常重要的区域，存储**所有从 Eden 复制过来的存活对象**，其中一部分会在后续 GC 中晋升到老年代。

2.幸存区需大到能够保留【当前活跃对象 + 即将晋升的对象】，不然会造成问题。

3.这就涉及到幸存区的一个晋升规则：如果幸存区太小，JVM 会动态的调整幸存区的晋升阈值，将其调小一些，降低对象的的晋升条件，为了就是及时的给幸存区腾出空间。

4.但这就造成一个问题，本身活跃对象的分代年龄比较小，还达不到晋升条件，并且下一时刻就可能不再使用，属于是存活时间比较短的对象。

5.但因为幸存区太小，JVM 动态地将晋升阈值调小，使一些存活对象提前达到晋升阈值，晋升到老年代。导致这些需要被清理的对象，只能等到老年代的 Full GC 时才能被回收，相当于变相的延长了对象的存活时间。

6.而这是我们不希望的，对于存活时间长的，应尽快晋升到老年代，而那些存活时间短的对象，应该尽快回收才好。

- `-XX:MaxTenuringThreshold=15`：指定最大的晋升年龄，默认为15，但是 JVM 会根据幸存区大小动态的调整。

- `-XX:+PrintTenuringDistribution`：日志中打印年龄分布，可据此分析晋升年龄是否正常

  ```java
  # 输出示例
  Desired survivor size 49492736 bytes, new threshold 5 (max 15)
  - age 1: 2839400 bytes, 2839400 total
  - age 2: 1592300 bytes, 4431700 total
  - age 3: 892000 bytes, 5323700 total
  - age 4: 450000 bytes, 5773700 total
  - age 5: 120000 bytes, 5893700 total  ← 阈值5，这批对象被晋升
  ```

  可以看到，新的最大晋升年龄 new threshold 5 为5，这属于是一个异常信号，因为大量对象在低龄 1~3 时就达到了阈值。











## 6.老年代调优

1.以 CMS 垃圾回收器为例：

- CMS 在保证新生代够用的前提下，**老年代内存越大越好**

  - 我们知道，CMS 是一个以响应时间优先的垃圾回收器，典型特征就是**并发回收**。
  - 并发回收的好处就是不会阻塞用户线程，但缺点同样如此，如果并发回收阶段，用户创建新对象产生的垃圾（称之为浮动垃圾）的速度 > 垃圾回收的速度，就会造成并发回收失败的情况，CMS 进而会退化为 SerialOld，产生长时间的 STW。

- 最好先尝试不做调优，先让程序运行一段时间，如果发现没有 Full GC 或极少发生 Full GC，说明老年代的空间是足够充裕的，应该先从新生代调优下手。

- 如果频繁发生 Full GC，说明老年代的空间确实太小了，可以观察一下发生 Full GC 时的老年代内存占用，并将老年代的内存调大 1/4 ~ 1/3。

- `-XX:CMSInitiatingOccupancyFraction=75`：指定触发回收阈值，当老年代的内存占用达到老年代的百分之多少时，就会触发 CMS 的垃圾回收。值越低，就越早触发。一般设置为75%~80%，留20%~25%给浮动垃圾。

- **一个常见的组合拳**：

  `-XX:+UseCMSInitiatingOccupancyOnly`  告诉 JVM：严格按照下面的比例来，别自作主张动态调整
  `-XX:CMSInitiatingOccupancyFraction=75`  老年代占用 75% 时触发 CMS









## 7.案例



**案例1**：**频繁发生 Minor GC 和 Full GC**

1.程序运行的的时候，频繁发生 Minor GC，可能达到一分钟上百次，最先想到的肯定是内存空间紧张的问题，那究竟是哪部分空间紧张，需要进一步分析。

2.分析：如果是新生代内存空间紧张，当高峰期时，用户线程创建大量对象，导致占满了整个新生代，结果就是幸存区中的对象，由于 JVM 的动态调整，提前晋升到老年代，老年代存储大量生命周期较短的对象，进一步触发老年代的 Full GC。

3.应先从新生代调优入手，增大新生代的内存空间，这样新生代能存储的对象就多了，触发 MInor GC 就没那么频繁了。而且幸存区的内存大了，对象就不至于提前被晋升到老年代，老年代的占用也就没那么紧张了，Full GC 也就没那么频繁了。





**案例2：请求高峰期发生 Full GC，单次暂停时间特别长（CMS）**

1.由于业务需求需要低延时，所以选择了 CMS 垃圾回收器。

2.CMS 分为初始标记、并发标记、最终标记、并发清理 这四个阶段，其中初始标记、并发标记都是比较快的，而重新标记阶段是比较慢的。

3.我们可通过`-XX:+PrintGCDetails`开启打印 GC 日志信息，查看每个阶段耗费的时间，如果发现确实是最终标记阶段耗时是比较久的，就可以将问题定义在最终标记阶段。

4.最终标记阶段是比较耗时的，因为需要扫描整个堆空间，包括新生代、老年代，如果在业务高峰期，对象创建量非常庞大的情况下，耗时是非常久的。

5.为了减小最终标记阶段，扫描对象的压力，可以先在标记之前进行一次垃圾清理，将非存活对象清理掉，这样在标记阶段，就可以只扫描存活的可能被修改引用的对象，无需再次扫描无意义的非存活对象，从而减小标记阶段的扫描压力。

6.这个功能之前在 CMS 中也提到过，通过`XX:+CMSScavengeBeforeRemark`指令，在最终标记阶段之前进行一次新生代的回收操作，从而减少最终标记的时间。









# 六.类加载与字节码

1.类加载和字节码技术是 Java 语言动态性和跨平台能力的基础，也是面试中“深入理解 JVM”的核心考察点。

2.该章节主要学习：

- **类文件结构**
- **字节码指令**
- **编译期处理**
- **类加载阶段**
- **类加载器**
- **运行期优化**

![](jvm学习笔记.assets/新对话-1779519292683-1.png)











## 1.类文件结构

1.在学习类文件结构之前，我们从一个简单的 `Hello World.java` 开始分析。

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
```

执行 `javac -parameters -d . HelloWorld.java`，将其进行编译，并查看他的字节码文件。

```cmd
[root@localhost ~]# od -t xC HelloWorld.class
0000000 ca fe ba be 00 00 00 34 00 23 0a 00 06 00 15 09
0000020 00 16 00 17 08 00 18 0a 00 19 00 1a 07 00 1b 07
0000040 00 1c 01 00 06 3c 69 6e 69 74 3e 01 00 03 28 29
0000060 56 01 00 04 43 6f 64 65 01 00 0f 4c 69 6e 65 4e
0000100 75 6d 62 65 72 54 61 62 6c 65 01 00 12 4c 6f 63
0000120 61 6c 56 61 72 69 61 62 6c 65 54 61 62 6c 65 01
0000140 00 04 74 68 69 73 01 00 1d 4c 63 6e 2f 69 74 63
0000160 61 73 74 2f 6a 76 6d 2f 74 35 2f 48 65 6c 6c 6f
0000200 57 6f 72 6c 64 3b 01 00 04 6d 61 69 6e 01 00 16
0000220 28 5b 4c 6a 61 76 61 2f 6c 61 6e 67 2f 53 74 72
0000240 69 6e 67 3b 29 56 01 00 04 61 72 67 73 01 00 13
0000260 5b 4c 6a 61 76 61 2f 6c 61 6e 67 2f 53 74 72 69
0000300 6e 67 3b 01 00 10 4d 65 74 68 6f 64 50 61 72 61
0000320 6d 65 74 65 72 73 01 00 0a 53 6f 75 72 63 65 46
0000340 69 6c 65 01 00 0f 48 65 6c 6c 6f 57 6f 72 6c 64
0000360 2e 6a 61 76 61 0c 00 07 00 08 07 00 1d 0c 00 1e
0000400 00 1f 01 00 0b 48 65 6c 6c 6f 20 77 6f 72 6c 64
0000420 07 00 20 0c 00 21 00 22 01 00 1b 63 6e 2f 69 74
0000440 63 61 73 74 2f 6a 76 6d 2f 74 35 2f 48 65 6c 6c
0000460 6f 57 6f 72 6c 64 01 00 10 6a 61 76 61 2f 6c 61
0000500 6e 67 2f 4f 62 6a 65 63 74 01 00 10 6a 61 76 61
0000520 2f 6c 61 6e 67 2f 53 79 73 74 65 6d 01 00 03 6f
0000540 75 74 01 00 15 4c 6a 61 76 61 2f 69 6f 2f 50 72
0000560 69 6e 74 53 74 72 65 61 6d 3b 01 00 13 6a 61 76
0000600 61 2f 69 6f 2f 50 72 69 6e 74 53 74 72 65 61 6d
0000620 01 00 07 70 72 69 6e 74 6c 6e 01 00 15 28 4c 6a
0000640 61 76 61 2f 6c 61 6e 67 2f 53 74 72 69 6e 67 3b
0000660 29 56 00 21 00 05 00 06 00 00 00 00 00 02 00 01
0000700 00 07 00 08 00 01 00 09 00 00 00 2f 00 01 00 01
0000720 00 00 00 05 2a b7 00 01 b1 00 00 00 02 00 0a 00
0000740 00 00 06 00 01 00 00 00 04 00 0b 00 00 00 0c 00
0000760 01 00 00 00 05 00 0c 00 0d 00 00 00 09 00 0e 00
0001000 0f 00 02 00 09 00 00 00 37 00 02 00 01 00 00 00
0001020 09 b2 00 02 12 03 b6 00 04 b1 00 00 00 02 00 0a
0001040 00 00 0a 00 02 00 00 00 06 00 08 00 07 00 0b
0001060 00 00 0c 00 01 00 00 00 09 00 10 00 11 00 00
0001100 00 12 00 00 00 05 01 00 10 00 00 00 01 00 13 00
0001120 00 00 02 00 14
```

我丢？这是那么东西，看着是不是很头大？先别急，接着向下看。





2.根据 JVM 规范，类文件结构如下：

- `u4、u2`这些代表着字节数

- `magic`，4 字节，魔数，标识文件类型

- `minor_version`，2 字节，次版本号

- `major_version`，2 字节，主版本号
- `constant_pool_count`，常量池大小，从 1 开始计数
- `constant_pool[]`，常量表，存储字面量和符号引用
- `access_flags`，类的修饰符
- `this_class`，指向常量池中的类名
- `super_class`，父类
- `interfaces_count`，实现的接口数量
- `interfaces[]`，指向常量池的接口名索引
- `fields_count` ，字段数量
- `fields[]`，field_info 结构数组
- `methods_count`，方法数量
- `methods[]`，method_info 结构数组
- `attributes_count`，属性数量
- `attributes[]`，属性信息（如 SourceFile、LineNumberTable、Code）

所以一个完整的类文件结构应包含类的**成员变量、成员方法，类修饰符，父类，接口，主次版本号，常量池表**，**属性**，这些信息。

```cmd
ClassFile { 
    u4             magic; 								
    u2             minor_version;
    u2             major_version;						
    u2             constant_pool_count;
    cp_info        constant_pool[constant_pool_count-1];
    u2             access_flags;
    u2             this_class;
    u2             super_class;
    u2             interfaces_count;
    u2             interfaces[interfaces_count];
    u2             fields_count;
    field_info     fields[fields_count];
    u2             methods_count;
    method_info    methods[methods_count];
    u2             attributes_count;
    attribute_info attributes[attributes_count];
}
```

知道了整体的结构信息，我们单独的看看每个部分的作用。







### magic

1.magic 魔数，用于标识文件类型。由于文件的类型有很多，比如`.java`，`.png`，`.class`，分了加以区分，就需要一个东西用以记录，这就是 magic 的作用，魔数用于标识文件类型，存储在文件头部，不同的文件，魔数信息不同，根据魔数就可以知道文件的类型。

2.在`.class`字节码文件中，魔数位于字节码文件的头 **0~3** 字节处，表示是否是【class】类型的文件。

0000000 `ca fe ba be` 00 00 00 34 00 23 0a 00 06 00 15 0

3.Java 选择 `ca fe ba be`作为`.class`的标识，也就是 Cafe Babe 咖啡宝贝，很有趣味，毕竟 Java 也是一杯“咖啡”。







### major_version

1.major_version 主版本号，用于标识该 Class 文件是由哪个 JDK 版本编译的。

2.major_version 位于字节码文件的 **4~7** 字节处，标识类的版本号，00 34（十进制：52）代表 JDK 8。

0000000 ca fe ba be` 00 00 00 34`00 23 0a 00 06 00 15 0









### constant_pool

1.constant_pool 占据了类文件结构的相当大的比重。

2.**8~9** 字节，表示常量池长度，00 23（十进制：35）表示常量池有 #1~#34 项，也就是34项，注意 #0 项不计入，也没有值。

0000000 ca fe ba be 00 00 00 34 `00 23` 0a 00 06 00 15 09

- 第 #1 项 0a 表示一个 Method 信息，00 06 和 00 15（21）表示它引用了常量池中 #6 和 #21 项来获得这个方法的【所属类】和【方法名】

  0000000 ca fe ba be 00 00 00 34 00 23` 0a 00 06 00 15` 09

- 第 #2 项 09 表示一个 Field 信息，00 16（22）和 00 17（23）表示它引用了常量池中 #22 和 #23 项来获得这个成员变量的【所属类】和【成员变量名】

  0000000 ca fe ba be 00 00 00 34 00 23 0a 00 06 00 15 09

3.可以看到，如果靠自己去理解分析这些字节码，难如登天！









## 2.javap 工具

1.单靠自己一点点分析十六进制的字节码文件太麻烦了，可以使用提供的 javap 工具来反编译 class 文件。

2.使用 `javap -v HelloWorld.class`指令，进行反编译。

3.可以看到类文件信息，包括上一次的**修改时间，字节大小，类名，版本号，父类，接口，字段，方法，属性**等信息。

![](jvm学习笔记.assets/屏幕截图 2026-05-24 175203-1779616915436-2.png)

4.第二部分就是常量池信息，可以看到它包含的编译时的**常量、引用**的信息。

![](jvm学习笔记.assets/屏幕截图 2026-05-24 180656.png)

5.最后就是他的方法信息了，具体怎么看，我在之前的常量池分析中讲解过，可以翻到该章节进行查看。

![](jvm学习笔记.assets/屏幕截图 2026-05-24 181251.png)











## 3.图解方法执行流程

1.先来看这样一段代码，很简单，定于了一个变量a，赋值为10；定义了一个变量b，赋值为 short 的最大值加1，之所以这样做，是想看看将来会是怎样的效果；变量c则是a+b。

2.接下来详解方法运行的流程。

```java
public class Demo3_1 {
    public static void main(String[] args) {
        int a = 10;
        int b = Short.MAX_VALUE + 1;
        int c = a + b;
        System.out.println(c);
    }
}
```





2.**常量池载入运行时常量池**

- 当 Java 程序运行时，首先由 JVM 的**类加载器**，将 **main** 方法所在的类进行一个**类加载**的操作，类加载实际上就是**将编译之后的`.class` 字节码文件读入内存**。其中**常量池**中的信息则被加载至方法区的**运行时常量池**中，等将来需要用到类中的一些信息，比如：某个变量，某个方法，以及某个具体的引用的时候，就到运行时常量池中寻找。在 JDK 7 时，运行时常量池位于永久代，而到了 JDK 8 时位于元空间。
- **运行时常量池是 .Class 文件常量池的运行时版本，存储在方法区（JDK8+ 元空间）。它除了包含编译期常量，还可以在运行时动态添加新常量（如 `intern()` 字符串）。当需要访问类、字段、方法时，JVM 会将运行时常量池中的符号引用解析为直接引用，通过该引用就能找到内存当中的变量的值了**。

```java
public class RuntimeConstantPoolDemo {
    public static void main(String[] args) {
        // 编译期常量：放入 Class 文件常量池
        String s1 = "hello";
        
        // 运行时常量池动态添加
        String s2 = new String("hello").intern();
        
        System.out.println(s1 == s2);  // true
    }
}
```

![](jvm学习笔记.assets/Java类文件结构.png)

3.而 main 方法的字节码则被载入**方法区**中。

![](jvm学习笔记.assets/Java类文件结构 (1).png)





4.main 方法**正式开始运行**。运行时启动一个 **main** 线程，为其分配一块**栈**内存，并为 main 方法创建一块**栈帧**内存，压入栈中。

栈帧中包含了方法的**局部变量表，操作数栈**等信息。

- 局部变量表用于存储**方法参数**和**方法内部定义的局部变量**，以槽位为单位。
- 操作数栈用于存放字节码指令执行时的**中间计算结果**和**运算参数**，生命周期是单条指令执行期间。

5.那这两个各自占用了多大的内存呢？

- 通过反编译之后的字节码文件可以看到，局部变量表的大小为4个槽位，操作数栈为2个槽位。

- 接下来就由执行引擎去读取一个个字节码指令去运行了。


![](jvm学习笔记.assets/屏幕截图 2026-05-24 210350.png)

![](jvm学习笔记.assets/Java类文件结构 (2)-1779690140145-1.png)





5.**执行引擎开始执行字节码指令**

第一行是 bipush 10。

**bipush 10**

- 因为10在 byte 的范围内，所以将一个 byte ，即10压入操作数栈，由于操作数栈的宽度为4个字节，而 byte 只有1个字节，剩下的3个字节会进行补齐操作，使用1或0填充。
- 类似的指令还有 sipush，将一个 short 压入操作数栈，也会进行补齐。
- ldc 将一个 int 压入操作数栈。
- ldc2_w 将一个 long 压入操作数栈，分两次压入，因为 long 是8个字节，拆成两部分。
- 这里**小的数字都是和字节码指令存放在一起**，超过 short（32767） 范围的数字存入了运行时常量池。
- 而 `b=Short.MAX_VALUE + 1`，已经超过了 short 的最大值，认为其是一个大数，被放进运行时常量池中。
- 而较小的`a=10`则直接和字节码指令存放在一起。

![](jvm学习笔记.assets/Java类文件结构 (3)-1779692455110-11.png)





6.**执行第二行：istore 1**

**istore 1**

- **弹出**操作数栈**栈顶元素**，并存入到局部变量表中。
- istore 后面的数字代表存储到几号槽位，istore 1 就是将栈顶元素存储到 1 号槽位。
- 这里有四个槽位，分别对应 args、a、b、c，其在编译阶段就已经确定下来了。
- 将 10 存储到1号槽位，最终将10赋值给了变量a。

![](jvm学习笔记.assets/图片变清晰-1779691851848-7.png)

![](jvm学习笔记.assets/图片变清晰 (2)-1779692031055-9.png)





7.**执行第三行：ldc #3**

**ldc #3**

- 再往下就是给b变量赋值了。
- ldc #3，从**运行时常量池**加载 #3 的数据到操作数栈中。
- 需要注意的是，由于 `b=Short.MAX_VALUE + 1`，实际上在编译期间就已经计算好了，已经超过了 short 的范围，Short.MAX_VALUE = 32767，b=32768，所以它实际上存储在**运行时常量池**中，而不是与字节码指令存储在一起。

![](jvm学习笔记.assets/图片变清晰 (3).png)





8.**执行第四行：istore 2**

- **弹出**操作数栈**栈顶元素 32768**，并存入到局部变量表的**2号槽位**。
- 最终将32768赋值给了变量b。

![](jvm学习笔记.assets/图片变清晰-1779693615094-20.png)

![](jvm学习笔记.assets/图片变清晰 (1)-1779693589267-15.png)





9.再接下来就要执行 a+b，并将计算结果赋值给 c 了。

- a+b 这个操作必须在操作数栈中进行，局部变量表中是无法进行计算操作的。
- 执行引擎会读取局部变量表中 a 和 b 的值，读取操作就对应着两个：

**iload 1**：将局部变量表1槽位的值，读取到操作数栈中（入栈）。

![](jvm学习笔记.assets/图片变清晰-1779694099609-22.png)

**iload 2**：将局部变量表2槽位的值，读取到操作数栈中（入栈）。

![](jvm学习笔记.assets/图片变清晰 (1)-1779694105452-24.png)

**iadd**

- 现在操作数栈已经有 a 和 b 了。
- iadd 会弹出操作数栈中的 a 和 b，进行**加法**操作，并将计算结果压入操作数栈。

![](jvm学习笔记.assets/图片变清晰 (3)-1779694674937-33.png)

![](jvm学习笔记.assets/图片变清晰 (4)-1779694682336-35.png)





10.**执行 istore 3**

**istore 3**

- 弹出操作数栈栈顶元素，存储到局部变量表3号槽位。
- 将32778赋值给变量c。

![](jvm学习笔记.assets/图片变清晰-1779695331907-37.png)

![](jvm学习笔记.assets/图片变清晰 (1)-1779695337611-39.png)





11.**接下来执行：getstatic #4**

**getstatic #4**

- 到运行时常量池中找到一个**成员变量的引用**。
- 从常量池冲得知，这是一个 `System.out` 的成员变量引用。
- 通过该引用就能找到堆中的对象。
- 之后将该对对象的引用地址放入到操作数栈中。

![](jvm学习笔记.assets/无标题.png)

![](jvm学习笔记.assets/图片变清晰 (1)-1779696036759-44.png)





12.接下来就是打印操作，而打印就需要用到变量c的值，所以又将3号槽位的c，压入到操作数栈中。

**iload 3**

![](jvm学习笔记.assets/图片变清晰 (2)-1779696287954-46.png)





13.**invokevirtual #5**

- 找到常量池 #5 项。
- 定位到方法区 java/io/PrintStream.println:(I) V 方法。
- 为 println 方法生成新的栈帧（分配 locals、stack 等）。
- 传递参数32778，执行新栈帧中的字节码。

![](jvm学习笔记.assets/图片变清晰 (3)-1779696675015-48.png)



14.打印执行完毕，弹出栈帧，并清除 main 操作数栈内容。

![](jvm学习笔记.assets/图片变清晰 (4)-1779696809194-50.png)



15.**return**

- 完成 main 方法调用，弹出 main 栈帧。
- 程序运行结束。













##  4.图解 i++

1.我们从字节码角度分析这段代码：

```java
/**
 * 从字节码角度分析  a++  相关题目
 */
public class Demo3_2 {
    public static void main(String[] args) {
        int a = 10;
        int b = a++ + ++a + a--;
        System.out.println(a); // 11
        System.out.println(b); // 34
    }
}
```

2.先通过 javap 反编译字节码文件：
我们主要分析这一段赋值操作的逻辑，后续的打印操作不做过多分析。

![](jvm学习笔记.assets/屏幕截图 2026-05-25 211128.png)



3.开始图解分析：

注意：

- a++ 和 ++a 自增操作实际上对应 JVM 的两条指令：`iinc` 、`iload`

- `iinc`：该指令会直接在局部变量表的槽位 slot 上对变量进行自增计算，而不是在操作数栈上进行。

- `iload`：读取 a 变量，用的还是 `iload` 指令 + 槽位号。

- a++ 与 ++a 的区别：

  - a++，先执行`iload`，再`iinc`，也就是先读取，再自增。操作数栈中的a是旧值

  - ++a，先执行`iinc`，再`iload`，也就是先自增，再读取。操作数栈中的a是新值。

    

（1）**先执行 bipush 10，将10压入操作数栈。**

![](jvm学习笔记.assets/a++相关字节码分析.png)

（2）接下来执行 istore 1，将变量10弹出操作数栈，存入局部变量表的1号槽位，赋值给变量a。

![](jvm学习笔记.assets/a++相关字节码分析 (2)-1779716376269-5.png)

（3）接下来执行 a++ 的操作，先执行 `iload`，再执行`iinc`。

- iload 1，将一号槽位的局部变量10，读取到操作数栈。
- iinc 1，1，将局部变量表1号槽位的元素，自增1，即11。

![](jvm学习笔记.assets/a++相关字节码分析 (3)-1779716540407-8.png)

（4）接下来执行 ++a 的操作，先执行 `iinc`，再执行`iload`。

- iinc 1，1，将局部变量表1号槽位的元素，自增1，即12。
- iload 1，将一号槽位的局部变量12，读取到操作数栈。

![](jvm学习笔记.assets/a++相关字节码分析 (4).png)

（5）执行 ladd：弹出操作数栈中的 12 和 10，进行一个加法操作，并压入操作数栈。第一个加法就完成了。

![](jvm学习笔记.assets/a++相关字节码分析 (5).png)

（6）第二个加法，+ i--

- 先 iload 1，将一号槽位的局部变量12，读取到操作数栈。
- 再 iinc 1，-1，将一号槽位的局部变量12自减，即11。

![](jvm学习笔记.assets/a++相关字节码分析 (5)-1779717567243-12.png)

（7）执行iadd，弹出12和22，进行加法操作，再将34压入操作数栈。

![](jvm学习笔记.assets/a++相关字节码分析 (6).png)

（8）最终执行 istore 2，将34存储到局部变量表的2号槽位，赋值给变量b。

![](jvm学习笔记.assets/a++相关字节码分析 (6)-1779718058287-15.png)















## 5.对象的结构

1.我们创建的对象，在堆中实际上是由三部分组成：**对象头 ，实例数据，对其填充字段。**

2.**实例数据**

(1)存储对象的**成员变量值**（包括从父类继承的）。

比如对象中有个 int a = 10，包括这个变量a的值和数据类型。



3.**对象头（Object Header）**

对象头非常关键，对象头又包含两部分：**Klass Pointer** 、**Mark Word**。

（1）**Klass Pointer**：类型指针，间接的指向**方法区中的类元数据**，JVM 通过它才能知道这个对象是哪个类的实例。

- 当我们创建某个类的实例的时候，JVM 需要知道该对象从属于哪个类，靠的就是 **Klass Pointer**。Klass Pointer 是一个指针，间接的记录了方法区中的类元数据的地址，因为类元数据在运行时会被加载到方法区中，通过该地址，就能找到该对象从属于哪个类。（这里为什么说是“间接”，可以跳到 [类加载阶段-加载](#1加载) 就明白了）。

- 大小：**64 位 JVM + 开启了指针压缩**，默认4个字节。

  

（2）**Mark Word**：标记字段，用于存储对象运行时的数据，包括对象的锁状态，GC 信息，分代年龄，哈希码等信息。默认8个字节。

​	具体用法可以参考 JUC 并发编程中的 Synchronized 的锁升级流程，重点用到了锁状态信息。

（3）64位虚拟机下的结构：

```ruby
|-------------------------------------------------------------------------------------|--------------------|
|                              Mark Word (64 bits)                                    |       State        |
|-------------------------------------------------------------------------------------|--------------------|
| unused:25 | identity_hashcode:31 | unused:1 | age:4 | biased_lock:0 | lock:01       |       Normal       |
|-------------------------------------------------------------------------------------|--------------------|
| thread:54 | epoch:2 | unused:1 | age:4 | biased_lock:1 | lock:01                    |       Biased       |
|-------------------------------------------------------------------------------------|--------------------|
| ptr_to_lock_record:62                                               | lock:00       | Lightweight Locked |
|-------------------------------------------------------------------------------------|--------------------|
| ptr_to_heavyweight_monitor:62                                       | lock:10       | Heavyweight Locked |
|-------------------------------------------------------------------------------------|--------------------|
|                                                                     | lock:11       |    Marked for GC   |
|-------------------------------------------------------------------------------------|--------------------|
```



4.**对齐填充字段**

（1）这个也很好理解，HotSpot JVM 的要求**对象大小必须是 8 字节的倍数**。

（2）有时候对象的大小不是8字节的倍数，比如10、12、20，这个时候就需要额外进行填充，比如填充6、4、4个字节，将其变为8字节的倍数16、16、23。这么做的原因是为了提高 CPU 的访问效率， CPU 访问 8 字节对齐的数据效率最高。



5.所以一个空 Object 对象占多少字节？

**64 位 JVM + 开启压缩指针**：

- Mark Word：8 字节
- Klass Pointer：4 字节
- 实例数据：0 字节
- 对齐填充：4 字节（补齐到 16 字节）

**总计：16 字节**













## 6.多态的原理

### 定义

1.多态：简单来说，就是父类或接口中的同一个方法，由于调用对象的不同，实际产生的行为是不同的。

2.多态又分为两类：

- **编译时多态**：通过**方法重载**实现，在编译阶段决定调用哪个方法。
- **运行时多态**：通过**方法重写**实现，在运行阶段根据对象的实际类型决定调用哪个方法。

以下我们针对运行时多态进行分析。



3.多态通常有两种实现方法：

（1）**子类继承父类，重写父类的方法。**

（2）**子类实现接口，实现接口的的方法。**

4.多态的**使用场景**：

- 可以想象，现在有这样一个需求，给用户发送短信消息：我们可以定义一个信息类，并定义一个发送短信的方法。但随着业务的变更，现在需要发送彩信，聪明的你想到，可以将原来发送短信的方法，修改为发送彩信。但是过了一段时间，又要求发送短信了，最笨的办法，就是再把发送彩信的方法修改为原来发送短信的方法，但这真的不优雅且麻烦，因为每一次的变动都意味着需要修改一次代码逻辑。
- 我们完全可以定义一个彩信类，并继承原短信类，对父类中发送短信的方法进行重写，改为发送彩信，原短信方法不动。这样，需要用到彩信的时候，我们就创建一个彩信类对象，并用短信类的引用指向该对象，调用的就是子类的的彩信方法了。当又想使用短信方法的时候，就创建短信类对象，并调用短信方法。

- 这就是多态，方法是同一个，但是调用对象不同，产生的效果不同。



5.**例子**：

Dog和Cat，两个子类都实现了父类的 eat 方法。test 方法接收一个 Animal 对象，并调用 eat。

这里就产生了多态，因为 test 实际可能传入 Dog 对象或 Cat 对象：

- 传入 Dog 类的对象，通过 animal 引用，调用的是 **Dog 对象的 eat 方法**。
- 传入 Cat 类的对象，通过 animal 引用，调用的是 **Cat 对象的 eat 方法**。

```java
package D2;

import java.io.IOException;


public class Demo4 {
    public static void main(String[] args) throws IOException {
        // 多态调用
        test(new Cat());
        test(new Dog());
        System.in.read();
    }

    public static void test(Animal animal) {
        // 多态调用，根据传入的实际对象类型调用不同的方法
        animal.eat();
        System.out.println(animal.toString());
    }
}

abstract class Animal {
    // 抽象方法，强制子类必须实现
    public abstract void eat();

    @Override
    public String toString() { return "我是" + this.getClass().getSimpleName(); }
}

class Dog extends Animal {
    @Override
    public void eat() { System.out.println("啃骨头"); }
}

class Cat extends Animal {
    @Override
    public void eat() { System.out.println("吃鱼"); }
}
```

```
吃鱼
我是Cat
啃骨头
我是Dog
```

6.那它又是怎么知道该调用哪个方法的？接下来开始详解。









### 运行代码

1.此时程序停在 `System.in.read()` 方法上，我们运行 `jps` 获取进程 id。

可以看到我们的 Demo4 的进程 id 是23744

![](jvm学习笔记.assets/屏幕截图 2026-05-26 190938.png)



### 运行 HSDB 工具

2.进入 JDK 安装目录，执行以下指令，运行 HSDB，查看虚拟机底层的内存状态与地址。

```cmd
jhsdb hsdb
```

![](jvm学习笔记.assets/屏幕截图 2026-05-26 191439.png)

进入图形界面 attach 进程 id。

![](jvm学习笔记.assets/屏幕截图 2026-05-26 191333.png)

![屏幕截图 2026-05-26 191218](jvm学习笔记.assets/屏幕截图 2026-05-26 191218.png)





### 查找对象

![](jvm学习笔记.assets/屏幕截图 2026-05-26 193349.png)

![](jvm学习笔记.assets/屏幕截图 2026-05-26 193322.png)

可以看到我们的 Dog 类的所有对象的地址。

![](jvm学习笔记.assets/屏幕截图 2026-05-26 193514.png)

这就是 Dog 类在方法区中的信息：

![](jvm学习笔记.assets/屏幕截图 2026-05-26 212853.png)













### 实现原理

本章节只关注**运行时多态**

1.多态在 Java 语法层面是“**父类引用指向子类对象，调用方法时执行子类的方法实现**“。

2.但在 **JVM 底层**，依赖的是**动态绑定**和**虚方法表**（vtable）。



3.**动态绑定**：在**运行时**才确定要调用哪个方法，而不是在编译时。

```java
Animal animal = new Dog();
animal.eat();  // 编译时只知道调用 Animal 的 eat()
               // 运行时才知道实际调用 Dog 的 eat()
```



4.**虚方法表**：.JVM 会在**方法区**为每一个类维护一张**虚方法表**，虚方法表用于记录该Class类的**所有虚方法的地址。**在**类加载的链接阶段**，JVM 会为类创建虚方法表。

5.**虚方法**包括：所有的实列方法（非 private、static、final 修饰的方法），因为这些方法本身是可以被实现或者重写的，具有多态性，编译期间还不知道具体执行哪个，必须要等待程序运行时才能确定具体要执行哪个方法的逻辑。

6.而 **private、static、final** 修饰的方法是**非虚方法**，非虚方法不会走方法表，因为其本身不可变不能被重写，比如 private方法，子类压根无法访问；static 方法，本身是类级别的方法，不属于对象；final 方法本身是不变的，不能被重写，所以非虚方法在编译期间就已经能确定具体执行哪个方法了。所以非虚方法是不具备多态性的。

7.下图就是Dog类的虚方法表，表中记录了 Dog 类的所有**虚方法的地址**。

![](jvm学习笔记.assets/屏幕截图 2026-05-26 215236.png)

7.我们来看看这些方法都对应哪些具体的方法：

（1）可以看到最后一个虚方法的地址，就是对应的 Dog 类的 **eat** 方法：地址都是 1c793fa8。

因为我们的 Dog 类重写了 Animal 类的 eat 方法，这里记录的就是重写之后的 eat 方法地址，所以将来调用的时候，就是调用 Dog 类的 eat 方法。

![](jvm学习笔记.assets/屏幕截图 2026-05-26 215509.png)

（2）第三个对应其父类的 toString 方法的地址。因为 Dog 并没有重写 toString 方法，所以记录的就是父类 Animal 的 toString 方法地址，将来调用的时候，也是调用的 Animal 的。

![](jvm学习笔记.assets/屏幕截图 2026-05-26 220008.png)

（3）还有 Object 类的 finalize、equals、hashCode、Clone 方法的地址。

![](jvm学习笔记.assets/屏幕截图 2026-05-26 220413.png)

8.有了虚方法表以后，JVM 就知道每个类的虚方法的入口地址，有的是来自于父类，有的是来自于本类，将来调用方法的时候就知道具体调用哪个了。









### invokevirtual 指令

1.前面我们了解了，多态的实现依靠的是**动态绑定+虚方法表**。

2.当我们在代码中调用了某个对象的虚方法的时候，底层对应的 JVM 指令是`invokevirtual`。它是**动态绑定和多态实现的核心指令**。

```java
public class Demo {
    public static void main(String[] args) {
        Animal animal = new Dog();
        animal.eat();  // 这里会生成 invokevirtual
    }
}
```

2.invokevirtual 的**执行流程**：

- 当我们调用了某个对象的虚方法时，例如：animal.eat( ) 方法
- 首先通过栈帧中的对象引用，找到堆中的实际对象。animal 引用了 Dog 的对象，找到的就是 Dog 对象。
- 找到后，从对象头的 `Klass Pointer`，找到对象从属于哪个 Class 类。这里从属于 Dog 类。
- Class 结构中有 vtable，它在类加载的链接阶段就已经根据方法的重写规则生成好了。
- 在虚方法表中找到该方法的实际入口地址，比如：Dog.eat( )。
- 跳转到方法区的 Dog.eat( ) 的地址行，执行方法。

3.总的来说，Java 的运行时多态是通过 **`invokevirtual` 指令 + 动态绑定** 机制实现的，底层依赖**方法区中每个类维护的虚方法表（vtable）**。

当调用虚方法时，JVM 不会直接执行编译时引用的那个版本，而是通过对象头的 `Klass Pointer` 找到实际类的元数据，从**虚方法表**里取出对应方法的**直接地址**再执行。这个虚方法表在**类加载的链接阶段（解析环节）** 就已经构建好了，子类会完全继承父类的索引结构，从而保证运行时查找的效率是 O(1)。”

















## 7.异常处理

1.异常处理是 Java 中用于处理程序运行时错误的机制，它可以让程序在遇到错误时不会崩溃，而是及时捕获异常，并采取相应的处理措施。

2.异常处理捕获的是 Exception 异常。系统错误 Error，比如：OOM， StackOverflowError  是不捕获的。





### try-catch 原理

```java
public class Demo3_11_1 {

    public static void main(String[] args) {
        int i = 0;
        try {
            i = 10;
        } catch (Exception e) {
            i = 20;
        }
    }
}
```

将这段程序的字节码进行反编译，我们只看主要的部分：



1.正常情况，执行 try 中的代码，将0压入操作数栈，然后赋值给变量i；将10压入操作数栈，赋值给变量i。

之后执行goto12，跳转到 return，结束运行。

中间的8、9、11，catch 块中的内容就不会执行。

![](jvm学习笔记.assets/屏幕截图 2026-05-27 182844-1779878143047-2.png)

2.那如果出现了异常，又是怎样进入 catch 块中的呢？关键在于异常表。

3.JVM 会在编译阶段为方法生成一张**异常表**（前提是该方法内部使用 try-catch 捕获异常）

**异常表 Exception table**

- 由 **from、to、target、type** 组成。
- from：try 块起始位置。
- to：try 块结束位置。
- target：catch 块起始位置。
- type：需捕获的异常类型。

4.**异常表工作原理**：

- 异常表会监测，从 **from 到 to** 这个区间的 JVM 指令代码（例如：2~5行，含头不含尾，不包括第5行）。
- 当指令执行出现异常，JVM 会创建对应的异常对象。
- 遍历当前方法的异常表，判断异常的发生点是否在 from~to 区间。如果在，
- 进行异常类型的匹配，判断发生的异常与声名的异常是否一致，或者是其子类异常。
- 满足，跳转至 target ，即 catch 块（第8行）。
- target 行对应指令`astore 2`，将异常对象 e 的引用，存储到局部变量表的 2 号槽位。
- 随后执行 `bipush 20，istore 1`，将20赋值给变量i。
- 最后 return。

![](jvm学习笔记.assets/屏幕截图 2026-05-27 201658-1779884757619-5.png)









### 多个try-catch 原理

```java
public class Demo3_11_2 {

    public static void main(String[] args) {
        int i = 0;
        try {
            i = 10;
        } catch (ArithmeticException e) {
            i = 30;
        } catch (NullPointerException e) {
            i = 40;
        } catch (Exception e) {
            i = 50;
        }
    }
}
```

1.当一个方法中存在多个 catch 块时，JVM 的异常表中会包含**多条记录**，每条记录对应一个 catch 块，所有 catch 块共享**同一个 try 块范围**

每条对应着都对应着我们声名的异常类型。

都是监测2~5行，也就是 try 中的指令。

发生异常的时候，创建异常对象，并和 type 进行匹配，满足就跳转到对应 target，catch 块执行逻辑。

![](jvm学习笔记.assets/屏幕截图 2026-05-27 203221.png)

2.这里有个需要注意的点，target 行执行 `astore`指令都是在局部变量的2号槽位，也就是同一个槽位上。

因为一行代码同一时刻只会发生一种类型的异常，创建一种异常类型的对象，没必要需要3个槽位来存储。

这里其实是槽位的复用，三种已成类型使用同一个槽位。

![](jvm学习笔记.assets/屏幕截图 2026-05-27 203221-1779885890418-8.png)

















### multi-catch 原理

1.对于某些代码块，可能发生多种类型的异常，为了全都捕获，笨方法就是写多个 catch 块，每个 catch 中声名一种异常类型。

```java
public class Demo3_11_2 {

    public static void main(String[] args) {
        int i = 0;
        try {
            i = 10;
        } catch (ArithmeticException e) {
            i = 30;
        } catch (NullPointerException e) {
            i = 40;
        } catch (Exception e) {
            i = 50;
        }
    }
}
```



2.更优雅的是使用 **multi-catch**。

**multi-catch** 是 JDK 7 引入的语法糖，如果你想声名多个异常类型，无需写多个 catch 块。

**它允许在一个 catch 块中捕获多中异常类型，之间用` | `分割，对象只写一个。**

```java
public class Demo3_11_3 {

    public static void main(String[] args) {
        try {
            Method test = Demo3_11_3.class.getMethod("test");
            test.invoke(null);
        } catch (NoSuchMethodException | IllegalAccessException | InvocationTargetException e) {
            e.printStackTrace();
        }
    }

    public static void test() {
        System.out.println("ok");
    }
}
```

3.来看看 **multi-catch** 的字节码：

- 异常表中为每个异常类型生成一条记录
- 所有记录的 `from/to` 相同（同一个 try 块）
- 所有记录的 `target` **相同**（指向同一个 catch 块入口）
- catch 块字节码只生成一份

4.这样，当 try 中出现异常时，创建异常对象，与异常表中的每个异常类型匹配，一致就跳转到 catch 块。

![](jvm学习笔记.assets/屏幕截图 2026-05-27 212446.png)











### finally 原理

1.finally 在程序中通常用于执行一些释放资源的操作，比如：锁的释放。无论是否发生异常，finally 中的内容最终都会执行。那它是怎样做到的呢？

```java
public class Demo3_11_4 {

    public static void main(String[] args) {
        int i = 0;
        try {
            i = 10;
        } catch (Exception e) {
            i = 20;
        } finally {
            i = 30;
        }
    }
}
```

2.反编译上述程序的字节码：

2~8 就是 try 块的内容，首先`bipush 10`，然后`istore 1`，将10赋值给变量i。这对应的就是 try 块中的 i=10。

但是之后又执行了`bipush 30`，然后`istore 1`，也就是将30赋值给变量i。

这就很奇怪啊，try 块中明明只是把10赋值给变量a，这个30又是哪来的？这其实和 finally 的工作方式有关。

![](jvm学习笔记.assets/屏幕截图 2026-05-27 225530.png)

3.**finally 的工作方式**：

JVM 会将 finally 块中的字节码指令，**分别放到 try 分支和 catch 分支上**，相当于把 finally 块中的指令复制到了它俩内部，保证了 try 或 catch执行完之后，一定会执行 finally 块的指令。

![](jvm学习笔记.assets/屏幕截图 2026-05-27 225530-1779895271807-2.png)



4.对于 try 块，如果执行过程中未出现异常，**执行完 try 块指令，就会执行 finally 块指令**，最终执行 return。

![](jvm学习笔记.assets/屏幕截图 2026-05-28 131602.png)



5.对于 catch 块，当 try 中发生异常，也是创建异常对象，并与异常表中声名的异常类型进行匹配，满足就执行 catch 块。**当 catch 执行完毕，执行 finally 块的指令**，最终执行 return。

![](jvm学习笔记.assets/屏幕截图 2026-05-28 131602-1779946116714-2.png)

6.但是还有特殊的情况，try 中发生异常，但是与 catch 声名的异常类型不匹配，导致根本不会被捕获；或者成功捕获，但 catch 中也发生了了异常，这都会导致他们分支里的 finally 不被执行。而 finally 又要求，只要发生异常，无论是否匹配，都必须执行，那又是怎样实现的？

实际上，JVM 通过**异常表中的 `any` 记录**，专门处理这种情况——它会跳转到另一份 finally 代码，执行完后重新抛出异常。



7.finally 块在异常表中有两条特殊的记录，**会同时监测 try 块与 catch 块**，其异常类型 type=any，表示匹配任何异常类型，try、catch 范围内发生任何异常都会跳转到 finally。

将异常对象存储到局部变量表，然后将30赋值给变量i。执行`athrow`并重新抛出异常。

![](jvm学习笔记.assets/屏幕截图 2026-05-28 134407.png)

8.可以看到 finally 中的代码被复制了3份，分别放入了 try，catch，以及 catch 剩余异常类型流程。











#### finally 出现 return

思考：最终的输出结果？

```java
public class Demo3_12_2 {
    public static void main(String[] args) {
        int result = test();
        System.out.println(result);
    }

    public static int test() {
        try {
            return 10;
        } finally {
            return 20;
        }
    }
}
```

1.来看看他的字节码：

- 先执行 try 块，将10压入操作数栈，然后弹出，存储到局部变量表 slot 0。
- 往下，将20压入操作数栈，因为 finally 块会被复制到 try 中，最终肯定会被执行。
- 如果 try 中发生异常，就会跳转到6，把 finally 块的代码执行一遍，将20压入操作数栈，然后返回栈顶20。
- 所以无论是否异常，最终都会返回20。

![](jvm学习笔记.assets/屏幕截图 2026-05-28 142704-1779950036069-6.png)

- **由于 `finally` 中的 `ireturn` 被插入了所有可能的流程，因此返回结果肯定以 `finally` 的为准。**
- 至于字节码中第 2 行，将10存储到局部变量表，似乎没啥用，且留个伏笔，看下个例子。
- 跟上例中的 `finally` 相比，发现没有 `athrow` 了，这告诉我们：如果在 `finally` 中出现了 `return`，会吞掉异常 😱😱😱，可以试一下下面的代码：

```java
public class Demo3_12_1 {
    public static void main(String[] args) {
        int result = test();
        System.out.println(result);
    }

    public static int test() {
        try {
            int i = 1/0;
            return 10;
        } finally {
            return 20;
        }
    }
}
```

可以看到没有抛出任何异常，看起来代码就没有错误。

![](jvm学习笔记.assets/屏幕截图 2026-05-28 144415.png)









#### finally 对返回值的影响

思考：最终的输出结果？

```java
public class Demo3_12_3 {
    public static void main(String[] args) {
        int result = test();
        System.out.println(result);
    }

    public static int test() {
        int i = 10;
        try {
            return i;
        } finally {
            i = 20;
        }
    }
}
```

答案是10。

2.分析字节码：

- 先将10压入操作数栈，然后弹出存储到局部变量表的 slot 0，然后再将10加载至操作数栈。
- 但是并没有返回10，而是执行了`istore 1`，又将10暂时存储到了 slot 1，这是为啥？接着向下看就知道了。
- 接下来执行 finally 块，将20压入操作数栈，弹出并存储到 slot 0，将20赋值给2。此时 finally 执行完毕。
- 接下来执行 `iload 1`，此时刚刚暂存的10就派上用场了，将slot 1槽位的10加载至操作数栈。
- 执行`ireturn`，将栈顶的10返回。

![](jvm学习笔记.assets/屏幕截图 2026-05-28 153424-1779954389388-10.png)

3.**所以如果在 try 中返回了值，但是该值在 finally 又被修改，不会影响最终的返回结果。返回值被暂时存储，最终返回暂存值。**











# 七.编译期处理

1.**语法糖**，其实就是指 java 编译器把 `*.java` 源码编译为 `*.class` 字节码的过程中，自动生成和转换的一些代码，主要是为了减轻程序员的负担，算是 java 编译器给我们的一个额外福利。

 2.注意，以下代码的分析，借助了 `javap` 工具、IDEA 的反编译功能、IDEA 插件 `jclasslib` 等工具。另外，编译器转换的结果直接就是 `class` 字节码，只是为了便于阅读，给出了几乎等价的 java 源码方式，并不是编译器还会转换出中间的 java 源码，切记。







## 1.默认构造器

1.我们在定义一个类的时候，语法上**不用显示的定义该类的构造方法**，即构造方法写不写都可以，但这里有个细节，虽然没有定义，但并不代表没有。

2.如果类中没有显示定义构造方法，编译器会自动生成一个默认的构造方法。

3.该构造方法属于无参构造方法，方法体内通过`super`调用父类的无参构造（若未继承任何类，则调用`Object`的无参构造）。

```java
public class Candy1 {
}
```

```java
public class Candy1 {
    // 这个无参构造是编译器帮助我们加上的
    public Candy1() {
        super(); // 即调用父类 Object 的无参构造方法，即调用 java/lang/Object."<init>":()V
    }
}
```



4.但前提是父类中有定义无参构造，否则子类必须显示的调用父类的有参构造。

否则，编译器生成默认构造器时会尝试写 `super()`，但找不到父类无参构造 → **编译报错**。

```java
class Parent {
    public Parent(String name) {
    }
}

class Child extends Parent {
    // 编译错误：Parent 没有无参构造
}
```













## 2.自动拆装箱

1.**基本类型数据**和**包装类型数据**，是可以相互转换的。

2.如：int 和 Integer，int 转换为 Integer 就是**装箱**，integer 转换为 int 就是**拆箱**。

3.现在的 JDK，能够实现自动的拆装箱：可以直**接将一个基本类型的数据赋值给包装类**，反过来也可以**直接将包装类赋值给基本类型数据**。

这种自动拆装箱的特新是在 **JDK 5**之后引进的。

```java
public class Candy2 {
    public static void main(String[] args) {
        Integer x = 1; // 自动装箱
        int y = x; // 自动拆箱
    }
}
```

4.而在 JDK 5之前，必须显示的进行拆装箱，否则编译期无法通过。

```java
public class Candy2 {
    public static void main(String[] args) {
        Integer x = Integer.valueOf(1); // 装箱
        int y = x.intValue(); // 拆箱
    }
}
```

5.显然之前版本的代码太麻烦了，需要在基本类型和包装类型之间来回转换（尤其是集合类中操作的都是包装类型）

6.因此这些转换的事情在 JDK 5 以后都由编译器在编译阶段完成。即 代码片段 1 都会在编译阶段被转换为 代码片段 2。













## 3.泛型集合取值

1.泛型也是在 JDK 5 开始加入的特性，它可以让我们编写代码的时候先模糊方法或数据的参数类型，等后期实现方法或使用数据的时候，再具体指定。

（1）好处1：**更强的类型安全**

没有泛型时，同一个集合中存储的数据类型是没有任何限制的，可以放任何类型，取出时容易出错。

```java
// 没有泛型（Java 5之前）
List list = new ArrayList();
list.add("hello");
list.add(123);        // 不小心放了整数
String str = (String) list.get(1); // 💥 运行时崩溃！
```

**有了泛型**：编译器会阻止错误

```java
List<String> list = new ArrayList<>();
list.add("hello");
list.add(123);  // ❌ 编译错误，提前发现
```



（2）好处2：**消除强制类型转换**

**没有泛型**：每次从集合中取出都要手动转换具体的数据类型。

```java
List list = new ArrayList();
list.add("hello");
String s = (String) list.get(0); // 必须强制转换
String s2 = (String) list.get(1); // 每次都要写
```

**有了泛型**：编译器自动处理。

```java
List<String> list = new ArrayList<>();
list.add("hello");
String s = list.get(0); // 自动就是String类型，无需转换
```



（3）好处3： **代码复用，避免重复**

**没有泛型**：每种类型都要写一个类

```java
class StringBox {
    private String content;
    public String get() { return content; }
    public void set(String s) { content = s; }
}

class IntegerBox {
    private Integer content;
    public Integer get() { return content; }
    public void set(Integer i) { content = i; }
}
// 还要写DoubleBox、BooleanBox... 太冗余
```

**有了泛型**：一个类搞定所有类型，直接把类型模糊，谁用谁指定。

```java
class Box<T> {
    private T content;
    public T get() { return content; }
    public void set(T t) { content = t; }
}

// 想用什么类型就用什么类型
Box<String> box1 = new Box<>();
Box<Integer> box2 = new Box<>();
Box<List<Double>> box3 = new Box<>();
```





2.但 java 在编译泛型代码后会执行 **泛型擦除** 的动作，即泛型具体信息在编译为字节码之后就丢失了，就不区分是 Integer 还是 String 了，实际的类型都当做了 `Object` 类型来处理：

例如：我们指定 List 中的数据泛型是 Integer，并调用了 add 方法，添加了一个 Integer 10。但是在编译阶段，Integer 泛型就被擦除了，实际类型当作了 Object 来处理。调用 get 时，返回的也是一个 Object。

```java
public class Candy3 {
    public static void main(String[] args) {
        List<Integer> list = new ArrayList<>();
        list.add(10); // 实际调用的是 List.add(Object e)
        Integer x = list.get(0); // 实际调用的是 Object obj = List.get(int index);
    }
}
```

可以看看它的字节码：

- 第一部分就是 new 了一个 ArrayList，并将其赋值给 slot 1。
- 之后将 ArrayList 加载至操作数栈，并将int 10压入操作数栈，因为10是基本类型，所以执行了自动装箱的操作，将其包装为 Integer 类型。
- 随后执行`invokeinterface`指令，调用了 LIst 接口的 add 方法，可以看到参数类型已经变成了 **Object**。
- 所以在编译成字节码之后，已经不区分是 Integer 还是 String 了，泛型信息在这里已经丢掉了。

![](jvm学习笔记.assets/屏幕截图 2026-05-29 103830-1780022809928-2.png)



3.所以在取值时，编译器真正生成的字节码中，还要额外做一个类型转换的操作：

```java
Integer x = list.get(0) // 实际调用的是 Object obj = List.get(int index);
          ↓
// 需要将 Object 转为 Integer
Integer x = (Integer)list.get(0);
```

他的字节码：

- 先将 ArrayList 加载至操作数栈，并指定下标。
- 执行`invokeinterface`指令，调用 List 的 get 方法，返回的是一个 Object 类型，也不区分泛型。
- 之后执行`chectcast`，这是一个强制转换的操作，将返回的 Object 强制转换为 Integer。

![](jvm学习笔记.assets/屏幕截图 2026-05-29 103830-1780023897144-1.png)



4.如果前面的 x 变量类型修改为 `int` 基本类型那么最终生成的字节码是：

```java
// 需要将 Object 转为 Integer，并执行拆箱操作
int x = ((Integer)list.get(0)).intValue();
```

还好这些麻烦事都不用自己做。



5.泛型擦除擦除的是方法体内的泛型信息，但是仍**有一些泛型信息会被保留下来**。

`LocalVariableTypeTable`，**局部变量类型表**的泛型信息会被保留。

可以看到，LocalVariableTypeTable 里包含了方法参数的泛型信息，list 的 Interger 泛型信息。

![](jvm学习笔记.assets/屏幕截图 2026-05-29 111236-1780024542992-4.png)









## 4.可变参数

1.可变参数也是 JDK 5新加入的一种特性，允许**一个方法接收任意数量的同一类型参数**。语法：String. . . args、int. . . numbers。

例如：

```java
public class Candy4 {
    public static void foo(String... args) {
        String[] array = args; // 直接赋值
        System.out.println(array);
    }

    public static void main(String[] args) {
        foo("hello", "world");
    }
}
```

 

2.可变参数 String. . . args 实际上是一个 String[ ] args，从代码中的赋值语句`String[] array = args`就可以看出来。

编译器在编译期间，将上述代码编译为以下代码：

String. . . args 被编译为了 String[] args，根据实参的数量，创建对应长度的数组。

```java
public class Candy4 {
    public static void foo(String[] args) {
        String[] array = args; // 直接赋值
        System.out.println(array);
    }

    public static void main(String[] args) {
        foo(new String[]{"hello", "world"});
    }
}
```

可以看到调用 foo，传入两个参数时，创建了一个长度为2的 String 数组。将 hello 存储到了数字的0号索引位置，world 存到 1号索引。

![](jvm学习笔记.assets/屏幕截图 2026-05-30 153627-1780126785207-2.png)



3.如果对有可变参数的方法，不传入参数（例如：foo( )），实际上是创建了一个长度为0的空数组，而不是传递 null 进去。

![](jvm学习笔记.assets/屏幕截图 2026-05-30 154208.png)













## 5.增强for循环

1.是 Java 5 引入的语法糖，用于简化数组和集合的遍历。就是少写点普通 for 的代码。

2.语法：

```java
// 语法
for (元素类型 变量名 : 数组或集合) {
    // 循环体
}

public class Candy5_1 {
    public static void main(String[] args) {
        int[] array = {1, 2, 3, 4, 5}; // 数组赋初值的简化写法也是语法糖哦
        for (int e : array) {
            System.out.println(e);
        }
    }
}
```

这里包含了**两个语法糖**：第一个在创建 array 数组时，**直接在花括号内添加元素**；第二个在遍历 array 数组时，使用**增强 for 循环**，他们会被编译器转换为：

```java
public class Candy5_1 {
    public Candy5_1() {
    }

    public static void main(String[] args) {
        int[] array = new int[]{1, 2, 3, 4, 5}; // new int[]{, , , }
        for(int i = 0; i < array.length; ++i) { // 普通for循环
            int e = array[i];
            System.out.println(e);
        }
    }
}
```



3.而**集合**的循环：

```java
public class Candy5_2 {
    public static void main(String[] args) {
        List<Integer> list = Arrays.asList(1,2,3,4,5);
        for (Integer i : list) {
            System.out.println(i);
        }
    }
}
```

编译器将其转换为迭代器的调用，先获取它的迭代器

```java
public class Candy5_2 {
    public Candy5_2() {
    }

    public static void main(String[] args) {
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
        Iterator iter = list.iterator();
        while(iter.hasNext()) {
            Integer e = (Integer)iter.next();
            System.out.println(e);
        }
    }
}
```

注意：

增强 for 循环，能够配合数组、以及所有实现了 Iterable 接口的集合类一起使用，其中 Iterable 用来获取集合的迭代器（Iterator）。













## 6.枚举类

1.枚举是 JDK 7 新增的一个特殊的类，**一般表示一组常量**，比如一年的 4 个季节，一年的 12 个月份，一个星期的 7 天，方向有东南西北等。

Java 枚举类使用 `enum`关键字来定义，各个常量使用逗号 **,** 来分割。

例如定义一个性别的枚举类。

```java
enum Sex 
{ 
    MALE,
    FEMALE;
} 
```

2.以上枚举类 Sex 性别常量有 MALE，FEMALE，表示男性、女性。

使用实例：

```java
enum Sex
{ 
    MALE,
    FEMALE;
} 
  
public class Test 
{ 
    // 执行输出结果
    public static void main(String[] args) 
    {
        Sex male = Sex.MALE;
        Sex female = Sex.FEMALE;

        System.out.println(male);
        System.out.println(female);
    } 
}

//输出：
MALE
FEMALE
```

3.**values(), ordinal() 和 valueOf() 方法**

enum 定义的枚举类默认继承了 java.lang.Enum 类，并实现了 java.lang.Serializable 和 java.lang.Comparable 两个接口。

values(), ordinal() 和 valueOf() 方法位于 java.lang.Enum 类中：

- values() 返回枚举类中所有的值。
- ordinal()方法可以找到每个枚举常量的索引，就像数组索引一样。
- valueOf()方法返回指定字符串值的枚举常量。

```java
enum Sex
{ 
    MALE,
    FEMALE;
} 
  
public class Test 
{ 
    // 执行输出结果
    public static void main(String[] args) 
    {
        // 1.values() 方法返回一个枚举值的数组
        Sex[] sexes = Sex.values();
        for (Sex sex : sexes) {
            System.out.println(sex);

            // 2.ordinal()方法可以找到每个枚举常量的索引，就像数组索引一样。
            int index = sex.ordinal();
            System.out.println(sex + "的索引是：" + index);
        }


        // 使用 valueOf() 返回枚举常量，不存在的会报错 IllegalArgumentException
        System.out.println(Sex.valueOf("MALE"));
        System.out.println(Sex.valueOf("UNKNOWN"));
    } 
}
```

![](jvm学习笔记.assets/屏幕截图 2026-05-31 140425.png)



4.**枚举类的原理**：

Sex 本质上是一个类，MALE 和 FEMALE 是它的两个实例对象。

Sex 转换之后的代码：

- Sex 是一个 Class 类，继承于 Enum 父类，支持泛型；该类被 **final** 修饰，其**不能被继承**。
- Sex 内部有两个静态成员常量，对应 MALE 和 FEMALE，类型都是 Sex 类型。
- 并且 Sex 内部有一个静态代码块，负责给 MALE 和 FEMALE 做赋初值的操作：**new 了一个 Sex 对象**，调用了它的**带参构造方法**，将枚举成员的名称，及其编号（也可以说是位置）传入。
- 构造方法接收两个参数：枚举成员的名称、编号。
- 除此之外，静态代码块也会初始化 $VALUES，也就是 Sex 类的实例数组：将两个对象实列 MALE 和 FEMALE 放入其中。

```java
// 编译之后的代码：
public final class Sex extends Enum<Sex> {
    public static final Sex MALE;
    public static final Sex FEMALE;
    private static final Sex[] $VALUES;

    static {
        // new Sex 对象，调用带参构造方法，传入成员名称，编号
        MALE = new Sex("MALE", 0);
        FEMALE = new Sex("FEMALE", 1);
        $VALUES = new Sex[]{MALE, FEMALE};
    }

    // 带参构造，用于初始化成员名称、编号
    private Sex(String name, int ordinal) {
        super(name, ordinal);
    }

    public static Sex[] values() {
        return $VALUES.clone();
    }
    
    public static Sex valueOf(String name) {
    	return Enum.valueOf(Sex.class, name);
    }
}
```











## 7.try-with-resources

1.try-with-resources 是 Java 7 引入的语法糖，用于**自动关闭资源**，省去了熟悉 finally 块的步骤，避免因为遗忘导致资源泄漏。

2.**基本用法**：

```java
// 语法
try (资源变量 = 创建资源对象) {
    // 使用资源
} catch (Exception e) {
    // 异常处理
}
// 资源会自动关闭，不用写 finally 块
```

3.**传统写法，需要通过 finally 块手动释放资源。**

 **try-with-resources：无需书写 finally 块，自动执行释放操作。**

```java
// 传统写法（Java 6 及之前）
BufferedReader br = null;
try {
    br = new BufferedReader(new FileReader("test.txt"));
    String line = br.readLine();
    System.out.println(line);
} catch (IOException e) {
    e.printStackTrace();
} finally {
    // 手写 finally，释放资源
    if (br != null) {
        try {
            br.close();  // 还要处理关闭时的异常
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}

/************** 对比 ***************/

// try-with-resources（Java 7+）
try (BufferedReader br = new BufferedReader(new FileReader("test.txt"))) {
    String line = br.readLine();
    System.out.println(line);
} catch (IOException e) {
    e.printStackTrace();
}
// br自动关闭，无需 finally
```



4.其中资源对象需要实现 AutoCloseable 接口，例如 `InputStream`、`OutputStream`、`Connection`、`Statement`、`ResultSet` 等接口都实现了 `AutoCloseable`，使用 try-with-resources 可以不用写 finally 语句块，编译器会帮助生成关闭资源代码，例如：

```java
public class Candy9 {
    public static void main(String[] args) {
        try(InputStream is = new FileInputStream("d:\\1.txt")) {
            System.out.println(is);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

会被转换为：

```java
public class Candy9 {
    public static void main(String[] args) {
        // 1. 资源初始化（在 try 之前）
        InputStream is = new FileInputStream("d:\\1.txt");
        Throwable primary = null;  // 记录主异常
        
        try {
            System.out.println(is);
        } catch (Throwable t) {
            primary = t;   // 捕获主异常
            throw t;       // 继续抛出
        } finally {
            // 2. 资源关闭（带异常抑制）
            if (is != null) {
                if (primary != null) {
                    // 有关闭异常时，抑制它
                    try {
                        is.close();
                    } catch (Throwable suppressed) {
                        primary.addSuppressed(suppressed);  // 关键！
                    }
                } else {
                    // 没有主异常时，正常关闭
                    is.close();
                }
            }
        }
    }
}
```



5.为什么要设计一个 addSuppressed (Throwable e)（添加被压制异常）的方法呢？是为了防止异常信息的丢失（想想 try-with-resources 生成的 fianlly 中如果抛出了异常）：

```java
public class Test6 {
    public static void main(String[] args) {
        try (MyResource resource = new MyResource()) {
            int i = 1/0;
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}

class MyResource implements AutoCloseable {
    public void close() throws Exception {
        throw new Exception("close 异常");
    }
}
```

输出:

如以上代码所示，两个异常信息都不会丢。

```java
java.lang.ArithmeticException: / by zero
    at test.Test6.main(Test6.java:7)
    Suppressed: java.lang.Exception: close 异常
        at test.MyResource.close(Test6.java:18)
        at test.Test6.main(Test6.java:6)
```











## 8.方法重写时的桥接方法

1.子类在重写父类方法，或者实现接口方法时，对重写方法的返回值分为两种情况：

- 子父类的方法返回值完全一致。
- 子类方法的返回值可以是父类方法返回值的子类型。比如：

```java
class A {
    // 返回值类型：Number
    public Number m() {
        return 1;
    }
}

class B extends A {
    @Override
    // 子类 m 方法的返回值是 Integer ，是父类 m 方法返回值 Number 的子类
    public Integer m() {
        return 2;
    }
}
```

2.这时候就很奇怪，明明返回值都不一致，是怎么被允许的呢？

对于子类，编译器会做如下处理：

- 原返回值类型的方法会保留下来。
- 生成一个新的**桥接方法**，方法的**返回值与方法名**与父类方法**完全一致**。
- 桥接方法内部再间接调用了子类重写的方法，然后向上转型为父类方法的返回类型。

```java
class B extends A {
    public Integer m() {
        return 2;
    }

    // 此方法才是真正重写了父类 public Number m() 方法
    public synthetic bridge Number m() {
        // 调用 public Integer m()，向上转型为 Number
        return m(); 
    }
}
```



3.其中桥接方法比较特殊，仅对 Java 虚拟机可见，并且与原来的 `public Integer m()` 没有命名冲突，可以用下面反射代码来验证：

**Java 代码部分：**

```java
for (Method m : B.class.getDeclaredMethods()) {
    System.out.println(m);
}
```

**输出说明：**

```java
public java.lang.Integer test.candy.B.m()
public java.lang.Number test.candy.B.m()
```











## 9.匿名内部类

1.当我们需要使用某个接口的方法时，传统做法：写一个实现类，然后去实现接口，重写方法。

2.但是有些场景是：该接口的方法**只会用到一次**，之后基本上就不用了，**复用性就比较低**，写一个子类属于是大费周章，很麻烦，毕竟要写一堆样板代码。

比如：我就是想启动一个线程，执行打印操作。

传统做法：就得先创建 Runnable接口 的实现类，类中重写 run 方法。创建实现类对象，并传给 Thread。

```java
public class Demo6 {
    public static void main(String[] args) {
        Thread thread = new Thread(new RunnableImpl());
        thread.start();
    }
}

// 实现类
class RunnableImpl implements Runnable {

    @Override
    public void run() {
        System.out.println("run...");
    }
}

```

3.更方便的方式是使用**匿名内部类**简化，实现 run 方法。

Java 的匿名内部类允许我们创建一个没有名字的类，并同时实例化它。这样的类通常用于实现一个接口或继承一个类。它的优势在于不必显式定义一个类，这样可以直接将类的实现细节写在构造函数内部。

```java
public class Demo6 {
    public static void main(String[] args) {
        Runnable runnable = new Runnable() {
            @Override
            public void run() {
                System.out.println("run...");
            }
        };
    }
}

```

该代码被编译器转换为：

- 编译器会而额外生成一个类，类名一般是外部类名+$+数字。
- 类中包含一个无参构造，并重写了 Runnable 的 run 方法。
- 之后创建这个实现类的对象，并赋值给 runnable 变量。

```java
// 额外生成的类
final class Candy11$1 implements Runnable {
    Candy11$1() {
    }
    public void run() {
        System.out.println("ok");
    }
}

public class Candy11 {
    public static void main(String[] args) {
        Runnable runnable = new Candy11$1();
    }
}
```



**4.更复杂的场景：引用局部变量的匿名内部类。**

有些场景是：需要在匿名内部类的内部使用一些外部的方法的局部变量，在 Java 中规定，这些变量必须是最终变量（不可变，被 final 修饰）。
下面我们来展示一个引用局部变量的示例：

```java
public class Main {
    public static void main(String[] args) {
        final String message = "Hello, World!";
        
        Runnable runnable = new Runnable() {
            @Override
            public void run() {
                System.out.println(message);
            }
        };

        new Thread(runnable).start();
    }
}
```
在这个示例中，我们定义了一个局部变量 message，并在匿名内部类中引用了它。由于 message 被声明为 final，因此它在内部类中是有效的。



5.**未被声明为 final 的局部变量**
如果我们尝试引用一个非 final 的局部变量，编译器会报错。来看一个示例：

```java
public class Main {
    public static void main(String[] args) {
        String message = "Hello, World!";
        
        Runnable runnable = new Runnable() {
            @Override
            public void run() {
                System.out.println(message); // 编译错误
            }
        };

        new Thread(runnable).start();
    }
}
```
在上述代码中，message 变量并没有声明为 final，所以在匿名内部类中引用它是不被允许的。



**6.局部变量的效果级 final**
从 Java 8 开始，局部变量即便没有显式声明为 final，如果其值没有在内部类中被修改，那么该变量也视为效果上是 final 的。让我们再看一个例子：

```java
public class Main {
    public static void main(String[] args) {
        String message = "Hello, World!";
        
        Runnable runnable = new Runnable() {
            @Override
            public void run() {
                System.out.println(message); // 可以正常使用
            }
        };

        new Thread(runnable).start();
        // message = "New Message"; // 这将导致编译错误
    }
}
```

在这个示例中，虽然 message 变量没有声明为 final，但我们并没有在匿名内部类中对它进行修改，这使得它的值可以被访问。



7.那它又是怎样实现的呢？

```java
public class Candy11 {
    public static void test(final int x) {
        Runnable runnable = new Runnable() {
            @Override
            public void run() {
                System.out.println("ok:" + x);
            }
        };
    }
}
```

该代码被编译器转换为：

- 可以看到，生成的匿名类的内部多了一个 `val$x`字段。
- 因为这是一个额外的类，他要是想在运行的时候用到外部的变量，就得存储起来。
- 通过匿名类的构造方法，将外部变量赋值给`val$x`字段，变量值就保存在该字段中了。
- 将来用到的就是自己内部的这个属性了，而不是外部的了。
- 使用的时候，将局部变量传入匿名类的构造方法，创建匿名类的对象，赋值给引用变量。

**重点：**

- 这也就是为什么，Java 要求匿名内部类引用的外部变量必须是**最终变量**，因为其在匿名类的构造方法做完赋值操作之后，外部变量的修改结果就对匿名类不可见了，如果可变，修改之后，匿名类中的`val$x`属性是没有机会更新的。
- 他唯一的赋值操作就是在调用构造方法赋初值的时候。
- 这必然会导致匿名类中的变量副本与实际值不一致的问题。

```java
final class Candy11$1 implements Runnable {
    int val$x;
    Candy11$1(int x) {
        this.val$x = x;
    }
    public void run() {
        System.out.println("ok:" + this.val$x);
    }
}

public class Candy11 {
    public static void main(String[] args) {
        final int x = 10；
        Runnable runnable = new Candy11$1(x);
    }
}
```















# 八.类加载阶段

类加载是 JVM 将 `.class` 文件中的字节码加载到内存中，并转化为 Java 类（`java.lang.Class` 实例）的过程。

类加载分为三个阶段：加载、链接、初始化。

![](jvm学习笔记.assets/提取图片文字 (1)-1780305977775-8.png)







## 1.加载

- Java 文件在经过编译之后，要将类的字节码转换为方法区的运行时**数据结构**。

- 底层内部采用 C++ 的数据结构 `instanceKlass` 描述 Java 的**类元数据**，它的重要 field 有：

  - `_java_mirror` ： Java 的类镜像，类似 C++ 与 Java 数据结构之间的桥梁。
    - 我们知道，加载阶段，类元数据会被加载至元空间，底层对应一个数据结构`instanceKlass`，但 Java 是不能直接访问这个类的数据结构的，只能通过镜像间接访问。
    
    - 例如对 String 来说，这个镜像就是 `String.class`，即 String 的类对象，可以理解为把 String 类再向上抽象了（对象向上抽象是类，这里是把类再向上抽象）。
    - 作用是把 klass 暴露给 Java 使用。我们不能直接访问 String 的 Klass，但是能访问 Stirng.class，Stirng.class 能访问 Klass，String.class 与 Klass 之间互相持有对方的指针。
    
  - `_super` ：父类
  
  - `_fields` ：成员变量
  
  - `_methods` ：方法
  
  - `_constants` ：常量池
  
  - `_class_loader` ：类加载器
  
  - `_vtable` ：虚方法表（多态）
  
  - `_itable` ：接口方法表
  
- 如果这个类还有父类没有加载，先加载父类。

- 加载和链接可能是交替运行的。

**注意**

- `instanceKlass` 这样的【元数据】是存储在方法区（1.8 后的元空间内），但 `_java_mirror` 是存储在堆中。
- 可以通过前面介绍的 HSDB 工具查看。

------

加载阶段，将类的字节码加载到元空间，对应`instanceKlass`这种数据结构。与此同时，在 JVM 的堆中，生成`_java_mirror`镜像，即`java.lang.Class` 对象，且双方互相持有对方的指针地址。它是 Java 中**所有类的运行时入口**，每个类被加载后，JVM 都会在**堆**中创建一个唯一的 `Class` 对象，作为该类在运行时的“代言人”。

当 new 类的实例的时候，对象对象头中`Klass Pointer`就会记录堆中的`java.lang.Class` 对象，即类对象，类对象中记录了元空间中的 `instanceKlass`类元数据的地址，这样就能间接的访问到它了。

![](jvm学习笔记.assets/屏幕截图 2026-05-31 213442.png)











## 2.链接

链接阶段又分为三个小阶段：



### 验证

验证类是否符合 JVM 规范，进行安全性检查，包括：

- 文件格式验证（Class 文件格式检查）
- 元数据验证（字节码语义检查）
- 字节码验证（程序语义检查）
- 符号引用验证（类的正确性检查）

![](jvm学习笔记.assets/class-loading-process-verification.png)

用 UE 等支持二进制的编辑器修改 HelloWorld.class 的魔数，在控制台运行，就会报错。

```java
E:\git\jvm\out\production\jvm>java cn.itcast.jvm.t5.HelloWorld
Error: A JNI error has occurred, please check your installation and try again
Exception in thread "main" java.lang.ClassFormatError: Incompatible magic value 3405691578
in class file cn/itcast/jvm/t5/HelloWorld
        at java.lang.ClassLoader.defineClass1(Native Method)
        at java.lang.ClassLoader.defineClass(ClassLoader.java:763)
        at java.security.SecureClassLoader.defineClass(SecureClassLoader.java:142)
        at java.net.URLClassLoader.defineClass(URLClassLoader.java:467)
        at java.net.URLClassLoader.access$100(URLClassLoader.java:73)
        at java.net.URLClassLoader$1.run(URLClassLoader.java:368)
        at java.net.URLClassLoader$1.run(URLClassLoader.java:362)
        at java.security.AccessController.doPrivileged(Native Method)
        at java.net.URLClassLoader.findClass(URLClassLoader.java:361)
        at java.lang.ClassLoader.loadClass(ClassLoader.java:424)
        at sun.misc.Launcher$AppClassLoader.loadClass(Launcher.java:331)
        at java.lang.ClassLoader.loadClass(ClassLoader.java:357)
        at sun.launcher.LauncherHelper.checkAndLoadMain(LauncherHelper.java:495)
```











### 准备

**准备阶段是正式为类变量（static 变量）分配内存，并设置类变量初始值的阶段**，这些内存都将在**方法区**中分配。对于该阶段有以下几点需要注意：

- 准备：为 static 变量分配空间，设置默认值（int 的默认值为0，等等...，如果该静态变量没有显示赋值的话）。
- static 变量在 JDK 7 之前存储于方法区的`instanceKlass`末尾，从 JDK 7 开始，存储于堆中`_java_mirror`末尾。
- static 变量**分配空间**和**赋值**是**两个步骤**，**分配空间在准备阶段完成**，**赋值在之后的初始化阶段通过构造方法完成**。
- 如果 static 变量是 final 的基本类型，或是 String，由于其具有确定性不可变，那么编译阶段值就确定了，赋值在**准备阶段**完成。
- 如果 static 变量是 final 的，但属于**引用类型**，那么赋值也会在**初始化阶段**完成。

![](jvm学习笔记.assets/提取图片文字 (2)-1780322772667-1.png)











### 解析

1.**解析阶段是虚拟机将常量池内的符号引用解析为直接引用的过程**。

符号引用仅仅只是个符号，JVM 根本不知道类中的方法，成员变量在内存当中的真实地址。只有其被解析为直接引用时，JVM 才能知道真实的内存地址。

![](jvm学习笔记.assets/8f65d8fa48434f5ea8cc46fda58b0dd9.png)

以如下代码为列：

类的初始化属于**懒惰初始化**，即某个类用到的时候，才进行初始化。例如：类C使用时，才会初始化。类D不用的时候是不进行初始化的。

```java
/**
 * 解析的含义
 */
public class Load2 {
    public static void main(String[] args) throws ClassNotFoundException, IOException {
        ClassLoader classloader = Load2.class.getClassLoader();
        // loadClass 方法不会导致类的解析和初始化
        Class<?> c = classloader.loadClass("cn.itcast.jvm.t3.load.C");
        
        System.in.read();
    }
}

class C {
    D d = new D();
}

class D {
}
```

------

2.需要注意的是：我们得到 Load2 的类加载器，并调用`loadClass`类加载方法，加载了类 C，但这只是加载，并没有解析及初始化类C 对象，所以类C 内部的 new D( ) 操作是不会执行的，类D不会被加载，更不会被初始化。

3.通过 HSDB，我们可以看到，类C的常量池信息中，包含一个类D，但其被标记为`UnresolvedClass`，即未加载的类，这证明加载阶段，类C内部的类D是没有被加载的。

![](jvm学习笔记.assets/屏幕截图 2026-06-01 143410.png)

------

4.如果**直接创建类C的对象**，情况就不一样了。

创建对象的时候，经过了**加载、链接、初始化**。

初始化阶段，类C中的类D就会被加载，并初始化创建类D对象。

```java
/**
 * 解析的含义
 */
public class Load2 {
    public static void main(String[] args) throws ClassNotFoundException, IOException {
        new C();
        System.in.read();
    }
}

class C {
    D d = new D();
}

class D {
}
```

可以看到，类D已经被加载了，并完成了初始化，实际知道了实例的地址。

![](jvm学习笔记.assets/屏幕截图 2026-06-01 144259.png)













## 3.初始化

1.**初始化阶段是执行初始化方法 `<clinit> ()`方法的过程，是类加载的最后一步，这一步 JVM 才开始真正执行类中定义的 Java 程序代码(字节码)**。

- **为静态变量赋真实初始值**（静态变量显示赋值，不是默认零值）
- 执行静态代码块

> 说明：`<clinit> ()`方法是编译之后自动生成的。

2.对于`<clinit> ()` 方法的调用，虚拟机会确保这个类的【构造方法】的线程安全。因为 `<clinit> ()` 方法是带锁线程安全，所以在多线程下进行类初始化可能会引起多个线程阻塞，并且这种阻塞很难被发现。

![](jvm学习笔记.assets/5c6d13186be74be298e8071a83634607.png)

------

**3.发生的时机**

概括得说，类初始化是【懒惰的】

- main 方法所在的类，总会被首先初始化
- 首次访问这个类的静态变量或静态方法时
- 子类初始化，如果父类还没初始化，会引发父类的初始化，并且父类的初始化发生在子类之前
- 子类访问父类的静态变量，只会触发父类的初始化
- Class.forName
- new 会导致初始化

不会导致类初始化的情况

- 访问类的 static final 静态常量（基本类型和字符串）不会触发初始化
- 访问类对象.class 不会触发初始化
- 创建该类的数组不会触发初始化
- 调用类加载器的 loadClass 方法
- Class.forName 的参数 2 为 false 时











## 4.使用

1.以上便是类加载的三个大阶段，此时内存中已经创建好我们需要的类对象了。

2.但我们通过 new 创建类的对象的时候，JVM 便能通过堆中的 Class 对象，间接访问到方法区中的类元数据，创建好该类的对象，供我们去使用。

![](jvm学习笔记.assets/f71c987f68c54263a33728686e3bf9b1.png)













## 5.练习



### 练习1

分析，使用 a, b, c 这三个常量是否会导致 E 初始化：

```java
public class Load4 {
    public static void main(String[] args) {
        System.out.println(E.a);
        System.out.println(E.b);
        System.out.println(E.c);
    }
}

class E {
    public static final int a = 10;
    public static final String b = "hello";
    public static final Integer c = 20;
}
```

结论：

（1）a为静态**基本类型常量**，b**字符串常量**，它俩在准备阶段就能确定大小，不会发生E的初始化。

可以看到，E并没有执行执行静态代码块的内容，因为没有被初始化。

![](jvm学习笔记.assets/屏幕截图 2026-06-01 152028.png)

------

（2）虽然c也是静态常量，但因为是**引用数据类型**，并且将20赋值给c，底层需要一个自动装箱的动作，调用`Integer.valueOf`，需要在初始化之后完成。

所以c会触发E的初始化。

![](jvm学习笔记.assets/屏幕截图 2026-06-01 152420.png)









### 练习2

1.使用懒惰初始化实现单例模式：

懒惰初始化：某个类用到时，才完成初始化操作。

单例模式：该类只能有一个实例对象。



2.实现思路：

- 首先需要限制类的构造方法的权限，得是`private`，否则类的外部能随意创建类的实例，不符合单例模式。
- 可以利用类加载机制，我们将创建类的实列，这一步操作，放到某个类X的内部。
- 只有当我们尝试加载X，调用创建操作类的时候，类X才会加载并初始化，并初始化我们需要的类。

```java
package D4;

public class SingletonPattern {
    public static void main(String[] args) {
        Singleton.test();
/*        Singleton instance1 = Singleton.getInstance();
        Singleton instance2 = Singleton.getInstance();*/
    }
}

class Singleton {
    // 限制类内调用
    private Singleton(){};

    // 静态内部类
    private static class LazyLoader {
        private static final Singleton SINGLETON= new Singleton();

        static {
            System.out.println("LazyLoader init...");
        }
    }

    public static Singleton getInstance() {
        // 懒惰加载：第一次调用是才会加载、链接、初始化 LazyLoader，并初始化 Singleton 实列
        return LazyLoader.SINGLETON;
    }

    public static void test() {
        System.out.println("Singleton init...");
    }
}
```



3.可以看到，当我们调用`Singleton.test();`时，LazyLoader 实际上并没有被加载，，因为压根没用到他，static 代码块的打印操作并没有被执行，SINGLETON 没有被初始化。

![](jvm学习笔记.assets/屏幕截图 2026-06-01 171019.png)

------

4.只有当我们第一次调用`getInstance`时，才会加载 LazyLoader，并初始化 Singleton 实例。

```java
public class SingletonPattern {
    public static void main(String[] args) {
        Singleton.test();
        Singleton instance1 = Singleton.getInstance();
        Singleton instance2 = Singleton.getInstance();
    }
}

class Singleton {
    // 限制类内调用
    private Singleton(){};

    // 静态内部类
    private static class LazyLoader {
        private static final Singleton SINGLETON= new Singleton();

        static {
            System.out.println("LazyLoader init...");
        }
    }

    public static Singleton getInstance() {
        // 懒惰加载：第一次调用是才会加载、链接、初始化 LazyLoader，并初始化 Singleton 实列
        return LazyLoader.SINGLETON;
    }

    public static void test() {
        System.out.println("Singleton init...");
    }
}
```

即使我们调用了两次 `getInstance`，也只是创建了一个 Singleton 实例，符合单例模式。

![](jvm学习笔记.assets/屏幕截图 2026-06-01 171313.png)













# 九.类加载器

1.我们编写的任何 Java 程序在经过编译之后，都是要放到 JVM 上运行的。但是编译之后的字节码此时还并未进入 JVM 的内存中，所以需要一种工具，将字节码读入 JVM 的内存并转换成数据结构，这就是类加载器。

2.**类加载器的主要作用就是动态加载 Java 类的字节码（ `.class` 文件）到 JVM 中（在内存中生成一个代表该类的 `Class` 对象）**。

**3.类加载器会通过二进制流的方式获取到字节码文件的内容，将获取到的数据交给 Java 虚拟机，虚拟机会在方法区和堆上生成对应的对象保存字节码信息**，是**类加载阶段的执行者**。

- 类加载器是一个负责加载类的对象，用于实现类加载过程中的**加载**这一步。
- 每个 Java 类都有一个引用指向加载它的 `ClassLoader`。
- 数组类不是通过 `ClassLoader` 创建的（数组类没有对应的二进制字节流），是由 JVM 直接生成的。

![](jvm学习笔记.assets/9afa19b20d0449b8b3a07ba43ac130dc.png)

3.根据层级关系，可以将类加载器分为：

以 JDK 8 为例：

| 名称                    | 加载哪的类            | 说明                          |
| ----------------------- | --------------------- | ----------------------------- |
| Bootstrap ClassLoader   | JAVA_HOME/jre/lib     | 无法直接访问                  |
| Extension ClassLoader   | JAVA_HOME/jre/lib/ext | 上级为 Bootstrap，显示为 null |
| Application ClassLoader | classpath             | 上级为 Extension              |
| 自定义类加载器          | 自定义                | 上级为 Application            |

![](jvm学习笔记.assets/提取图片文字 (3).png)













## 1.启动类加载器

1.**`BootstrapClassLoader`(启动类加载器)**：最顶层的加载类，由 C++实现，**无法在Java代码中直接获取到**，通常表示为 null，并且没有父级。

主要用来加载 JDK 内部的核心类库（ `%JAVA_HOME%/jre/lib`目录下的 `rt.jar`、`resources.jar`、`charsets.jar`等 jar 包和类，如：String, ArrayList, Thread, IO, NIO等）以及被 `-Xbootclasspath`参数指定的路径下的所有类。

 **拓展一下：**

- **`rt.jar`**：rt 代表 “RunTime”，`rt.jar`是 Java 基础类库，包含 Java doc 里面看到的所有的类的类文件。也就是说，我们常用内置库 `java.xxx.*`都在里面，比如`java.util.*`、`java.io.*`、`java.nio.*`、`java.lang.*`、`java.sql.*`、`java.math.*`。



2.比如：我们尝试获取加载 String 的类加载器：

- 如果获取到的 `ClassLoader` 为`null`的话，那么该类加载器的父类加载器是 `BootstrapClassLoader` 。

- **为什么获取到 `ClassLoader` 为`null`就是 `BootstrapClassLoader` 加载的呢？** 这是因为`BootstrapClassLoader` 由 C++ 实现，由于这个 C++ 实现的类加载器在 Java 中是没有与之对应的类的，所以拿到的结果是 null。

```java
/**
 * 启动类加载器案例
 */
public class BootstrapClassLoaderDemo {
    public static void main(String[] args) throws IOException {
        //通过String类获取到它的类加载器。String.class 取到当前堆上的class对象
        ClassLoader classLoader = String.class.getClassLoader();
        System.out.println(classLoader);   //输出null

        //让程序不再退出
        System.in.read();
    }
}

```

输出：可以看到确实是 null。

![](jvm学习笔记.assets/屏幕截图 2026-06-02 151128.png)





2.也可以通过一些 JVM 指令，能将我们自定义的类 Java 类交由`BootstrapClassLoader`加载：

```java
public class F {
    static {
        System.out.println("bootstrap F init");
    }
}
```

执行：

```java
public class Load5_1 {
    public static void main(String[] args) throws ClassNotFoundException {
        // 在运行时动态加载一个类，并返回该类的 Class 对象。
        Class<?> aClass = Class.forName("cn.itcast.jvm.t3.load.F");
        // 获取类加载器
        System.out.println(aClass.getClassLoader());
    }
}
```



3.BootstrapClassLoader 会加载通过 `-Xbootclasspath` 参数指定的路径：

```java
E:\git\jvm\out\production\jvm>java -Xbootclasspath/a:. cn.itcast.jvm.t3.load.Load5_1
bootstrap F init
null
```

- `-Xbootclasspath` 表示设置 `bootclasspath`

- 其中 `/a:.` 表示将当前目录追加至 `bootclasspath` 之后

- 可以用这个办法替换核心类

  - `java -Xbootclasspath:<new bootclasspath>`
  - `java -Xbootclasspath/a:<追加路径>`
  - `java -Xbootclasspath/p:<追加路径>`

  









接下来介绍一下**扩展类加载器**和**应用程序加载器**：

- 扩展类加载器和应用程序类加载器都是JDK中提供的、**使用Java编写**的类加载器。
- **它们的源码都位于sun.misc.Launcher中，是一个静态内部类**。继承自URLClassLoader，具备通过目录或者指定jar包将字节码文件加载到内存中的能力。

![](jvm学习笔记.assets/Java类加载器相关代码执行.png)







## 2.扩展类加载器

**1.`Extension ClassLoader`（扩展类加载器、Java实现）**：主要加载`JAVA_HOME/jre/lib/ext`目录下的 jar 包和类以及被 `java.ext.dirs` 系统变量所指定的路径下的所有类，如：加密、扩展文件系统、脚本引擎等。

2.来看以下代码：

```java
package cn.itcast.jvm.t3.load;

public class G {
    static {
        System.out.println("classpath G init");
    }
}
```

```java
public class Load5_2 {
    public static void main(String[] args) throws ClassNotFoundException {
        Class<?> aClass = Class.forName("cn.itcast.jvm.t3.load.G");
        System.out.println(aClass.getClassLoader());
    }
}
```

3.正常情况下，我们编写的 Java类以及第三方的 Jar 包都是由应用程序加载器（Application ClassLoader）加载，所以此处打印的加载器肯定是应用程序加载器。

```cmd
classpath G init
sun.misc.Launcher$AppClassLoader@18b4aac2
```



4.但是如果我们将该程序打成 JAR 包，放到 ext 目录后运行（不推荐，尽量不要更改原始文件目录），类加载器就不一样了：

```cmd
# 编译
javac -d . G.java

# 打包成 jar（注意要保持包路径结构）
jar cvf g.jar cn/itcast/jvm/t3/load/G.class

# 1. 复制 jar 到扩展目录
cp g.jar $JAVA_HOME/jre/lib/ext/

# 2. 运行（此时不需要指定 -cp，因为 ext 目录是自动加载的）
java cn.itcast.jvm.t3.load.Load5_2
```

可以看到，此时类加载器已经变成了扩展类加载器：

```cmd
G class initialized
sun.misc.Launcher$ExtClassLoader@15db9742   # ← ExtClassLoader！
```



5.这里有个细节，Java 9 引入模块化系统之后，废弃了传统的 `jre/lib/ext` 扩展机制，原先的`Extension ClassLoader`加载器相应改名为 `Platform ClassLoader`。











## 3.应用程序类加载器

1.**`AppClassLoader`(应用程序类加载器)**：面向我们用户的加载器，负责加载当前应用 classpath 下的所有 jar 包和类，也就是我们自己写的类，还有第三方Jar包的类。

```java
package cn.itcast.jvm.t3.load;

public class G {
    static {
        System.out.println("classpath G init");
    }
}
```

```java
public class Load5_2 {
    public static void main(String[] args) throws ClassNotFoundException {
        Class<?> aClass = Class.forName("cn.itcast.jvm.t3.load.G");
        System.out.println(aClass.getClassLoader());
    }
}
```

打印：应用程序加载器

```java
classpath G init
sun.misc.Launcher$AppClassLoader@18b4aac2
```











## 4.双亲委派模式

1.双亲委派模式是一种发生在**类加载器加载类时，查找类的规则**。简单来说，当一个类加载器需要加载某个类时，它不会先自己尝试加载，而是先把这个任务委托给它的 “父加载器”；如果父加载器也无法加载，再由自己尝试加载。

```
【检查阶段】自下而上                    【加载阶段】自上而下

    自定义加载器                             Bootstrap
         ↑ ① 委托                               ↓ ⑤ 加载
    AppClassLoader                           ExtClassLoader
         ↑ ② 委托                               ↓ ⑥ 加载
    ExtClassLoader                           AppClassLoader
         ↑ ③ 委托                               ↓ ⑦ 加载
    Bootstrap ClassLoader                   自定义加载器
         ↑ ④ 检查缓存
         
检查完成，开始加载（找到第一个能加载的）
```



2.以`ClassLoader`中的`loadClass`方法为例：

类加载器加载类时，**实际调用的是 `ClassLoader.loadClass()` 方法**。

其遵循的就是双亲委派模式

```java
protected Class<?> loadClass(String name, boolean resolve)
    throws ClassNotFoundException
{
    synchronized (getClassLoadingLock(name)) {
        //首先，检查该类是否已经加载过
        Class c = findLoadedClass(name);
        if (c == null) {
            //如果 c 为 null，则说明该类没有被加载过
            long t0 = System.nanoTime();
            try {
                if (parent != null) {
                    //当父类的加载器不为空，则通过父类的loadClass来加载该类
                    c = parent.loadClass(name, false);
                } else {
                    //当父类的加载器为空，则调用启动类加载器来加载该类
                    c = findBootstrapClassOrNull(name);
                }
            } catch (ClassNotFoundException e) {
                //非空父类的类加载器无法找到相应的类，则抛出异常
            }

            if (c == null) {
                //当父类加载器无法加载时，则调用findClass方法来加载该类
                //用户可通过覆写该方法，来自定义类加载器
                long t1 = System.nanoTime();
                c = findClass(name);

                //用于统计类加载器相关的信息
                sun.misc.PerfCounter.getParentDelegationTime().addTime(t1 - t0);
                sun.misc.PerfCounter.getFindClassTime().addElapsedTimeFrom(t1);
                sun.misc.PerfCounter.getFindClasses().increment();
            }
        }
        if (resolve) {
            //对类进行link操作
            resolveClass(c);
        }
        return c;
    }
}
```



3.**双亲委派的执行流程**：分为两个过程

注意：每个Java实现的类加载器中保留了一个成员变量叫“父”（Parent）类加载器。

![](jvm学习笔记.assets/屏幕截图 2026-06-02 214929.png)



**查询过程：**

1. 当类加载器加载一个类的时候，会先在本类加载器的缓存里查找该类，判断当前类是否被加载过
   - 如果能找到该类对象，证明该类已经加载了，则直接返回该类对象
2. 如果未加载，那它不会自己去尝试加载这个类，会判断自己有无上级的类加载器
   - 如果有，则是把这个请求委派给上级的类加载器去完成（调用父加载器 `loadClass()`方法来加载类）
3. 上级的类加载器同样也会先判断自己是否加载过该类
   - 如果是，则返回该类对象
4. 如果没有，则再向上委托，所有的请求最终都会传送到顶层的启动类加载器 `BootstrapClassLoader` 中
5. 如果`BootstrapClassLoader`也未加载，就由`BootstrapClassLoader`自上而下开始加载该类。



**加载过程：**

只有当父加载器反馈自己无法完成这个加载请求（它的搜索范围中没有找到所需的类）时，子加载器才会尝试自己去加载（调用自己的 `findClass()` 方法来加载类）。

1. 在**启动类加载器**的加载路径中查询该类，如果找到，就加载并返回对象，并将对象加入到缓存中，如果找不到则交给**扩展类加载器**
2. 在**扩展加载器**的加载路径中查询该类，如果找到，就加载并返回对象，并将对象加入到缓存中，如果找不到则交给**应用程序类加载器**
3. 在**应用程序类加载器**中查找并加载类，如果能找到就加载并返回对象，并将对象加入到缓存中，如果找不到则交给**自定义类加载器**
4. 在**自定义类加载器查找**中查找并加载类，如果能找到就加载并返回对象，并将对象加入到缓存中
5. 如果直到最后都未找到，则抛出：`ClassNotFoundException`异常

所以说，双亲委派模式是自下而上检查，自上而下加载的。

![](jvm学习笔记.assets/d098a68482214e3c8e4111ad5b73bb31.png)



4.我们以这个Demo为例，看看它被加载的时候，双亲委派模式的执行流程。

```java
public class Test {
    public static void main(String[] args) {
        // 加载我们自己写的类
        ClassLoader loader = Test.class.getClassLoader();
        System.out.println("Test类的加载器: " + loader);
        System.out.println("父加载器: " + loader.getParent());
        System.out.println("祖父加载器: " + loader.getParent().getParent());
    }
}
```

```java
Test类的加载器: jdk.internal.loader.ClassLoaders$AppClassLoader@...
父加载器: jdk.internal.loader.ClassLoaders$PlatformClassLoader@...
祖父加载器: null   ← null 代表 Bootstrap ClassLoader
```

加载 `Test` 类时的完整流程：

```java
【检查阶段】自下而上
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. AppClassLoader 收到加载 Test 类的请求
   └── 先查自己的缓存 → 没有

2. AppClassLoader 委托给父加载器 PlatformClassLoader
   └── PlatformClassLoader 查缓存 → 没有

3. PlatformClassLoader 委托给父加载器 Bootstrap
   └── Bootstrap 查缓存 → 没有
   └── Bootstrap 在自己的核心库路径查找 → 找不到（Test不是核心类）


【加载阶段】自上而下
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

4. Bootstrap 找不到，返回给 PlatformClassLoader

5. PlatformClassLoader 在自己的扩展路径查找 → 找不到
   └── 返回给 AppClassLoader

6. AppClassLoader 在自己的 classpath 路径查找 → ✅ 找到了！
   └── 加载 Test 类，存入缓存，返回 Class 对象
```

![](jvm学习笔记.assets/加载Test类流程.png)



5.这里有个细节，Java 9 引入模块化系统之后，废弃了传统的 `jre/lib/ext` 扩展机制，原先的`Extension ClassLoader`加载器相应改名为 `Platform ClassLoader`。

6.双亲委派模式的**好处**：

- 通过双亲委派机制可以避免某一个类被重复加载，由于其委派的特性，加载时总会先从父类加载器中获取类对象，避免同一个类被重复类加载。
- 为了安全，保证类库API不会被修改。
  - 双亲委派优先让 Bootstrap 加载核心类，用户自定义的同名类永远不会被加载。















## 5.线程上下文类加载器

1.在介绍什么是**线程上下文类加载器**之前，我们先看这样一段场景。

2.我们平成使用最多的持久层框架 MyBatis、MyBatis-Plus，底层实际上都是对 **JDBC** 进行的封装，当使用这些框架的时候，其实都是在间接的调用 **JDBC 的 API**。



3.先来看一个反常识的现象：我们在使用 JDBC 时，都需要加载 Driver 驱动，不知道你注意到没有，不写：

```java
Class.forName("com.mysql.jdbc.Driver")
```

也是可以让 com.mysql.jdbc.Driver 正确加载的，你知道是怎么做的吗？



4.让我们追踪一下**源码**：

```java
public class DriverManager {

    // 注册驱动的集合
    private final static CopyOnWriteArrayList<DriverInfo> registeredDrivers
        = new CopyOnWriteArrayList<>();

    // 初始化驱动
    static {
        loadInitialDrivers();
        println("JDBC DriverManager initialized");
    }
}
```

可以看到在`DriverManager`内部有一个静态代码块，调用了`loadInitialDrivers();`方法，这其实就是在加载 Driver 驱动。



5.那我们就来看看，**DriverManager** 到底是由哪个类加载器加载的：

```java
System.out.println(DriverManager.class.getClassLoader());
```

```java
// 打印结果
null
```

可以看到，打印结果为 null，前面我也说了，如果为 null，则它是由`BootstrapClassLoader`启动类加载器加载的。

但这个时候问题就来了，DriverManager 是由**启动类加载器**加载的，它的扫描路径是`%JAVA_HOME%/jre/lib`，而`mysql-connector-java-5.1.47.jar`由于是第三方的 JAR 包，肯定位于 ClassPath 目录下，显然是不在启动类加载器的扫描加载范围内，那既然不在，DriverManager 的静态代码块又是怎样正确加载 MySQL 的驱动`com.mysql.jdbc.Driver`的呢？

------



6.关键点肯定在于 DriverManager 静态块的`loadInitialDrivers();`这个方法，我们来重点分析一下：

 `loadInitialDrivers();`负责初始化驱动，源码（简化版本）：

```java
private static void loadInitialDrivers() {
    // 1. ServiceLoader 机制
    AccessController.doPrivileged(new PrivilegedAction<Void>() {
        public Void run() {
            ServiceLoader<Driver> loadedDrivers = ServiceLoader.load(Driver.class); // 重点
            Iterator<Driver> driversIterator = loadedDrivers.iterator();
            try {
                while (driversIterator.hasNext()) {
                    driversIterator.next();
                }
            } catch (Throwable t) {
            }
            return null;
        }
    });
    
    // 2. jdbc.drivers 系统属性
    String drivers = System.getProperty("jdbc.drivers");
    // ... 解析并 Class.forName
}
```

`loadInitialDrivers()` 内部主要做了两件事：

1. 通过 `ServiceLoader` 机制加载驱动

2. 通过 `jdbc.drivers` 系统属性加载

   

6.`loadInitialDrivers()` 内部核心逻辑：

```java
ServiceLoader<Driver> loadedDrivers = ServiceLoader.load(Driver.class);
```

重点看 `ServiceLoader.load()` 的实现：

```java
public static <S> ServiceLoader<S> load(Class<S> service) {
    ClassLoader cl = Thread.currentThread().getContextClassLoader();
    return ServiceLoader.load(service, cl);
}
```

**关键点：**

- 它没有使用 `DriverManager` 自己的类加载器（Bootstrap）
- 而是使用了**当前线程的上下文类加载器**
- 在普通 Java 应用中，这个类加载器默认是 `AppClassLoader`（系统类加载器）

`AppClassLoader` 的扫描路径包括 **ClassPath**，因此可以找到：

- `mysql-connector-java-xxx.jar`
- 其中的 `META-INF/services/java.sql.Driver` 配置文件
- 配置文件里写着 `com.mysql.jdbc.Driver`

于是驱动被加载，并在其静态块中调用 `DriverManager.registerDriver()`，完成注册。

**核心就在于：线程上下文类加载器（Thread Context ClassLoader）**

------







7.**线程上下文类加载器是 Java 为每个线程关联的一个类加载器引用，它允许父类加载器加载的代码“反过来”调用子类加载器加载的类，从而打破双亲委派模型的单向性。**

8.获取与设置

```java
// 获取
ClassLoader cl = Thread.currentThread().getContextClassLoader();

// 设置
Thread.currentThread().setContextClassLoader(myClassLoader);
```



9.为什么需要它

1.**打破双亲委派模型的局限性：**

- 双亲委派：子加载器 -> 父加载器，单向向上
- 问题：父加载器加载的代码，想调用子加载器的类时，无法直接访问
- 完全可以理解为：线程上下文类加载器就像是父加载器的"代理人"，默认情况下这个代理人是 `AppClassLoader`（应用程序类加载器），父加载器拿到它后，就可以把"自己加载不了的任务"委托给它去完成。

2.**典型场景（SPI 机制）：**

- 接口（如 `java.sql.Driver`）在 **rt.jar**，由 Bootstrap 加载
- 实现（如 `com.mysql.jdbc.Driver`）在 ClassPath，由 AppClassLoader 加载
- 接口方的代码（`DriverManager`）需要找到并实例化实现类

3.**解决方案：**

- 接口方不直接加载实现类
- 而是通过 `Thread.currentThread().getContextClassLoader()` 获取“能加载到实现类的加载器”
- 把加载动作委托出去













## 6.自定义类加载器

1.Java内置的类加载器如果都不满足于我们加载类的需求，我们就可以自定义一个类加载器，通常有以下几种情况：

- **扩展类加载源**

  某些类不在 JVM 提供的任何类加载器的加载范围内，可以自定义类加载器从数据库、网络等非 classpath 位置加载类。

- **实现类隔离**

  Web 容器（如 Tomcat）多应用部署时，避免不同版本依赖类冲突，比如应用程序A依赖了一个三方 jar 的1.0.0版本， 应用程序B依赖了同一个三方 jar 的版本1.1.0, 他们使用了同一个类`User.class`， 这个类在两个版本 jar 中有内容上的差别，如果不做隔离处理的话，程序A加载了1.0.0版本中的`User.class`，此时程序B也去加载时，发现已经有了`User.class,` 它实际就不会去加载1.1.0版本中的User.class,

  Web 应用类加载器优先加载自身类，打破双亲委派实现隔离。

- **保护源码安全**

  对加密编译的类，通过自定义类加载器解密加载，防止源码泄露。

  

2.**实现方式**：

Java提供了抽象类`java.lang.ClassLoader`，所有用户自定义的类加载器都应该继承`ClassLoader`类。

在自定义`ClassLoader`的子类时候，我们常见的会有两种做法:

● 重写loadClass()方法

● 重写findClass()方法

查看源码，我们发现loadClass()最终调用的还是findClass()方法。

![](jvm学习笔记.assets/屏幕截图 2026-06-03 185215.png)

**那我们该用那种方法呢？**

主要根据实际需求来，

1. 如果想打破双亲委派模型，那么就重写整个loadClass方法

`loadClass()`中封装了双亲委派模型的核心逻辑，如果我们确实有需求，需要打破这样的机制，那么就需要重写`loadClass()`方法。

1. 如果不想打破双亲委派模型，那么只需要重写findClass方法即可

但是大部分情况下，建议的做法还是重写`findClass()`自定义类的加载方法，根据指定的类名，返回对应的Class对象的引用。因为任意打破双亲委派模型可能容易带来问题，我们重写`findClass()`是在双亲委派模型的框架下进行小范围的改动。



3.**实现步骤**：

1. 继承 ClassLoader 父类
2. 要遵从双亲委派机制，重写 findClass 方法
   - 注意不是重写 loadClass 方法，否则不会走双亲委派机制
3. 读取类文件的字节码
4. 调用父类的 defineClass 方法来加载类
5. 使用者调用该类加载器的 loadClass 方法



4.示例：

我现在要加载`C:\Users\zhangzhl7\Desktop\Test`目录下的两个 Class 文件：

![](jvm学习笔记.assets/屏幕截图 2026-06-03 191445.png)

文件内容也很简单：

![](jvm学习笔记.assets/屏幕截图 2026-06-03 212309.png)

我们先来自定义类加载器：

```java
/**
 * 自定义类加载器
 */
public class MyClassLoader extends ClassLoader {

    // 重写 findClass方法，参数name为类名，返回值为类对象
    @Override
    protected Class<?> findClass(String name) throws ClassNotFoundException {
        // 1.加载的类的路径
        String path = "C:\\Users\\zhangzhl7\\Desktop\\Test\\" + name + ".class";

        try {
            // 2.将类的 Class字节码加载为二进制字节流
            ByteArrayOutputStream byteArrayOutputStream = new ByteArrayOutputStream();
            Files.copy(Paths.get(path), byteArrayOutputStream);

            // 3.转换为字节数组
            byte[] byteArray = byteArrayOutputStream.toByteArray();

            // 4.加载类
            return defineClass(name, byteArray, 0, byteArray.length);
        } catch (IOException e) {
            throw new ClassNotFoundException(name);
        }
    }
}

```



**测试1：调用两次类加载方法**

可以看到，该类已经被加载，并且只加载了一次

```java
public class TestMyClassLoader {
    public static void main(String[] args) throws ClassNotFoundException {
        // 创建自定义类加载器
        MyClassLoader myClassLoader = new MyClassLoader();
        // 加载 Test1，调用两次 findClass 方法，看看是否会重复加载
        Class<?> t1 = myClassLoader.loadClass("Test1");
        Class<?> t2 = myClassLoader.loadClass("Test1");
        System.out.println(t1 == t2);
    }
}
```

```java
// 输出结果
true
```



**测试2：如果使用两个不同的类加载器加载同一个类，会不会重复加载。**

```java
public class TestMyClassLoader {
    public static void main(String[] args) throws ClassNotFoundException {
        // 创建自定义类加载器
        MyClassLoader myClassLoader = new MyClassLoader();

        // 加载 Test1，调用两次 findClass 方法，看看是否会重复加载
        Class<?> t1 = myClassLoader.loadClass("Test1");
        Class<?> t2 = myClassLoader.loadClass("Test1");
        System.out.println(t1 == t2);

        // 新的类加载器
        MyClassLoader myClassLoader2 = new MyClassLoader();
        Class<?> t3 = myClassLoader2.loadClass("Test1");
        System.out.println(t1 == t3);
    }
}
```

```java
// 输出结果
true
false
```

这是因为，在判定一个类是否已经被加载过，除了判断它的包名、类名，还要看加载他的类加载器一不一样。由于 Test1 是被两个不同的类加载加载的，所以就是两个不同的 Class 对象，所以才会打印 false，本质上是两个不同的类对象。



**测试3：拿到了类对象，我们便可以创建它的对象。**

```java
public class TestMyClassLoader {
    public static void main(String[] args) throws ClassNotFoundException, InstantiationException, IllegalAccessException {
        // 创建自定义类加载器
        MyClassLoader myClassLoader = new MyClassLoader();

        // 加载 Test1，调用两次 findClass 方法，看看是否会重复加载
        Class<?> t1 = myClassLoader.loadClass("Test1");
        Class<?> t2 = myClassLoader.loadClass("Test1");
        System.out.println(t1 == t2);

        // 新的类加载器
        MyClassLoader myClassLoader2 = new MyClassLoader();
        Class<?> t3 = myClassLoader2.loadClass("Test1");
        System.out.println(t1 == t3);

        Class<?> test2 = myClassLoader.loadClass("Test2");
        // 创建实例
        test2.newInstance();
    }
}
```

```java
true
false
我是 Test2
```













# 十.运行期优化

1.先来看这样一段代码：

逻辑很简单，连续20轮，每轮创建1000次 Object 对象，每轮执行完打印一下该轮次创建时间。

```java
public class JIT1 {

    // -XX:+PrintCompilation -XX:-DoEscapeAnalysis
    public static void main(String[] args) {
        for (int i = 0; i < 200; i++) {
            long start = System.nanoTime();
            for (int j = 0; j < 1000; j++) {
                new Object();
            }
            long end = System.nanoTime();
            System.out.printf("%d\t%d\n",i,(end - start));
        }
    }
}
```

2.我们运行它，便可以看到一个非常有意思的现象：

刚开始的几轮，创建集中在20000~40000 ns。

![](jvm学习笔记.assets/屏幕截图 2026-06-03 215027.png)

突然，时间降到10000以内。

![](jvm学习笔记.assets/屏幕截图 2026-06-03 215047.png)

最后甚至降到1000以内。

![屏幕截图 2026-06-03 215056](jvm学习笔记.assets/屏幕截图 2026-06-03 215056.png)

按理来说，每轮都创建1000次，花费的时间应该是差不多的，为什么随着运行，反倒是越来越省时了？

这其实得益于 JVM 的运行期间的优化。



3.我们知道 Java 程序在经过编译形成字节码后，还不能被 CPU 执行，需要经由执行引擎中的`解释器`将每条 JVM 指令翻译成 CPU 能够执行的机器码。普通场景还好，但有些场景是：某个方法或代码块的运行特别频繁，这些代码认定为“**热点代码**”（Hot Spot Code），而解释器对热点代码的执行规则仍然是逐条解释，这就导致重复执行，影响性能，简而言之就是：慢！

4.为了**提高热点代码的执行效率**，**即时编译器（JIT Compiler）**应运而生。

![](jvm学习笔记.assets/what-is-jvm-20231223155202.png)









## 1.即时编译器

1.**JIT 会将热点代码直接编译成 CPU 能偶执行的机器码，并缓存起来，当下次在遇到相同代码时，直接复用，省去了重复编译的时间。**

![](jvm学习笔记.assets/jit-20240105180655.png)

2.JVM 将执行状态分成了 5 个层次：

- 0 层，解释执行（Interpreter）
- 1 层，使用 C1 即时编译器编译执行（不带 profiling）
- 2 层，使用 C1 即时编译器编译执行（带基本的 profiling）
- 3 层，使用 C1 即时编译器编译执行（带完全的 profiling）
- 4 层，使用 C2 即时编译器编译执行

> profiling 是指在运行过程中收集一些程序执行状态的数据，例如【方法的调用次数】，【循环的回边次数】等

3.即时编译器（JIT）与解释器的**区别**:

- 解释器是将字节码解释为机器码，下次即使遇到相同的字节码，仍会执行重复的解释。
- JIT 是将**一些字节码**编译为机器码，并缓存至 Code Cache（代码缓存区），位于 JVM 的本地内存，下次遇到相同的代码，直接执行，无需再编译。
- 解释器是将字节码解释为针对所有平台都通用的机器码。
- JIT 会根据平台类型，生成平台特定的机器码。



4.对于占据大部分的不常用的代码，我们无需耗费时间将其编译成机器码，而是采取解释执行的方式运行；另一方面，对于仅占据小部分的热点代码，我们则可以将其编译成机器码，以达到理想的运行速度。执行效率上简单比较一下 解释器＜ C1 ＜ C2，总的目标是发现热点代码（hotspot 名称的由来），并优化。



**5.怎么样才会被认为是热点代码呢**？

JVM 中有一个阈值，当方法或者代码块的在一定时间内的调用次数超过这个阈值时就会被认定为热点代码，然后编译存入 codeCache 中。当下次执行时，再遇到这段代码，就会从 codeCache 中直接读取机器码，然后执行，以此来提升程序运行的性能。











### 逃逸分析

1.在上个例子中，我们分析到，即时编译器通过缓存热点代码机器码的形式，以提高执行效率。

```java
public class JIT1 {

    // -XX:+PrintCompilation -XX:-DoEscapeAnalysis
    public static void main(String[] args) {
        for (int i = 0; i < 200; i++) {
            long start = System.nanoTime();
            for (int j = 0; j < 1000; j++) {
                new Object();
            }
            long end = System.nanoTime();
            System.out.printf("%d\t%d\n",i,(end - start));
        }
    }
}
```

有意思的一个现象是，通过查看打印信息，可以看到前面的执行时间确实是降低了，但是差距并不大。可是到了最后，直接降到了1000以下，这未免太离谱了，为什么又突然降低了？

![](jvm学习笔记.assets/屏幕截图 2026-06-03 215056-1780558700590-3.png)



2.这得益于 **JIT + 逃逸分析**

我们观察这段代码，问自己几个问题：

- 对象虽说创建了很多，但有被外部使用吗？
  - 答案：没有
- 那对象是否逃逸了？
  - 答案：没有，对象的引用压根没从方法内传出去
  - 怎样分析对象是否逃逸，具体详情[2.虚拟机栈](#逃逸分析)

逃逸分析是 JIT 优化手段的一种，**JIT 认为对象不会逃逸，对象创建出来也不会被使用，那就干脆不创建了**，这也是为什么后面阶段的创建时间一下降到了1000以下，因为直接不创建了。



3.通过`-XX:-DoEscapeAnalysis` VM指令，可以关闭逃逸分析，但真实开发场景不推荐这样做。

验证：

![](jvm学习笔记.assets/屏幕截图 2026-06-04 213733.png)

这次差别就不像上一次这么大了

![](jvm学习笔记.assets/屏幕截图 2026-06-04 213838.png)

















### 方法内联

1.方法内联也是 JIT 优化热点代码执行效率的一种手段。

2.如果某个方法的代码是**热点代码**，并且长度不会太长，JIT 就会将热点代码直接**拷贝粘贴到到调用方法中**，**从而消除方法调用开销**，这就是方法内联。



3.例如：square 中的代码是热点代码

```java
private static int square(final int i) {
    return i * i;
}
```

JIT 会直接将热点代码`i * i`复制到调用方法中：

通过内联，算术运算直接在调用点展开，消除两次参数压栈和方法返回操作。

```java
System.out.println(square(9));
			↓ 方法内联
System.out.println(9 * 9);
```



4.还能够进行**常量折叠**的优化：

就是 JIT 认为重复执行 9*9，不如直接编译成91

```java
System.out.println(81);
```



4.验证：循环500轮，每轮调用1000次`square`，每轮结束后统计一下执行时间。

```java
package D5;

public class JIT2 {
    public static void main(String[] args) {
        int x = 0;
        for (int i = 0; i < 500; i++) {
            long start = System.nanoTime();
            for (int j = 0; j < 1000; j++) {
                x = square(9);
            }
            long end = System.nanoTime();
            System.out.printf("%d\t%d\t%d\n",i,x,(end - start));
        }
    }

    private static int square(final int i) { return i * i; }
}
```

可以看到：执行时间在逐渐降低。

![](jvm学习笔记.assets/屏幕截图 2026-06-04 215735.png)

![屏幕截图 2026-06-04 215743](jvm学习笔记.assets/屏幕截图 2026-06-04 215743.png)

![屏幕截图 2026-06-04 215750](jvm学习笔记.assets/屏幕截图 2026-06-04 215750.png)











## 2.反射

反射这这一块的知识点实际上是挺抽象的，当初学习 Java 基础的时候，也掌握的不太好，这里我尽量以大白话讲的透彻一点。

1.**反射**：反射机制是在运行状态中，对于任意一个类，都能够知道这个类的所有属性和方法；对于任意一个对象，都能够调用它的任意一个方法和属性；这种动态获取的信息以及动态调用对象的方法的功能称为 Java 的反射机制。



3.看着是不是很绕：其实理解起来很简单，**反射 = 把类的各个成分（变量、方法、构造器等）映射成 Java 对象**

一个类是不是可以有变量、方法这些参数，通过反射，就可以把类中的变量、方法，映射成一个个 Java 对象（没错，原先我们都是创建类的对象，现在我们能创建类里面的属性或方法的对象），并且直接调用，**即使他们是 private 私有的**，通过反射可以直接饶过它。



3.要想解剖一个类必须先要获取到该类的**字节码文件对象**。而解剖使用的就是 Class 类中的方法。所以先要获取到每一个字节码文件对应的Class 类型的对象。

- **`java.lang.Class`**：表示类的对象。提供了方法来获取类的字段、方法、构造函数等。
- **`java.lang.reflect.Field`**：表示类的字段（属性）。提供了访问和修改字段的能力。
- **`java.lang.reflect.Method`**：表示类的方法。提供了调用方法的能力。
- **`java.lang.reflect.Constructor`**：表示类的构造函数。提供了创建对象的能力。



4.工作流程

- **获取 `Class` 对象**：首先获取目标类的 `Class` 对象。
- **获取成员信息**：通过 `Class` 对象，可以获取类的字段、方法、构造函数等信息。
- **操作成员**：通过反射 API 可以读取和修改字段的值、调用方法以及创建对象。



5.以下是 Java 反射的基本使用方式及其常见应用。

（1）**获取 Class 对象**

```java
// 通过类字面量
Class<?> clazz = String.class;

// 通过对象实例
String str = "Hello";
Class<?> clazz = str.getClass();

// 通过 Class.forName() 方法：
Class<?> clazz = Class.forName("java.lang.String");
```



（2）**创建对象**

```java
// 可以使用反射动态创建对象：
Class<?> clazz = Class.forName("java.lang.String");
Object obj = clazz.getDeclaredConstructor().newInstance();
```



**（3）访问字段**

```java
Class<?> clazz = Person.class;
Field field = clazz.getDeclaredField("name");
field.setAccessible(true); // 如果字段是私有的，需要设置为可访问

Object value = field.get(personInstance); // 获取字段值
field.set(personInstance, "New Name"); // 设置字段值
```



**（4）调用方法**

```java
Class<?> clazz = Person.class;
Method method = clazz.getMethod("sayHello");
method.invoke(personInstance);

Method methodWithArgs = clazz.getMethod("greet", String.class);
methodWithArgs.invoke(personInstance, "World");
```



**（5）获取构造函数**

```java
Class<?> clazz = Person.class;
Constructor<?> constructor = clazz.getConstructor(String.class, int.class);
Object obj = constructor.newInstance("John", 30);
```

完整示例：

```java
public class User {
    private String name;           // 普通变量
    private int age;               // 普通变量
    
    public User() {}               // 构造器
    public String getName() {      // 普通方法
        return name;
    }
}

// 反射：把这些"静态结构"变成"对象"
Class<?> clazz = User.class;       // 类 → Class 对象

// 变量 → Field 对象
Field nameField = clazz.getDeclaredField("name");
Field ageField = clazz.getDeclaredField("age");

// 方法 → Method 对象
Method getNameMethod = clazz.getDeclaredMethod("getName");

// 构造器 → Constructor 对象
Constructor<?> constructor = clazz.getDeclaredConstructor();
```

拿到每个属性或方法的对象之后，便可以使用了：

```java
// 1. 通过 Constructor 创建实例
User user = (User) constructor.newInstance();

// 2. 通过 Field 操作私有变量（需要打破封装）
nameField.setAccessible(true);   // 绕过 private
nameField.set(user, "张三");

ageField.setAccessible(true);
ageField.set(user, 25);

// 3. 通过 Method 调用方法
String name = (String) getNameMethod.invoke(user);

// 4. 也可以调用 private 方法
Method privateMethod = clazz.getDeclaredMethod("privateLogic");
privateMethod.setAccessible(true);
privateMethod.invoke(user);
```



**5.总结：**

> **反射 = 把类的各个成分（变量、方法、构造器等）映射成 Java 对象（Field、Method、Constructor），配合 `setAccessible(true)` 可以绕过 private 访问限制，实现动态调用。**

> "反射的核心是 `Class` 对象，它是 JVM 中代表类的元数据。反射本质是**将编译期的静态约束推迟到运行时**，这给了框架极大的灵活性，但代价是性能和封装性的牺牲。"













### 反射优化

1.我们先来看这样一段代码：

Reflect1 中定义了一个静态方法`foo`，在 main 中通过反射获取到 Reflect1 中 foo 对象，循环16次调用foo，每次调用打印执行时间。

```java
import java.io.IOException;
import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Method;

public class Reflect1 {

    public static void foo() {
        System.out.println("foo...");
    }

    public static void main(String[] args) throws Exception {
        Method foo = Reflect1.class.getMethod("foo");
        for (int i = 0; i <= 16; i++) {
            long start = System.nanoTime();
            System.out.printf("%d\t", i);
            foo.invoke(null);
            long end = System.nanoTime();
            System.out.printf("%d\n", end - start);
        }
        System.in.read();
    }
}
```

2.我们运行它，可以看到一个有意思的现象：

前15次执行时间都在10万ns左右，但是到了16次就突然就降低到了3万ns，这是咋回事？

![](jvm学习笔记.assets/屏幕截图 2026-06-04 231430.png)



3.我们从源码角度进行分析：

进入反射方法`invoke`内，发现它间接调用了`MethodAccessor`，一个**方法访问器**的`invoke`方法：

![](jvm学习笔记.assets/屏幕截图 2026-06-04 231925.png)

`MethodAccessor`是一个接口，里面规定了`invoke`方法，但未作实现：

```java
public interface MethodAccessor {
    
    public Object invoke(Object obj, Object[] args)
        throws IllegalArgumentException, InvocationTargetException;

    public Object invoke(Object obj, Object[] args, Class<?> caller)
            throws IllegalArgumentException, InvocationTargetException;
}
```

他有几个实现类，`MethodAccessor`默认调用`DelegatingMethodAccessorImpl`这个实现类，但它其实也是啥也没做，它又调用了`NativeMethodAccessorImpl`**本地方法访问器** 这个实现类。所以最终还是调用的`NativeMethodAccessorImpl`的`invoke`实现方法。

![](jvm学习笔记.assets/屏幕截图 2026-06-04 232718-1780587124683-9.png)

`NativeMethodAccessorImpl` 的 `invoke` 内部是这样的，前十五次实际上都是调用它内部的一个**本地方法** `invoke0`去执行方法，但我们都知道 Java 层面调用本地方法实际上性能是比较低的。这也就是为什么上述例子中，前十五次的执行时间比较长的缘故。

![](jvm学习笔记.assets/屏幕截图 2026-06-04 233627.png)

在 if 块内，会拿**本地方法的执行次数**，也就是执行`invoke`的次数，与一个**膨胀阈值**作比较，**膨胀阈值默认为15**，当执行次数达到膨胀阈值时，就不再执行本地方法的`invoke0`了。而是会在运行期间动态的生成一个**新的方法访问器**`MethodAccessorGenerator`，通过 idea 查看，发现它没有源码，是一个空的类。

```java
MethodAccessorGenerator() {
}
```

他是在运行期间动态生成的，生成后赋值给了它的父类`MethodAccessorImpl`，并且替换掉了`NativeMethodAccessorImpl`本地方法加载器。

那我们是不是可以猜测，替换掉之后，就不再执行本地 native 方法了，而是执行我们 Java 层面的某个方法？从而性能才能提高？

![](jvm学习笔记.assets/屏幕截图 2026-06-04 233627-1780588646139-14.png)



4.我们通过阿里巴巴提供的 Java 检测工具**阿尔萨斯**，去捕捉这个动态生成的方法访问器：

他也是继承了`MethodAccessorImpl`，并且重写了`invoke`方法，按照我们的理解他应该是通过反射的方式调用`foo`方法，但他并没有，而是直接通过`Reflect1.foo();`直接静态调用 foo 方法，也就是正常方法调用了。

也就是说，JVM 在16次之后，从反射方法调用转换成了正常方法调用，这也就是为什么，上述例子第16次的执行时间突然降低原因。

可以看到其字节码：

```java
public class GeneratedMethodAccessor1
extends MethodAccessorImpl {
/*
 * Loose catch block
 * Enabled aggressive block sorting
 * Enabled unnecessary exception pruning
 * Enabled aggressive exception aggregation
 * Lifted jumps to return sites
 */
public Object invoke(Object object, Object[] arrobject) throws InvocationTargetException {
    block4 : {
        if (arrobject == null || arrobject.length == 0) break block4;
        throw new IllegalArgumentException();
    }
    try {
        // 直接调用方法
        Reflect1.foo();
        return null;
    }
    catch (Throwable throwable) {
        throw new InvocationTargetException(throwable);
    }
    catch (ClassCastException | NullPointerException runtimeException) {
        throw new IllegalArgumentException(Object.super.toString());
    }
}
}
Affect(row-cnt:1) cost in 1120 ms.
$
```



5.总结：

> JDK 反射默认**前 15 次用【本地方法（Native）】调用**，性能低；
>
> **第 16 次触发【膨胀机制】**，动态生成**纯 Java 字节码的调用器**，直接硬编码调用目标方法，性能直接逼近原生调用。













# 十一.JMM 内存模型

很多人将【Java 内存结构】与【Java 内存模型】傻傻分不清，【java 内存模型】是 Java Memory Model（JMM）的意思。

简单的说，JMM 是 Java **并发编程**的基石，它定义了一套在**多线程环境下共享变量的访问规则**，保证了程序的**可见性、有序性和原子性**。





## 1.原子性

1.**原子性**：一个或多个操作在 CPU 执行过程中**不被中断**的特性。典型特点：要么全部执行成功，要么全部不执行，不存在执行到一半的状态。

- 典型特列：就是数据库事务，将多张表的操作定义为一个事务，从而保证其原子性，防止执行过程中数据库操作出现异常，导致数据不一致的问题。

- 这就好比烧开水：必须得先准备锅 ——> 接水 ——> 点火 ——> 烧水，这些步骤必须全部执行成功，才能完成烧水，缺少一步，都不行。



2.在 Java 中**典型的不是原子性**的特列：**自增、自减**

- 我们看一下这段代码：启动了两个线程，定一个了一个**静态变量 count=0**，t1 负责对 count 自增10000次，t2 负责对 count 自减10000次。
- 理论上来说，自增10000次，再自减10000次，最终应该还是0对吧。

```java
@Slf4j
public class ThreadTestDemo17 {
    static int count = 0;

    public static void main(String[] args) throws InterruptedException {
        Thread t1 = new Thread(() -> {
            for (int i = 0; i < 10000; i++) {
                count++;
            }
        });

        Thread t2 = new Thread(() -> {
            for (int i = 0; i < 10000; i++) {
                count--;
            }
        });

        t1.start();
        t2.start();

        t1.join();
        t2.join();

        log.debug("count = {}",count);
    }
}
```

但是稍微学过点并发编程的都知道，最终可能是正数、负数、0。

```java
2026-03-21 17:37:52.768 [main] DEBUG JUC.JUCTest.Demo.D1.ThreadTestDemo17 - count = 1986
```

那为什么会造成这种问题呢？我们来从自增、自减的字节码角度分析一下。



**2.字节码角度分析 i++、i--**

字节码角度分析 i++ 我在之前的章节详细分析过，可以查看《图解i++》。

例如对于 i++ 而言（i 为静态变量），实际会产生如下的 JVM 字节码指令：

简单来说，就是先读取i，然后i+1，最终写回i。

```java
getstatic     i   // 获取静态变量i的值
iconst_1         // 准备常量1
iadd             // 加法
putstatic     i   // 将修改后的值存入静态变量i
```

而对应 i-- 也是类似：

```java
getstatic     i   // 获取静态变量i的值
iconst_1         // 准备常量1
isub             // 减法
putstatic     i   // 将修改后的值存入静态变量i
```

知道了这些，我们接着向下看







### 主存与工作内存

1.JMM 将内存分为了两大部分：**主存、工作内存**

- **主存**：所有的变量，包括：实例变量、静态变量、数组元素，都必须存储在**主存**中，相当于中央仓库，特点是线程共享的。
- **工作内存**：每个线程都会有自己的工作内存，工作内存中用到的数据变量是主存中的数据的拷贝副本，相当于共享资料的复印件，特点是线程私有。

**注意：这里不要和 JVM 的堆、栈这些内存结构搞混，不是一个东西。**

所以一个线程要想对某个变量做修改，必须先从主存中读取该变量到自己的工作内存，在自己的工作内存中修改变量副本，更新完成后，再将变量同步到主存中。

![](jvm学习笔记.assets/提取文字.png)



2.对于i++、i--，同样需要在**主存与线程的工作内存间**交换数据：

![](jvm学习笔记.assets/提取文字 (1).png)

如果是**单线程**执行i++、i--，以上8行字节码指令是**顺序执行**的，不会有问题：

```java
// i++
getstatic     i   // 获取静态变量i的值
iconst_1         // 准备常量1
iadd             // 加法
putstatic     i   // 将修改后的值存入静态变量i
// i--
getstatic     i   // 获取静态变量i的值
iconst_1         // 准备常量1
isub             // 减法
putstatic     i   // 将修改后的值存入静态变量i
```

但是在**多线程**模式下，这8行代码就可能交错执行，很有可能出现这种情况：

- 按理来说，t1 执行一次+1操作，i 变为1；t2 执行一次-1操作，i 又变回0，i 最终的值应该始终为0

- 但是就在 t1 行完+1操作，还未将 i 写回到主存时，t1 发生阻塞，可能是 CPU 时间片用完，也可能是IO阻塞，总之没把 i 写回主存
- 由于是多线程
- 这是轮到 t2 使用 CPU，因为 t1 还未写回，所以主存中的 i 还是 0，t2 读取 i，做 -1操作，i=-1，并写回主存

- 就在这时，t1 恢复运行，继续执行未完成的操作，把i=1写回主存，结果把 t2 的结果覆盖了

- 最后，i=1而不是0。

- 发生了线程安全问题，但是实际上两个线程都没做错。

对应的字节码指令是这样的：

```java
// 假设i的初始值为0
getstatic     i   // 线程1-获取静态变量i的值 线程内i=0
getstatic     i   // 线程2-获取静态变量i的值 线程内i=0
iconst_1         // 线程1-准备常量1
iadd             // 线程1-自增 线程内i=1
iconst_1         // 线程2-准备常量1
isub             // 线程2-自减 线程内i=-1
putstatic     i   // 线程2-将修改后的值存入静态变量i 静态变量i=-1
putstatic     i   // 线程1-将修改后的值存入静态变量i 静态变量i=1
```

3.正是因为 i++、i-- 并不是原子操作，多线程下指令可能交替执行，出现并发安全问题。







### synchronized 详解

1.synchronized 是 Java 提供的一个**关键字**，也是 JMM 保证程序**原子性**的一个具体**实现手段**。

2.我们知道，如果一段代码块内有对**共享资源**的读写操作，那这段代码就是**临界区**。临界区由于被多个线程共享访问，极有可能造成**线程并发安全问题**，为了保证临界区的**原子性**，肯定需要使用同步机制的手段，保证线程间互斥的访问临界区资源。

```java
int count = 0；
public void increment() {
	count++;
}
public void decrement() {
	count--;
}
```

接下来介绍 Java 中非常重要的同步机制：synchronized



3.**synchronized**

- synchronized 是 JVM 层面实现的一种同步机制，也可以叫“对象锁”， **Java 1.0 版本就引入的原生特性**，从 Java 诞生之初就存在
- 它采用**互斥**的方式，保证了同一时刻只能有一个线程持有**【对象锁】**
- 其他线程要是想获取这个对象锁就会被阻塞，保证了线程执行**临界区的代码**的时候不会有其他线程也来执行

> 可以把临界区想象成一间房间，最开始房间是开放的，谁都可以进。使用 synchronized 后，等同于为房间上了一把锁，并配了一把钥匙，对象就等同于钥匙，你要想进去肯定得插入钥匙。线程就好比是要进入房间的人，同一时刻，一把钥匙只能被一个人拿到，只有拿到钥匙的人，才能解开门锁，进入房间。那没有拿到钥匙的人，只能在房间外面等着，等第一个人出来，他再拿钥匙，打开门锁，进入房间。



**4.synchronized 用法**

之所以叫对象锁，肯定与对象有关嘛

**（1）加在代码块上**

```java
synchronized (对象) { //线程一（获取锁），线程二（阻塞）
	临界区；
}
```

```java
@Slf4j
public class ThreadTestDemo17 {
    static int count = 0;
    static final Object lock = new Object();

    public static void main(String[] args) throws InterruptedException {
        Thread t1 = new Thread(() -> {
            for (int i = 0; i < 10000; i++) {
                synchronized (lock) {
                    count++;
                }
            }
        });

        Thread t2 = new Thread(() -> {
            for (int i = 0; i < 10000; i++) {
                synchronized (lock) {
                    count--;
                }
            }
        });

        t1.start();
        t2.start();

        t1.join();
        t2.join();

        log.debug("count = {}", count);
    }
}
```

```cmd
2026-03-21 17:41:49.741 [main] DEBUG JUC.JUCTest.Demo.D1.ThreadTestDemo17 - count = 0
```

**注意**

- 如果多个线程的临界区内访问的共享资源是相同的，就要获取同一个对象的对象锁

  例如 t1 synchronized(obj1) ，t2 synchronized(obj1)

- 而不是 t1 synchronized(obj1)，t2 synchronized(obj2)

  第二种：获取的都不是同一个对象的锁，就压根锁不住，两个线程就压根不是互斥进行的



**（2）加在普通方法上**

```java
Class test{
    public synchronized void add() {
    	count++;
	}
}

# 等价于
Class test{
    public void add() {
    	synchronized (this) {   // 真实等价写法
        	count++;
         }
	}
}
```

这种写法看上去好像是把方所锁住了一样，但其实并不是，synchronized 锁的永远是对象。

加在方法上锁住的是 this，也就是调用方法的这个对象。通过哪个对象调用这个方法，锁住的就是这个对象。

如果线程想要执行 add 这个方法，就必须得先拿到 this 这个对象的锁。

这里有个坑，这种操作，锁住的是this，是调用方法的实例的对象，

那假如现在，有两个实例对象，A B 两个线程各自执行各自对象的add操作，那么还会锁住吗？还会进行互斥操作吗？

```java
Counter c1 = new Counter();
Counter c2 = new Counter();

Thread A -> c1.add();
Thread B -> c2.add();
```

各自会锁住，但是两个线程不会互斥执行，因为两个线程拿到的是两个不同对象实列的锁，所以根本不会互斥执行，

synchronized 修饰普通方法的锁，是对象级别的，只要锁对象相同，所有使用这把锁的代码都会互斥



**（3）加在静态方法上**

synchronized  修饰静态方法

锁的就不是实例对象this了，而是整个类的 Class 对象

```java
Class test{
    public synchronized static void add() {
    	count++;
	}
}

// 等价于
Class test{
    public static void add() {
    	synchronized (Test.class) {   // 真实等价写法
        	count++;
         }
	}
}
```

就是说，即使创建了同一个类的两个不同的对象，并且通过这两个不同的对象调用这个方法，依然会被锁住。

```java
class Counter {
    private static int count = 0;

    public static synchronized void add() {
        count++;
    }

    public static int getCount() {
        return count;
    }
}

Counter c1 = new Counter();
Counter c2 = new Counter();

Thread A -> c1.add();
Thread B -> c2.add();
```

虽然c1 c2 是不同的实列对象，但是锁的都是Counter.Class，所以线程A 和 线程B会互斥。













### synchronized 原理

接下来我们来研究一下 synchronized 底层的实现原理

1.synchronized 底层实现依靠 **Monitor监视器锁**  实现的，并且依靠 **对象头 MarkWord +Monitor** 实现**加锁和解锁**。



2.**Monitor 监视器锁**

- 每个Java对象，底层都可以关联一个**Monitor** 监视器锁，它是由 JVM 层面实现的。当第一次使用 synchronized 为对象加锁时，JVM 就会创建一个 Monitor 与之关联，所以 Monitor 属于懒惰加载，只有当使用 synchronized 时才会加载并创建。

- 对象头中的 MarkWord 部分，高 62 位存储了指向 `ObjectMonitor` 对象的**指针地址**，将来加锁的时候，通过加锁对象的 MarkWord，便能找到与之关联的`ObjectMonitor`。


`ObjectMonitor` 的 C++ 数据结构是这样的：

```java
// HotSpot ObjectMonitor 简化结构
class ObjectMonitor {
    void* _owner;           // 当前持有锁的线程
    ObjectWaiter* _EntryList;   // 等待获取锁的线程队列
    ObjectWaiter* _WaitSet;     // 调用 wait() 的线程集合
    volatile int _count;    // 重入计数
}
```



3.**Monitor** 重点包含四部分：

- **Owner**：表示持有锁的线程
- **EntryList**：阻塞队列（也叫：入口列表），用于存放试图获取锁，但是获取失败的线程集合
- **WaitSet**：等待队列，包含所有调用 `wait()` 方法后被挂起的线程的集合。某些线程获取锁后，可能需要其他线程提供一些资源，线程调用`wait()时`，会释放掉锁，进入wait set，暂时挂起自己。
- **count**：重入计数，synchronized 是可重入锁，所谓可重入锁指的是，一个线程获取到该锁之后，要是再想获取这把锁还能获取到，而不至于把自己锁死。

**工作流程**：

1. 线程尝试获取锁，但失败，进入 `EntryList`
2. 成功获取锁则 `owner = currentThread`
3. 调用 `wait()` 进入 `WaitSet` 并释放锁，暂时阻塞
4. `notify()` 将线程从 `WaitSet` 移到 `EntryList`，重新尝试获取锁

![](jvm学习笔记.assets/synchronized 原子性与用法详解.png)



**4.加锁流程演示：**

线程 T2 想要执行临界区内的代码，会尝试获取 obj 这把对象锁。而 obj 和一个 Monitor 相关联，就会从 obj 对象头中的 **MarkWord **找到**Monitor**的**地址**。

由于此时未发生竞争，只有 T2 来加锁，所以 Monitor 中的 **Owner** 设置为t2，代表t2拥有了这把锁。

![](jvm学习笔记.assets/synchronized 原子性与用法详解 (1).png)

T2 上锁的过程中，T1、T3 线程也来执行临界区内的代码，也会先加锁，但加锁肯定会失败，因为此时 owner=T2，T1、T3就会进入EntryList 受到阻塞。

![](jvm学习笔记.assets/synchronized 原子性与用法详解 (2).png)

**5.解锁流程演示：**

T2 执行完临界区内的代码，然后唤醒 EnrtryList 中等待的线程竞争锁，竞争时是非公平的，不一定先进来的先获得锁，就算是T1先来的，也要和后来的 T3 同时竞争。

![](jvm学习笔记.assets/synchronized 原子性与用法详解 (3).png)







### synchronized 原理（字节码角度分析）

接下来我们从字节码角度来详细分析一下 synchronized 工作原理

1.synchronized 能实现对对象加锁的效果，且**加锁和解锁操作必须成对出现**，否则将导致其他线程永远获取不到对象锁。

2.那它是怎样保证，加锁期间如果出现异常，仍能成功解锁的呢？

3.来看这个例子：

```java
public class Demo3_13 {
    public static void main(String[] args) {
        Object lock = new Object();
        synchronized (lock) {
            System.out.println("ok");
        }
    }
}
```

查看其字节码：

4.**第一部分：创建对象，分配引用**

- 首先 new 了一个 Object 对象。
- `dup`将对象的引用复制一份，为了使用两次。
- 第一次：`invokespecial`，消耗掉一个栈顶引用，调用对象的构造方法。
- 第二次：将引用赋值给 slot 1 上的 lock 引用。

![](jvm学习笔记.assets/屏幕截图 2026-05-28 160317.png)



5.**第二部分：加锁，进入 synchronized 代码块**

- `aload1`，先将 lock 引用加载至操作数栈，并`dup`复制该引用，用于后续的加锁和解锁。
- `astore 2`，将 lock 引用存储到 slot 2 槽位上，此时栈顶还剩下一个引用。
- `monitorenter`，将栈顶的引用消耗掉，执行加锁操作，锁住了 lock 引用的对象。
- 加锁后，就可以安全的执行 syn 中的打印操作了。
- 执行完毕后，就需要进行解锁了，其仍使用异常表的操作。



6.**第三部分：解锁**

**如果加锁过程中没有异常：**

- `aload 2`，将 slot 2 暂存的 lock 引用加载至操作数栈。
- `monitorexit`，将栈顶的引用消耗掉，执行解锁操作。
- 之后跳转至 return 结束。

![](jvm学习笔记.assets/屏幕截图 2026-05-28 160317-1779957537026-13.png)



**如果加锁中出现异常：**

- 异常表中会监测12~22，25~28的部分。
- 一旦在加锁、加锁-解锁、解锁的过程出现异常，都会重新执行解锁操作。
- 创建异常对象，异常表 type=any，任何异常都会被捕获。
- `astore 3`，将异常对象的引用存到 slot 3。
- `aload 2`，将 slot 2 槽位暂存的 lock 引用加载至操作数栈，用于解锁。
- `monitorexit`，对 lock 对象最终解锁。
- 然后`athrow`，抛出异常对象。
- 可以看到，无论是加锁、解锁过程中出现异常，最终还是会解锁

![](jvm学习笔记.assets/屏幕截图 2026-05-28 160317-1779958321685-15.png)



















## 2.可见性

**1.可见性问题：**

一个线程对主存中的数据进行了修改，但是这个修改对于另外一个线程不可见，其他的线程无法感知数据已经更改了，他会一直使用自己的工作内存中的旧数据。



2.我们来看这样一个现象：

我们定义一个布尔变量，初始为true。开始时，线程t处于空转，1s后主线程将run改为false，按理来说while循环结束，打印 end...

```java
static boolean run = true;

public static void main(String[] args) throws InterruptedException {
    Thread t = new Thread(()->{
        while(run){
            
        }
        System.out.println("end...");
    });
    t.start();

    Thread.sleep(1000);
    run = false; // 线程t不会如预想的停下来
}
```

但实际上并没有，没有打印 end...，也就是说while循环一直运行，这是为什么？

![](jvm学习笔记.assets/屏幕截图 2026-06-06 175501.png)



2.分析一下：

（1）初始状态时，t线程从主存中读取到了 run 的值到自己工作内存中。

![](jvm学习笔记.assets/屏幕截图 2026-06-06 175707.png)

（2）但因为t线程需要频繁的读取 run 的值，为了提高读速率，JIT即时编译器会将 run 的值缓存到t线程工作内存的高速缓存中，这样每次就能从高速缓存中读取 run 了，不用再到主存，提高效率。

![](jvm学习笔记.assets/屏幕截图 2026-06-06 175719.png)

（3）但这就造成了一个问题，1s之后主线程修改了 run，并同步至主存，但它的修改对t线程是不可见的，t还是会在自己的高速缓存中读取 run，结果永远是旧值。

![](jvm学习笔记.assets/屏幕截图 2026-06-06 175812.png)











### volatile

1.volatile（易变关键字）

- volatile：可以修饰成员变量，静态成员变量。

- 作用：让线程读数据的时候，只能到主存中读，不能去自己的工作内存中读数据。

- 这就保证了线程读取到的数据是最新的，虽然性能有所损失。



2.修改之前的代码：

```java
public class Test1 {
    volatile static boolean run = true;

    public static void main(String[] args) throws InterruptedException {
        Thread t = new Thread(()->{
            while(run){
                // ...
            }
            System.out.println("end...");
        });
        t.start();

        Thread.sleep(1000);
        run = false; // 线程t不会如预想的停下来
    }
}
```

![](jvm学习笔记.assets/屏幕截图 2026-06-06 181448.png)

可以看到，确实是结束了。



3.前面例子体现的实际就是**可见性**，它保证的是在多个线程之间，**一个线程对 volatile 变量的修改对另一个线程可见**，**不能保证原子性**，这是重点，仅用在一个写线程、多个读线程的情况：

上述代码从字节码理解是这样的：

```java
getstatic    run  // 线程 t 获取 run true
getstatic    run  // 线程 t 获取 run true
getstatic    run  // 线程 t 获取 run true
getstatic    run  // 线程 t 获取 run true
putstatic    run  // 线程 main 修改 run 为 false，仅此一次
getstatic    run  // 线程 t 获取 run false
```

比较一下之前我们将线程安全时举的例子：两个线程一个 i++ 一个 i--

```java
// 假设i的初始值为0
getstatic     i // 线程1-获取静态变量i的值 线程内i=0
getstatic     i // 线程2-获取静态变量i的值 线程内i=0
iconst_1        // 线程1-准备常量1
iadd            // 线程1-自增 线程内i=1
putstatic     i // 线程1-将修改后的值存入静态变量i 静态变量i=1
iconst_1        // 线程2-准备常量1
isub            // 线程2-自减 线程内i=-1
putstatic     i // 线程2-将修改后的值存入静态变量i 静态变量i=-1
```

**4.总结：**

- **volatile 保证可见性**：单一写线程、多读线程场景，写操作立刻刷入主存，读线程实时拿到最新值，所以`run=false`可以终止循环。
- **volatile 不保证原子性**：`i++/i--`是**读取 - 运算 - 写入**三步复合操作，即便加 volatile，两个线程仍会提前读取旧值，最终结果错乱，原子性需要`synchronized/AtomicInteger`保证。









### volatile原理

volatile的底层实现原理是**内存屏障**

- 对volatile变量的写操作后会加入写屏障

- 对volatile变量的读操作前会加入读屏障

  

1.**写屏障**

- 写屏障之前的，对共享变量的改动（包括非 volatile 变量），都会同步到主存当中，保证了主存中永远是最新的数据。

- ready 被 volatie 修饰，num没有，但是写屏障会顺带把 num 也写回主存。

```java
public void write() {
	num++;
	ready = true;
    // 写屏障
}
```

2.读屏障

- 读屏障之后的，对共享变量的读取，都是加载的主存当中的最新数据。
- 保证读屏障之后的读操作，能看到写屏障之前的所有写入。

```java
public void read() {
    // 读屏障
	if(ready) {
		...
	} else {
		num++;
	}
}
```













## 3.有序性

**1.有序性问题：**

为了提升执行效率，编译器和处理器会对指令进行**重排序**（Reordering），但在多线程环境下，重排序可能导致意想不到的结果。

```java
// 一个看似简单的代码
int a = 1;     // 语句1
int b = 2;     // 语句2
int c = a + b; // 语句3
```

这两个赋值操作，无论先执行哪个，对结果都没有影响。实际执行时，可能是 语句2 → 语句1 → 语句3，只要不改变单线程下的最终结果，编译器和CPU可以自由重排序。



2.这种调整了语句的执行顺序，也叫 **指令重排**。

- 单线程模式下指令重排没啥问题，但是多线程模式下就有问题了。



**3.来看一个经典的有序性案例：**

```java
public class OrderingDemo {
    static int x = 0, y = 0;
    static int a = 0, b = 0;

    public static void main(String[] args) throws InterruptedException {
        for (int i = 0; ; i++) {
            x = 0; y = 0; a = 0; b = 0;
            
            Thread t1 = new Thread(() -> {
                a = 1;      // 语句1
                x = b;      // 语句2
            });
            
            Thread t2 = new Thread(() -> {
                b = 1;      // 语句3
                y = a;      // 语句4
            });
            
            t1.start(); t2.start();
            t1.join(); t2.join();
            
            // 正常情况下，(x,y) 可能的结果？
            if (x == 0 && y == 0) {
                System.out.println("发生重排序！第" + i + "次循环");
                break;
            }
        }
    }
}
```

**可能的结果分析：**

| 执行顺序    | x 值      | y 值      | 说明 |
| :---------- | :-------- | :-------- | :--- |
| 1→2→3→4     | x=b=0     | y=a=1     | 正常 |
| 3→4→1→2     | x=b=1     | y=a=0     | 正常 |
| 1→3→2→4     | x=b=1     | y=a=1     | 正常 |
| **1→3→4→2** | **x=b=1** | **y=a=1** | 正常 |
| **3→1→2→4** | **x=b=1** | **y=a=1** | 正常 |

**但出现 (x=0, y=0) 是不正常的！**

只有当重排序发生时才会出现：语句2跑到了语句1前面，或语句4跑到了语句3前面。

```
发生重排序的执行顺序（产生 x=0, y=0）：
┌─────────────────────────────────────────────────┐
│ 线程1：x = b (先执行，此时 b=0) → x=0            │
│ 线程2：y = a (先执行，此时 a=0) → y=0            │
│ 线程1：a = 1                                    │
│ 线程2：b = 1                                    │
│ 最终：x=0, y=0                                  │
└─────────────────────────────────────────────────┘
```



**4.重排序的好处与代价：**

- 好处：提升执行效率，充分利用 CPU 流水线
- 代价：多线程环境下，重排序可能导致可见性问题和有序性问题









### 保证有序性

1.volatile 保证有序性，防止指令重排。

**核心原理**：通过**内存屏障**（Memory Barrier）禁止指令重排序。



2.volatile 的内存屏障策略

- volatile 写屏障，禁止上面的普通写与 volatile 写重排序；禁止 volatile 写与下面的任意读写重排序。
- volatile 读屏障，禁止 volatile 读与下面的普通读写重排序。











## 4.CAS 详解

1.CAS （**Compare And Swap**），Java 里大量**并发集合、原子类、轻量级锁**底层都依赖 CAS 实现变量更新。

- CAS基于**乐观锁**的思想，synchronized 基于悲观锁的思想。

- CAS 体现的是无锁并发，无阻塞并发，不加锁却能达到加锁的效果。

  - CAS不会让线程陷入阻塞状态，从而能够提升效率。

  - 但是如果线程竞争非常激烈，使用 CAS 必然会陷入频繁的重试，这反而会影响效率，为什么？看一下它的工作方式就知道了。

    

2.**例子**

这段代码可以展示 CAS 的工作方式：

```java
 public void withdraw(Integer amount) {
        while (true) {
            int prev = this.balance.get();
            int next = prev - amount;
            // 比较值并且设置值
            boolean success = balance.compareAndSet(prev, next);
            if (success) {
                break;
            }
        }
   }
```

这段代码的执行：

- 首先获得当前的余额值，然后计算扣减之后的余额值，之后将余额值写回。

- 关键点就在于这个 **compareAndSet** （也叫 CAS），它是一个原子操作。



3.**CAS的工作方式：**

在 CAS 中，有这样三个值：

- V：要更新的变量(var)
- E：预期值(expected)
- N：新值(new)

1. **读取阶段**：读取共享变量的当前值 V 到工作内存（本地变量）

2. **计算阶段**：基于当前值计算新值 N

3. 比较交换阶段

   ：原子性地比较主存中的值 E 与之前读取的值 V（即**期望值与副本**）

   - **如果相同**：说明在此期间没有被其他线程修改该值，可以安全更新，并且退出循环
   - **如果不同**：说明在此期间被其他线程修改了，更新失败，进行下一次CAS

核心思想：采用不断尝试不断校验，直至成功的思想。









### 原理

1.在 Java 中，实现 CAS（Compare-And-Swap, 比较并交换）操作的一个关键类是`Unsafe`。

2.`Unsafe`类位于`sun.misc`包下，是一个提供低级别、不安全操作的类。由于其强大的功能和潜在的危险性，它通常用于 JVM 内部或一些需要极高性能和底层访问的库中，而不推荐普通开发者在应用程序中使用。

3.CAS 底层依靠 `Unsafe`类来直接调用操作系统底层的 CAS 指令，

4.`Unsafe`类提供了`compareAndSwapObject`、`compareAndSwapInt`、`compareAndSwapLong`方法来实现的对`Object`、`int`、`long`类型的 CAS 操作：

```java
/**
 * 以原子方式更新对象字段的值。
 *
 * @param o        要操作的对象
 * @param offset   对象字段的内存偏移量
 * @param expected 期望的旧值
 * @param x        要设置的新值
 * @return 如果值被成功更新，则返回 true；否则返回 false
 */
boolean compareAndSwapObject(Object o, long offset, Object expected, Object x);

/**
 * 以原子方式更新 int 类型的对象字段的值。
 */
boolean compareAndSwapInt(Object o, long offset, int expected, int x);

/**
 * 以原子方式更新 long 类型的对象字段的值。
 */
boolean compareAndSwapLong(Object o, long offset, long expected, long x);
```

![](jvm学习笔记.assets/屏幕截图 2026-06-06 221519.png)







### 乐观锁和悲观锁

Java 中的乐观锁与悲观锁典型的就是：**CAS** 和 **synchronized**

1.乐观锁：乐观的认为，修改期间不会有其他线程进行干扰，以比较并重试的方式，就算有线程修改了也没关系，大不了重试一次。

- 优点：性能高于悲观锁
- 缺点：竞争激烈的情况下，会导致不断重试，反倒性能降低

2.悲观锁：悲观的认为，修改期间一定有其他线程干扰，所以修改前必须上锁，杜绝一切外部因素的干扰，只有当修改完成解锁，其他线程才有机会。

- 优点：上锁后数据绝对安全
- 缺点：上锁导致并发度降低













## 5.synchronized 锁升级流程

1.synchronized 属于 Java 能够保证代码原子性的一种原生操作，底层依靠 Monitor + MarkWord 实现加锁与解锁操作，属于**重量级锁**，一旦对对象加锁时，就需要创建一个`ObjectMonitor`，并在对象头的 MarkWord 中与之关联，虽能保证原子性，但同样带来性能的消耗。

2.所以 synchronized 一直以性能不高所被诟病。

3.在**JDK 1.6 之后，为了优化 synchronized 的性能，引入了「锁升级」机制**，不再是上来就直接用重量级锁，而是根据并发程度，从**无锁 → 偏向锁 → 轻量级锁 → 重量级锁**，仅在竞争激烈时采用重量级锁，从而大幅提升性能

4.锁升级之所以能够提高 synchronized 的性能，本质上就是尽可能地不创建 Monitor（锁监视器），也就是尽可能地不使用重量级锁，除非到了万不得已，才使用。







### 无锁状态

- 对象刚创建时，MarkWord 中没有任何锁标记
- 线程可以自由竞争









### 轻量级锁

1.适用场景：**少量线程交替持有锁，无真正并发竞争。**

虽然某个**对象被多个线程**访问上锁，但多个线程的**访问时间是错开**的（同一时刻不存在竞争关系），可使用**轻量级锁优化**。

- 好比一间房间，小明在上午使用，小红在下午使用，他们两个人的使用是交替的，同一时刻不存竞争。



2**.轻量级锁的原理**

轻量级锁依靠 **锁记录（Lock Record）对象 + CAS** 实现加锁解锁操作。

**Lock Record** 是轻量级锁阶段，线程在**自己的栈帧**中创建的数据结构，用于记录对象原有的 MarkWord。

**Lock Record** 包含两部分：

- **Object reference** **对象指针**：记录锁住的对象的地址。
- **Displaced Mark Word**：记录对象的 **Mark Word**



3.加锁流程：

- 线程在自己的栈帧中创建 `Lock Record`
- 通过 CAS 尝试将 MarkWord 复制到 Lock Record，并将 MarkWord 指向锁记录
- 成功 → 获得轻量级锁
- 失败 → 说明有竞争，膨胀为重量级锁



4.解锁流程：

- 检查当前线程的 Lock Record 中 Displaced Mark Word 是否为 `null`
- 若为 `null` → 表示重入，直接弹出 Lock Record，解锁完成（未真正释放锁）
- 若不为 `null` → 通过 **CAS** 尝试将 Displaced Mark Word 还原回对象的 MarkWord
- CAS 成功 → 解锁完成，对象恢复无锁状态（`01`）
- CAS 失败 → 说明锁已膨胀为重量级锁，进入 ObjectMonitor 的重量级锁解锁流程（唤醒等待线程）



5.流程演示：

**加锁**

（1）程T1执行 method1，在栈里创建一个栈帧，栈帧里创建一个**锁记录（Lock Record）对象**，Lock Record包含两部分：

- **Object reference** **对象指针**：记录锁住的对象的地址。
- **Displaced Mark Word**：记录对象的 **Mark Word**

![](jvm学习笔记.assets/屏幕截图 2026-06-08 132008.png)

（2）尝试获取锁，让**锁记录中的 Object reference** 指向加锁的对象，并尝试 CAS 赋值 Object 的 Mark Word，将 MarkWord 的值存入到锁记录中。

![](jvm学习笔记.assets/屏幕截图 2026-06-08 132205.png)

（3）如果 **CAS 成功**，对象头中存储**锁记录的地址**和状态00，代表获得了轻量级锁，该线程给对象加了锁。

![](jvm学习笔记.assets/屏幕截图 2026-06-08 132415.png)

（4）如果**CAS失败**，分两种情况：

**情况 1：轻量级锁已被其他线程持有（最常见）**

- 对象头标志位 = **`00`**（轻量级锁状态）
- 对象头存储的是 **其他线程的 Lock Record 地址**
- 当前线程 CAS 失败 → **锁膨胀为重量级锁**（因为说明有真正的并发竞争）

**情况 2：当前线程重入（不是真正的失败）**

- 线程自己又执行了synchronized（**锁重入**）
- 检查发现对象头中的 Lock Record 地址指向当前线程的栈帧
- 这不是 CAS 失败，而是重入判定（前面会先判断，不会走到 CAS 失败）
- 处理方式：在当前线程栈中再创建一个 Lock Record
  - Object reference 还会指向锁对象，但是 CAS 交换会失败，因为线程自己已经上过锁了。此时锁记录不会存储对象的 Mark Word，而是空 null

![](jvm学习笔记.assets/屏幕截图 2026-06-08 133255.png)



**解锁**

（1）退出 synchronized 代码块（解锁），如果锁记录取值为 null，代表有重入，重置锁记录，重入数-1。

（2）不为 null，会 CAS 将 Mark Word 的值恢复给对象头

- 成功，对象头被还原为原始 MarkWord，对象头标志位从 `00` 变为 `01`，并弹出 Lock Record，解锁成功

- 失败，说明轻量级锁进入了膨胀或已经升级为重量级锁，进入**重量级锁的解锁流程**

![](jvm学习笔记.assets/屏幕截图 2026-06-08 133917.png)









### 自旋优化

重量级锁竞争时，可以使用自旋进行优化。

- **自旋**就是：竞争的时候，发现已经线程抢到对象锁了，这个线程暂时先不进入 Monitor 的 EntryList 受到 Blocked，而是尝试几次循环，如果循环的过程中发现持锁线程已经释放锁了，它就可以成为新的 Owner 了，避免了阻塞，这是**自旋成功**。

- **自旋失败**：循环过程中，其他线程没释放锁，导致线程还是抢不到锁，最后还是会进入 EntrtList中。

单核CPU自旋没有用，因为自旋会使用到CPU，单核情况下，一个线程如果已经持有锁，根本没有 CPU 分给其他线程去自旋。













### 锁膨胀

1.线程尝试加**轻量级锁**，但是 **CAS** 操作失败，一种情况代是其他线程已经为对象加上了**轻量级锁**，此时产生竞争，发生**锁膨胀**，**轻量级锁**变为**重量级锁**。

**2.加锁流程：**

（1）T1想给对象加轻量级锁，使用 CAS 操作交换对象的 Mark Word，但是T0已经给对象加了轻量级锁。

![](jvm学习笔记.assets/屏幕截图 2026-06-08 142940.png)

（2）T1加轻量级锁肯定失败，这时会先让T1进行自旋优化：

- T1 CAS 失败后，**不会立刻膨胀**
- 会先**自旋若干次**（默认 10 次，可通过 `-XX：PreBlockSpin` 调整）
- 如果自旋期间 T0 释放了锁，T1 直接获得锁，**不会膨胀**
- 如果自旋次数用完 T0 仍未释放锁，**才真正开始膨胀**

（3）**开始膨胀：**

- 因为T1拿不到锁，不能让他干耗着，而轻量级锁没有阻塞队列的概念，此时会为 Object 对象创建一个 **Monitor 锁监视器**，让 **Object 的 Mark Word 指向重量级锁的地址，状态变为10**，Monitor的 Owner 设置为T0
- T0 栈帧中的 Lock Record，其中的 **Displaced Mark Word 置为 null**
- 此时就变为了重量级锁
- 然后T1会进入 **Monitor 的 EntryList BLOCKED**

![](jvm学习笔记.assets/屏幕截图 2026-06-08 143252.png)

**3.解锁流程：**

- T0 想要解锁，尝试 CAS 将 Displaced Mark Word 还原回对象头，但对象头此时已经指向 Monitor（与备份值不同），CAS 必然失败
- T0 发现 Displaced Mark Word 为 `null`（膨胀标记），**或者**通过对象头标志位 `10` 判断出锁已膨胀，于是进入重量级锁解锁流程：
  - 通过对象头的 MarkWord 找到 Monitor
  - 将 Owner 设置为空
  - 唤醒 EntryList 中的等待线程











### 偏向锁

1.轻量级锁提高了 synchronized 的性能，但同样带来了一个新的性能开销：**轻量级锁**每次重入造成多次 CAS 操作的问题

2.我们看这样的一个场景：

轻量级锁在没有竞争的时候（自己一个线程），多次执行 synchronized（产生锁重入），而轻量级锁底层依靠 Lock Record + CAS 实现，每次重入都需要创建 Lock Record，并 CAS 交换对象的 Mark Word。

而每做一次 CAS 都会带来性能的开销。

![](jvm学习笔记.assets/屏幕截图 2026-06-08 150310.png)

为了避免重复的 CAS 操作，引入了偏向锁进行优化



3.**偏向锁**是 JDK 1.6 引入的锁优化机制，核心思想是：**一个线程获得锁后，消除这个线程后续重入时的所有同步开销**。

4.**核心原理:**

如果一个锁被同一个线程反复获取，JVM 就让该锁“偏向”这个线程，之后该线程进出 synchronized 块时，**不再需要任何 CAS 操作**，只检查对象头中的线程 ID 是否匹配。



5.对象头中的偏向锁状态

**关键字段**：

- `threadId`：持有偏向锁的线程 ID
- `biased_lock`（偏向标志）：1 表示可偏向，0 表示不可偏向
- `lock`（锁标志）：`01` 表示无锁或偏向锁（需配合 biased_lock 区分）



**6.偏向锁的工作流程:**

**（1）对象初始状态（可偏向）**

对象刚创建时，若偏向锁功能开启（JDK 1.6-14 默认开启），对象头初始就标记为“可偏向”：

- `biased_lock = 1`（可偏向）
- `threadId = 0`（未偏向任何线程）
- `lock = 01`



**（2） 线程获取偏向锁**

```java
线程 A 首次进入 synchronized
    ↓
检查对象头是否可偏向（biased_lock=1）
    ↓
检查 threadId 是否为 0
    ↓
CAS 将自己的 threadId 写入对象头
    ↓
CAS 成功 → 获得偏向锁
```

**后续重入**：

- 线程 A 再次进入 synchronized
- 检查对象头中的 threadId 是否等于自己
- 相等 → 直接进入，**零开销**
- 无需 CAS，无需创建 Lock Record



7.演示流程：

- 第一次使用CAS的时候，将**线程ID**设置到对象的对象头中的**Mark Word**中，也就是Mark Word不在存储轻量级锁的锁记录**Lock Record的地址**，也不存储重量级锁**Monitor的地址**，只存储**持锁线程ID**，将对象锁状态设为 biased_lock:1 ， lock:01

- 之后要是再抢锁，发现线程ID是自己，就不用重新CAS。只要不发生竞争，这个对象就归这个线程所有。

![image-20260608151342899](jvm学习笔记.assets/image-20260608151342899.png)









#### 偏向锁的撤销

1.偏向锁撤销是当其他线程尝试获取一个已经被偏向的锁时，JVM 需要执行的**锁状态转换操作**，将偏向锁退回到不可偏向的未锁定状态或者升级为轻量级锁。

2.造成偏向锁撤销的原因有：

| **其他线程尝试获取锁**         | 线程 B 尝试获取已被线程 A 偏向的锁        | ✅ 是 |
| ------------------------------ | ----------------------------------------- | ---- |
| **调用 `hashCode()`**          | 对象头需要存储 hashCode，与 threadId 冲突 | ✅ 是 |
| **调用 `wait()` / `notify()`** | 这些方法依赖重量级锁的 Monitor            | ✅ 是 |





**（1）撤销-调用对象的hashCode（）**

如果对象此时处于偏向锁状态，调用对象的hashCode（）方法会出现很诡异的一件事：

偏向锁会被撤销，对象的锁状态从101 变为 001。

原因：

- 偏向锁会在对象头中存储线程 ID，而调用 hashCode() 后需要在对象头中存储 hashCode，由于 Mark Word 空间有限，无法同时存储两者，因此 JVM 会撤销偏向锁，并将锁升级为轻量级锁或其他状态。



**（2）撤销-其他线程使用对象**

- 当有其他线程使用偏向锁对象时候，偏向锁会升级为轻量级锁。



**（3）撤销-调用wait/notify**

- 偏向锁升级为重量级锁。











# 十二.结尾寄语

当你读到这里，恭喜你完成了《JVM由浅入深_字节码级别分析》的所有学习，让我先对你说一句：牛逼👍

至此有关《JVM由浅入深_字节码级别分析》全部更新完毕。

本项目是我从0到1，基于 HotSpot 虚拟机学习 JVM 的全部过程，历时长达一个月。

从最初的懵逼，为什么是这样的？到字节码指令，到对象内存布局，再到GC、类加载与字节码、synchronized 锁升级的每一个细节，每一行笔记、每一张图示，都是逐字推敲、反复验证的结果。

### 为什么要做这件事？

讲真的，在我学习并记录的时候，最开始并没有想过要做一份开源文档，但是随着我学习的愈发深刻，我能大致感同身受与我同为学习者在学的过程中所遇到的问题。

表面上看，是在学 JVM；本质上，是在建立一种“**从底层看问题**”的思维方式。

当别人还在纠结“synchronized 是不是太重了”时，你能说出偏向锁的 threadId 存在对象头的哪一位、轻量级锁的 Lock Record 在栈帧中如何重入、重量级锁的 Monitor 如何唤醒 EntryList 中的线程——这种差异，就是**内功**。

### 关于坚持

一个月说长不长，说短不短。中间有过卡壳、有过推翻重写、也有过“为了一个 CAS 失败场景翻遍源码”的较真。但回头看，正是这些较真，让这份笔记有了厚度。

感谢自己没有在半路停下。

### 关于未来

JVM 的学习没有终点。这份笔记只是一个阶段的总结，后续可能还会围绕以下方向继续深耕：

- 垃圾回收器的细节对比（G1、ZGC、Shenandoah）
- JVM 具体调优案例
- JDK 21+ 下虚拟线程与 JVM 的适配

但那是之后的事了。

### 最后

如果这份笔记能帮助到任何一个正在学习 JVM 的人，那它的意义就远不止于“我的学习记录”。

**与诸君共勉。**

—— 写于一个终于把 JVM 搞懂的夜晚......
