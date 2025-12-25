

---

## 一、集合框架总体结构

### 1. 两大核心体系

- **Collection**：处理单一元素的容器（如 List、Set、Queue）。
    
- **Map**：键为 key、值为 value 的映射结构（不继承 Collection）。  
    **作用差异**：Collection 用于存元素序列；Map 用于 key → value 映射。([JavaGuide](https://javaguide.cn/java/collection/java-collection-questions-01.html?utm_source=chatgpt.com "Java集合常见面试题总结(上)"))
    

### 2. 主要接口及特点

| 接口    | 语义               | 是否可重复    | 是否有序      |
| ----- | ---------------- | -------- | --------- |
| List  | 有序元素集合           | 是        | 是         |
| Set   | 不重复元素集合          | 否        | 不一定       |
| Queue | 队列结构（FIFO/优先级顺序） | 可重复      | 是         |
| Map   | 键值对映射            | key 不可重复 | key 不保证顺序 |

---

## 二、核心实现类与底层数据结构

### 1. List 系列

- **ArrayList**：基于动态数组（Object[]）实现，支持随机访问，扩容机制是 _原容量×1.5 复制至新数组_。
    
- **LinkedList**：双向链表结构，不支持快速随机访问，但插入删除头尾效率更优。
    
- **Vector**：老旧实现，线程安全，通常不推荐。
    

> 不同场景可根据操作密集型选择：随机访问优先 → ArrayList；频繁插入删除 → LinkedList。

### 2. Set 系列

- **HashSet**：基于 HashMap 实现，无序、唯一。
    
- **LinkedHashSet**：基于 LinkedHashMap，维护插入顺序。
    
- **TreeSet**：基于红黑树，支持排序。
    

> Set 的核心逻辑依赖元素的 `hashCode()` 和/或 `compareTo()`；不同实现有不同性能与顺序保障。([JavaGuide](https://javaguide.cn/java/collection/java-collection-questions-01.html?utm_source=chatgpt.com "Java集合常见面试题总结(上)"))

### 3. Queue 系列

- **PriorityQueue**：堆结构，通过 Comparator 或自然顺序排序。
    
- **ArrayDeque**：基于可变数组的双端队列，性能优于 LinkedList。
    
- **BlockingQueue**：支持生产者–消费者模式（阻塞特性）。
    

> 区分 _Queue_（单端）与 _Deque_（双端）。([JavaGuide](https://javaguide.cn/java/collection/java-collection-questions-01.html?utm_source=chatgpt.com "Java集合常见面试题总结(上)"))

### 4. Map 系列

- **HashMap**：数组 + 链表/红黑树（JDK8 后），key 可为 null。
    
- **LinkedHashMap**：HashMap + 双向链表，保持插入/访问顺序。
    
- **TreeMap**：红黑树结构，按 key 排序。
    
- **Hashtable**：线程安全旧实现，不推荐。
    

> Map 实现的底层结构决定了其查找、插入、排序行为和性能特征。([JavaGuide](https://javaguide.cn/java/collection/java-collection-questions-01.html?utm_source=chatgpt.com "Java集合常见面试题总结(上)"))

---

## 三、常见面试考点与精要回答

### 1. List vs Set vs Map vs Queue

- **List**：有序、可重复；**Set**：不重复；
    
- **Queue**：按规则出队（可能是优先队列，而非 FIFO）；
    
- **Map**：键唯一映射值。
    

### 2. ArrayList 和 LinkedList 的关键区别

**随机访问**：ArrayList O(1) VS LinkedList O(n)  
**插入/删除**：ArrayList 移动数组开销 VS LinkedList 修改指针开销  
**空间利用**：数组连续 vs 链表节点指针额外空间

### 3. HashMap 的底层机制（JDK8）

- 桶数组 + 链表 → 当链表长度 >8 并且容量 ≥ 64 时转成**红黑树**；
    
- 使用位运算替代 `%length` 以优化索引计算；
    
- 支持 null key 与 null value。
    

### 4. fail-fast 与 fail-safe

- **fail-fast**：迭代器在检测 concurrent 修改（modCount）时抛出 ConcurrentModificationException；
    
- **fail-safe**：如 CopyOnWriteArrayList，通过写时复制避免冲突但具有副本语义。
    

> 这是并发集合和常规集合行为的关键区别。

### 5. 优先队列 PriorityQueue 特性

- 非线程安全、无 null 元素；
- 底层二叉堆实现；
- 可通过 Comparator 自定义优先级。

---

## 四、集合选型与适用场景

| 场景       | 推荐集合                    | 理由           |
| -------- | ----------------------- | ------------ |
| 需要快速随机访问 | ArrayList               | O(1) 索引      |
| 频繁插入/删除  | LinkedList / ArrayDeque | 链表或双端队列      |
| 唯一元素且无序  | HashSet                 | HashMap 驱动   |
| 有序集合     | TreeSet / TreeMap       | 排序结构         |
| 高并发读写    | 并发集合（不在本文深述）            | JUC 提供线程安全版本 |
|          |                         |              |
|          |                         |              |

> 应根据数据量、操作密集度和线程需求综合评估。

## Map 系列核心对比

### 1. **HashMap vs Hashtable**

|特性|HashMap|Hashtable|
|---|---|---|
|线程安全|❌ 非线程安全|✅ 线程安全（方法同步）|
|性能|高|低（同步开销）|
|是否允许 null|key 可为 null，value 可为 null|不允许 null key/value|
|默认容量 & 扩容|默认 16，扩容 2 倍|默认 11，扩容 2n + 1|
|推荐程度|✔ 广泛使用|❌ 不推荐（已基本淘汰）|

**面试角度核心输出**

- HashMap 性能优于 Hashtable，因为后者所有方法都同步。
    
- Hashtable 设计较早，不支持 null；现代应用优先用 ConcurrentHashMap 替代线程安全场景。
    

---

### 2. **HashMap vs TreeMap vs LinkedHashMap**

**HashMap**

- 底层数组 + 链表/红黑树（JDK8）
    
- 无序
    
- 查询效率优秀（O(1) 平均）
    

**TreeMap**

- 基于红黑树
    
- 有序（按照 key 排序）
    
- 查询/插入 O(log n)
    
- 提供导航操作如 `ceilingEntry`、`floorEntry` 等（SortedMap/NavigableMap
    

**LinkedHashMap**

- HashMap + 双向链表
    
- 保留插入顺序或访问顺序（可配置）
    
- 遍历稳定性强
    
- 常用于 LRU 缓存实现（accessOrder 模式）
    

**面试重点总结**  
按所需行为选型：

- **快速查找**：HashMap
    
- **有序遍历**：LinkedHashMap / TreeMap
    
- **基于排序的范围查找**：TreeMap
    

---

### 3. **HashMap vs HashSet**

- HashSet 底层基于 HashMap 实现
    
- add 操作实际调用 HashMap.put(key, PRESENT)
    
- HashSet 只存元素，不存值
    
- key 的唯一性由 hashCode + equals 保证
    
- 对象在桶中位置由 hashCode 决定，若冲突则 equals 决定是否重复添加
    

**面试输出要点**  
HashSet 不允许重复，是通过 HashMap 键唯一性实现的；HashMap 通过 hash + equals 保证 key 唯一。

---

## 二、ConcurrentHashMap 深度理解

### 1. **线程安全实现对比（JDK7 vs JDK8）**

| 版本       | 锁策略                       | 核心特性                                                 |
| -------- | ------------------------- | ---------------------------------------------------- |
| **JDK7** | Segment 分段锁               | 每个段有独立 ReentrantLock，写锁隔离，提高并发写性能                    |
| **JDK8** | Node + CAS + synchronized | 取消 Segment，使用 CAS 保证读无锁，写只 synchronized 当前节点，大幅提升并发度 |

**实现细节要点**   
- **JDK8**
    
    - 利用 volatile + CAS 保证数组结构安全
        
    - 插入冲突时局部 synchronized 仅锁定链表头节点或树节点
        
    - 链表长度超过阈值转红黑树以优化查找性能（树化）
        

**面试答题模板**

> _“JDK8 以后的 ConcurrentHashMap 取消分段锁设计，采用更细粒度的 CAS + synchronized 保证线程安全，同时结合链表/红黑树结构优化性能，提高整体并发能力。”_

---

## 三、Collections 工具类使用与限制

### 1. **主要功能分类**

|功能类别|常用方法|
|---|---|
|排序与变换|sort, reverse, shuffle, swap, rotate|
|查找与统计|binarySearch, max/min, frequency|
|修改与替换|fill, replaceAll|
|线程安全包装|synchronizedList/Map/Set/Collection|

**说明**

- Collections.sort 支持自然排序与自定义 Comparator
    
- binarySearch 需要排序后 List
    
- synchronizedXxx 方法并非真正并发集合，效率低，不推荐用于高并发场景，用 JUC 并发集合替代更优。
    

---

## 四、必备面试场景题模板

### 1. **如何保证 Map 并发安全？**

- 普通 Map：非线程安全（如 HashMap）
    
- Hashtable：线程安全但性能差
    
- 使用 ConcurrentHashMap 优于 synchronizedMap
    
- synchronizedMap 是粗粒度锁，每次访问均锁定整个 Map
    
- ConcurrentHashMap 支持更高并发度、读无锁策略
    

---

### 2. **如何根据业务选择集合？**

|业务需求|推荐实现|
|---|---|
|需要高并发读写|ConcurrentHashMap / CopyOnWriteArrayList|
|有序需要稳定输出|LinkedHashMap / TreeMap|
|仅插入删除|LinkedList / ArrayDeque|
|快速随机访问|ArrayList|

---

## 五、应答模板示例（面试）

**Q:** HashMap 与 Hashtable 区别？  
**A:**

- HashMap 非线程安全、允许 null key/value；Hashtable 线程安全不允许 null。
    
- HashMap 扩容 2 倍；Hashtable 扩容 2n+1。
    
- Hashtable 基于 synchronized 方法，性能较低，现代建议使用 ConcurrentHashMap 代替。
    

**Q:** ConcurrentHashMap 线程安全如何保证？  
**A:**

- JDK8 后采用 CAS + synchronized 把锁粒度降到节点级别，结合红黑树/链表结构提升并发性能。
    
- 相比 Segment 锁，适用于高并发写场景。