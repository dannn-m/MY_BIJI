# 01 · 高级 VLAN 技术

## 1. VLAN 聚合（Super-VLAN）

### 1.1 要解决的问题

传统“一个 VLAN 一个 IP 子网一个网关”会为每个小 VLAN 分配：

- 网络地址、广播地址；
- 网关地址；
- 可用主机地址范围。

大量小 VLAN 会造成 IP 地址浪费。VLAN 聚合让多个 Sub-VLAN 共享同一个 IP 子网和 Super-VLAN 网关，同时保留二层广播隔离。

### 1.2 角色与报文逻辑

| 角色 | 是否包含用户端口 | 是否配置三层 VLANIF | 作用 |
|---|---|---|---|
| Super-VLAN | **不直接包含物理用户端口** | 是 | 提供统一 IP 网关和三层转发 |
| Sub-VLAN | 是 | 通常不配置独立网关 | 提供独立二层广播域 |

同一 Super-VLAN 下不同 Sub-VLAN 的主机：

- 二层仍隔离；
- 若要互相通信，需要经 Super-VLAN 的三层转发；
- 因它们认为彼此在同一 IP 子网，通常需要 **Proxy ARP** 协助解析对端 MAC/转发，否则主机会直接 ARP 目的 IP 而跨不过 Sub-VLAN 边界。

> 正确速记：Super-VLAN 有三层网关、不直接挂用户；Sub-VLAN 有二二层用户、共用三层网关。不是“Super-VLAN 里放上行物理口”。

## 2. MUX VLAN：同一 IP 网段内的通信权限

### 2.1 角色

- Principal VLAN：主 VLAN，通常接服务器/网关；
- Group VLAN：互通型从 VLAN；
- Separate VLAN：隔离型从 VLAN。

### 2.2 通信矩阵

| 发起方 → 目的方 | Principal | 同 Group | 不同 Group | Separate |
|---|---:|---:|---:|---:|
| Principal | 允许 | 允许 | 允许 | 允许 |
| Group | 允许 | 允许 | 禁止 | 禁止 |
| Separate | 允许 | 禁止 | 禁止 | **禁止（同 Separate 内也隔离）** |

一个 Principal 下通常只能有一个 Separate VLAN，可有多个 Group VLAN。Separate 只应与 Principal 通信。

### 2.3 与 Super-VLAN 对比

| 对比 | MUX VLAN | Super-VLAN |
|---|---|---|
| 主要目的 | 同网段用户访问权限控制 | 节省 IP 地址并保留二层隔离 |
| 通信控制 | Principal/Group/Separate 权限 | Sub-VLAN 间通过三层/Proxy ARP |
| 典型场景 | 酒店、访客、部门与公共服务器 | 大量小二层域共享网关 |

## 3. QinQ：双层 802.1Q Tag

### 3.1 报文结构

```text
普通 802.1Q：[DstMAC][SrcMAC][C-Tag][IP]
QinQ：       [DstMAC][SrcMAC][S-Tag][C-Tag][IP]
```

- S-Tag：运营商/外层 VLAN；
- C-Tag：客户/内层 VLAN；
- 比单 Tag 多 4 字节；
- 客户不同 VLAN 可在外层统一承载，运营商只按外层转发。

### 3.2 基本 QinQ

基于整个接入端口：

- 端口收到带 Tag 报文，再添加端口默认 S-VLAN；
- 收到无 Tag 报文，也可添加一层端口默认 VLAN；
- 同一端口所有客户 VLAN 使用相同外层，配置简单；
- 适合单客户/单业务整口接入。

### 3.3 灵活 QinQ

按“端口 + 内层 C-VLAN/流分类”决定外层：

- C-VLAN 101～200 → S-VLAN 1001；
- C-VLAN 201～300 → S-VLAN 2001；
- 同一物理端口可承载多个客户/业务；
- 还可结合 802.1p、VLAN Mapping、MQC 等。

### 3.4 QinQ 与 VLAN Mapping

| 操作 | 结果 | 典型用途 |
|---|---|---|
| QinQ Stacking | **增加**外层 Tag，保留内层 | 运营商透明承载客户 VLAN |
| VLAN Mapping 1:1 | **替换**原 VLAN ID | 解决两端 VLAN 规划不一致 |
| VLAN Mapping N:1 | 多个 VLAN 替换为一个 | 业务归并（需关注反向恢复能力） |

“10→100、20→200”若表示增加外层，是 Stacking；若表示原 Tag 被替换，是 Mapping。考试要看是否保留内层。

## 4. TPID 与 MTU

外层 Tag 的 TPID 可能出现：

- 0x8100；
- 0x88A8（802.1ad 常见）；
- 某些旧实现的 0x9100/0x9200。

两端 TPID 不一致时，对端可能无法正确识别外层 Tag，把双 Tag 报文当普通单 Tag 或异常帧处理。

MTU/最大帧长需容纳额外 4 字节；普通 1500 字节载荷场景至少考虑 1504 字节帧头开销，中间所有链路都要一致检查。

## 5. 高级 VLAN 排障

| 现象 | 检查 |
|---|---|
| Super-VLAN 同 Sub-VLAN 通、跨 Sub 不通 | Super-VLANIF、Proxy ARP、主机网关、Sub-VLAN 成员 |
| MUX VLAN Group 组间仍通 | VLAN 绑定、端口角色、是否绕过三层路由 |
| QinQ 一端学到错误 VLAN | TPID、外层 S-VLAN、Trunk 放行 |
| 大包不通小包通 | 最大帧长、双 Tag 额外 4 字节 |
| 灵活 QinQ 未按预期封装 | C-VLAN 匹配范围、规则优先级、端口方向 |

## 6. 进阶自测

### 题 1【多选】关于 Super-VLAN，正确的是？

A. Super-VLAN 提供统一三层网关  
B. Sub-VLAN 保留二层广播隔离  
C. Super-VLAN 必须直接包含所有用户物理口  
D. 跨 Sub-VLAN 同网段通信常需 Proxy ARP/三层转发配合

> **答案：ABD。**用户端口属于 Sub-VLAN。

### 题 2【单选】MUX VLAN 中，Group-A 用户与 Group-B 用户通信，仅看二层权限？

A. 允许  
B. 禁止  
C. 只有 Separate 才允许  
D. 必须使用 QinQ

> **答案：B。**不同 Group 隔离，但都可访问 Principal。

### 题 3【多选】Separate VLAN 的用户可以？

A. 与 Principal 通信  
B. 与同一 Separate 内其他用户自由通信  
C. 与 Group 用户通信  
D. 与其他从 VLAN 隔离

> **答案：AD。**Separate 内部也隔离，只能与 Principal 通信。

### 题 4【单选】某报文从客户 VLAN 10 进入运营商后变成外层 100、内层 10，这是？

A. QinQ Stacking  
B. 1:1 VLAN Mapping  
C. 删除 Tag  
D. Super-VLAN

> **答案：A。**内层保留并新增外层，是 Stacking。

### 题 5【多选】QinQ 业务不通，合理检查包括？

A. 两端 TPID  
B. 中间 Trunk 是否放行 S-VLAN  
C. 最大帧长  
D. 灵活 QinQ 的 C-VLAN 匹配规则

> **答案：ABCD。**这些都是双 Tag 转发链路的实际条件。

### 题 6【单选】VLAN Mapping 与 QinQ 的本质区别是？

A. Mapping 替换 Tag，QinQ 增加一层 Tag  
B. 两者都必须加密  
C. Mapping 一定增加两层  
D. QinQ 会删除所有内层 Tag

> **答案：A。**是否保留原 C-Tag 是关键判断。

## 参考资料

- [华为：了解 MUX VLAN](https://support.huawei.com/enterprise/zh/doc/EDOC1100334394/c8631586)
- [华为：QinQ 原理](https://support.huawei.cn/enterprise/zh/doc/EDOC1100333621/37b7e8d9)
