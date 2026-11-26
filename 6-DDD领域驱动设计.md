# 6-DDD领域驱动设计

> 本页由第六次主题授课课件《领域驱动设计（DDD）的实现》轻度扩写而成，以「订单上下文」代码为案例。代码完整源码见随课件发布的 `demo.zip`（Spring Boot 项目，59 个 Java 文件，订单 + 商品两个限界上下文）。

## 1. 贫血模型的问题

### 贫血的 Order

**贫血模型（Anemic Domain Model）**：领域对象只有字段 + getter/setter，没有行为。

```java
public class Order {
    private String orderId;
    private String status;
    private BigDecimal totalAmount;
    private Date paidAt;

    // 全是 getter / setter，没有业务方法
    public void setStatus(String status) { this.status = status; }
    public void setPaidAt(Date paidAt)   { this.paidAt = paidAt; }
    // 谁都能调
}
```

### Order 没有行为 → 规则外流 → Service 变胖

```java
// OrderService.pay()
public void pay(String orderId) {
    Order o = dao.select(orderId);
    if ("PAID".equals(o.getStatus())) throw...;      // 规则流到这里
    if ("CANCELLED".equals(o.getStatus())) throw...;
    o.setStatus("PAID");                             // 对象自己管不住状态
    o.setPaidAt(new Date());
    dao.update(o);
    pointsService.add(o.getCustomerId(), o.getAmount()); // 依赖越滚越多
    smsService.send(o.getPhone(), "支付成功");
}
```

问题在于：Order 对象没有行为，业务规则（哪些状态能支付、支付后要做什么）只能外流到 Service，Service 被迫变胖、依赖越滚越多。

## 2. DDD 的解决思路

**把规则收回对象，把边界划清楚。**

| 传统贫血写法 | DDD 的主张 |
|---|---|
| 以数据表为中心建对象 | 以**业务不变量**为中心建聚合 |
| `order.setStatus("PAID")` | `order.pay()` —— 对象自己拒绝非法流转 |
| 一个 Service 管多个对象 | **一个事务只改一个聚合** |
| 上层依赖下层的具体实现 | 依赖倒置：内层定义接口，外层实现 |
| 一个系统一套模型 | 按**限界上下文**切分模型 |

**demo 里划了两条边界（限界上下文）：**

```
com.shop.order    订单上下文 ← 主线
com.shop.product  商品上下文 ← 协作方
```

同一个「商品」：订单只要快照（ID、名称、当时价格），商品才是完整聚合（价格、库存、状态）。

## 3. DDD 分层

四层架构与依赖方向（箭头指向 domain）：

| 层 | 职责 | 说明 |
|---|---|---|
| **interfaces** | Controller / DTO | 请求响应与协议转换 |
| **application** | 应用服务 / 端口 | 用例编排 · 事务边界 · 事件发布 |
| **domain** | 聚合 / 实体 / 值对象 / 领域服务 / 领域事件 / 仓储接口（Port） | ⚠️ 本层不依赖任何框架、数据库与外部服务 |
| **infrastructure** | JPA / Adapter / 事件发布实现 | 技术细节 |

**依赖规则**：箭头指向 domain；domain 不认识任何框架。

## 4. 目录结构设计与解释

从需求推导出目录结构（每层一个包，包名就是层的名字）：

```
com.shop.order/
├── interfaces/      → 接收 HTTP 请求 → OrderController
├── application/     → 编排用例 → OrderApplicationService、Command、View
├── domain/          → 业务规则 → Order、OrderItem、Money、OrderPricingService、事件、仓储接口
└── infrastructure/  → 框架细节 → persistence、adapter、event

com.shop.product/    → 同一个四层结构（另一个限界上下文）
```

**目录背后的规则：**

| 规则 | 理由 |
|---|---|
| domain 零 Spring / JPA 注解 | 领域可 new 出来直接测，不依赖容器 |
| 仓储接口在 domain，实现在 infrastructure | 换数据库不动业务代码（DIP） |
| 对外只返回 DTO（OrderView） | 外部拿不到聚合，绕不过 pay() 乱改状态 |
| 一个 @Transactional 只改一个聚合 | 事务边界 = 一致性边界 |

**验证方法**：把 Spring 从 classpath 拿掉，domain 包还能不能编译？能，才算划对了。

## 5. 用户接口层：Controller

**Controller 只做翻译和转发。**

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {
    private final OrderApplicationService applicationService;  // 只依赖应用服务

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public OrderView place(@Valid @RequestBody PlaceOrderCommand cmd) {
        return applicationService.placeOrder(cmd);   // 一行
    }

    @PostMapping("/{orderId}/pay")
    public OrderView pay(@PathVariable String orderId) {
        return applicationService.payOrder(orderId);  // 一行
    }

    // 领域异常翻译成 HTTP 状态：OrderStateException → 409 Conflict
    @ExceptionHandler(OrderStateException.class)
    @ResponseStatus(HttpStatus.CONFLICT)
    public Map<String, String> handleOrderState(OrderStateException e) {
        return Map.of("error", e.getMessage());
    }
}
```

要点：

- 入参 `PlaceOrderCommand`、出参 `OrderView` 都是 DTO，不是聚合；
- 领域异常在这里翻译成 HTTP 状态：`OrderStateException` → 409 Conflict。

## 6. 应用服务层：应用服务

**应用服务 = 一个用例的编排脚本。**

```java
@Transactional
public OrderView placeOrder(PlaceOrderCommand cmd) {
    // 1. 查外部依赖
    List<...> snapshots = cmd.items().stream()
        .map(line -> productPort.getProduct(line.productId())
            .orElseThrow(() -> new IllegalArgumentException("商品不存在")))
        .toList();
    MemberLevel level = memberLevelPort.getLevel(cmd.customerId());

    // 2. 委托给领域（校验 + 定价 + 事件都在里面）
    Order order = Order.place(..., new Address(...), level, pricingService);

    // 3. 保存 → 发事件 → 转 DTO
    orderRepository.save(order);
    eventPublisher.publish(order.pullEvents());
    return OrderViewAssembler.toView(order);
}
```

**固定套路**：查依赖 → 调聚合 → 存 → 发事件 → 转 DTO。

**应用服务的边界：**

| 不做什么 | 谁来做 |
|---|---|
| 不写业务 if / switch | 聚合 `Order.pay()` |
| 不算金额 | 领域服务 `OrderPricingService` |
| 不碰 JPA / SQL | 仓储 `OrderRepository` |

`@Transactional` 画出的就是一致性边界：**一个事务只改一个聚合**。

## 7. 领域层：核心构件

`com.shop.order.domain` 包里都有什么：

```
├── Order.java                 聚合根
├── OrderItem.java             实体
├── OrderId / Money / Address  值对象
├── OrderPricingService.java   领域服务
├── OrderPlacedEvent / OrderPaidEvent / OrderCancelledEvent   领域事件
├── OrderRepository.java       仓储接口
└── ProductPort / MemberLevelPort.java                        端口
```

### 聚合根 Order：规则的守护者

```java
public class Order {
    private final OrderId orderId;          // 身份
    private final String customerId;        // 只存 ID，不跨聚合引用
    private final List<OrderItem> items;    // 聚合内实体
    private final Address address;          // 值对象
    private final Money totalAmount;        // 值对象
    private OrderStatus status;             // 可变状态
    private final List<Object> domainEvents = new ArrayList<>();

    private Order(...) { ... }              // 构造器私有：外面 new 不出来
}
```

**聚合根 = 一致性边界**：外部只能通过它访问内部；OrderItem 生命周期从属订单，不独立对外暴露。

### 聚合的两处入口：工厂方法与业务方法

```java
// 创建：工厂保证「生下来就合法」
public static Order place(...) {
    if (snapshots.isEmpty()) throw new IllegalArgumentException("至少选择一件商品");
    Money total = /* 订单项小计累加 */;
    Money finalTotal = pricing.apply(total, memberLevel);
    Order order = new Order(OrderId.newOne(), ..., finalTotal,
                            OrderStatus.PENDING_PAYMENT, LocalDateTime.now());
    order.domainEvents.add(new OrderPlacedEvent(...));
    return order;
}

// 变更：业务方法，没有 setter
public void pay() {
    switch (this.status) {
        case PENDING_PAYMENT -> {
            this.status = OrderStatus.PAID;
            this.paidAt = LocalDateTime.now();
            this.domainEvents.add(new OrderPaidEvent(...));
        }
        case PAID      -> throw OrderStateException.cannotPayBecauseAlreadyPaid();
        case CANCELLED -> throw OrderStateException.cannotPayBecauseCancelled();
    }
}
```

### 实体 OrderItem：聚合内部的成员

```java
public class OrderItem {
    private final int lineNo;          // 聚合内部身份
    private final String productId;
    private final String productName;
    private final Money unitPrice;
    private final int quantity;
    private final Money lineTotal;     // 构造时算好，永不变化

    OrderItem(int lineNo, OrderItemSnapshot snapshot, int quantity) {  // 构造器包可见
        if (quantity <= 0) throw new IllegalArgumentException("商品数量必须大于 0");
        this.lineTotal = snapshot.unitPrice().multiply(quantity);
    }
}
```

- 构造器**包可见**：只由 `Order.place()` 创建，外部造不出来；
- 判据：业务上需要身份 → 实体；只靠属性值相等 → 值对象。

### 领域服务：规则不属于任何单个对象时

需求：「会员折扣 + 满 300 减 30，不叠加」。放哪里？

| 放在哪 | 为什么不行 |
|---|---|
| Order 实体 | 涉及会员等级与促销协作，放进去让 Order 变上帝对象 |
| 应用服务 | 应用服务不许写业务判断 |
| **领域服务** | 是业务规则，又无状态、可复用、好测试 |

```java
public Money apply(Money originalTotal, MemberLevel memberLevel) {
    Money afterMemberDiscount = originalTotal.discount(
        BigDecimal.valueOf(memberLevel.discountRate()));
    Money afterPromotion = originalTotal;
    if (memberLevel == MemberLevel.NORMAL
            && originalTotal.isGreaterThanOrEqual(THRESHOLD_300)) {
        afterPromotion = originalTotal.subtract(REDUCTION_30);   // 二选一
    } else {
        afterPromotion = afterMemberDiscount;
    }
    return afterPromotion;
}
```

### 领域事件：记录「已发生的事实」

| 事件 | 产生处 | 后续消费者 |
|---|---|---|
| OrderPlacedEvent | `Order.place()` | 推送「订单已创建」 |
| OrderPaidEvent | `Order.pay()` | 扣库存、加积分、通知 |
| OrderCancelledEvent | `Order.cancel()` | 恢复库存、取消通知 |

```java
// 和业务状态变更写在同一处
public void pay() {
    this.status = OrderStatus.PAID;
    this.domainEvents.add(new OrderPaidEvent(this.orderId.value(), this.paidAt));
}

// 清空式取出：聚合不认识 Spring Event，也不认识 MQ
public List<Object> pullEvents() {
    List<Object> snapshot = List.copyOf(domainEvents);
    domainEvents.clear();
    return snapshot;
}
```

**pull 而非 publish**：让 domain 不依赖消息基础设施。

### 仓储接口：领域层说「我需要什么」

```java
// domain/OrderRepository.java —— 只有接口，没有 @Repository / JPA
public interface OrderRepository {
    Order save(Order order);
    Optional<Order> findById(OrderId orderId);
    List<Order> findByCustomerId(String customerId);
}
```

- 接口放在 **domain**：仓储是「聚合的持久化手段」，属于领域概念；
- 返回的是**聚合** `Order`，不是数据库 PO；
- 实现类在 infrastructure——领域对 JPA / MyBatis / 文件存储一无所知。

## 8. 基础设施层：仓储

### 仓储实现：把聚合翻译成数据库行

```java
@Repository
public class OrderRepositoryImpl implements OrderRepository {
    private final OrderJpaRepository jpa;  // Spring Data 技术接口

    public Order save(Order order) {
        OrderPO po = jpa.findById(order.orderId().value())
            .orElseGet(() -> OrderMapper.toPO(order));  // 更新时只同步可变字段
        return OrderMapper.toDomain(jpa.save(po));
    }
}
```

**依赖倒置闭环**：外层实现了内层定义的接口，内层一行不改就能换数据库。

### 聚合与 PO 是两个模型

| | 聚合 Order | 持久化对象 OrderPO |
|---|---|---|
| 注解 / setter | 无 @Entity、有 setter | 有 @Entity、有 setter |
| 业务规则 | 有 | 无 |
| 目的 | 表达业务 | 映射数据表 |

PO → 聚合：用 `reconstruct` 恢复状态（绕过业务校验，因为数据已合法）。

### 领域事件落地：事务提交后再发

```java
// application 定义端口
public interface DomainEventPublisher {
    void publish(List<Object> events);
}

// infrastructure 实现适配器
@Component
public class SpringDomainEventPublisher implements DomainEventPublisher {
    public void publish(List<Object> events) {
        events.forEach(springPublisher::publishEvent);
    }
}
```

消费者统一用 `@TransactionalEventListener(phase = AFTER_COMMIT)`：事务提交后才派发，消费者绝不会读到未提交的数据。

### 跨上下文：支付事件驱动商品扣库存

```java
@TransactionalEventListener(phase = AFTER_COMMIT)
public void onPaid(OrderPaidEvent event) {
    var order = orderRepository.findById(OrderId.of(event.orderId())).orElse(null);
    transactionTemplate.executeWithoutResult(status -> {  // 独立事务 B
        for (var item : order.items())
            productService.deductStock(item.productId(), item.quantity());
    });
}
```

```
事务 A：订单支付（只改 Order）→ 提交 ──AFTER_COMMIT──► 事务 B：商品扣库存 → 提交
```

**一个事务一个聚合** → 事件达成最终一致（扣库存失败需补偿，代码里有告警日志）。

## 9. 什么时候用 DDD

| 适合 | 业务规则复杂、持续变化、长期维护的**核心域** |
|---|---|
| 不适合 | 简单 CRUD、报表系统 |

常见误区：

| 常见误区 | 正解 |
|---|---|
| DDD = 分层和类名 | 核心是**边界与不变量** |
| 所有模块都要 DDD | 只用在核心域 |
| 聚合越大越好 | 越小事务冲突越少 |
