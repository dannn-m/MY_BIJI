# 03 · OSPF 特殊区域与 NSSA 转换

## 1. 特殊区域的设计目标

特殊区域通过限制某些 LSA，减少区域内部设备的 LSDB 和路由表，并用默认路由保持出区域/出 AS 可达。

| 区域 | 允许的区域内路由 | 区域间 Type 3 | 外部 Type 5 | 本地引入外部路由 | 默认路由 |
|---|---|---|---|---|---|
| Stub | 允许 | 允许 | 阻止 | 不允许，区域内不应有 ASBR | ABR 自动 Type 3 |
| Totally Stub | 允许 | 除默认外阻止 | 阻止 | 不允许 | ABR Type 3 |
| NSSA | 允许 | 允许 | 阻止，改用 Type 7 引入 | 允许 Type 7 | 按 NSSA 配置/角色产生 Type 7 |
| Totally NSSA | 允许 | 除默认外阻止 | 阻止 | 允许 Type 7 | ABR Type 3；具体产品还可能涉及 Type 7 |

NSSA 的本质是：**既想像 Stub 一样屏蔽其他区域的外部 Type 5，又希望本区域 ASBR 能引入自己的外部路由。**

## 2. 特殊区域的共同约束

- Area 0 不能配置为 Stub/NSSA；
- Stub 区域不能有 ASBR；
- Virtual Link 不能穿越 Stub/NSSA；
- 同一区域所有路由器的区域属性需一致；
- Hello 中 E-bit/N-bit 等选项不一致会导致邻居无法建立；
- `no-summary` 通常在 ABR 上配置以进一步阻止区域间明细，区域内其他设备仍需配置相应 Stub/NSSA 类型。

## 3. Type 7 的生命周期

```text
NSSA 内 ASBR 引入外部路由
   ↓ 生成 Type 7，仅在 NSSA 内泛洪
NSSA ABR 收到
   ↓ 满足转换条件且本机是转换器
生成 Type 5，向其他普通区域传播
```

Type 7 与 Type 5 的区别：

| 对比 | Type 7 | Type 5 |
|---|---|---|
| 产生者 | NSSA 内 ASBR | ASBR，或 NSSA ABR 转换生成 |
| 泛洪范围 | 仅 NSSA | OSPF AS 内允许的区域 |
| 作用 | 允许 NSSA 引入外部路由 | 描述 AS 外部路由 |
| 是否可直接传播出 NSSA | 否 | 可以 |

## 4. 7 转 5 的三个关键条件

### 4.1 P-bit

P-bit（Propagate bit）告诉转换器：这条 Type 7 是否需要被转换为 Type 5。

- P-bit=1：允许按规则转换；
- P-bit=0：不转换；
- NSSA ABR 产生的 Type 7 默认路由通常不置 P-bit，因此不会转成 Type 5 默认路由。

P 不是 Preference，不表示路由优先级。

### 4.2 FA 非零

华为文档常见口径：只有 **P-bit 置位且 FA 非零**的 Type 7 才执行转换。Type 7 FA 的选择与普通 Type 5 外部下一跳优化相关，并可由特定接口/Loopback 地址产生。

### 4.3 转换器角色

NSSA 有多个 ABR 时，通常由 **Router ID 最大的 ABR**担任默认转换器，避免多个 ABR 对同一路由重复转换。

某些产品支持 `translator-always` 指定转换器和 `translator-interval` 控制角色切换平滑性。

## 5. NSSA 默认路由：不要只背一句话

不同文档/产品的默认行为描述会有细节差异，但常见配置逻辑是：

- `nssa default-route-advertise` 可用于向 NSSA 产生 Type 7 默认路由；
- ABR 与 ASBR 的触发条件不同；
- ABR 往往可在满足骨干邻居等条件时产生，ASBR 通常要求本机存在默认路由；
- Totally NSSA 的 ABR 还会通过 Type 3 默认路由提供区域间可达，Type 3 默认通常优先于 Type 5/7 默认。

考试若给具体产品/配置，应按条件推导，不要把“NSSA 一定自动有 Type 7 默认”或“只有 ASBR 才能发”绝对化。

## 6. 特殊区域排障

| 现象 | 优先检查 |
|---|---|
| 配置 Stub 后邻居 Down | 两端区域类型、E-bit 是否一致 |
| 配置 NSSA 后邻居 Down | N-bit、区域号、是否所有设备都配置 NSSA |
| NSSA 内无外部路由 | ASBR 是否生成 Type 7、区域过滤、默认路由策略 |
| 其他区域无 NSSA 外部路由 | P-bit、FA、转换器、ABR 是否完成 7 转 5 |
| 只有默认路由没有区域间明细 | 是否 Totally/`no-summary`，可能是预期行为 |
| Virtual Link 失败 | 是否穿越特殊区域，区域 0 逻辑连续性 |

## 7. 进阶自测

### 题 1【多选】关于 Stub 与 NSSA，正确的是？

A. Stub 通常不允许本区域 ASBR 引入外部路由  
B. NSSA 允许本区域用 Type 7 引入外部路由  
C. NSSA 允许其他区域的 Type 5 原样进入  
D. Totally Stub 可进一步阻止区域间明细 Type 3

> **答案：ABD。**NSSA 屏蔽外部 Type 5，本区域外部路由用 Type 7。

### 题 2【单选】同一区域一端配置 Stub，另一端未配置，最可能？

A. Hello 选项不一致，邻居无法建立  
B. 自动变成 BGP  
C. 只影响 QoS，不影响邻居  
D. 自动生成 Type 7

> **答案：A。**E-bit 等区域属性必须一致。

### 题 3【多选】Type 7 转 Type 5 需要关注？

A. P-bit  
B. FA 是否非零  
C. 哪台 ABR 是转换器  
D. VLAN 端口是否为 Access

> **答案：ABC。**D 与 OSPF NSSA 转换无关。

### 题 4【单选】多个 NSSA ABR 并存时，默认转换器通常是？

A. Router ID 最大者  
B. MAC 地址最小者  
C. 接口最多者  
D. Cost 最大者

> **答案：A。**可避免多个 ABR 重复转换。

### 题 5【判断】ABR 产生的 Type 7 默认路由通常会继续转换为 Type 5 默认路由。

> **答案：错。**这类 Type 7 默认路由通常不置 P-bit，不执行 7 转 5。

### 题 6【单选】NSSA 内 LSDB 有 Type 7，但其他区域无对应 Type 5，首先不应直接认定？

A. 可能是 P-bit 未置位  
B. 可能是 FA=0  
C. 可能本 ABR 不是转换器  
D. 一定证明 ASBR 从未产生 Type 7

> **答案：D。**题目已明确 NSSA 内有 Type 7，应沿转换条件排查。

## 参考资料

- [华为：OSPF NSSA 原理](https://support.huawei.com/enterprise/zh/doc/EDOC1100332384/d271e9f2)
- [华为：配置 OSPF NSSA](https://support.huawei.com/enterprise/zh/doc/EDOC1100410510/623935ad)
