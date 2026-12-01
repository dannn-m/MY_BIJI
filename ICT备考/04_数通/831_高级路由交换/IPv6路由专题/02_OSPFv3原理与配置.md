# 02 · OSPFv3 原理与配置

> 核心不是背“v2 与 v3 不同”，而是理解：**OSPFv3 把拓扑计算与前缀发布拆开了。**

## 1. OSPFv3 保留了什么

OSPFv3 是独立协议，但仍保留 OSPF 的基本思想：

- 协议号仍为 **89**，直接封装在 IPv6 后；
- Hello、DD、LSR、LSU、LSAck 五类报文；
- Down、Init、2-Way、ExStart、Exchange、Loading、Full 等邻居状态；
- LSDB 同步、LSA 泛洪与老化、SPF 计算；
- 区域、ABR、ASBR、DR/BDR、Stub/NSSA 等概念；
- Cost、路由优先级与常见选路原则。

因此不能认为 OSPFv3 “全部重写，原有 OSPF 知识都无效”。真正变化集中在**编址、报文字段和 LSA 组织方式**。

## 2. 按链路运行与 Instance ID

OSPFv2 常按接口 IP 网段将接口加入区域；OSPFv3 则直接在接口上启用：

```text
interface GigabitEthernet0/0/0
 ospfv3 1 area 0.0.0.0
```

这体现了 **per-link（按链路）运行**：

- 同一链路两端区域和 Instance ID 等参数匹配即可建邻居；
- 不再要求两端接口全球单播地址处于同一 IPv6 前缀；
- 同一链路可通过 Instance ID 运行多个相互独立的 OSPFv3 实例；
- 邻居由 Router ID 标识，而不是用接口 IPv6 地址作为身份。

## 3. Router ID 与 Area ID 仍是 32 位

OSPFv3 的 Router ID、Area ID 仍为 32 bit，书写形式类似 IPv4 地址：

```text
router-id 1.1.1.1
area 0.0.0.0
```

但它们只是标识符，不是用于转发的 IPv4 地址。

在纯 IPv6 设备上如果没有可自动选择的 IPv4 地址，通常需要显式配置 Router ID。即使在双栈设备上，实验和生产也建议手工规划，避免重复或重启后变化。

## 4. 报文地址与组播

普通链路上的 OSPFv3 报文：

- 源地址通常使用接口 **Link-Local 地址**；
- AllSPFRouters：`FF02::5`；
- AllDRouters：`FF02::6`，DR/BDR 接收；
- Virtual Link 等跨链路场景可使用全球单播地址。

这解释了为什么 OSPFv3 邻居可在没有全球单播地址的链路上建立：它依赖的是链路本地通信。

基础 OSPFv3 报文头比 OSPFv2 精简，并增加 Instance ID；原 OSPFv2 头部的 Authentication 字段不再沿用，831 常规口径是安全认证借助 **IPsec** 等机制。

## 5. 拓扑与前缀分离：正确理解“LSA 去地址化”

### 5.1 Type 1/2 只描述拓扑

- Type 1 Router-LSA：描述路由器到邻居/链路的拓扑连接与 Cost；
- Type 2 Network-LSA：由 DR 描述广播/NBMA 网络的伪节点及相连路由器。

它们不再像 OSPFv2 那样同时承担接口 IP 前缀的描述任务。这样，**接口前缀变化不必改变拓扑 LSA**，有利于减少不必要的完整 SPF。

### 5.2 前缀由其他 LSA 承载

- Type 8 Link-LSA：提供本链路的 Link-Local 地址、IPv6 前缀和选项等；
- Type 9 Intra-Area-Prefix-LSA：把区域内 IPv6 前缀与 Router-LSA 或 Network-LSA 关联；
- Type 3/5/7 等仍携带相应区域间或外部前缀。

所以正确说法是：

> **OSPFv3 的 Type 1/2 拓扑 LSA 与前缀信息分离，不是所有 OSPFv3 LSA 都不含地址。**

## 6. OSPFv3 LSA 全景表

| 类型 | 名称 | 谁产生 | 主要内容 | 泛洪范围 |
|---:|---|---|---|---|
| 1 | Router-LSA | 每台路由器 | 区域内部件拓扑连接 | Area |
| 2 | Network-LSA | DR | 多接入网络伪节点拓扑 | Area |
| 3 | Inter-Area-Prefix-LSA | ABR | 区域间 IPv6 前缀 | Area |
| 4 | Inter-Area-Router-LSA | ABR | 到 ASBR 的区域间可达信息 | Area |
| 5 | AS-External-LSA | ASBR | AS 外部 IPv6 前缀 | AS（特殊区域受限） |
| 7 | NSSA-LSA | NSSA ASBR | NSSA 内外部前缀 | NSSA Area |
| 8 | Link-LSA | 每个链路上的路由器 | Link-Local 地址、链路前缀、选项 | **Link** |
| 9 | Intra-Area-Prefix-LSA | 路由器/DR | 与拓扑节点关联的区域内前缀 | Area |

考试若问“新增 LSA”，通常是 Type 8、Type 9；若问“承载区域内 IPv6 前缀”，重点是 Type 9；若问“只在链路本地泛洪”，重点是 Type 8。

## 7. LSA 泛洪范围与 U 位

OSPFv3 将 LSA 的泛洪范围显式编码：

- Link-local；
- Area；
- AS。

对于未知类型 LSA，LS Type 中的 U 位影响处理方式：

- U=1：即使不识别，也按 LSA 指定的泛洪范围存储并泛洪；
- U=0：按未知 LSA 的链路本地范围等规则处理。

其价值是增强协议向后兼容性：新功能可以引入新 LSA，而旧设备不至于让整个数据库同步机制崩溃。不要简单套成“OSPFv3 遇到未知 LSA 一律丢弃”。

## 8. 基本配置与验证

```text
# 全局使能 IPv6
ipv6

# 创建 OSPFv3 进程并规划 Router ID
ospfv3 1
 router-id 1.1.1.1

# 接口使能 IPv6、配置地址并加入区域
interface GigabitEthernet0/0/0
 ipv6 enable
 ipv6 address 2001:DB8:12::1/64
 ospfv3 1 area 0.0.0.0
```

验证：

```text
display ospfv3 peer
display ospfv3 interface
display ospfv3 lsdb
display ospfv3 lsdb link
display ospfv3 lsdb intra-prefix
display ospfv3 routing
display ipv6 routing-table protocol ospfv3
```

检查逻辑：

1. 接口 IPv6/链路本地是否正常；
2. Peer 是否 Full；
3. LSDB 是否有 Type 1/2 拓扑；
4. 是否有相应 Type 8/9 前缀；
5. SPF/路由表是否生成有效下一跳。

## 9. 故障定位

| 现象 | 可能原因与检查 |
|---|---|
| 没有邻居 | 全局/接口 IPv6、接口 OSPFv3、Area、Instance ID、Hello/Dead、认证、ACL |
| Router ID 冲突告警/状态异常 | 两端 RID 是否重复，尤其复制配置后 |
| ExStart/Exchange 卡顿 | MTU、DD 交互、Router ID 冲突 |
| 邻居 Full 但无前缀路由 | Type 9/3/5/7 是否存在、前缀接口是否加入进程、过滤策略、SPF 下一跳 |
| 同一链路多实例邻居异常 | Instance ID 是否一致，是否把不同进程混淆 |
| Link-Local 正常但跨网段不通 | 全球前缀是否发布、回程路由与网关，不要只查邻居 |

## 10. 进阶自测

### 题 1【多选】关于 OSPFv3，正确的是？

A. 协议号仍为 89  
B. Router ID 必须为 128 位  
C. 普通链路报文源地址可使用 Link-Local  
D. 同一链路可通过 Instance ID 区分实例

> **答案：ACD。**Router ID 仍为 32 位标识符。

### 题 2【单选】OSPFv3 的 Type 1/2 LSA 与前缀分离，主要意味着？

A. OSPFv3 不再发布 IPv6 前缀  
B. 拓扑变化与地址前缀变化可由不同 LSA 描述  
C. 所有 LSA 只在链路本地泛洪  
D. Type 1/2 专门描述外部路由

> **答案：B。**前缀由 Type 8/9/3/5/7 等按作用承载。

### 题 3【单选】只在本链路泛洪、可通告本链路 Link-Local 地址与前缀的是？

A. Type 3  
B. Type 5  
C. Type 8  
D. Type 9

> **答案：C。**Type 8 Link-LSA 的泛洪域是 Link。

### 题 4【多选】关于 Type 9 Intra-Area-Prefix-LSA，正确的是？

A. 承载区域内 IPv6 前缀  
B. 可与 Router-LSA 或 Network-LSA 关联  
C. 只用于 AS 外部路由  
D. 泛洪范围通常为 Area

> **答案：ABD。**Type 9 不是外部路由 LSA。

### 题 5【单选】同一链路两端全球单播地址不在同一 /64，但 Link-Local 正常、Area/Instance 等匹配。OSPFv3 邻居？

A. 仍可能正常建立，因为按链路运行  
B. 一定不能建立，因为必须同网段  
C. 只有改成 IPv4 才能建立  
D. 只能建立 BGP 邻居

> **答案：A。**OSPFv3 不以全球单播同子网作为基本邻居条件。

### 题 6【多选】邻居 Full 但某 IPv6 前缀未进入路由表，应检查？

A. 对应前缀 LSA 是否存在  
B. 前缀接口是否加入正确 OSPFv3 进程  
C. 路由过滤与 SPF 下一跳  
D. 直接把 Router ID 改为 128 位

> **答案：ABC。**Full 只证明 LSDB 同步，不证明所有前缀都被本机采用。

### 题 7【判断】“OSPFv3 的所有 LSA 都不携带任何 IPv6 地址或前缀”是准确表述。

> **答案：错。**Type 1/2 与前缀分离，但 Type 8/9 等仍承载地址/前缀。

### 题 8【单选】OSPFv3 基础头部不再沿用 OSPFv2 的认证字段，831 常规口径下认证主要借助？

A. IPsec  
B. ARP  
C. DHCP Snooping  
D. VLAN Mapping

> **答案：A。**这是 v2/v3 常见对比点。

## 参考资料

- [华为：OSPFv3 基本原理](https://support.huawei.cn/enterprise/zh/doc/EDOC1100410510/16119b7a)
