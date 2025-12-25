### 1) 什么是进程（Process）
- 进程是程序的一次执行过程，是资源分配的基本单位。
- 启动 JVM 即创建一个进程，其中 main 线程为主线程。
### 2) 什么是线程（Thread）
- 线程是比进程更小的执行单位，也称为轻量级进程，调度的基本单位
- 同一进程内的线程共享 **堆** 和 **方法区**，但拥有各自的 **程序计数器、虚拟机栈、Native 方法栈**。
### 3) 线程 vs 进程 区别（必会）
- **资源共享**：线程共享进程堆/方法区，进程之间独立。
- **开销**：线程创建切换开销远小于进程。
- **调度主体**：线程由操作系统或 JVM 调度。

## 线程状态 & 生命周期

| 状态            | 含义        |
| ------------- | --------- |
| NEW           | 创建未启动     |
| RUNNABLE      | 已启动可运行    |
| BLOCKED       | 因锁竞争被阻塞   |
| WAITING       | 等待另一个线程操作 |
| TIMED_WAITING | 有超时限制的等待  |
| TERMINATED    | 执行完毕      |
## 三、线程调度 & 上下文切换

### 1) 线程调度
- JVM / OS 执行抢占式调度（通过时间片轮转机制）。
- Runnable 状态不等同于 Running，取决于调度。
### 2) 线程上下文切换
- 当线程被暂停或切换时，需要保存现场和恢复现场。
- 上下文切换涉及寄存器、程序计数器、栈帧等状态保存，频繁切换带来性能开销。

## 线程暂停机制

| 方法               | 是否释放锁  | 用途         |
| ---------------- | ------ | ---------- |
| `Thread.sleep()` | ❌ 不释放锁 | 单纯暂停当前线程执行 |
| `Object.wait()`  | ✅ 释放锁  | 线程等待其他线程通知 |

面试常问：为什么 wait 在 Object 类而不是 Thread 类？（因为 wait 操作对象监视器锁）‘

## 2️⃣ 死锁产生的四个必要条件
1. **互斥条件**  
    资源一次只能被一个线程占用（如锁）
2. **请求与保持条件**  
    线程已持有资源，同时请求新资源
3. **不可剥夺条件**  
    已获得的资源不能被强制抢占，只能主动释放
4. **循环等待条件**  
    多个线程之间形成环状资源等待链
### 排除死锁JVM 层面

- `jstack pid`
    
    - 可直接定位 **Found one Java-level deadlock**
        
- `jconsole / visualvm`
    
    - 可视化线程阻塞关系

## 5️⃣ 如何避免死锁
###  方法一：破坏循环等待
- **统一加锁顺序**
- 例如：始终先锁 A，再锁 B
### ✅ 方法二：使用可中断锁
- `ReentrantLock.lockInterruptibly()`
### ✅ 方法三：限时加锁
- `tryLock(timeout)`
### ✅ 方法四：减少锁粒度 / 使用无锁结构
- ConcurrentHashMap
- CAS / Atomic 类

# Java 内存模型 & JMM

**考点1 | 什么是 JMM？**

- **Java 内存模型定义了 线程之间如何通过主内存（主存）和工作内存（本地内存）交互**，以及 **可见性 / 有序性 / 原子性** 的保证规则。

**考点2 | volatile 的语义**
- **可见性**：写操作立即刷新到主内存，读操作从主内存读取。
- **禁止指令重排序**：在读/写 volatile 变量前后插入内存屏障，确保执行顺序。
- **不保证原子性**（++ 不是原子操作，需要 Lock 或 Atomic 支持）。
---
# volatile 与单例模式

**考点3 | 双重检查锁 + volatile 单例**
- 防止 **指令重排** 导致初始化对象引用提前赋值。
- JMM 保证写 volatile 之前的初始化对其他线程可见。
- 如果不是可能返回未初始化对象
```java
public final class Singleton {

    // 关键点：volatile 禁止指令重排，保证可见性
    private static volatile Singleton instance;

    // 私有构造函数，防止外部实例化
    private Singleton() {
        // 防止反射破坏单例（可选增强）
        if (instance != null) {
            throw new RuntimeException("Singleton already initialized");
        }
    }

    public static Singleton getInstance() {
        // 第一次检查：避免不必要的同步开销
        if (instance == null) {
            synchronized (Singleton.class) {
                // 第二次检查：确保只创建一次实例
                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}

```

---

# 同步策略 & 锁机制

## 1. 悲观锁 vs 乐观锁

**考点4 | 悲观锁 vs 乐观锁**

| 类型  | 核心思想          | Java 实现                        |
| --- | ------------- | ------------------------------ |
| 悲观锁 | 假定会冲突，每次访问都上锁 | `synchronized`、`ReentrantLock` |
| 乐观锁 | 假定不会冲突，提交前验证  | **CAS / Atomic 类**             |

**背诵模板：**

> 悲观锁避让冲突但有阻塞开销；乐观锁无阻塞但可能失败重试。
---

## 2. synchronized vs ReentrantLock（关键对比）

**考点5 | synchronized 特性**
- JVM 实现，内置锁（monitor）
- 可重入
- 自动释放锁（由 JVM 管理）
- 自旋、轻量锁、锁升级

**考点6 | ReentrantLock 特性**
- API 实现，更灵活
- 支持 **可中断锁、超时获取、公平锁/非公平锁**
- 显式 lock/unlock 需配合 try/finally
- 底层基于 **AQS（AbstractQueuedSynchronizer）** 实现锁队列机制。
    

**面试必背对比表：**

| 维度          | synchronized | ReentrantLock   |
| ----------- | ------------ | --------------- |
| 实现          | JVM          | API             |
| 功能          | 基本加锁         | 更多控制（中断/超时/公平性） |
| 性能优化        | JVM 优化       | 需要手动管理          |
| 是否必须 unlock | 否            | 是               |
|             |              |                 |

---

# 四、原子性 & CAS（核心并发基础）

**考点7 | CAS（Compare And Swap）是什么？**


> CAS 是一种无锁机制，通过 **比较预期值和当前值一致才交换** 实现原子更新。  
> 优点：并发性能高（无阻塞）。缺点：**ABA 问题与长时间自旋开销大**。([JavaGuide](https://javaguide.cn/java/concurrent/java-concurrent-questions-02.html "Java并发常见面试题总结（中） | JavaGuide"))

**CAS 局限：**
- 只能作用于一个变量
- 自旋失败重试 CPU 开销大
- 可用 **AtomicReference** 封装多个变量场景或组合对象 CAS。

---

# 五、内存屏障 & 指令重排序（底层原理）

**考点8 | 什么是内存屏障？**

面试重点概念：

- 内存屏障用于 **控制编译器和 CPU 重排序行为**
    
- volatile 操作会在前后插入内存屏障，保证顺序性和可见性。

# ThreadLocal

重要度：★★★★☆ (4/5)

要点（速记）

- 本质：ThreadLocal 为线程提供**线程范围的局部变量**，每个线程都有独立副本，避免共享并发冲突。
    
- 存储结构：ThreadLocalMap 在 Thread 对象中维护（key 为 ThreadLocal 实例弱引用，value 为实际值）。
    
- 生命周期与内存泄漏：如果 ThreadLocal 实例不再被引用但 Thread 存活，entry 的 key 可能为 null，value 若不清理会导致内存泄漏（尤其在线程池场景）。**务必在使用完毕后调用 remove()。**
    
- 典型用途：事务/会话上下文（如 traceId、DB-connection/context）、避免方法传参链。
    

典型面试问法与要点答案

- “ThreadLocal 是如何实现的？” → 说明 Thread 中有 ThreadLocalMap，key 为 ThreadLocal 的弱引用，value 为实际对象；解释弱引用与 GC 行为。
    
- “为什么 ThreadLocal 会内存泄漏？如何避免？” → 弱引用 key 变为 null 后 value 仍然可达，在线程长生命周期（线程池）中需手动 remove() 或使用 try-finally。
    
- “ThreadLocal 与 synchronized 比较？” → ThreadLocal 用于线程局部状态，避免竞争；synchronized 用于不同线程间同步，解决可见性/互斥。
    
---

# 线程池（ThreadPool）

重要度：★★★★★ (5/5)

要点（速记）

- 核心接口与类：`Executor`/`ExecutorService`、`ThreadPoolExecutor`、`Executors`。
    
- 关键参数：核心线程数 corePoolSize、最大线程数 maximumPoolSize、工作队列（Queue）、线程空闲存活时间 keepAliveTime、拒绝策略 RejectedExecutionHandler、线程工厂 ThreadFactory。
    
- 常用队列与含义：直接提交（SynchronousQueue）、有界队列（ArrayBlockingQueue）、无界队列（LinkedBlockingQueue）——不同队列影响扩容策略与吞吐/响应。


- 拒绝策略要点：AbortPolicy（默认，抛异常）、CallerRunsPolicy（回退给调用线程）、DiscardPolicy（静默丢弃）、DiscardOldestPolicy（丢弃队列头）。
## **一、线程池队列类型及运用场景**

1. **ArrayBlockingQueue**
    
    - 特点：有界数组队列，FIFO。
        
    - 行为：任务提交到队列后，如果核心线程已满，则进入队列排队；队列满时才会创建非核心线程或触发拒绝策略。
        
    - 场景：任务量可预估且稳定，比如业务请求量在可控范围内的场景。
        
2. **LinkedBlockingQueue**
    
    - 特点：链表实现，可有界或无界。
        
    - 行为：默认无界队列，核心线程满后任务进入队列排队；几乎不会触发非核心线程扩容，但可能导致任务堆积。
        
    - 场景：高吞吐量、任务量可控但可能波动较大，比如后台异步任务处理。
        
3. **SynchronousQueue**
    
    - 特点：不存储元素，每个插入操作必须等待线程接收。
        
    - 行为：没有缓冲区，每个任务提交直接触发线程创建或拒绝策略。
        
    - 场景：高并发短任务，任务必须立即执行，如 RPC 调用或异步事件处理。
        
4. **PriorityBlockingQueue**
    
    - 特点：优先级队列，按照任务优先级执行。
        
    - 行为：任务根据优先级排序执行，线程池扩容逻辑与 LinkedBlockingQueue 类似。
        
    - 场景：任务需要优先级调度，例如定时任务、任务调度系统。
        

**总结区别**：有界队列可以防止内存耗尽，无界队列吞吐量高但可能堆积任务，SynchronousQueue 没有缓冲，优先级队列支持任务优先级调度。
1. **AbortPolicy**
    
    - 行为：直接抛出 `RejectedExecutionException`。
        
    - 适用场景：核心任务，必须保证任务被处理，否则系统逻辑可能出错。
        
2. **CallerRunsPolicy**
    
    - 行为：提交任务的线程自己执行该任务。
        
    - 适用场景：高负载下流量控制，短任务可以接受延迟，同时减缓线程池压力。
        
3. **DiscardPolicy**
    
    - 行为：直接丢弃任务，不抛异常。
        
    - 适用场景：非核心任务可丢弃，避免线程池阻塞或内存耗尽。
        
4. **DiscardOldestPolicy**
    
    - 行为：丢弃队列中最旧的任务，并尝试提交当前任务。
        
    - 适用场景：高并发任务流，优先处理最新任务，丢弃过期或积压任务。


- 典型面试关注点：如何调参（业务特性、IO/CPU bound）、线程池创建反模式（避免使用 Executors.newFixedThreadPool/newCachedThreadPool 直接暴露无界队列或不可控增长）。
    


```java
public void execute(Runnable command) {
    if (command == null)
        throw new NullPointerException();

    int c = ctl.get();

    // 1. 当前工作线程数 < corePoolSize → 直接创建核心线程
    if (workerCountOf(c) < corePoolSize) {
        if (addWorker(command, true))
            return;
        c = ctl.get(); // 失败则重新读取状态
    }

    // 2. 线程池处于 RUNNING 状态 → 尝试入队
    if (isRunning(c) && workQueue.offer(command)) {
        int recheck = ctl.get();

        // 2.1 入队后发现线程池已不是 RUNNING → 回滚并拒绝
        if (!isRunning(recheck) && remove(command))
            reject(command);

        // 2.2 队列有任务但没有工作线程 → 兜底创建一个非核心线程
        else if (workerCountOf(recheck) == 0)
            addWorker(null, false);

    }
    // 3. 队列满 or 非 RUNNING → 尝试创建非核心线程
    else if (!addWorker(command, false)) {
        // 4. 创建失败 → 执行拒绝策略
        reject(command);
    }
}

```
典型面试问法与要点答案

- “ThreadPoolExecutor 的工作流程？” → 任务提交后先比较 corePoolSize，再放队列，再尝试扩容到 maximumPoolSize，最后调用拒绝策略。
    
- “如何为高并发短耗时任务调参？” → 偏向增加 corePool、使用有界队列并合适的拒绝策略，避免过大队列导致 OOM/延迟。
    
- “为什么不直接用 Executors 的静态工厂方法？” → 解释这些方法可能使用无界队列或容易导致资源耗尽，生产环境推荐显式构造 ThreadPoolExecutor 并设置合理参数。
    

常见坑/建议回答点

- 明确线程池与任务队列的相互作用（决定是否扩容）。
    
- 强调监控指标：活跃线程数、队列长度、拒绝计数、任务等待/执行时间。
    
- 在面试中给出调参思路（估算任务平均耗时、并发量、可容忍延迟、内存限制）。
    

面试记忆点（3-5 条）

- 提交流程：核心线程 -> 队列 -> 扩容 -> 拒绝策略。
    
- 重点参数：core、max、queue、keepAlive、rejection。
    
- 生产用法：自定义 ThreadPoolExecutor + 有界队列 + 合理拒绝策略 + 监控。
    

---

# Future / CompletableFuture / 异步任务处理

重要度：★★★★☆ (4/5)

要点（速记）

- `Future`：代表异步计算结果，支持 cancel、isDone、get（可能阻塞）。缺点：get 阻塞且不便于组合。
    
- `FutureTask`：实现 RunnableFuture，可用于提交到线程池或包装可调用任务。
    
- `CompletableFuture`（Java8+）：支持链式、非阻塞回调、异常处理、任务组合（thenApply/thenCompose/thenCombine/exceptionally/handle）、并行/异步执行（supplyAsync/runAsync）。是现代面试重点。
    
- 常见场景：异步并发调用、并行聚合（多个服务并行请求合并结果）、超时与容错（orTimeout/completeOnTimeout/handle）。
    

典型面试问法与要点答案

- “Future 有哪些缺点？为什么用 CompletableFuture？” → Future 阻塞、不支持回调和组合；CompletableFuture 提供丰富的非阻塞组合与异常处理能力。
    
- “如何用 CompletableFuture 并行调用多个服务并等待全部完成？” → 使用 `CompletableFuture.allOf(...)`，再 `.thenApply()` 聚合结果或 `join()`。注意异常传播与超时处理。
    
- “如何取消任务？” → 调用 Future.cancel(true/false)，讨论中断语义与任务需支持中断。
    

常见坑/建议回答点

- 不要滥用 blocking get()，优先使用非阻塞回调/组合。
    
- 任务超时与取消要显式处理（设置超时、使用 timeout 方法或外部调度器）。
    
- 在 CompletableFuture 中注意线程池来源（默认 ForkJoinPool.commonPool()）与可能的线程饱和，必要时传入自定义 Executor。
    

面试记忆点（3-5 条）

- Future 是阻塞式，CompletableFuture 是非阻塞且可组合。
    
- 用 allOf/anyOf 做并行聚合；记住异常处理链（exceptionally/handle）。
    
- 取消需要任务支持中断；注意线程池选择。
    

---

# AQS（AbstractQueuedSynchronizer）

重要度：★★★★★ (5/5)

要点（速记）

- 本质：AQS 是构建同步器（独占/共享锁）的**框架性基础**，基于一个同步队列（CLH 队列）实现线程排队与唤醒管理。多数 JDK 并发工具（ReentrantLock、Semaphore、CountDownLatch、FutureTask 的同步器部分）基于 AQS。
    
- 状态与队列：核心是 `int state`（子类通过 CAS 操作状态），以及双向 FIFO 等候队列（Node）。
    
- 模式：独占模式（exclusive）与共享模式（shared），子类通过实现 `tryAcquire`/`tryRelease`（独占）或 `tryAcquireShared`/`tryReleaseShared`（共享）来定义行为。
    
- 典型实现：ReentrantLock（独占，可重入）、Semaphore（共享许可）、CountDownLatch（共享-释放型）、ReadWriteLock 的实现思路。
    

典型面试问法与要点答案

- “AQS 的核心组成与工作流程？” → 说明 state、等待队列（Node），获取失败入队，阻塞/挂起，再由释放方通过唤醒逻辑 unpark 下一个等待节点。
    
- “如何实现一个简单的自定义同步器（例如一次性门）？” → 说明继承 AQS，重写 tryAcquireShared/tryReleaseShared；state 初始为 0，release 时 set state 并返回正值唤醒所有等待线程。
    
- “AQS 的独占与共享有什么区别？” → 独占只允许一个线程成功获取（如 ReentrantLock），共享允许多个线程同时通过（如 Semaphore）。
    

常见坑/建议回答点

- 面试中最好能画出简化的队列结构（head/tail）并解释入队/出队逻辑与 CAS。
    
- 理解为什么使用 CLH 队列（公平性、减少竞争）和 park/unpark（避免 busy-wait）。
    
- 能举出 AQS 在 JDK 中的典型应用（ReentrantLock、Semaphore、CountDownLatch、FutureTask 的同步机制）。
    

面试记忆点（3-5 条）

- AQS = state + FIFO 等候队列 + 子类实现 tryAcquire/tryRelease。
    
- 区分独占/共享模式与典型实现。
    
- 能用 3-4 行话描述线程失败入队、阻塞、释放唤醒流程。
    

---