### **一、总览与答题策略（要点）** ★5
**面试目的**：考察从Spring框架原理（IoC/AOP）、到Spring Boot自动装配与生产就绪特性、再到**云原生环境下微服务的容器化部署、编排与治理**的全栈理解和实战能力。
**答题策略**：
1.  **结论先行**：用1-2句话清晰给出定义或最终答案。
2.  **解析原理**：阐述核心机制、流程或设计思想。对于复杂问题（如事务传播），可配合流程图或比喻。
3.  **落地实践**：结合**生产场景**、常见配置、踩坑经验与优化方案进行说明，展现工程化思维。

### **二、Spring Core（IoC / DI / Bean）——必考与深问点** ★5
**1. 控制反转（IoC）与依赖注入（DI）**
*   **核心思想**：IoC是思想，DI是实现。将对象的创建与依赖关系的控制权从程序内部**反转**到外部容器。
*   **注入方式**：
    *   **构造器注入（推荐）**：保证依赖不可变、完全初始化的Bean，利于单元测试。是解决循环依赖的**前提**。
    *   Setter注入/字段注入：更灵活，但可能产生非完全初始化的对象。
*   **循环依赖**：Spring通过**三级缓存**（`singletonObjects`, `earlySingletonObjects`, `singletonFactories`）解决**单例Bean通过Setter/字段注入**的循环依赖。**构造器注入的循环依赖无法解决**，会在启动时抛出 `BeanCurrentlyInCreationException`。

**2. Bean 生命周期与作用域**
*   **作用域**：`singleton`（默认）、`prototype`、`request`、`session`等。
*   **生命周期关键扩展点**：
    1.  **实例化与属性填充**。
    2.  `BeanPostProcessor.postProcessBeforeInitialization`：**AOP代理等在此介入**。
    3.  初始化：`@PostConstruct`、`InitializingBean.afterPropertiesSet`、自定义 `init-method`。
    4.  `BeanPostProcessor.postProcessAfterInitialization`。
    5.  销毁：`@PreDestroy`、`DisposableBean.destroy`。

**3. 相关接口与注解**
*   `@Component`：通用注解。`@Repository`、`@Service`、`@Controller`是其特化，具有特定语义，`@Repository` 还封装了数据访问异常。
*   `BeanPostProcessor`：bean生命周期中的强大后置处理器，可用于修改bean或返回代理对象。`ApplicationContext` 会自动检测并注册它们。

### **三、AOP（面向切面编程）——常考点** ★5
*   **核心概念**：**连接点**（如方法执行）、**切点**（匹配连接点的表达式）、**通知**（增强逻辑）、**切面**（通知+切点）。
*   **通知类型**：`@Before`, `@After`, `@AfterReturning`, `@AfterThrowing`, `@Around`（功能最全，可控制是否执行目标方法）。
*   **实现原理**：基于**动态代理**。
    *   **JDK动态代理**：要求目标类**实现至少一个接口**，代理对象实现相同接口。
    *   **CGLIB代理**：通过生成目标类的**子类**来创建代理，可代理无接口的类。可通过 `spring.aop.proxy-target-class=true` 强制使用。

### **四、Spring 事务（Transaction）——必考且常深问** ★5
*   **传播行为**：定义多个事务方法相互调用时，事务如何传播。
    *   `REQUIRED`（默认）：加入当前事务，没有则新建。
    *   `REQUIRES_NEW`：挂起当前事务，创建新事务。**两个事务独立提交/回滚**。
    *   `NESTED`：在当前事务中嵌套一个子事务，可独立回滚。
*   **隔离级别**：`READ_COMMITTED`（默认，解决脏读）、`REPEATABLE_READ`（解决不可重复读）、`SERIALIZABLE`（解决幻读，性能最低）。
*   **@Transactional失效常见场景**：
    1.  方法非 `public`。
    2.  **同类非事务方法调用事务方法**（未经过代理）。
    3.  异常被 `catch` 未抛出，或抛出非 `RuntimeException` 且未指定 `rollbackFor`。
    4.  数据库引擎不支持事务（如MyISAM）。

### **五、Spring MVC / Web** ★5
*   **请求流程**：`DispatcherServlet` → `HandlerMapping` → `HandlerAdapter` → 调用Controller → 返回 `ModelAndView` → `ViewResolver` 渲染。
*   **常用注解**：`@RestController`（=`@Controller`+`@ResponseBody`）、`@RequestBody`（接收JSON）、`@RequestParam`/`@PathVariable`、`@Valid`（参数校验）。
*   **全局异常处理**：使用 `@ControllerAdvice` 配合 `@ExceptionHandler`。

### **六、Spring Boot 核心** ★5
*   **自动装配**：核心是 `@EnableAutoConfiguration`，通过读取 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`（新）或 `spring.factories`（旧）中的配置类，并利用 `@ConditionalOnXxx`（如 `@ConditionalOnClass`, `@ConditionalOnMissingBean`）条件化加载Bean。
*   **外部化配置**：优先级从高到低为：命令行参数 → `application-{profile}.properties/yml` → `application.properties/yml`。使用 `@ConfigurationProperties` 进行类型安全绑定。
*   **Spring Boot Actuator**：提供生产就绪特性，如 `/actuator/health`（健康检查）、`/actuator/metrics`（指标）、`/actuator/env`（环境变量）。是微服务监控的基础。

### **七、数据访问与缓存** ★4
*   **Spring Data JPA**：通过 `Repository` 接口简化CRUD，支持方法名派生查询。
*   **事务与懒加载**：在 `@Transactional` 方法内才能安全访问懒加载（`LAZY`）关联，否则会抛 `LazyInitializationException`。
*   **缓存抽象**：`@Cacheable`（缓存结果）、`@CacheEvict`（删除缓存）、`@CachePut`（更新缓存）。需配置 `CacheManager`（如Redis、Caffeine）。

### **八、测试** ★4
*   **测试切片**：
    *   `@SpringBootTest`：加载完整应用上下文，用于集成测试。
    *   `@WebMvcTest`：仅加载Web层，用于控制器测试。
    *   `@DataJpaTest`：仅加载数据访问层，使用嵌入式数据库。

### **九、Spring Boot 与云原生（容器化与Kubernetes）** ★5
这是当前面试，尤其是大厂面试的**绝对重点**，需要将Spring Boot应用视为一个在K8s中运行的“云原生公民”。

**1. 容器化基础：Docker**
*   **核心价值**：解决了“环境一致性”问题，实现**一次构建，处处运行**。
*   **与虚拟机的区别**：
    | 特性 | 容器 | 虚拟机 |
    | :--- | :--- | :--- |
    | **启动速度** | 秒级 | 分钟级 |
    | **资源开销** | 小，共享宿主机内核 | 大，需运行完整OS |
    | **隔离性** | 进程级（较弱） | 系统级（强） |
*   **Dockerfile要点**：`FROM`（基础镜像）、`COPY`/`ADD`、`RUN`（构建时执行）、`CMD`/`ENTRYPOINT`（容器启动命令）。

**2. 容器编排核心：Kubernetes**
*   **与Docker关系**：Docker负责创建单个容器，K8s负责管理成百上千的容器，处理部署、扩缩容、网络、存储等。
*   **核心概念与组件**：
    *   **Pod**：最小调度单元，包含一个或多个**共享网络和存储**的容器。设计Pod是为了管理紧密耦合的容器组（如应用+日志收集sidecar）。
    *   **Deployment**：定义Pod的期望状态，管理无状态应用的部署和滚动更新。
    *   **Service**：为一组Pod提供**稳定的网络入口和负载均衡**，实现服务发现。类型包括：`ClusterIP`（集群内）、`NodePort`（节点端口）、`LoadBalancer`（云负载均衡器）。
    *   **ConfigMap & Secret**：分别用于管理应用的非敏感配置和敏感信息（如密码），实现配置与镜像分离。

**3. Spring Boot应用在K8s中的核心实践：健康检查(Health Probe)**
这是Spring Boot与K8s集成的**重中之重**，直接关系到应用的可用性和自愈能力。
*   **三种探针**：
    *   **Liveness Probe（存活探针）**：检查应用是否“存活”。失败时，K8s会**重启容器**。
    *   **Readiness Probe（就绪探针）**：检查应用是否“准备好”接收流量。失败时，K8s会**将Pod从Service的负载均衡中移除**，但不会重启。
    *   **Startup Probe（启动探针）**：用于启动特别慢的应用。在它成功之前，其他探针不会启动。
*   **Spring Boot Actuator集成**：自2.3起，Actuator原生提供 `/actuator/health/liveness` 和 `/actuator/health/readiness` 端点，专供K8s探针使用。
*   **配置示例与核心原则**：
    ```yaml
    # deployment.yaml 片段
    spec:
      containers:
      - name: my-app
        livenessProbe:
          httpGet:
            path: /actuator/health/liveness
            port: 8080
          initialDelaySeconds: 30  # 应用启动30秒后开始检查
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /actuator/health/readiness
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
    ```
    *   **黄金法则**：**Liveness探针应只检查应用内部状态**（如内存、线程），**绝不要检查外部依赖**（如数据库、Redis）。否则，外部服务故障会导致所有应用实例被K8s不断重启，引发**雪崩**。
    *   **Readiness探针**可谨慎检查关键外部依赖，用于在依赖故障时主动将Pod摘流，但需结合熔断降级策略。

**4. 微服务架构与云原生**
*   **Spring Cloud与K8s的职责演进**：
    *   传统Spring Cloud（Netflix套件）自行实现了服务发现(Eureka)、配置中心(Config)、负载均衡(Ribbon)等。
    *   在K8s体系中，**许多功能可被其原生机制替代**：Service替代Eureka做服务发现，ConfigMap/Secret替代Config中心，kube-proxy和Ingress实现负载均衡。
    *   现代最佳实践是：**K8s负责基础设施（网络、部署、资源调度），Spring Boot应用负责业务逻辑，并轻量集成K8s原生API**（通过`spring-cloud-kubernetes`等项目）。

### **十、工程化、性能与监控** ★4
*   **启动性能优化**：使用Spring Boot 2.4+的**懒加载** (`spring.main.lazy-initialization=true`)、减少不必要的Starter、考虑**Spring Native**（GraalVM AOT编译）以追求极致启动速度。
*   **监控体系**：**Actuator + Micrometer** 作为应用指标采集标准，导出到 **Prometheus**，由 **Grafana** 进行可视化，并设置告警规则。