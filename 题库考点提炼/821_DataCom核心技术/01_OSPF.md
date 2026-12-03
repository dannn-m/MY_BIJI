# 821 · OSPF 题库考点

> 对应题量约 110，是 821 最大主题。按"状态机 → 报文 → 网络类型 → DR → LSA → 区域 → 过滤与汇总"顺序过一遍。

## 1. 邻居状态机
```
Down → Init → 2-Way → ExStart → Exchange → Loading → Full
```
- **ExStart**：协商主从（Router ID 大者为 Master），此时 DD 为空、不带 LSA 摘要
- **Exchange**：才传带 LSA 摘要的 DD
- **停在 2-Way**：广播网 DRother 之间是正常；异常只可能是 DR 优先级都为 0。Router-ID 冲突 / Hello 不一致 / Area 不一致都会停在更早状态，**不是** 2-Way 的原因

## 2. 五种报文
| 报文    | 作用         | 要点                                                        |
| ----- | ---------- | --------------------------------------------------------- |
| Hello | 发现、建立、保持邻居 | 组播 224.0.0.5                                              |
| DD    | 传 LSA 摘要   | 第一个 DD 的 I=1、M=1、S=1；MS=1 表示发送方是 Master；I=1 是第一个；M=1 后面还有 |
| LSR   | 索取 LSA     | 单播                                                        |
| LSU   | 传完整 LSA    | 组播                                                        |
| LSAck | 确认         | —                                                         |

- DD 可靠性靠 **隐式确认**，字段是 **DD Sequence Number**
- 组播：**224.0.0.5** 所有 OSPF 路由器；**224.0.0.6** DR/BDR。DRother 给 DR/BDR 发 DD 用 224.0.0.6
- 以太网 Broadcast：Hello/LSU 组播，**DD/LSR 单播**
- 认证字段 Auth Type=1 → 简单明文密码；接口认证与区域认证同开时，**接口认证优先**

## 3. 网络类型（高频表格）
| 网络类型      | 缺省链路层      | Hello          | 发送方式                   | DR/BDR | 需同网段掩码 |
| --------- | ---------- | -------------- | ---------------------- | ------ | ------ |
| Broadcast | Ethernet   | 10s / Dead 40s | Hello/LSU 组播，DD/LSR 单播 | 选      | 是      |
| P2P       | PPP、HDLC   | 10s / 40s      | **所有报文组播**             | 不选     | 否      |
| NBMA      | 帧中继        | 30s            | **所有报文单播**，需手工 peer    | 选      | 是      |
| P2MP      | **必须手工指定** | 30s            | Hello 组播               | 不选     | 是      |

- 以组播发 Hello 的：P2P、P2MP、Broadcast
- 不选 DR/BDR：P2P、P2MP
- P2P 与 P2MP 直连：Hello 改一致后**可以**建邻居并同步 LSDB

## 4. DR/BDR
- **基于接口**选举，优先级默认 1（0–255），越大越优；等于 0 不参与
- **缺省非抢占**，新来的更高优先级不会顶掉
- 两台直连优先级都为 0 → 都停 2-Way，不成邻接
- 要让 R1 必为 DR、R2 必为 BDR、R3~R5 不参与：R1=255，R2=254，其余=0

## 5. Router ID
- 选举：手工配置 > Loopback 最大 IP > 物理口最大 IP
- 改了必须**重启 OSPF 进程**才生效；进程已存在时不能在系统视图用 `ospf 1 router-id` 直接改
- Router-ID 冲突：直连同区域 → DD 主从选不出；非直连同区域 → 1 类 LSA 算错；不同区域且一方是 ASBR → LSA 振荡
- 用 `display ospf error` 排查

## 6. LSA 类型（必背）
| 类型 | 名称 | 谁产生 | 关键点 |
|---|---|---|---|
| 1 | Router | 每台 OSPF 路由器 | **E=1 是 ASBR，B=1 是 ABR** |
| 2 | Network | DR | 描述广播网 |
| 3 | Network Summary | ABR | 区域间路由；Link State ID=目的网段；**跨区域会变** |
| 4 | ASBR Summary | ABR | 指向 ASBR |
| 5 | AS External | ASBR | 不属于任何区域；**跨区域不变**；FA 字段 |
| 7 | NSSA | NSSA 区域的 ASBR | 由 ABR 转成 5 类外发 |

- 仅 ABR 可能产生：3 类、4 类（也可有 1、2 类）
- 仅 ASBR（非 ABR）不可能产生：2、3、4 类
- LSA 三元组：**LS Type + Link State ID + Advertising Router**（不含 Sequence Number）
- LS Age 到 **3600s** 删除；收到更新的 LSA 会更新并泛洪

## 7. 区域与防环
- 骨干 Area 0；非骨干必须与 Area 0 直连；区域间路由经 Area 0 中转；**非骨干之间不直接传**
- ABR 不会把某区域的 3 类 LSA 注回该区域
- 一台路由器的**接口**可属不同区域（IS-IS 不行）；Area 0.0.1.0 = Area 256
- 虚连接：修复被分割的骨干、优化路径；**不能穿越 STUB**；配在 ABR 之间

### 特殊区域
| 区域 | 允许 ASBR | 存在的 LSA | ABR 发缺省 |
|---|---|---|---|
| STUB | 否 | 1、2、3 类 + 3 类缺省（无 4、5） | 3 类缺省 |
| Totally STUB | 否 | 1、2 类 + 3 类缺省（**无 3 类明细**） | 3 类缺省 |
| NSSA | **是** | 1、2、3、7 类（无 4、5） | 否 |
| Totally NSSA | 是 | 1、2、3、7 类 + 7 类缺省 + 3 类缺省 | 7 类缺省 |

- STUB 所有路由器都要配 STUB；不能有 ASBR；不能有虚连接
- NSSA 的 ABR **不向 NSSA 泛洪 4/5 类**，把 7 类转 5 类外发；ABR 可对 7 转 5 做汇总

## 8. 路由优先级与汇总
- 路由类型从优到劣：区域内 > 区域间 > **Type1 外部 > Type2 外部**
- Type2 外部开销**只算 AS 外部开销**，忽略内部
- 缺省路由：3 类缺省 > 5 类/7 类缺省
- OSPF 内部优先级 10，外部 ASE 150
- 汇总位置：**ABR 上做 abr-summary 减 3 类**；**ASBR 上做 asbr-summary 减 5 类**。在 ASBR 上做汇总是减不了 3 类的
- 开销 = 100 Mbit/s ÷ 接口带宽；GE 口默认 1

## 9. 多进程与过滤
- 进程号只在本机有效，邻居间**可以不同**；不同进程独立，同网段不能宣告进两个进程
- `import-route` 可引：直连、静态、BGP、其他 OSPF 进程
- **Filter-Policy**：只过滤本机路由表，**不过滤 LSA**，LSDB 仍完整；OSPFv2/v3 都能用
- OSPF 过滤**不能用** ip as-path-filter
- 降低计算负荷：区域汇总、部署 Stub、silent-interface、划分非骨干区域
- OSPFv3 必须手工 `router-id`（不依赖 IPv4 地址）
- `stub-router` 命令是把本机配成 Stub 路由器，**不是**配置 STUB 区域

## 10. OSPF vs IS-IS
| 对比项 | OSPF | IS-IS |
|---|---|---|
| 工作层 | 网络层（IP） | **数据链路层** |
| 区域归属 | 接口级，可多区域 | **一台路由器一个区域** |
| 骨干 | Area 0 | Level-2 |
| 扩展性 | 一般 | **强（TLV）**，原生支持 IPv4/IPv6 |
| DR/DIS | DR 有 BDR 备份，非抢占 | DIS 无备份，可抢占 |
