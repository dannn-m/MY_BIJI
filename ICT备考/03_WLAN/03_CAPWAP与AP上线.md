# CAPWAP 协议与 AP 上线（⭐⭐⭐⭐⭐）

> 📌 考纲位置：WLAN 工作原理（CAPWAP 隧道、关键报文、AP 上线流程、STA 接入流程）
> 考法：**双通道端口号 5246/5247、AP 上线五步排序、Option 43 与三层发现、DTLS 加密、MTU/分片、上线失败与 STA 拿不到 IP 的排障**。

---

## 1. CAPWAP 是什么（先定位）

CAPWAP（Control And Provisioning of Wireless Access Points）：**AC 与 FIT AP 间的标准通信协议**（RFC 5415），承载两类通道：

| 通道 | 端口 | 承载 | 特性 |
|---|---|---|---|
| **控制通道** | **UDP 5246** | AP 上线状态机、配置下发、Keepalive | 信道可靠（重传确认）、DTLS 可选加密 |
| **数据通道** | **UDP 5247** | 业务数据帧封装（隧道转发模式） | 不加密不确认（性能优先） |

> 📌 高频判断：**直接转发模式下控制通道仍然存在**（5246 一直在），只是数据不走 5247——见 [[04_数据转发模式与模板体系]]。

### CAPWAP 隧道在哪些场景存在

- AC 与 FIT AP 间：控制隧道**必有**；
- 数据隧道：**隧道转发模式**才有；直接转发没有；
- AC 间漫游（[[06_漫游]]）：AC 间隧道（华为 HAC 间数据隧道）可配。

## 2. CAPWAP 报文类型（配对）

| 报文 | 方向 | 作用 |
|---|---|---|
| Discovery Request/Response | AP↔AC | AP 发现 AC（广播/单播/Option43 指定） |
| Join Request/Response | AP→AC | 请求加入，含版本/能力协商（结果决定 AC/AP 版本不匹配如何处理） |
| **Change State Event** | AP→AC | 上报状态变化（含失败原因码——排障题眼） |
| Configuration Status/Update | 双向 | 配置请求与下发（AP 收模板） |
| Echo（控制通道 Keepalive） | AP↔AC | 保活（默认 **30s** 周期；3 倍超时判死） |
| Data Keepalive | 数据通道 | 数据隧道保活 |
| WTP Event | AP→AC | 事件上报（如 STA 上下线） |

## 3. AP 上线五步（顺序必考，排障主干）

```
① 获取 IP（DHCP 为主）
② 发现 AC（Discover）
③ 建立 CAPWAP 隧道（含 DTLS 加密协商——可选但华为默认开启控制通道加密）
④ AP 加入（Join，版本/能力协商）
⑤ 状态维护（配置下发 Config；Keepalive 维持）
```

逐步细拆（每步的故障=排障题选项）：

### ① 获取 IP 地址
- DHCP 方式为主（Option 43 在这步带出 AC 地址）；静态也可；
- **失败现象**：AP 一直不发包——检查地址池/DHCP 中继/VLAN。

### ② 发现 AC（三种方式，考"AP 如何知道 AC"）
| 方式 | 机制 | 适用 |
|---|---|---|
| **二层发现（广播）** | AP 广播 Discovery（同一二层网）| AC 与 AP 同网段（小型） |
| **三层发现（单播）** | DHCP **Option 43**（AC 的 IP 放在选项里）| AC 与 AP 不同网段——**主流** |
| 静态配置 | AP 上 `capwap source`/AC list 预配置 | 特殊场景 |
- **Option 43 格式考点**：AC IP 以**十六进制**填（如 1.1.1.1 → 01010101）——配置题判断格式正确与否；
- AP 也支持 DNS（capwap 的域名解析）与广播尝试——但跨网段必须 Option 43（判断：跨网段 AP 能靠广播找到 AC ❌）。

### ③ 建立 CAPWAP 隧道
- 建隧道时协商**版本、MTU**；
- **DTLS**：控制通道加密（华为默认开启）；数据通道加密可选（性能损耗大）；
- **MTU/分片**：CAPWAP+UDP+IP 开销，AC/AP 间 MTU 小于 1500 时靠 CAPWAP 分片重组——隧道口 MTU 与网络 MTU 不匹配 → 大包丢（"小包通大包不通"经典故障）。

### ④ Join 阶段（版本与能力协商）
- AP 与 AC **版本不匹配**时行为：AP 尝试升级 AC 下发的版本（自动升级场景）或拒绝上线——`display ap all` 看 State；
- 认证：MAC/序列号（SN）认证——未授权 AP 显示 **auth-fail**（非法 AP 上线阻断）。

### ⑤ 状态维护
- Echo/Keepalive 保活（默认 30s，判死 3 倍）；
- 配置下发（模板体系：[[04_数据转发模式与模板体系]]）；
- **AP 状态机总结**：`Idle→Discovery→Join→Image(升级)→Config→Normal`——display capwap 的 idle/discovery/join/normal 一一对应上面五步，给状态选故障的经典题。

## 4. STA（终端）接入流程（考纲并列要求）

```
① STA 搜索 SSID（Probe Request/Response，含 Beacon 帧广播）
② 链路认证（Open/共享密钥/WPA2-PSK 等——见 [[05_WLAN安全认证]]）
③ 关联（Association Request/Response，成功后 STA 获得 AID）
④ 接入认证（802.1X/Portal/MAC——三层认证在这步）
⑤ 获取 IP（DHCP）→ 业务通信
```

> 📌 顺序题细节：**先链路认证再关联**（二层）；802.1X 认证在关联后、DHCP 前——顺序错了选项直接排除。"STA 拿不到 IP 但能看到 SSID"→ 故障在关联/认证或 DHCP，不在发现阶段。

## 5. 排障速查（给现象定位阶段，831 排障高频）

| 现象 | 阶段 | 首查 |
|---|---|---|
| AP 全程无 Discovery | ① | AP 的 IP（地址池/中继/VLAN） |
| Discovery 反复，无 Join | ② 或 ③ | Option 43 地址对不对、UDP 5246 中间设备是否放行、AC 的 source interface |
| 卡在 Join/版本 | ④ | 版本匹配、MAC/SN 认证列表 |
| 卡在 Config/升级 | ⑤ | 模板下发、升级文件空间 |
| Normal 但 STA 不通 | STA 流程 | SSID/认证方式/VLAN/DHCP |
| 小包通大包不通 | ③ | MTU 分片/隧道 MTU 配置 |
| 上线后频繁掉线 | ⑤ | Echo 30s 丢包、双 AC 争抢（AP 主 AC 配置） |

## 6. 常见误区集合

| 说法 | 对错 | 理由 |
|---|---|---|
| 直接转发时 CAPWAP 控制隧道也断开 | ❌ | **控制通道永远在**；数据通道才没有 |
| Option 43 的 AC 地址用十进制填 | ❌ | **十六进制** |
| 跨网段 AP 可通过广播发现 AC | ❌ | 广播不跨三层；需 Option 43/静态 |
| CAPWAP 控制通道默认端口 5247 | ❌ | **5246 控制，5247 数据** |
| DTLS 只能加密控制通道 | ❌ | 数据通道也可（性能代价大，可选） |
| Echo 默认 60s | ❌ | **30s**，判死 3 倍 |
| STA 接入顺序：关联→链路认证 | ❌ | 先链路认证后关联 |
| 802.1X 认证发生在获取 IP 之后 | ❌ | 关联后、DHCP 前 |
| AP 版本与 AC 不一致时一定能上线 | ❌ | 需要升级流程成功或版本兼容 |
| Discovery Request 是 AC 发起 | ❌ | **AP 发起**找 AC |

## 经典题目

**1.【单选】CAPWAP 控制通道与数据通道的 UDP 端口分别是？**
A. 5247/5246 B. **5246/5247** C. 500/4500 D. 1812/1813
> **B**。控制 5246、数据 5247（对照：IKE 500，NAT-T 4500，RADIUS 1812）。

**2.【单选】FIT AP 与 AC 跨三层网段部署，AP 发现 AC 的主流方式是？**
A. 广播 B. DHCP Option 43（携带 AC 地址）C. GARP D. STP
> **B**。三层发现靠 Option 43（地址为十六进制）。

**3.【单选】AP 上线的正确顺序是？**
A. 发现→取 IP→建隧道→加入→维护 B. 取 IP→发现→建隧道→加入→维护 C. 取 IP→建隧道→发现→加入→维护 D. 发现→建隧道→取 IP→加入→维护
> **B**。没有 IP 发不出任何报文。

**4.【单选】CAPWAP 隧道的 DTLS 加密，华为默认行为是？**
A. 不支持 B. 默认加密控制通道 C. 默认加密数据通道 D. 强制加密所有通道
> **B**。控制通道默认可 DTLS（数据通道可选、性能损耗）。

**5.【单选】AP 状态卡在 Discovery，以下最不可能的原因是？**
A. Option 43 未配置/配错 B. 中间设备未放行 UDP 5246 C. AC capwap source 接口配错 D. AP 版本不匹配
> **D**。版本匹配是 Join 阶段的事。

**6.【单选】STA 无线接入的正确顺序是？**
A. 关联→认证→链路认证→DHCP B. 搜索→链路认证→关联→（接入认证）→DHCP C. 搜索→关联→DHCP→认证 D. 认证→搜索→关联→DHCP
> **B**。先链路（二层）后关联，三层认证随后，DHCP 最后。

**7.【单选】AP 与 AC 间"小包通、大包不通"的最可能原因是？**
A. 认证失败 B. CAPWAP/链路 MTU 不匹配（分片丢失）C. SSID 隐藏 D. 信道干扰
> **B**。MTU 与分片问题——CAPWAP 分片重组配置。

**8.【单选】CAPWAP Echo 报文的默认周期与作用是？**
A. 30s，控制通道保活 B. 10s，数据加密 C. 60s，漫游 D. 90s，DHCP
> **A**。30s 保活，超时（3 倍）判 AC/AP 故障。

**9.【判断】直接转发模式下 AC 与 AP 之间没有任何 CAPWAP 隧道。**
> **❌**。控制隧道（5246）仍在——只有数据隧道不存在。

**10.【单选】AP 状态卡在 Join（未到 Config），最可能的原因是？**
A. DHCP 池满 B. AP MAC/SN 未授权或版本协商失败 C. Option 43 错 D. STA 认证失败
> **B**。Join 阶段=版本/能力/认证（auth-fail）。

**11.【多选】关于 CAPWAP 协议，正确的有？**
A. 控制通道可靠（重传确认）B. 数据通道不加密不确认 C. 控制通道 UDP 5246 D. 数据通道仅隧道转发模式使用
> **ABCD**。全对——四句话都是标准口径。

**12.【单选】未授权 AP 尝试上线被拒，在 AC 上最可能查到的状态是？**
A. idle B. discovery C. auth-fail（非法/未认证）D. normal
> **C**。MAC/SN 认证失败的典型状态。

---
> 关联：转发模式与模板见 [[04_数据转发模式与模板体系]]；组网架构（FAT/FIT/云管）见 [[02_组网架构]]；安全认证阶段见 [[05_WLAN安全认证]]；漫游对隧道的影响见 [[06_漫游]]；高可靠双 AC 对上线的重定向见 [[09_WLAN高可靠]]。
