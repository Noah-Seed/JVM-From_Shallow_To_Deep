<div align="center">

  <!-- 深浅色自适应封面 Banner（GitHub 自动切换） -->
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/images/banner-light.svg">
    <img alt="JVM Bytecode Analysis - From Shallow to Deep" src="docs/images/banner-dark.svg" width="100%">
  </picture>

  <br><br>

  <h1>📘 JVM 由浅入深 · 字节码级别分析</h1>

  <p>
    <strong>从 0 到 1 吃透 HotSpot 虚拟机底层原理、字节码指令、GC 调优、类加载与 JMM 并发模型</strong>
  </p>

  <!-- 徽章栏 -->
  <p>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-F89820?style=flat-square" alt="License: MIT"></a>
    <a href="https://www.oracle.com/java/technologies/javase-downloads.html"><img src="https://img.shields.io/badge/Java-8%2B-38BDF8?style=flat-square&logo=openjdk&logoColor=white" alt="Java 8+"></a>
    <a href="https://github.com/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep/stargazers"><img src="https://img.shields.io/github/stars/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep?style=flat-square&color=FBBF24" alt="GitHub Stars"></a>
    <a href="https://github.com/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep/network/members"><img src="https://img.shields.io/github/forks/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep?style=flat-square&color=6366F1" alt="GitHub Forks"></a>
    <a href="https://github.com/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep/issues"><img src="https://img.shields.io/github/issues/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep?style=flat-square&color=2DD4BF" alt="GitHub Issues"></a>
    <a href="https://github.com/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep/commits/main"><img src="https://img.shields.io/github/last-commit/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep?style=flat-square&color=A78BFA" alt="Last Commit"></a>
    <a href="https://gitee.com/zhang-zhaobo-is-the-666-master/jvm-bytecode_-analysis-from_-shallow_-to_-deep"><img src="https://img.shields.io/badge/Mirror-Gitee-C71D23?style=flat-square&logo=gitee&logoColor=white" alt="Gitee Mirror"></a>
  </p>

  <!-- 语言切换 -->
  <p>
    <b>简体中文</b> · <a href="README.en.md">English</a>
  </p>

  <!-- 快捷导航 -->
  <p>
    <a href="#roadmap"><b>学习路线</b></a> ·
    <a href="#modules"><b>核心导览</b></a> ·
    <a href="#toc"><b>完整目录</b></a> ·
    <a href="#interviews"><b>面试速览</b></a> ·
    <a href="#cheatsheet"><b>参数速查</b></a> ·
    <a href="#usage"><b>使用方式</b></a>
  </p>

</div>

---

## 📖 项目简介

对于复杂底层、抽象原理的学习，有时掌握一份好的学习笔记，常常能够达到事半功倍的目的。本项目是一份从 0 到 1 系统学习 Java 虚拟机（基于 **HotSpot**）整理而成的完整实战笔记，结合视频课程、技术文章与大量调试实操，以 **文字拆解 + 图解流程 + 源码案例 + 字节码分析** 的方式，带你逐层穿透 JVM 底层实现逻辑。

> [!TIP]
> **点击开始阅读**：[进入完整正文 `jvm学习笔记.md`](jvm学习笔记.md)（共 12 章，支持目录内所有小节锚点一键直达）。

| 章节体量 | 文档行数 | 正文字数 | 配图引用 | 代码示例 | 目标版本 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **12 大章节** | **9,200+ 行** | **15 万+ 字** | **267 处** | **202 段** | **HotSpot JDK 8+** |

### ✨ 笔记特色

- 🧩 **体系完整**：覆盖内存结构、GC 回收与调优、字节码结构、编译期语法糖、类加载器、JIT 运行期优化到 JMM 与锁升级全链路。
- 🔬 **字节码级剖析**：不止停留在背结论，配合 `javap`、HSDB、栈帧与操作数栈图解，把 `i++`、多态、异常处理、`synchronized` 拆到指令级。
- 🛠️ **实战诊断导向**：配备 CPU 飙高排查、堆内存溢出分析、GC 日志解读、大对象 OOM 等可复现案例。
- 🎯 **面试高频直击**：贯穿 `StringTable` 与 `intern()`、`volatile` 内存屏障、CAS、偏向/轻量/重量级锁升级、双亲委派与 G1 等核心考点。

---

<a id="roadmap"></a>

## 🗺️ 知识全景与学习路线

<div align="center">
  <img src="docs/images/jvm-panorama.svg" alt="JVM Architecture & Learning Panorama" width="100%">
</div>

<br>

如果你是首次系统学习 JVM，推荐按以下 **四个阶段** 循序渐进阅读（也可按需跳读感兴趣模块）：

```mermaid
flowchart LR
    A["阶段一 · 夯实基础<br/>第 1–3 章<br/>定义 / 路线 / 内存结构"] --> B["阶段二 · 回收与调优<br/>第 4–5 章<br/>GC 算法 / G1 / 参数调优"]
    B --> C["阶段三 · 字节码与加载<br/>第 6–9 章<br/>Class 结构 / 语法糖 / 类加载器"]
    C --> D["阶段四 · 性能与并发<br/>第 10–12 章<br/>JIT / 反射 / JMM 与锁升级"]

    style A fill:#1E2650,stroke:#38BDF8,stroke-width:2px,color:#F8FAFC
    style B fill:#1E2650,stroke:#2DD4BF,stroke-width:2px,color:#F8FAFC
    style C fill:#1E2650,stroke:#A78BFA,stroke-width:2px,color:#F8FAFC
    style D fill:#2A1D15,stroke:#F89820,stroke-width:2px,color:#FEF3C7
```

---

<a id="modules"></a>

## 🎨 核心模块视觉导览

以下四个核心模块覆盖了日常排查、性能调优与中高级面试的绝大部分重点内容。点击每组标题下的链接即可直达正文对应章节。

### 01 · JVM 运行时内存结构

<div align="center">
  <img src="docs/images/module-memory.svg" alt="JVM Runtime Memory Structure" width="100%">
</div>

- **线程私有**：程序计数器（唯一不会 OOM）、虚拟机栈（栈帧、逃逸分析、栈溢出、`jstack` CPU 诊断）、本地方法栈。
- **线程共享**：堆（`Eden / S0 / S1 / Old`、OOM 与 `jmap` 诊断）、方法区（永久代 → 元空间演进、常量池、`StringTable` 机制与调优）。
- **堆外内存**：NIO 直接内存分配、释放原理、`Unsafe` 类与 `-XX:+DisableExplicitGC` 陷阱。
- 👉 直达章节：[三.JVM 内存结构](jvm学习笔记.md#三jvm-内存结构) · [StringTable](jvm学习笔记.md#stringtable) · [线程运行诊断](jvm学习笔记.md#线程运行诊断) · [直接内存](jvm学习笔记.md#6直接内存)

---

### 02 · GC 垃圾回收与调优

<div align="center">
  <img src="docs/images/module-gc.svg" alt="GC Algorithms & Collectors" width="100%">
</div>

- **判断与引用**：引用计数法 vs 可达性分析、`GC Roots` 定位，强 / 软 / 弱 / 虚 / 终结器五种引用及引用队列应用。
- **算法与分代**：标记-清除、标记-整理、标记-复制对比；新生代 `Minor GC` 与老年代 `Full GC` 晋升与回收流程。
- **收集器与调优**：Serial、Parallel、CMS 到 **G1**（Region、Card Table 卡表、Remark、JDK 8u20/8u40/8u60/9 特性演进）及实战调优案例。
- 👉 直达章节：[四.GC 垃圾回收](jvm学习笔记.md#四gc-垃圾回收) · [8.G1垃圾回收器](jvm学习笔记.md#8g1垃圾回收器) · [五.GC 垃圾回收调优](jvm学习笔记.md#五gc-垃圾回收调优)

---

### 03 · 类加载与字节码剖析

<div align="center">
  <img src="docs/images/module-classloading.svg" alt="Class Loading & Bytecode" width="100%">
</div>

- **Class 与字节码**：魔数 `0xCAFEBABE`、主版本号、常量池、`javap` 反编译、方法执行栈帧图解、`i++` 拆解、对象结构、多态 `invokevirtual` 与异常表（`try-catch-finally`）。
- **编译期语法糖**：默认构造器、自动拆装箱、泛型擦除、可变参数、增强 `for`、枚举、`try-with-resources`、桥接方法与匿名内部类。
- **加载与委派**：加载 → 链接（验证 / 准备 / 解析）→ 初始化，启动/扩展/应用/自定义类加载器、双亲委派模式与线程上下文类加载器。
- 👉 直达章节：[六.类加载与字节码](jvm学习笔记.md#六类加载与字节码) · [七.编译期处理](jvm学习笔记.md#七编译期处理) · [八.类加载阶段](jvm学习笔记.md#八类加载阶段) · [九.类加载器](jvm学习笔记.md#九类加载器)

---

### 04 · JMM 内存模型与锁升级

<div align="center">
  <img src="docs/images/module-jmm.svg" alt="JMM & synchronized Lock Escalation" width="100%">
</div>

- **三大特性**：主存与工作内存交互、原子性（`synchronized` 源码及字节码 `monitorenter/monitorexit`）、可见性（`volatile` 读写屏障）、有序性与指令重排。
- **无锁并发**：`CAS` 原理与乐观锁 / 悲观锁对比。
- **锁升级路径**：无锁 → 偏向锁（及撤销）→ 轻量级锁（`Lock Record` + CAS + 自旋优化）→ 锁膨胀为重量级锁（`ObjectMonitor`）。
- 👉 直达章节：[十一.JMM 内存模型](jvm学习笔记.md#十一jmm-内存模型) · [volatile 原理](jvm学习笔记.md#volatile原理) · [4.CAS 详解](jvm学习笔记.md#4cas-详解) · [5.synchronized 锁升级流程](jvm学习笔记.md#5synchronized-锁升级流程)

---

<a id="toc"></a>

## 🗂️ 完整 12 章目录

<details open>
<summary><b>展开 / 收起全部 12 章导航（点击任意小节直达正文）</b></summary>

| 章节 | 核心小节直达 |
| :--- | :--- |
| **[一.JVM 定义](jvm学习笔记.md#一jvm-定义)** | JVM 核心职责、跨平台原理与基本特点 |
| **[二.学习路线](jvm学习笔记.md#二学习路线)** | 整体知识脉络与学习建议 |
| **[三.JVM 内存结构](jvm学习笔记.md#三jvm-内存结构)** | [1.程序计数器](jvm学习笔记.md#1程序计数器) · [2.虚拟机栈](jvm学习笔记.md#2虚拟机栈)（[逃逸分析](jvm学习笔记.md#逃逸分析) / [栈内存溢出](jvm学习笔记.md#栈内存溢出) / [线程运行诊断](jvm学习笔记.md#线程运行诊断)）· [3.本地方法栈](jvm学习笔记.md#3本地方法栈) · [4.堆](jvm学习笔记.md#4堆)（[堆内存溢出](jvm学习笔记.md#堆内存溢出) / [堆内存诊断](jvm学习笔记.md#堆内存诊断)）· [5.方法区](jvm学习笔记.md#5方法区)（[常量池](jvm学习笔记.md#常量池) / [运行时常量池](jvm学习笔记.md#运行时常量池) / [StringTable](jvm学习笔记.md#stringtable) / [intern( )](jvm学习笔记.md#intern-) / [性能调优](jvm学习笔记.md#stringtable-性能调优)）· [6.直接内存](jvm学习笔记.md#6直接内存)（[Unsafe 类](jvm学习笔记.md#unsafe-类) / [禁用显式回收](jvm学习笔记.md#禁用显式回收)） |
| **[四.GC 垃圾回收](jvm学习笔记.md#四gc-垃圾回收)** | [1.判断垃圾的算法](jvm学习笔记.md#1判断垃圾的算法)（[GC Roots](jvm学习笔记.md#gc-roots)）· [2.五种引用](jvm学习笔记.md#2五种引用) · [3.引用的应用](jvm学习笔记.md#3引用的应用)（[引用队列](jvm学习笔记.md#引用队列)）· [4.垃圾回收算法](jvm学习笔记.md#4垃圾回收算法) · [5.分代回收机制](jvm学习笔记.md#5分代回收机制) · [6.GC 分析](jvm学习笔记.md#6gc-分析)（[相关 VM 参数](jvm学习笔记.md#相关-vm-参数) / [案例1](jvm学习笔记.md#案例1gc分析) / [案例2](jvm学习笔记.md#案例2大对象oom)）· [7.垃圾回收器](jvm学习笔记.md#7垃圾回收器)（[Serial](jvm学习笔记.md#串行-serial) / [Parallel](jvm学习笔记.md#吞吐量优先-parallel) / [CMS](jvm学习笔记.md#cms)）· [8.G1垃圾回收器](jvm学习笔记.md#8g1垃圾回收器)（[Card Table 卡表](jvm学习笔记.md#card-table-卡表) / [Remark 重新标记](jvm学习笔记.md#remark-重新标记)） |
| **[五.GC 垃圾回收调优](jvm学习笔记.md#五gc-垃圾回收调优)** | [1.调优领域](jvm学习笔记.md#1调优领域) · [2.确定目标](jvm学习笔记.md#2确定目标) · [3.最快的 GC 是不发生 GC](jvm学习笔记.md#3最快的-gc-是不发生-gc) · [4.新生代调优](jvm学习笔记.md#4新生代调优) · [5.新生代-Survivor调优](jvm学习笔记.md#5新生代-survivor调优) · [6.老年代调优](jvm学习笔记.md#6老年代调优) · [7.案例](jvm学习笔记.md#7案例) |
| **[六.类加载与字节码](jvm学习笔记.md#六类加载与字节码)** | [1.类文件结构](jvm学习笔记.md#1类文件结构)（[magic](jvm学习笔记.md#magic) / [major_version](jvm学习笔记.md#major_version) / [constant_pool](jvm学习笔记.md#constant_pool)）· [2.javap 工具](jvm学习笔记.md#2javap-工具) · [3.图解方法执行流程](jvm学习笔记.md#3图解方法执行流程) · [4.图解 i++](jvm学习笔记.md#4图解-i) · [5.对象的结构](jvm学习笔记.md#5对象的结构) · [6.多态的原理](jvm学习笔记.md#6多态的原理)（[HSDB](jvm学习笔记.md#运行-hsdb-工具) / [invokevirtual](jvm学习笔记.md#invokevirtual-指令)）· [7.异常处理](jvm学习笔记.md#7异常处理)（[try-catch](jvm学习笔记.md#try-catch-原理) / [finally](jvm学习笔记.md#finally-原理)） |
| **[七.编译期处理](jvm学习笔记.md#七编译期处理)** | [1.默认构造器](jvm学习笔记.md#1默认构造器) · [2.自动拆装箱](jvm学习笔记.md#2自动拆装箱) · [3.泛型集合取值](jvm学习笔记.md#3泛型集合取值) · [4.可变参数](jvm学习笔记.md#4可变参数) · [5.增强for循环](jvm学习笔记.md#5增强for循环) · [6.枚举类](jvm学习笔记.md#6枚举类) · [7.try-with-resources](jvm学习笔记.md#7try-with-resources) · [8.方法重写时的桥接方法](jvm学习笔记.md#8方法重写时的桥接方法) · [9.匿名内部类](jvm学习笔记.md#9匿名内部类) |
| **[八.类加载阶段](jvm学习笔记.md#八类加载阶段)** | [1.加载](jvm学习笔记.md#1加载) · [2.链接](jvm学习笔记.md#2链接)（[验证](jvm学习笔记.md#验证) / [准备](jvm学习笔记.md#准备) / [解析](jvm学习笔记.md#解析)）· [3.初始化](jvm学习笔记.md#3初始化) · [4.使用](jvm学习笔记.md#4使用) · [5.练习](jvm学习笔记.md#5练习)（[练习1](jvm学习笔记.md#练习1) / [练习2](jvm学习笔记.md#练习2)） |
| **[九.类加载器](jvm学习笔记.md#九类加载器)** | [1.启动类加载器](jvm学习笔记.md#1启动类加载器) · [2.扩展类加载器](jvm学习笔记.md#2扩展类加载器) · [3.应用程序类加载器](jvm学习笔记.md#3应用程序类加载器) · [4.双亲委派模式](jvm学习笔记.md#4双亲委派模式) · [5.线程上下文类加载器](jvm学习笔记.md#5线程上下文类加载器) · [6.自定义类加载器](jvm学习笔记.md#6自定义类加载器) |
| **[十.运行期优化](jvm学习笔记.md#十运行期优化)** | [1.即时编译器](jvm学习笔记.md#1即时编译器)（[逃逸分析](jvm学习笔记.md#逃逸分析-1) / [方法内联](jvm学习笔记.md#方法内联)）· [2.反射](jvm学习笔记.md#2反射)（[反射优化](jvm学习笔记.md#反射优化)） |
| **[十一.JMM 内存模型](jvm学习笔记.md#十一jmm-内存模型)** | [1.原子性](jvm学习笔记.md#1原子性)（[主存与工作内存](jvm学习笔记.md#主存与工作内存) / [synchronized 详解](jvm学习笔记.md#synchronized-详解) / [字节码角度分析](jvm学习笔记.md#synchronized-原理字节码角度分析)）· [2.可见性](jvm学习笔记.md#2可见性)（[volatile](jvm学习笔记.md#volatile) / [volatile原理](jvm学习笔记.md#volatile原理)）· [3.有序性](jvm学习笔记.md#3有序性) · [4.CAS 详解](jvm学习笔记.md#4cas-详解)（[乐观锁和悲观锁](jvm学习笔记.md#乐观锁和悲观锁)）· [5.synchronized 锁升级流程](jvm学习笔记.md#5synchronized-锁升级流程)（[偏向锁](jvm学习笔记.md#偏向锁) / [轻量级锁](jvm学习笔记.md#轻量级锁) / [自旋优化](jvm学习笔记.md#自旋优化) / [锁膨胀](jvm学习笔记.md#锁膨胀)） |
| **[十二.结尾寄语](jvm学习笔记.md#十二结尾寄语)** | 为什么要做这件事 · 关于坚持 · 关于未来 |

</details>

---

<a id="interviews"></a>

## 🎯 高频面试题速览

点击题目展开核心要点，想看完整字节码推演和代码示例可直达正文对应章节：

<details>
<summary><b>Q1. <code>"a" + "b"</code>、<code>s1 + s2</code> 与 <code>intern()</code> 的引用比较结果为什么不同？</b></summary>

- `"a" + "b"` 是字面量拼接，直接复用串池中的 `"ab"` 引用；`s1 + s2` 是变量拼接，会在堆中创建新的 `"ab"` 对象。
- JDK 7/8 下调用 `x2.intern()` 时，若串池尚无 `"cd"`，会尝试把**该对象引用**直接放入串池，因此先 `intern()` 再字面量赋值时 `x1 == x2` 为 `true`；反之串池已存在则入池失败，结果为 `false`。
- 📖 详见：[StringTable 面试题](jvm学习笔记.md#stringtable-面试题) · [intern( )](jvm学习笔记.md#intern-)
</details>

<details>
<summary><b>Q2. <code>i++</code> / <code>count++</code> 为什么不是线程安全的？</b></summary>

- 从字节码层面看，自增并不是单条原子指令，而是拆分为读取变量、执行运算、写回结果等多个步骤。
- 多线程并发时指令发生交错，一个线程的写入可能覆盖另一个线程的更新，导致最终结果小于预期。
- 📖 详见：[4.图解 i++](jvm学习笔记.md#4图解-i) · [1.原子性](jvm学习笔记.md#1原子性)
</details>

<details>
<summary><b>Q3. <code>volatile</code> 是如何保证可见性与有序性的？</b></summary>

- 底层实现原理是**内存屏障**：写操作后插入写屏障，将之前对共享变量的改动（包括非 `volatile` 变量）刷新到主存；读操作前插入读屏障，确保后续读取来自主存最新值。
- 同时通过屏障限制重排序以保障有序性，但需注意 `volatile` 不保证复合操作（如自增）的原子性。
- 📖 详见：[volatile 原理](jvm学习笔记.md#volatile原理) · [3.有序性](jvm学习笔记.md#3有序性)
</details>

<details>
<summary><b>Q4. <code>synchronized</code> 的锁升级过程是怎样的？</b></summary>

- 对象初始为**无锁状态**（`001`）；单线程反复获取时使用**偏向锁**（`101`），仅检查对象头线程 ID，免去重复 CAS 开销。
- 少量线程交替访问时升级为**轻量级锁**（`00`），通过栈帧 `Lock Record` + CAS 交换 Mark Word，并辅以自旋优化；一旦并发竞争激烈无法获取，则膨胀为**重量级锁**（`10`），关联 `ObjectMonitor`。
- 📖 详见：[5.synchronized 锁升级流程](jvm学习笔记.md#5synchronized-锁升级流程)
</details>

<details>
<summary><b>Q5. G1 垃圾回收器是如何实现可预测停顿时间的？</b></summary>

- G1 将堆内存划分为多个等大 `Region`（1~32MB，可动态作为 Eden、Survivor、Old 或 Humongous），综合高吞吐与低延迟，默认目标停顿 200ms。
- 回收阶段分为 `Young Collection` → `Young Collection + Concurrent Mark` → `Mixed Collection`，优先回收垃圾最多的区域，并通过 `-XX:MaxGCPauseMillis` 指定目标停顿时间。
- 📖 详见：[8.G1垃圾回收器](jvm学习笔记.md#8g1垃圾回收器) · [G1 垃圾回收阶段](jvm学习笔记.md#g1-垃圾回收阶段)
</details>

<details>
<summary><b>Q6. 什么是双亲委派模式？它的工作流程是什么？</b></summary>

- 类加载器收到加载请求时（通过 `ClassLoader.loadClass()`），不会先自己加载，而是**自下而上委托**父类加载器（`Custom` → `AppClassLoader` → `ExtClassLoader` → `Bootstrap ClassLoader`）。
- 只有父类加载器检查并确认无法加载时，才**自上而下回退**交给子类尝试加载，保证核心类库的安全性与全局唯一性。
- 📖 详见：[4.双亲委派模式](jvm学习笔记.md#4双亲委派模式)
</details>

---

<a id="cheatsheet"></a>

## ⚡ JVM 核心参数与工具速查

以下整理了笔记实战案例中高频出现的 VM 参数与诊断命令，方便日常开发与排查时随时查阅。

### 常用 VM 参数

| 分类 | 参数 | 含义说明 |
| :--- | :--- | :--- |
| **堆与栈** | `-Xms` / `-Xmx` | 设置堆内存初始大小 / 最大大小（也可写为 `-XX:MaxHeapSize=size`） |
| **堆与栈** | `-Xmn` | 设置新生代大小（等价于 `-XX:NewSize` + `-XX:MaxNewSize`） |
| **堆与栈** | `-Xss` | 设置每个线程的虚拟机栈大小 |
| **方法区 / 直接内存** | `-XX:MaxMetaspaceSize=10m` | 限制元空间最大内存 |
| **方法区 / 直接内存** | `-XX:MaxDirectMemorySize=100M` | 限制直接内存上限 |
| **StringTable / GC** | `-XX:StringTableSize=200000` | 调整串池哈希桶数量以降低冲突、优化性能 |
| **StringTable / GC** | `-XX:+PrintStringTableStatistics` | 打印 `StringTable` 统计信息 |
| **StringTable / GC** | `-XX:+DisableExplicitGC` | 禁用 `System.gc()` 触发的显式 Full GC |
| **GC 日志与分代** | `-verbose:gc` / `-XX:+PrintGCDetails` | 输出简易 / 详细 GC 日志 |
| **GC 日志与分代** | `-XX:SurvivorRatio=ratio` | 设置新生代 Eden 与 Survivor 区的固定比例 |
| **GC 日志与分代** | `-XX:MaxTenuringThreshold=15` | 设置对象晋升老年代的最大年龄阈值 |
| **GC 日志与分代** | `-XX:+PrintTenuringDistribution` | 打印每次 GC 后存活对象的年龄分布 |
| **回收器选择** | `-XX:+UseSerialGC` / `-XX:+UseParallelGC` / `-XX:+UseConcMarkSweepGC` / `-XX:+UseG1GC` | 分别启用 Serial / Parallel / CMS / G1 垃圾回收器 |
| **G1 调优** | `-XX:G1HeapRegionSize=16m` | 指定 G1 单个 Region 大小（1–32MB） |
| **G1 调优** | `-XX:MaxGCPauseMillis=200` | 指定 G1 目标停顿时间（毫秒） |
| **JIT 观察** | `-XX:+PrintCompilation` / `-XX:-DoEscapeAnalysis` | 打印 JIT 编译信息 / 关闭逃逸分析对比性能 |

### 常用诊断与分析工具

| 工具 | 典型用途 | 笔记关联 |
| :--- | :--- | :--- |
| `javap` | 反编译 `.class` 文件，查看常量池、字节码指令、栈帧与异常表 | [2.javap 工具](jvm学习笔记.md#2javap-工具) |
| `jps` | 查看当前运行的 Java 进程 PID | [线程运行诊断](jvm学习笔记.md#线程运行诊断) |
| `jstack` | 导出线程快照，定位 CPU 占用过高与死锁线程 | [线程运行诊断](jvm学习笔记.md#线程运行诊断) |
| `jmap` | 查看堆内存占用、对象分布及导出堆转储文件 | [堆内存诊断](jvm学习笔记.md#堆内存诊断) |
| `jconsole` / `jvisualvm` | 图形化监控堆内存、线程与 GC 变化趋势 | [堆内存诊断](jvm学习笔记.md#堆内存诊断) |
| `HSDB` | HotSpot 调试器，深入查看对象内存布局与虚方法表（多态底层） | [运行 HSDB 工具](jvm学习笔记.md#运行-hsdb-工具) |

---

## ✅ 适用人群

- ✅ 有一定 Java 基础，希望从字节码层彻底理解 JVM 的开发者
- ✅ 准备 Java 中高级面试、需要系统串联高频考点的求职者
- ✅ 对 GC 日志分析、内存排查与性能调优感兴趣的工程师
- ✅ 想参考结构化笔记从 0 到 1 搭建个人 JVM 知识体系的学习者

---

<a id="usage"></a>

## 🚀 使用方式

> [!IMPORTANT]
> 本项目包含 200+ 张高清图解与截图（`jvm学习笔记.assets/`），克隆仓库时可能需要一定时间；若只想在线浏览，可直接访问下方 GitHub / Gitee 仓库地址。

### 1. 在线预览

- 🌐 **GitHub**：<https://github.com/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep>
- 🌐 **Gitee（国内镜像）**：<https://gitee.com/zhang-zhaobo-is-the-666-master/jvm-bytecode_-analysis-from_-shallow_-to_-deep>

### 2. 本地阅读（推荐）

```bash
git clone https://github.com/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep.git
cd JVM-Bytecode_Analysis-From_Shallow_To_Deep
```

推荐使用以下工具打开 [jvm学习笔记.md](jvm学习笔记.md)：

- [Typora](https://typora.io/)（推荐，图文渲染与大纲跳转体验最佳）
- VS Code + **Markdown Preview Enhanced** 插件

---

## 🤝 贡献与反馈

由于个人水平有限，笔记中难免存在表述不够严谨或理解待完善之处，欢迎通过以下方式一起完善这份开源笔记：

- 发现错误、错别字或失效链接 → 提交 [Issue](https://github.com/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep/issues)
- 愿意补充案例、新版本 JDK 特性或优化排版 → 发起 [Pull Request](https://github.com/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep/pulls)

## 📄 开源协议

本项目采用 [MIT License](LICENSE) 开源协议，可自由学习、引用与二次整理，请保留原始署名。

---

<div align="center">

  **如果这份笔记对你理解 JVM 有所帮助，欢迎点一个 ⭐️ [Star](https://github.com/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep) 支持一下！**

</div>
