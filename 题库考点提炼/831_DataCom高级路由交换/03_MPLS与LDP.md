# 831 · MPLS 与 LDP 题库考点

> 对应题量约 40。标签空间、特殊标签、LDP 会话、PHP、TTL 模式是必考。

## 1. 标签基础
- 标签 **20 bit**，取值 0–1048575；**本地有效**，不同设备的标签值**可以重叠**
- 优先级（EXP/TC）**3 bit = 8 种**；TTL 8 bit；S=1 表示**栈底**
- 多层标签嵌套：先处理**栈顶**（靠近二层头部）标签
- LSP 是**单向**路径
- LSR ID 缺省 = **Loopback 最大 IP**（说"物理接口"是错的），可手工配
- MPLS 可承载单播/组播 IPv4/IPv6；可解决 BGP 黑洞

### 标签空间
| 范围 | 用途 |
|---|---|
| 0–15 | **特殊标签** |
| **16–1023** | 静态 LSP 手工分配 |
| 1024 起 | 动态信令协议（LDP/RSVP-TE）分配 |

- 静态 LSP 手工指定的入/出标签范围 **16–1023**（说 0–1048575 是错的）

### 特殊标签
| 值 | 含义 |
|---|---|
| **0** | IPv4 显式空标签 |
| **1** | 路由器告警标签 |
| **2** | IPv6 显式空标签 |
| **3** | 隐式空标签（**PHP** 倒数第二跳弹出） |

## 2. LDP
- **Hello：UDP 646**（组播 224.0.0.2 或单播）→ 建立邻接体
- **Session / Advertisement / Notification：TCP 646**
- **传输地址大的一方**主动发起 TCP（说"小的"是错的）
- 标签发布方式：**DU**（下游自主，缺省）/ DoD
- 标签分配控制：**Ordered**（有序，缺省）/ Independent
- DoD + Ordered：Transit 只有收到 Egress 的映射才向 Ingress 分发
- 可建**本地会话**或**远端会话**
- 会话重建触发：**修改传输地址**、**修改标签发布方式**
- Keepalive 维持会话

### 使能 MPLS LDP 必配四条
```
[Huawei] mpls lsr-id 1.1.1.1
[Huawei] mpls
[Huawei-GigabitEthernet0/0/1] mpls
[Huawei-GigabitEthernet0/0/1] mpls ldp
```
- LDP 会话建不起来：接口未使能 MPLS/LDP、拒绝了 UDP/TCP 646、拒绝了组播 224.0.0.2、传输地址路由不可达

## 3. PHP 与标签操作
- **PHP（Penultimate Hop Popping）**：倒数第二跳弹出标签，Egress 直接 IP 转发
- Transit 交换后标签为 **3** → **弹出**标签，转发给最后一跳
- Transit 交换后标签为 **0** → 把标签换成 **0**（显式空）继续转发，Egress 再按内层处理
- `label advertise explicit-null`：Egress 向倒数第二跳分配 **0**
- Egress 收到 S=**1** 的标签 → 栈底，直接 IP 转发

## 4. TTL 处理模式
| 模式 | 行为 |
|---|---|
| **uniform** | 每经过一跳 TTL 减 1（同 IP） |
| **pipe** | MPLS 域内 TTL **不减**，只在入节点减 1 |

- pipe 下 Egress 不能基于内层 QoS 处理（uniform 才能保持内层优先级）

## 5. 转发平面的表项
| 表项 | 作用 |
|---|---|
| RIB | 路由表 |
| LIB | 标签信息表（控制平面，LDP 学到） |
| LFIB | **标签转发信息表**，负责**带标签报文转发** |
| FIB / NHLFE / ILM | 入节点和中间节点的转发映射 |

- FIB、NHLFE、ILM 之间靠 **Tunnel ID** 关联
- Ingress 查**目的 IP**（不是源 IP）对应 Tunnel ID：**0x0 → IP 转发**，非 0 → MPLS 转发

## 6. 静态 LSP
| 角色 | 命令 | 必须指定 |
|---|---|---|
| Ingress | `static-lsp ingress` | 目的地址 + **下一跳** + 出标签 |
| Transit | `static-lsp transit` | 入标签 + 下一跳 + 出标签 |
| Egress | `static-lsp egress` | **只需入标签** |

- Ingress 推荐**指定下一跳**，确保本地有精确匹配路由
- 目的网段没在路由表 → Ingress 无法 MPLS 转发
- `display mpls lsp` 中 OUT 标签为 **3** 的那跳是倒数第二跳
