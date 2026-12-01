# CAPWAP 协议与 AP 上线

> 📌 考纲位置：WLAN 基础业务之"WLAN 工作原理（CAPWAP 隧道、关键报文、STA 上线流程）"
> 考法：两个端口号（5246/5247）必考、AP 上线顺序、Option 43、STA 接入流程、AP 上不了线/终端拿不到 IP 的排障。

---

## 1. CAPWAP 是什么

CAPWAP（Control And Provisioning of Wireless Access Points，无线接入点控制与配置协议）：**AC 和 FIT AP 之间的通信协议**。

它干两件事：
1. **控制**：AC 通过它管理 AP、下发配置
2. **数据**：需要时把业务数据封装成隧道送到 AC（隧道转发模式）

### 两个通道（必背端口）

| 通道 | 端口 | 跑什么 |
|---|---|---|
| **控制通道** | **UDP 5246** | 管理报文、配置下发、认证报文（EAPOL 等） |
| **数据通道** | **UDP 5247** | 隧道转发模式下的**业务数据** |

> 📌 数字必背：**控制 5246、数据 5247**（5246 控制、5247 数据，按顺序记）。
> ⚠️ 别和 IKE 500/4500、RADIUS 1812/1813 混。

## 2. AP 上线流程（五步，按序背）

```
① AP 上电 → 通过 DHCP 获取管理 IP（AP 所在 VLAN 必须有 DHCP）
② 发现 AC → 拿到 AC 的 IP 地址
③ 建立 CAPWAP 隧道 → AP 发 Join Request，AC 校验（SN 白名单/MAC）后回 Join Response
④ AC 下发配置 → 通过 Configuration Update 把 SSID/安全模板/射频参数发给 AP
⑤ AP 应用配置 → 开始广播 SSID，无线业务可用
```

### 第②步：AP 怎么找到 AC（考点）

| 方式 | 说明 |
|---|---|
| **DHCP Option 43** | 三层组网的标准方式：DHCP 服务器在给 AP 分配 IP 时，用 Option 43 字段把 AC 的 IP 地址一起告诉 AP |
| 二层广播 | AP 和 AC 同网段时，AP 广播发现 |
| 静态指定 | AP 上手工配 AC 地址（少用） |

> 📌 高频单选："AP 跨三层网络发现 AC 靠什么？" → **DHCP Option 43**。

### 第③步的合法性校验

AC 不是谁都能连：可以配 **AP 白名单（SN 序列号/MAC）**，不在白名单的 AP 不许上线。这是防"私接 AP"的第一道关。

## 3. STA 接入流程（终端上网的完整过程）

```
① 扫描：STA 扫描到 SSID（AP 广播 Beacon 帧）
② 链路认证：STA 与 AP 之间做 802.11 认证（通常是 Open）
③ 关联（Association）：STA 发关联请求，AP 回响应 → STA "连上"了
④ 用户接入认证：AC/交换机发起 802.1X / Portal / MAC 认证（走控制通道）
⑤ 获取 IP：认证通过后 STA 通过 DHCP 拿业务 IP（在业务 VLAN 里）
⑥ 上线：AC 记录用户表项，开始转发数据
```

> 📌 关键理解：**"连上 Wi-Fi" ≠ "能上网"**。
> 连上 = 关联成功；能上网 = 认证通过 + 拿到 IP + 策略放行。
> 这就是"连上了但打不开网页"的经典故障：卡在第④或第⑤步。

## 4. 常见故障定位（给现象选原因的单选/多选，很爱考）

### 4.1 AP 无法上线

按顺序查：
1. **AP 有没有拿到 IP**？（DHCP、AP 管理 VLAN 配置）
2. **AP 能不能路由到 AC**？（ping 测试、路由）
3. **Option 43 配了吗**？（跨三层时必须）
4. **AC 白名单**：AP 的 SN 是否已添加
5. **CAPWAP 源接口**：AC 上配的 capwap source interface 是否正确（跨网段建议用 loopback 或管理 VLAN 接口）
6. 中间设备是否拦截了 **UDP 5246/5247**

### 4.2 STA 能连 SSID 但拿不到 IP

1. AP 上联接口有没有**放行业务 VLAN**（直接转发模式下必须）
2. 业务 VLAN 的 **DHCP 服务**是否配置/可达
3. 认证是否通过（没通过不会进业务 VLAN）
4. VLAN 规划是否与 VAP 模板一致

### 4.3 信号满格但网速慢

1. 同频干扰（2.4G 信道重叠）→ `display radio all` 查信道/功率
2. 单个 AP 用户过多 → 负载均衡
3. 终端连在 2.4G → 频段导航

## 5. 常用查看命令（了解，实验题有帮助）

| 命令 | 看什么 |
|---|---|
| `display ap all` | AP 在线状态、型号、IP |
| `display vap ssid` | VAP/SSID 下发情况 |
| `display station all` | 在线终端 |
| `display capwap configuration` | CAPWAP 源接口等配置 |
| `display radio all` | 射频信道、功率、干扰 |

## 经典题目

**1.【单选】CAPWAP 控制通道和数据通道的端口分别是？**
A. 5246、5247 B. 5247、5246 C. 1812、1813 D. 500、4500
> **A**。控制 5246、数据 5247。

**2.【单选】AP 跨三层网络发现 AC 的主要方式是？**
A. 二层广播 B. DHCP Option 43 C. ARP D. DNS
> **B**。DHCP 服务器通过 Option 43 下发 AC 地址。

**3.【单选】AP 上线流程的正确顺序是？**
A. 建隧道→拿IP→发现AC→下发配置 B. 拿IP→发现AC→建隧道→下发配置 C. 下发配置→建隧道→拿IP D. 发现AC→下发配置→拿IP
> **B**。DHCP 拿 IP → Option 43 找 AC → CAPWAP 建隧道 → 配置下发。

**4.【判断】STA 关联上 SSID 就一定能上网。**
> **❌**。还要通过接入认证、拿到 IP、策略放行；"连上但打不开网页"就卡在后面几步。

**5.【单选】STA 能连上 SSID 但获取不到 IP，最可能的原因是？**
A. AC 宕机 B. 业务 VLAN 的 DHCP 未配置或 AP 上联口未放行该 VLAN C. SSID 名字错 D. AP 功率过大
> **B**。直接转发模式尤其要检查 AP 上联口放行和 DHCP。

**6.【单选】AC 校验 AP 合法性的常见方式是？**
A. 只校验 IP B. AP 白名单（SN/MAC） C. 校验 SSID D. 不需要校验
> **B**。防止私接 AP。
