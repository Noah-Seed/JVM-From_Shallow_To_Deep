<div align="center">

  <!-- Adaptive Dark/Light Hero Banner (auto-switches on GitHub) -->
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/images/banner-light.svg">
    <img alt="JVM Bytecode Analysis - From Shallow to Deep" src="docs/images/banner-dark.svg" width="100%">
  </picture>

  <br><br>

  <h1>📘 JVM Bytecode Analysis: From Shallow to Deep</h1>

  <p>
    <strong>A practical, bytecode-level guide to HotSpot internals — Memory, GC Tuning, ClassLoading, Bytecode &amp; JMM</strong>
  </p>

  <!-- Badges -->
  <p>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-F89820?style=flat-square" alt="License: MIT"></a>
    <a href="https://www.oracle.com/java/technologies/javase-downloads.html"><img src="https://img.shields.io/badge/Java-8%2B-38BDF8?style=flat-square&logo=openjdk&logoColor=white" alt="Java 8+"></a>
    <a href="https://github.com/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep/stargazers"><img src="https://img.shields.io/github/stars/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep?style=flat-square&color=FBBF24" alt="GitHub Stars"></a>
    <a href="https://github.com/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep/network/members"><img src="https://img.shields.io/github/forks/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep?style=flat-square&color=6366F1" alt="GitHub Forks"></a>
    <a href="https://github.com/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep/issues"><img src="https://img.shields.io/github/issues/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep?style=flat-square&color=2DD4BF" alt="GitHub Issues"></a>
    <a href="https://github.com/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep/commits/main"><img src="https://img.shields.io/github/last-commit/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep?style=flat-square&color=A78BFA" alt="Last Commit"></a>
    <a href="https://gitee.com/zhang-zhaobo-is-the-666-master/jvm-bytecode_-analysis-from_-shallow_-to_-deep"><img src="https://img.shields.io/badge/Mirror-Gitee-C71D23?style=flat-square&logo=gitee&logoColor=white" alt="Gitee Mirror"></a>
  </p>

  <!-- Language Switcher -->
  <p>
    <a href="README.zh-CN.md">简体中文</a> · <b>English</b>
  </p>

  <!-- Quick Navigation -->
  <p>
    <a href="#roadmap"><b>Roadmap</b></a> ·
    <a href="#modules"><b>Core Modules</b></a> ·
    <a href="#toc"><b>Contents</b></a> ·
    <a href="#interviews"><b>Interview Q&amp;A</b></a> ·
    <a href="#cheatsheet"><b>Cheatsheet</b></a> ·
    <a href="#usage"><b>Usage</b></a>
  </p>

</div>

---

## 📖 Overview

This repository is a comprehensive, hands-on study note built from 0 to 1 on the **HotSpot Java Virtual Machine (JVM)**. Combining structured explanations, visual diagrams, runnable Java examples, and `javap` bytecode disassemblies, it walks you through JVM internals layer by layer.

> [!NOTE]
> The full study note ([`jvm学习笔记.md`](jvm学习笔记.md)) is written in **Simplified Chinese**. All chapter links below jump directly to the exact section anchors inside the note.

| Chapters | Lines | Characters | Image Refs | Code Blocks | Target Runtime |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **12 Chapters** | **9,200+** | **150,000+** | **267** | **202** | **HotSpot JDK 8+** |

### ✨ Highlights

- 🧩 **End-to-End Coverage**: Runtime memory areas, GC algorithms & tuning, class file structure, compile-time syntactic sugar, class loading, JIT optimizations, and JMM concurrency.
- 🔬 **Bytecode-Level Analysis**: Uses `javap`, HSDB, stack frame diagrams, and operand stack traces to dissect `i++`, polymorphism, exception tables, and `synchronized`.
- 🛠️ **Diagnostics-Driven**: Includes reproducible cases for high-CPU thread tracing, heap OOM analysis, GC log inspection, and large-object OOM.
- 🎯 **Interview-Ready**: Covers classic hot topics including `StringTable` & `intern()`, `volatile` memory barriers, CAS, `synchronized` lock escalation, parent delegation, and G1 GC.

---

<a id="roadmap"></a>

## 🗺️ Architecture Panorama & Learning Roadmap

<div align="center">
  <img src="docs/images/jvm-panorama.svg" alt="JVM Architecture & Learning Panorama" width="100%">
</div>

<br>

If you are learning JVM systematically for the first time, following these **four progressive phases** is recommended:

```mermaid
flowchart LR
    A["Phase 1 · Fundamentals<br/>Ch. 1–3<br/>Intro / Roadmap / Memory"] --> B["Phase 2 · GC & Tuning<br/>Ch. 4–5<br/>Algorithms / G1 / Flags"]
    B --> C["Phase 3 · Bytecode & Loading<br/>Ch. 6–9<br/>Class File / Sugar / Loaders"]
    C --> D["Phase 4 · Perf & Concurrency<br/>Ch. 10–12<br/>JIT / Reflection / JMM"]

    style A fill:#1E2650,stroke:#38BDF8,stroke-width:2px,color:#F8FAFC
    style B fill:#1E2650,stroke:#2DD4BF,stroke-width:2px,color:#F8FAFC
    style C fill:#1E2650,stroke:#A78BFA,stroke-width:2px,color:#F8FAFC
    style D fill:#2A1D15,stroke:#F89820,stroke-width:2px,color:#FEF3C7
```

---

<a id="modules"></a>

## 🎨 Core Module Visual Guide

### 01 · JVM Runtime Memory Structure

<div align="center">
  <img src="docs/images/module-memory.svg" alt="JVM Runtime Memory Structure" width="100%">
</div>

- **Thread-Private**: PC Register (the only area that never throws OOM), VM Stack (frames, escape analysis, `StackOverflowError`, `jstack` CPU diagnosis), Native Method Stack.
- **Thread-Shared**: Heap (`Eden / S0 / S1 / Old`, OOM & `jmap` inspection), Metaspace (PermGen → Metaspace evolution, constant pools, `StringTable` internals & tuning).
- **Off-Heap**: NIO Direct Memory allocation, reclamation via `Cleaner` / `Unsafe`, and the `-XX:+DisableExplicitGC` pitfall.
- 👉 Jump to note: [Ch. 3 Memory Structure](jvm学习笔记.md#三jvm-内存结构) · [StringTable](jvm学习笔记.md#stringtable) · [Thread Diagnostics](jvm学习笔记.md#线程运行诊断) · [Direct Memory](jvm学习笔记.md#6直接内存)

---

### 02 · GC Algorithms & Tuning

<div align="center">
  <img src="docs/images/module-gc.svg" alt="GC Algorithms & Collectors" width="100%">
</div>

- **Reachability & References**: Reference Counting vs Reachability Analysis (`GC Roots`), and all five reference types (Strong, Soft, Weak, Phantom, Finalizer) with `ReferenceQueue`.
- **Algorithms & Generations**: Mark-Sweep, Mark-Compact, Mark-Copy trade-offs; Young Gen `Minor GC` and Old Gen `Full GC` promotion flow.
- **Collectors & Tuning**: Serial, Parallel, CMS, and **G1** (Regions, Card Table, Remark, JDK 8u20/8u40/8u60/9 enhancements) plus practical tuning cases.
- 👉 Jump to note: [Ch. 4 GC](jvm学习笔记.md#四gc-垃圾回收) · [G1 Collector](jvm学习笔记.md#8g1垃圾回收器) · [Ch. 5 GC Tuning](jvm学习笔记.md#五gc-垃圾回收调优)

---

### 03 · Class Loading & Bytecode

<div align="center">
  <img src="docs/images/module-classloading.svg" alt="Class Loading & Bytecode" width="100%">
</div>

- **Class File & Bytecode**: Magic `0xCAFEBABE`, `major_version`, constant pool, `javap`, method execution frames, `i++` bytecode breakdown, object layout, `invokevirtual` polymorphism, and exception tables (`try-catch-finally`).
- **Compile-Time Sugar**: Default constructor, autoboxing, generics type erasure, varargs, enhanced `for`, enums, `try-with-resources`, bridge methods, and anonymous inner classes.
- **Loading & Delegation**: Loading → Linking (Verify / Prepare / Resolve) → Initialization; Bootstrap / Extension / Application / Custom ClassLoaders, parent delegation, and thread context class loader.
- 👉 Jump to note: [Ch. 6 Bytecode](jvm学习笔记.md#六类加载与字节码) · [Ch. 7 Compile-Time](jvm学习笔记.md#七编译期处理) · [Ch. 8 Loading Phases](jvm学习笔记.md#八类加载阶段) · [Ch. 9 ClassLoaders](jvm学习笔记.md#九类加载器)

---

### 04 · JMM & Lock Escalation

<div align="center">
  <img src="docs/images/module-jmm.svg" alt="JMM & synchronized Lock Escalation" width="100%">
</div>

- **Three Properties**: Main vs Working Memory, Atomicity (`synchronized` & `monitorenter/monitorexit`), Visibility (`volatile` read/write barriers), Ordering & instruction reordering.
- **Lock-Free Concurrency**: `CAS` internals and optimistic vs pessimistic locking.
- **Lock Escalation**: Unlocked → Biased Lock (and revocation) → Lightweight Lock (`Lock Record` + CAS + spinning) → Heavyweight Lock (`ObjectMonitor`).
- 👉 Jump to note: [Ch. 11 JMM](jvm学习笔记.md#十一jmm-内存模型) · [volatile Internals](jvm学习笔记.md#volatile原理) · [CAS Deep Dive](jvm学习笔记.md#4cas-详解) · [Lock Escalation](jvm学习笔记.md#5synchronized-锁升级流程)

---

<a id="toc"></a>

## 🗂️ Complete 12-Chapter Contents

<details open>
<summary><b>Expand / Collapse all 12 chapters (links jump to Chinese note anchors)</b></summary>

| Chapter | Key Sections |
| :--- | :--- |
| **[Ch. 1 · JVM Definition](jvm学习笔记.md#一jvm-定义)** | Core responsibilities, platform independence & key characteristics |
| **[Ch. 2 · Learning Roadmap](jvm学习笔记.md#二学习路线)** | Overall structure & study suggestions |
| **[Ch. 3 · Memory Structure](jvm学习笔记.md#三jvm-内存结构)** | [1. PC Register](jvm学习笔记.md#1程序计数器) · [2. VM Stack](jvm学习笔记.md#2虚拟机栈) ([Escape Analysis](jvm学习笔记.md#逃逸分析) / [StackOverflow](jvm学习笔记.md#栈内存溢出) / [Thread Diagnostics](jvm学习笔记.md#线程运行诊断)) · [3. Native Stack](jvm学习笔记.md#3本地方法栈) · [4. Heap](jvm学习笔记.md#4堆) ([OOM](jvm学习笔记.md#堆内存溢出) / [Diagnostics](jvm学习笔记.md#堆内存诊断)) · [5. Metaspace](jvm学习笔记.md#5方法区) ([Constant Pool](jvm学习笔记.md#常量池) / [Runtime Pool](jvm学习笔记.md#运行时常量池) / [StringTable](jvm学习笔记.md#stringtable) / [intern( )](jvm学习笔记.md#intern-) / [Tuning](jvm学习笔记.md#stringtable-性能调优)) · [6. Direct Memory](jvm学习笔记.md#6直接内存) ([Unsafe](jvm学习笔记.md#unsafe-类) / [DisableExplicitGC](jvm学习笔记.md#禁用显式回收)) |
| **[Ch. 4 · Garbage Collection](jvm学习笔记.md#四gc-垃圾回收)** | [1. Liveness](jvm学习笔记.md#1判断垃圾的算法) ([GC Roots](jvm学习笔记.md#gc-roots)) · [2. Five References](jvm学习笔记.md#2五种引用) · [3. Applications](jvm学习笔记.md#3引用的应用) ([ReferenceQueue](jvm学习笔记.md#引用队列)) · [4. GC Algorithms](jvm学习笔记.md#4垃圾回收算法) · [5. Generational GC](jvm学习笔记.md#5分代回收机制) · [6. GC Analysis](jvm学习笔记.md#6gc-分析) ([VM Flags](jvm学习笔记.md#相关-vm-参数) / [Case 1](jvm学习笔记.md#案例1gc分析) / [Case 2](jvm学习笔记.md#案例2大对象oom)) · [7. Collectors](jvm学习笔记.md#7垃圾回收器) ([Serial](jvm学习笔记.md#串行-serial) / [Parallel](jvm学习笔记.md#吞吐量优先-parallel) / [CMS](jvm学习笔记.md#cms)) · [8. G1 GC](jvm学习笔记.md#8g1垃圾回收器) ([Card Table](jvm学习笔记.md#card-table-卡表) / [Remark](jvm学习笔记.md#remark-重新标记)) |
| **[Ch. 5 · GC Tuning](jvm学习笔记.md#五gc-垃圾回收调优)** | [1. Tuning Areas](jvm学习笔记.md#1调优领域) · [2. Goals](jvm学习笔记.md#2确定目标) · [3. Fastest GC](jvm学习笔记.md#3最快的-gc-是不发生-gc) · [4. Young Gen](jvm学习笔记.md#4新生代调优) · [5. Survivor](jvm学习笔记.md#5新生代-survivor调优) · [6. Old Gen](jvm学习笔记.md#6老年代调优) · [7. Case Study](jvm学习笔记.md#7案例) |
| **[Ch. 6 · Class & Bytecode](jvm学习笔记.md#六类加载与字节码)** | [1. Class File](jvm学习笔记.md#1类文件结构) ([magic](jvm学习笔记.md#magic) / [major_version](jvm学习笔记.md#major_version) / [constant_pool](jvm学习笔记.md#constant_pool)) · [2. javap](jvm学习笔记.md#2javap-工具) · [3. Method Execution](jvm学习笔记.md#3图解方法执行流程) · [4. i++ Trace](jvm学习笔记.md#4图解-i) · [5. Object Layout](jvm学习笔记.md#5对象的结构) · [6. Polymorphism](jvm学习笔记.md#6多态的原理) ([HSDB](jvm学习笔记.md#运行-hsdb-工具) / [invokevirtual](jvm学习笔记.md#invokevirtual-指令)) · [7. Exceptions](jvm学习笔记.md#7异常处理) ([try-catch](jvm学习笔记.md#try-catch-原理) / [finally](jvm学习笔记.md#finally-原理)) |
| **[Ch. 7 · Compile-Time Sugar](jvm学习笔记.md#七编译期处理)** | [1. Default Ctor](jvm学习笔记.md#1默认构造器) · [2. Autoboxing](jvm学习笔记.md#2自动拆装箱) · [3. Generics](jvm学习笔记.md#3泛型集合取值) · [4. Varargs](jvm学习笔记.md#4可变参数) · [5. Enhanced for](jvm学习笔记.md#5增强for循环) · [6. Enums](jvm学习笔记.md#6枚举类) · [7. try-with-resources](jvm学习笔记.md#7try-with-resources) · [8. Bridge Methods](jvm学习笔记.md#8方法重写时的桥接方法) · [9. Anonymous Classes](jvm学习笔记.md#9匿名内部类) |
| **[Ch. 8 · Class Loading Phases](jvm学习笔记.md#八类加载阶段)** | [1. Loading](jvm学习笔记.md#1加载) · [2. Linking](jvm学习笔记.md#2链接) ([Verify](jvm学习笔记.md#验证) / [Prepare](jvm学习笔记.md#准备) / [Resolve](jvm学习笔记.md#解析)) · [3. Initialization](jvm学习笔记.md#3初始化) · [4. Usage](jvm学习笔记.md#4使用) · [5. Exercises](jvm学习笔记.md#5练习) ([Ex. 1](jvm学习笔记.md#练习1) / [Ex. 2](jvm学习笔记.md#练习2)) |
| **[Ch. 9 · ClassLoaders](jvm学习笔记.md#九类加载器)** | [1. Bootstrap](jvm学习笔记.md#1启动类加载器) · [2. Extension](jvm学习笔记.md#2扩展类加载器) · [3. Application](jvm学习笔记.md#3应用程序类加载器) · [4. Parent Delegation](jvm学习笔记.md#4双亲委派模式) · [5. Context Loader](jvm学习笔记.md#5线程上下文类加载器) · [6. Custom Loader](jvm学习笔记.md#6自定义类加载器) |
| **[Ch. 10 · Runtime Optimizations](jvm学习笔记.md#十运行期优化)** | [1. JIT Compiler](jvm学习笔记.md#1即时编译器) ([Escape Analysis](jvm学习笔记.md#逃逸分析-1) / [Inlining](jvm学习笔记.md#方法内联)) · [2. Reflection](jvm学习笔记.md#2反射) ([Optimization](jvm学习笔记.md#反射优化)) |
| **[Ch. 11 · JMM & Concurrency](jvm学习笔记.md#十一jmm-内存模型)** | [1. Atomicity](jvm学习笔记.md#1原子性) ([Memory Model](jvm学习笔记.md#主存与工作内存) / [synchronized](jvm学习笔记.md#synchronized-详解) / [Bytecode](jvm学习笔记.md#synchronized-原理字节码角度分析)) · [2. Visibility](jvm学习笔记.md#2可见性) ([volatile](jvm学习笔记.md#volatile) / [Internals](jvm学习笔记.md#volatile原理)) · [3. Ordering](jvm学习笔记.md#3有序性) · [4. CAS](jvm学习笔记.md#4cas-详解) ([Optimistic vs Pessimistic](jvm学习笔记.md#乐观锁和悲观锁)) · [5. Lock Escalation](jvm学习笔记.md#5synchronized-锁升级流程) ([Biased](jvm学习笔记.md#偏向锁) / [Lightweight](jvm学习笔记.md#轻量级锁) / [Spin](jvm学习笔记.md#自旋优化) / [Inflation](jvm学习笔记.md#锁膨胀)) |
| **[Ch. 12 · Closing Notes](jvm学习笔记.md#十二结尾寄语)** | Why build this · Consistency · Looking ahead |

</details>

---

<a id="interviews"></a>

## 🎯 High-Frequency Interview Q&amp;A

<details>
<summary><b>Q1. Why do <code>"a" + "b"</code>, <code>s1 + s2</code>, and <code>intern()</code> behave differently with <code>==</code>?</b></summary>

- `"a" + "b"` is folded at compile time and reuses the interned `"ab"` reference in `StringTable`, whereas `s1 + s2` concatenates variables at runtime and creates a new `"ab"` object on the heap.
- In JDK 7/8, `x2.intern()` places the **object reference** directly into `StringTable` if no equal string exists yet — so calling `intern()` before literal assignment yields `x1 == x2` (`true`), while calling it after yields `false`.
- 📖 Details: [StringTable Q&amp;A](jvm学习笔记.md#stringtable-面试题) · [intern( )](jvm学习笔记.md#intern-)
</details>

<details>
<summary><b>Q2. Why is <code>i++</code> / <code>count++</code> not thread-safe?</b></summary>

- At the bytecode level, incrementing is not a single atomic instruction — it splits into reading the value, computing the increment, and writing it back.
- Under concurrent execution, instructions interleave across threads and overwrite each other's updates, producing lost writes.
- 📖 Details: [i++ Trace](jvm学习笔记.md#4图解-i) · [Atomicity](jvm学习笔记.md#1原子性)
</details>

<details>
<summary><b>Q3. How does <code>volatile</code> guarantee visibility and ordering?</b></summary>

- Under the hood, `volatile` relies on **memory barriers**: a write barrier after a write flushes prior shared-variable modifications (including non-`volatile` variables) to main memory, while a read barrier before a read forces subsequent reads to load the latest value from main memory.
- Barriers also prevent prohibited instruction reordering, though `volatile` does **not** guarantee atomicity for compound operations like `count++`.
- 📖 Details: [volatile Internals](jvm学习笔记.md#volatile原理) · [Ordering](jvm学习笔记.md#3有序性)
</details>

<details>
<summary><b>Q4. How does <code>synchronized</code> lock escalation work in HotSpot?</b></summary>

- Objects start **Unlocked** (`001`). Repeated acquisition by the same thread uses a **Biased Lock** (`101`), checking only the thread ID in the Mark Word to avoid repeated CAS overhead.
- Alternating access across threads upgrades to a **Lightweight Lock** (`00`) using stack-frame `Lock Record` + CAS + adaptive spinning. Heavy contention inflates it into a **Heavyweight Lock** (`10`) backed by `ObjectMonitor`.
- 📖 Details: [Lock Escalation](jvm学习笔记.md#5synchronized-锁升级流程)
</details>

<details>
<summary><b>Q5. How does G1 achieve predictable pause times?</b></summary>

- G1 divides the heap into equal-sized `Region`s (1–32 MB each, dynamically serving as Eden, Survivor, Old, or Humongous) with a default pause target of 200 ms.
- Collection proceeds through `Young Collection` → `Young Collection + Concurrent Mark` → `Mixed Collection`, prioritizing regions with the most garbage while honoring `-XX:MaxGCPauseMillis`.
- 📖 Details: [G1 Collector](jvm学习笔记.md#8g1垃圾回收器) · [G1 Phases](jvm学习笔记.md#g1-垃圾回收阶段)
</details>

<details>
<summary><b>Q6. What is the Parent Delegation Model and why does it matter?</b></summary>

- When loading a class via `ClassLoader.loadClass()`, a loader first **delegates upward** to its parent (`Custom` → `AppClassLoader` → `ExtClassLoader` → `Bootstrap ClassLoader`).
- Only if the parent cannot find/load the class does loading **fall back downward** to the child, ensuring core library security and class uniqueness.
- 📖 Details: [Parent Delegation](jvm学习笔记.md#4双亲委派模式)
</details>

---

<a id="cheatsheet"></a>

## ⚡ JVM Flags &amp; Diagnostic Tools Cheatsheet

### Common VM Flags

| Category | Flag | Description |
| :--- | :--- | :--- |
| **Heap &amp; Stack** | `-Xms` / `-Xmx` | Initial / maximum heap size (or `-XX:MaxHeapSize=size`) |
| **Heap &amp; Stack** | `-Xmn` | Young generation size (equivalent to `-XX:NewSize` + `-XX:MaxNewSize`) |
| **Heap &amp; Stack** | `-Xss` | Per-thread VM stack size |
| **Metaspace / Direct** | `-XX:MaxMetaspaceSize=10m` | Caps maximum Metaspace size |
| **Metaspace / Direct** | `-XX:MaxDirectMemorySize=100M` | Caps maximum off-heap direct memory |
| **StringTable / GC** | `-XX:StringTableSize=200000` | Sets `StringTable` bucket count to reduce hash collisions |
| **StringTable / GC** | `-XX:+PrintStringTableStatistics` | Prints `StringTable` statistics on exit |
| **StringTable / GC** | `-XX:+DisableExplicitGC` | Ignores explicit `System.gc()` Full GC calls |
| **GC Logging** | `-verbose:gc` / `-XX:+PrintGCDetails` | Prints brief / detailed GC logs |
| **GC Logging** | `-XX:SurvivorRatio=ratio` | Sets fixed Eden-to-Survivor ratio |
| **GC Logging** | `-XX:MaxTenuringThreshold=15` | Sets max object age before promotion to Old Gen |
| **GC Logging** | `-XX:+PrintTenuringDistribution` | Logs surviving object age distribution per GC |
| **Collectors** | `-XX:+UseSerialGC` / `-XX:+UseParallelGC` / `-XX:+UseConcMarkSweepGC` / `-XX:+UseG1GC` | Selects Serial / Parallel / CMS / G1 collector |
| **G1 Tuning** | `-XX:G1HeapRegionSize=16m` | Sets G1 region size (1–32 MB) |
| **G1 Tuning** | `-XX:MaxGCPauseMillis=200` | Sets G1 pause-time target (ms) |
| **JIT Inspection** | `-XX:+PrintCompilation` / `-XX:-DoEscapeAnalysis` | Logs JIT compilations / disables escape analysis |

### Diagnostic &amp; Analysis Tools

| Tool | Typical Usage | Note Reference |
| :--- | :--- | :--- |
| `javap` | Disassembles `.class` files to inspect constant pools, bytecode, stack frames &amp; exception tables | [javap](jvm学习笔记.md#2javap-工具) |
| `jps` | Lists running Java process IDs (PIDs) | [Thread Diagnostics](jvm学习笔记.md#线程运行诊断) |
| `jstack` | Dumps thread stacks to diagnose high CPU usage and deadlocks | [Thread Diagnostics](jvm学习笔记.md#线程运行诊断) |
| `jmap` | Inspects heap usage, object histograms &amp; heap dumps | [Heap Diagnostics](jvm学习笔记.md#堆内存诊断) |
| `jconsole` / `jvisualvm` | GUI monitoring for heap, threads &amp; GC activity | [Heap Diagnostics](jvm学习笔记.md#堆内存诊断) |
| `HSDB` | HotSpot Serviceability Debugger for inspecting object headers &amp; vtables | [HSDB](jvm学习笔记.md#运行-hsdb-工具) |

---

## ✅ Who This Is For

- Java developers who want to understand JVM internals at the bytecode level
- Engineers preparing for mid-to-senior Java interviews
- Developers investigating GC logs, memory leaks, or CPU spikes
- Learners looking for a structured template to organize their own JVM notes

---

<a id="usage"></a>

## 🚀 Usage

> [!IMPORTANT]
> This repository includes 200+ high-resolution screenshots and diagrams (`jvm学习笔记.assets/`), so cloning may take a moment. You can also browse directly online via GitHub or Gitee.

### 1. Browse Online

- 🌐 **GitHub**: <https://github.com/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep>
- 🌐 **Gitee (Mirror)**: <https://gitee.com/zhang-zhaobo-is-the-666-master/jvm-bytecode_-analysis-from_-shallow_-to_-deep>

### 2. Read Locally (Recommended)

```bash
git clone https://github.com/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep.git
cd JVM-Bytecode_Analysis-From_Shallow_To_Deep
```

Recommended Markdown readers for [`jvm学习笔记.md`](jvm学习笔记.md):

- [Typora](https://typora.io/) (best outline & image rendering experience)
- VS Code + **Markdown Preview Enhanced**

---

## 🤝 Contributing &amp; Feedback

- Found a typo, inaccuracy, or broken link? Open an [Issue](https://github.com/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep/issues).
- Want to add examples, newer JDK features, or formatting improvements? Submit a [Pull Request](https://github.com/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep/pulls).

## 📄 License

Distributed under the [MIT License](LICENSE). Free to study, reference, and adapt with proper attribution.

---

<div align="center">

  **If this note helped you understand the JVM better, please consider giving it a ⭐️ [Star](https://github.com/zhangzb040630/JVM-Bytecode_Analysis-From_Shallow_To_Deep)!**

</div>
