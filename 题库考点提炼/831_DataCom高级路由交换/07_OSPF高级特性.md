# 831 · OSPF 高级特性 题库考点

> 对应题量约 30。FRR、Stub 路由器、LSA 定时器、Type7 转换、负载分担选路。

## 1. Stub 路由器
- `stub-router` 把本机配成 Stub 路由器，发出的 **LSA 链路度量值 = 65535**
- 用途：设备升级/重启时让流量绕行（GNS）
- **不是**配置 STUB 区域

## 2. LSA 与 LSDB 限制
- **数据库超限**：Type7 或 Type5 LSA 数量超限（如 >7 条）→ 邻居能 Full，但超出的 LSA **不接收**
- `lsa-arrival-interval`、`lsa-originate-interval` 在**稳定网络**可设为 **0** 加快收敛
- **SPF 最长间隔不能为 0**；Hello 间隔**不能**设 1ms
- 缺省：P2P / Broadcast **Hello 10s、Dead 40s**

## 3. FRR（快速重路由）
- 提前算好**备份路径**，主路径断后立即切换，不等全网收敛
- 受 `maximum load-balancing` 影响：等价路由数影响 FRR 的备份出接口
- 可与 **BFD 联动**：BFD 检测到主路径故障立即切备份
- 备份出接口、备份下一跳由 FRR 预先计算

## 4. BFD 联动 OSPF 的坑
- **BFD up ≠ OSPF Full**，**BFD down ≠ OSPF 邻居立即 down**
- BFD 只加快故障检测；邻居状态仍按 OSPF 自身机制

## 5. Type7 LSA
- 只在 **NSSA 区域内**泛洪（不是像 Type5 那样全 AS）
- Type7 → Type5 的转换者：NSSA 区域中 **Router ID 最大的 ABR**
- `default-route-advertise always` 在 **Stub / NSSA 区域不会**下发缺省（被 ABR 的 Type3 缺省替代）

## 6. 负载分担选路
- `maximum load-balancing` 开启后：
  - 先选**接口索引大**的出接口
  - 优先级和接口索引都相同时，选**下一跳 IP 大**的（说"小的"是错的）
- 优先级看接口 OSPF Cost

## 7. 邻居与接口
- **Router ID 冲突** → 邻居建不起来（`display ospf error` 可看）
- P2P 网络类型两端**不同网段也能 Full**
- 这些接口命令**不影响**邻居：`dr-priority`、`cost`、`description`
- 影响邻居的：Hello/Dead、Area、认证、网段掩码（Broadcast）、MTU（DD 中）
- OSPFv3 引入缺省 `default-route-advertise always` 后：普通区域有 Type5 缺省，Stub 区域被 Type3 缺省替代

## 8. 区域间选路
- ABR 上做区域间汇总 `abr-summary`；ASBR 上做外部汇总 `asbr-summary`
- 区域间路由经骨干中转；非骨干之间不直接传
