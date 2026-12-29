# tcp_elastic_fec

**`tcp_elastic_fec`** 是一个面向 Linux 内核的树外（out-of-tree）可动态加载 TCP 拥塞控制与单端前向纠错模块（注册拥塞控制算法名称：`elastic_fec`）。

它无需任何用户态代理协同，也不要求对端修改协议栈，即可在**每一个 TCP 连接独立粒度**上自动感知链路带宽、真实线损、排队膨胀、ECN 拥塞标记、限速器（Policer）反噬与数据包乱序，并结合 **D-SACK 闭环守恒** 与 **时间分集 Repetition-FEC**，在保持标准公网兼容性与低排队延迟的同时，显著提升高丢包/弱网环境下的吞吐与交互尾延迟。

---

## 核心亮点

- **零配置、零写死参数**：不硬编码任何带宽上限或链路速率，冷启动由无量纲关系 `init_cwnd * MSS / RTT` 推导，自动适配从 `1ms 10Gbps LAN` 到 `250ms 卫星链路` 的全谱系网络。
- **零用户态协同、纯单端标准 TCP**：对端可以是任意未修改的 Linux / Windows / macOS / iOS / Android 客户端，100% 兼容 RFC 标准 TCP 与 SACK/D-SACK。
- **按连接完全隔离**：每个 TCP 连接拥有独立状态机（精确 `104 字节`，零堆分配，直接内嵌于 `inet_connection_sock.icsk_ca_priv`），同一台主机可同时服务 0% 丢包内网与 50%+ 丢包弱网客户端而互不干扰。
- **时间分集单端 Repetition-FEC**：针对延迟敏感报文（队头重传 HoL、建连初期、稀疏交互小包、真实交互尾包/FIN 及限速保护的 `SYN-ACK`），按闭式二项方程 $p^{1+r} \le \varepsilon$ 计算最优冗余副本数，并通过 `sch_fq` Earliest Departure Time (EDT) 非均匀几何间隔（常态 `+0.75·dt` / `+2.5·dt`，突发黑洞下自适应展宽至 `min(srtt + 20ms, 65ms)`）分散发送，穿透多十毫秒级相关突发断流。
- **抗误判、低膨胀、公平共存**：
  - 通过主动系统辨识（`EFEC_GUARD` 降速核验）与 3-sigma 队列模型，严格区分外生随机线损、令牌桶硬丢包限速器、深缓冲队列膨胀、ECN 标记与物理延迟剧烈抖动；
  - 干净链路自动退化为零冗余发包（`dups = 0`），不浪费一字节流量；
  - 支持 FQ-CoDel / CAKE 等 ECN AQM 零丢包调速，并与 CUBIC / BBRv3 实现近乎 50/50（`Jain = 0.993`）公平共存。
- **100% 安全热插拔**：支持在线 `insmod` / `rmmod`，无需重启或修改内核源码树。

---

## 内核兼容性矩阵

`tcp_elastic_fec` 通过 `Kbuild` 自动探测目标内核头文件特征（而非仅依赖脆弱的 `LINUX_VERSION_CODE` 宏），同时兼容**主线内核**、**发行版 LTS 反向移植内核**以及**带 BBRv3 补丁的内核树**（如 XanMod / CachyOS）。

| Linux 内核版本 | 编译与运行状态 | 关键特性支持说明 |
| :--- | :--- | :--- |
| **6.10 – 7.0+**（主线 / 发行版） | 完全支持 | 4 参数 `cong_control`、`SKB_CLOCK_MONOTONIC` EDT、`rs->delivered_ce`、`min_tso_segs` |
| **6.6 – 6.18+（BBRv3 补丁树）** | 完全支持 | 自动识别 `.tso_segs` + `tcp_tso_autosize` 与扩展 `tcp_bbr_info` 诊断字段 |
| **6.1 – 6.9 LTS / 稳定版** | 完全支持 | 自动识别 `skb_set_delivery_time` 的 `bool` / `SKB_CLOCK_MONOTONIC` 签名（含 6.6.90+ 反向移植） |
| **5.4 – 5.15 LTS** | 完全支持 | 直接设置 `skb->tstamp` 供 `sch_fq` EDT 调度；ECN 自动回退至 `tp->delivered_ce` 增量追踪 |
| **4.19 LTS**（最低支持版本） | 支持（受限） | 完整支持拥塞控制、D-SACK 守恒、ECN 与 Repetition-FEC；因 `sch_fq` EDT 在 Linux 4.20 引入，4.19 上冗余副本无时间间隔展开（推荐 5.4+） |
| **< 4.19**（如 4.9 / 4.14） | 不支持 | 缺少 `tp->dsack_dups`、`tp->reord_seen`、`tp->tcp_mstamp`、`tp->delivered_ce` 等核心内核遥测，编译期明确报错退出 |

> **队列调度器建议**：时间分集 Repetition-FEC 依赖内核按 EDT 时间戳延迟发包，强烈建议在出口网卡上启用 **`fq`**（`tc qdisc replace dev <iface> root fq`）。若未启用 `fq`，拥塞控制主体仍正常工作，但副本时间分散效果会退化。

---

## 快速上手（用户指南）

### 1. 环境准备

确保已安装当前运行内核对应的头文件和构建工具：

```bash
# Debian / Ubuntu
sudo apt update && sudo apt install -y build-essential linux-headers-$(uname -r)

# RHEL / Rocky / Fedora
sudo dnf install -y kernel-devel-$(uname -r) gcc make
```

若目标内核使用 Clang/LLVM 编译（`CONFIG_CC_IS_CLANG=y`），本项目的 `Makefile` 会自动检测并启用 `LLVM=1`（需安装 `clang` / `lld`）。

### 2. 编译与热加载

```bash
# 默认针对当前运行内核编译
make

# 或显式指定内核构建目录 / 工具链
make KDIR=/lib/modules/$(uname -r)/build
make KDIR=/path/to/kernel/build LLVM=1

# 动态加载（无需重启）
sudo insmod ./tcp_elastic_fec.ko

# 查看加载状态与可用算法
make status
```

加载成功后，`sysctl net.ipv4.tcp_available_congestion_control` 中会出现 `elastic_fec`。

### 3. 启用方式

**方式 A：按应用/单连接灰度启用（推荐先行验证）**

无需改动全局默认算法，应用程序在创建 socket 时设置 `TCP_CONGESTION` 即可：

```c
const char *cc = "elastic_fec";
setsockopt(fd, IPPROTO_TCP, TCP_CONGESTION, cc, strlen(cc));
```

**方式 B：设为系统默认 TCP 拥塞控制算法**

```bash
# 强烈建议同时开启 fq 队列以发挥 EDT 时间分集效果
sudo sysctl -w net.core.default_qdisc=fq
sudo sysctl -w net.ipv4.tcp_congestion_control=elastic_fec
```

### 4. 安装到系统 / DKMS 持久化

```bash
# 直接安装到当前内核模块目录
sudo make install

# 或注册至 DKMS（随系统内核升级自动重编）
sudo cp -r . /usr/src/tcp_elastic_fec-1.1.0
sudo dkms add -m tcp_elastic_fec -v 1.1.0
sudo dkms build -m tcp_elastic_fec -v 1.1.0
sudo dkms install -m tcp_elastic_fec -v 1.1.0
```

> 若系统开启了 Secure Boot / 模块签名强制校验（`CONFIG_MODULE_SIG_FORCE=y`），请在 `insmod` 前使用对应 MOK 或内核签名私钥对 `tcp_elastic_fec.ko` 签名。

### 5. 运行时观测与在线调参

模块默认参数已覆盖绝大多数网络场景，通常**无需手工调参**；所有参数支持运行时热修改（`/sys/module/tcp_elastic_fec/parameters/`）：

| 参数 | 默认值 | 取值范围 | 说明 |
| :--- | :--- | :--- | :--- |
| `dup_enable` | `1` | `0 / 1` | 自适应时间分集 Repetition-FEC 总开关 |
| `hint_enable` | `1` | `0 / 1` | 每前缀（IPv4 `/24`、IPv6 `/48`）120s 衰减先验缓存开关 |
| `max_dup_copies` | `2` | `0 .. 2` | 单个关键报文允许追加的最大时间分集副本数 |
| `min_ack_rate` | `35` | `25 .. 100` | 非保护态下丢包补偿对应的最小确认率下限（`35` ≈ 最高 `2.86×` 补偿；极高丢包若偏好极限大流可调低至 `25`） |
| `dup_delay_min_us` | `2000` | `200 .. 50000` | 按 RTT 缩放的 EDT 副本基础间隔下限（微秒） |
| `dup_delay_max_us` | `15000` | `200 .. 50000` | 按 RTT 缩放的 EDT 副本基础间隔上限（微秒） |
| `max_rate` | `0` | `0` 或 `>=16384` | 可选硬速率天花板（B/s，`0` 表示全自动无上限） |
| `stats` | 只读/写入清零 | 写入任意值清零 | 实时输出活跃连接数、主动/重传/SYN-ACK 副本数、限速保护、探测、反噬与 ECN 事件计数 |

```bash
# 查看实时统计计数器
cat /sys/module/tcp_elastic_fec/parameters/stats

# 清零统计计数器（不影响 active_flows）
echo 1 | sudo tee /sys/module/tcp_elastic_fec/parameters/stats

# 查看单个连接实时内部遥测（带宽、min_rtt、平滑线损、保护态等）
ss -tin state established | grep elastic_fec
```

### 6. 安全回滚与热卸载

```bash
# 1. 将全局默认算法切回原算法（例如 cubic 或 bbr）
sudo sysctl -w net.ipv4.tcp_congestion_control=cubic

# 2. 确认活跃连接计数归零后即可安全卸载
cat /sys/module/tcp_elastic_fec/parameters/stats   # 确认 active_flows=0
sudo rmmod tcp_elastic_fec
```

---

## 性能基准对比

所有对比均在相同软硬件条件下与传统固定速率 **Brutal**（高发包上限配置）及 **BBRv3** 同台实测，涵盖 **14 组隔离 `netns` 对抗性合成场景** 与 **3 类真实跨国公网路径**（均为服务端作为发送端向客户端下行发送）。

### 1. 14 组 `netns` 对抗性合成基准（`veth` + `sch_fq` + `ifb` + `tbf`/`netem`/`fq_codel`）

| 场景 | 网络工况 | Brutal | BBR (v3) | **`elastic_fec`** | 关键收益 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R1** | 1ms 10G 干净内网 | 285.2M / 98.9% | 7873M / 99.8% | **9331M / 99.9% / dups=0** | 吞吐第一，零冗余开销 |
| **R2** | 20ms Wi-Fi 5% 丢包 80M | 74.6M / rtt 300ms / p95 142ms | 26.6M / rtt 20ms / p95 150ms | **72.6M / eff 93.8% / rtt 23ms / p95 24.4ms** | 2.7× BBR，延迟膨胀较 Brutal 降 13×，交互 p95 降 **83%** |
| **R3** | 80ms 深缓冲 30M 0% 丢包 | 23.6M / eff 30.4% / rtt 343ms | 27.2M / eff 98.0% / rtt 80.1ms | **27.7M / eff 94.6% / rtt 80.1ms / dups=0** | 吞吐反超 BBR，零排队膨胀、零冗余 |
| **R4** | 80ms 浅限速器 30M + 10% 外生丢包 | 25.9M / rtt 1491ms / p95 460ms | 7.5M / rtt 81ms / p95 270ms | **23.7M / rtt 112ms / p95 85.6ms** | 3.2× BBR，膨胀较 Brutal 降 13×，交互 p95 降 **81%** |
| **R5** | 100ms 25% Gilbert 相关突发丢包 | 116.2M / p95 432ms / max 822ms | 6.7M / p95 496ms / max 714ms | **81.5M / rtt 99.4ms / p95 105.1ms** | 12.1× BBR，交互 p95 压至 **1.05× RTT**（降 76%–79%） |
| **R6** | 250ms 卫星 15% 丢包 40M | 16.3M / rtt 980ms / p95 777ms | 1.9M / rtt 254ms / p95 863ms | **14.4M / rtt 255ms / p95 264.3ms** | 7.5× BBR，膨胀低 3.8×，交互 p95 降 **66%–69%** |
| **R7** | 0% 正向 + 30% 反向 ACK 丢包 | 66.1M / eff 86.4% / rtt 289ms | 69.3M / eff 99.3% / rtt 82.3ms | **69.6M / eff 97.7% / rtt 82.3ms** | 吞吐第一，反向丢包不触发虚假前向冗余 |
| **R8** | 0% 丢包 + 25% 强 ECMP 重排（3 轮） | 20.5–50.6M / eff 28% / rtt 124–564ms | 2.5–5.7M / rtt 78–83ms | **21.3–25.4M / eff 59.2% / rtt 85–87ms** | 4–9× BBR，较 Brutal 效率翻倍且 RTT 减半 |
| **R8b** | 10% 真丢包 + 25% 强重排混合 | 50.0M / rtt 356ms / max 274ms | 2.4M / rtt 77ms / max 453ms | **45.6M / rtt 113ms / p95 89.6ms / max 90.7ms** | 19.3× BBR，30 次交互请求**零卡顿** |
| **R9** | 4 流错峰公平（60M + 5% 丢包） | — | sum 52.1M / Jain 0.891 | **sum 70.9–73.7M / Jain 0.77–0.90** | 总吞吐高出 BBR 25%–41%，空闲带宽回收迅速 |
| **R10** | 跨协议共存（60M 深缓冲 0% 丢包） | — | — | **vs CUBIC: 34.6M/21.5M (Jain 0.948)** | 与 CUBIC 高度公平，零饿死、零冗余 |
| **R11** | 动态阶跃 60M→15M→60M（5% 丢包） | eff 63.9%，降速跌至 3.8M | eff 92.7%，升速卡死在 8–11M | **eff 93.3%，稳定跟踪 55M→18M→55M** | 兼顾最高线效率与容量回升跟踪 |
| **R12** | ECN AQM `fq_codel`（30M 0% 丢包） | 22.8M / ret 23787 / rtt 492ms | 27.1M / ret 0 / rtt 80.1ms | **25.7M / eff 96.6–97.3% / ret 0 / dups=0** | 完整零丢包 ECN 响应 |
| **R13** | 同 `/24` 从 20% 正向切至 0%正+30%反 | — | — | **首流 62.5M → 次流 72.2M / eff 98.8% / ret 0** | 过时高丢包缓存快速自动收敛清除 |

### 2. 三类真实跨国公网链路实测（服务端下行发送）

| 链路类别 | 负载类型 | Brutal | BBR (v3) | **`elastic_fec`** |
| :--- | :--- | :--- | :--- | :--- |
| **Path A：干净跨国专线**<br>（0% 丢包，~99ms RTT） | 大流吞吐 (12s) | 267.86 Mbps (`71k` NIC pkts) | 224.30 Mbps (`14k` pkts) | **270.21 Mbps**（`14.4k` pkts 省 4.9× 发包，`dups=0`） |
| | 并发大流 + 交互 | 266.98M / 交互 p99 107.7ms | 216.36M / 交互 p99 106.2ms | **268.86M / 交互 max 98.9ms**（`dups=0`） |
| **Path B：高丢包跨国机房链路**<br>（~27% ICMP / ~34% TCP 丢包，~101ms RTT） | 大流吞吐 (12s) | 31.61 Mbps (rtt 113.7ms) | 0.24 Mbps（失速） | **31.29 Mbps**（自动测速，**130× BBR**，rtt 108.1ms） |
| | 交互小包 (45 RPC) | avg 200.2 / **p90 407.9ms** / 卡顿>400ms: **5** | avg 226.2 / **p90 546.2ms** / 卡顿: **9** | **avg 128.9 / p90 115.8ms (-72%) / 卡顿>400ms: 0** |
| | 短流 (4KB × 25) | ok 24/25 / **p50 423.1ms** | ok 24/25 / **p50 846.1ms** | **ok 25/25 (100%) / p50 245.9ms (-42% / -71%)** |
| | 并发大流 + 交互 | 33.06M / p90 464.4ms / 卡顿: 7 | 0.37M / p90 470.1ms / 卡顿: 5 | **36.51M (+10.4%) / p90 306.6ms / 卡顿: 2 (-71%)** |
| **Path C：极端丢包跨国末梢链路**<br>（~47% ICMP / ~60–76% TCP 丢包，~122ms RTT） | 交互小包 (45 RPC) | avg 258.9 / **p90 600.0ms** / 卡顿>400ms: **10** | avg 226.1 / **p90 551.7ms** / 卡顿: **7** | **avg 148.1 / p90 143.9ms (-76%) / 卡顿>400ms: 2 (-80%)** |
| | 短流 (4KB × 25) | **p50 1035.6** / avg 1692.5ms | p50 800.7 / avg 1107.8ms | **p50 535.4 (-48%) / avg 980.3ms (-42%)** |
| | 并发大流 + 交互 | 0.80M (线发 7.20MB) / **p90 599.2 / max 822.5ms / 卡顿: 15/9** | 0.02M / p90 591.8ms / 卡顿: 11/5 | 0.43M (线发 3.37MB 省 53%，**21.5× BBR**) / **p90 136.6 / max 137.9ms (-83%) / 卡顿: 0/0** |

### 3. 11 项红队极限对抗基准（`v1.1.3` vs BBRv3 vs CUBIC）

针对极端非稳态容量、剧烈物理延迟跳变、令牌桶硬丢包限速、软 QoS 复合限速、反向链路劣化、20 流高并发/跨算法竞争、周期性黑洞断流与物理抖动叠加队列膨胀等 11 项红队对抗工况（隔离 `netns` + `iptables` 精准断流 + `tc police` 硬限速）：

| 编号 | 红队对抗工况 | 检验维度 | BBRv3 | CUBIC | **`elastic_fec v1.1.0`** | 相对 `v1.0.2` / 竞品收益 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **A1** | 电梯弱网：`100M→2M→断网3s→50M` | 极端容量变化与恢复 | `94.0/1.9/0/47.0M`<br>RTT `204.5ms` | `94.4/1.9/0/47.8M`<br>RTT `399.4ms` | **`94.0/1.9/0/47.1M`**<br>RTT **`60.5ms`** | 恢复秒级达峰，中位 RTT 较 BBRv3 低 **3.4×**、较 CUBIC 低 **6.6×** |
| **A2** | 随机物理延迟：`RTT 20~500ms`（50M 0% 丢包） | 排队误判抗性 | `4.61M` | `6.63M` | **`21.14M`** (`g=0`) | 领先 BBRv3 **4.6×**、CUBIC **3.2×**，零误触发保护态 |
| **A3** | 混合弱网：`30%` 随机丢包 + `60M→15M→45M` | 拥塞与外生线损分离 | `0.41M` | `0.10M` | **`21.94M`**（45M 达 `35.7M`） | 领先 BBRv3 **53.5×**、CUBIC **219×** |
| **A4** | 动态令牌桶：`100M` 突发 1.5MB → `10M` 硬丢包限速 | 短期探测防反噬 | 效率 `68.5%`<br>重传 `5,335` | 效率 `77.8%`<br>重传 `3,263` | 稳态 **`9.89M`** / 效率 **`71.2%–79.0%`**<br>重传 **`2,826–4,432`** | 较 `v1.0.2`（`5.8% / 173,761`）效率提升 **12–13×**、重传降 **98%**，稳定反超 BBRv3 |
| **A5** | 反向劣化：ACK 丢包 `50%` + `30%` 乱序（50M 正向） | 带宽估计抗干扰 | `41.43M` / RTT `98.1ms` | `29.26M` / RTT `393.8ms` | **`43.17M` / RTT `55.9ms` / 重传 `0`** | 吞吐、延迟与零重传三项全面领先 |
| **A6a** | 多用户并发：20 流同启（100M 深缓冲 600KB） | 群体稳定性与公平 | `101.2M` / Jain `0.996`<br>RTT `104.2ms` | `110.5M` / Jain `0.998`<br>RTT `352.7ms` | **`105.6M` / Jain `0.997`**<br>RTT **`59.1ms`** | 近乎满分公平性，RTT 较 BBRv3 低 **43%**、较 CUBIC 低 **6.0×** |
| **A6b** | 多用户并发：20 流同启（100M 浅缓冲 120KB） | 浅缓冲群体稳定 | `101.0M` / Jain `0.995`<br>RTT `103.6ms` | `110.6M` / Jain `0.956`<br>RTT `350.2ms` | **`101.9M` / Jain `0.988`**<br>RTT **`53.0ms` / 重传 `0`** | 零重传且 RTT 仅为 BBRv3 一半 |
| **A7a** | 跨算法竞争：`10 EFEC + 10 BBRv3`（0% 丢包） | 跨协议公平共存 | `54.0M (53.1%)` | — | **`47.8M (46.9%)`**<br>**`Jain_all = 0.993`** | 与 BBRv3 近乎 50/50 公平共存（组内 `J=0.995/0.997`） |
| **A7b** | 跨算法竞争：`10 EFEC + 10 BBRv3`（5% 丢包） | 弱网共存友好度 | `41.2M (41.2%)` | — | **`58.6M (58.8%)`**<br>RTT **`48.6ms`** (`J=0.933`) | 弱网合理占优且不饿死 BBRv3，低排队延迟 |
| **A8** | 周期干扰：每 `200ms` 断流 `50ms`（40M 60ms） | 时间分集抗黑洞 | 大流 `17.51M`<br>交互 p95/max **`616/634ms`** | 大流 `0.36M`<br>交互 p95/max **`356/618ms`** | 大流 **`27.28M`**<br>交互 p95/max **`127.5/128.0ms`** | 突发自适应 EDT 穿透 50ms 黑洞，**零 RTO**，交互尾延迟低 **5.0×** |
| **A9** | 自适应振荡：`10M ↔ 100M` 1Hz（理论上限 55M） | 控制系统响应与稳定 | `51.04M` / RTT `268.6ms` | `51.98M` / RTT `390.4ms` | **`51.43M` / RTT `245.3ms`** | 较 `v1.0.2`（`41.4M / 319ms`）提速 **24%**，吞吐与延迟双双反超 BBRv3 |
| **A10** | 双重干扰：物理 RTT `20~120ms` + 30M 深队列 | 物理抖动 vs 队列辨识 | `26.98M` / RTT `111.6ms`<br>估算排队 `41.6ms` / p95 `146.4ms` | `28.06M` / RTT `318.2ms`<br>估算排队 `248.2ms` / p95 `342.9ms` | **`25.61M`** / RTT **`88.9ms`**<br>估算排队 **`18.9ms`** / p95 **`133.9ms`** | 较 `v1.0.2`（排队 `417ms`）下降 **22×**；排队较 BBRv3 再降 **2.2×**、重传 `118` vs `326` |
| **A11** | 软 QoS 复合弱网：`125ms` + `35%` 基线线损 + `2M` 浅桶限速 | 高线损叠加限速器 | `0.25M`（`cwnd=1` 4 次） | `0.09M`（`cwnd=1` 27 次） | **`0.91M`**（`floor=0, cw1=0, g=1`） | 领先 BBRv3 **3.6×**、CUBIC **10.1×**，零触底限速 |
| **极端线损** | 极端高外生线损：`130ms` + `60%–65%` 稳态与 `25%↔65%` 波动 | 防 `GUARD` 误判与触底 | — | — | **`6.01–6.18M`**（`60%–65%`）<br>**`11.99M`**（波动），`floor=0` | 较 `v1.1.0`（`65%` 丢包跌至 `131K` 地板仅 `1.80M`）提速 **3.4×**，彻底消除 `131 Kbps` 误压死 |

### 4. 消融实验（Ablation Study：100ms 25% Gilbert 突发丢包，60M 链路）

逐层开关各核心模块，量化拥塞控制、均匀间隔 FEC、几何间隔 FEC 与前缀先验缓存的独立贡献：

| 消融配置 | 大流吞吐 | 线效率 | 交互 Mean / p95 / Max 延迟 | 结论说明 |
| :--- | :--- | :--- | :--- | :--- |
| **BBRv3**（对照基线） | `16.49 Mbps` | `90.3%` | `175.2 / 430.9 / 1261.5 ms` | 突发丢包触发反复降速与多轮 RTO 尖峰 |
| **CUBIC**（对照基线） | `0.67 Mbps` | `89.0%` | `154.5 / 422.6 / 735.1 ms` | 吞吐严重坍塌（仅 ~1% 链路容量） |
| **仅 Elastic CC**（`dup=0, hint=0`） | `37.60 Mbps` | `91.2%` | `154.0 / 422.6 / 731.7 ms` | **弹性拥塞控制贡献核心大流增益（2.3× BBRv3）**，但单包丢失仍需等 RTO |
| **+ 均匀 EDT FEC**（`6ms` 固定间隔） | `47.37 Mbps` | `92.1%` | `276.9 / 752.4 / 3089.3 ms` | 固定短间隔无法跨越长突发相关性，易与原包同落同一丢包簇 |
| **+ 非均匀几何 EDT FEC**（`hint=0`） | **`46.20 Mbps`** | `92.0%` | `149.1 /` **`118.5`** `/ 1049.4 ms` | 几何展开 + 突发自适应展宽大幅压低交互 `p95`（逼近 `1.18× RTT`） |
| **完整 `elastic_fec`（+ `/24` 先验）** | `35.79–45.54 Mbps` | `90.1–92.0%` | **`138.8`** `/ 414.1 /` **`434.0 ms`** | 首包即继承前缀丢包与突发先验，交互最大尖峰延迟较 BBRv3 降 **2.9×** |

---

## 开发者技术架构与技术栈

### 技术栈与内核集成点

- **语言与构建**：C（GNU11 内核标准）、Kbuild 头文件特征自探、GCC / Clang(LLVM) 双工具链自适应、DKMS 支持。
- **Linux 内核子系统**：
  - `tcp_congestion_ops`（`cong_control` / `tso_segs` 或 `min_tso_segs` / `get_info` / `init` / `release`）
  - `Netfilter`（`NF_INET_POST_ROUTING`、`NF_IP_PRI_LAST` / `NF_IP6_PRI_LAST`、`pernet_operations` 多网络命名空间隔离）
  - `sch_fq` Earliest Departure Time (EDT) 孤儿桶调度（`skb_copy` + `skb_dst_force` + `nf_reset_ct` + `state->okfn(net, NULL, dup)`）
  - `inet_diag`（`INET_DIAG_BBRINFO` 结构兼容 `ss -tin` 观测）与 `sysfs` 参数回调

### 数据通路与状态机总览

```text
                    +-------------------------------------------+
                    |        TCP ACK / SACK / D-SACK / ECN      |
                    +---------------------+---------------------+
                                          |
                                          v
                    +-------------------------------------------+
                    |           efec_main (cong_control)        |
                    |  - Committed Retrans (R) vs D-SACK (S)    |
                    |  - Little's Law 1-RTT Pipeline Lag        |
                    |  - Delivery-Rate 2-Epoch Max Filter       |
                    |  - 3-Sigma Standing Queue & ECN-CE Track  |
                    +---------------------+---------------------+
                                          |
           +------------------------------+------------------------------+
           v                                                             v
+-------------------------+                               +-----------------------------+
|  Elastic State Machine  |                               |    16-Stripe Prefix Cache   |
|  STARTUP -> DRAIN ->    |                               |  IPv4 /24 & IPv6 /48 (120s) |
|  CRUISE <-> PROBE       |                               |  Decaying Loss / BW / RTT   |
|         \-> GUARD       |                               +--------------+--------------+
+------------+------------+                                              |
             | sets sk_pacing_rate & snd_cwnd                            | SYN-ACK & cold-start prior
             v                                                           v
+---------------------------------------------------------------------------------------+
|                       NF_INET_POST_ROUTING (efec_nf_out)                              |
|  Classify: HoL Retrans / Early Flow / Thin-Sparse / True Interactive Tail / SYN-ACK  |
|  Binomial Solver: min r in {0,1,2} s.t. p^(1+r) <= eps                                |
|  Inject Copies: skb_copy -> skb_dst_force -> nf_reset_ct -> Geometric EDT (+0.75/+2.5)|
|                 -> state->okfn(net, NULL, dup) -> sch_fq orphan bucket (sk == NULL)   |
+---------------------------------------------------------------------------------------+
```

### 七大核心数学/物理模型

1. **精确承诺重传–D-SACK 守恒方程 + Little's Law 管道补偿**：
   - 使用承诺重传增量 $R$（即 `tp->total_retrans` 增量）替代投机性 `TCPCB_LOST` 标记（后者在乱序晚到未重传时会被 RACK 静默清除而不产生 D-SACK）。
   - 设 3 秒滑窗内承诺重传 $R$、NF 副本 $D$、收到 D-SACK 数 $S$：
     - 当 $S > D$ 时，扣除伪重传及其在途 1-RTT 回程滞后 $L_{\text{inflight}} = \min\left(\frac{(S - D) \cdot \text{srtt}}{T_{\text{win}}}, \frac{S - D}{2}\right)$；
     - 当 $D > S$ 时，通过未确认副本反推 FEC 之前的真实线损（扣除 1-RTT 在途回程滞后）；并在满足统计显著性（滑窗 `acked >= 40` 或连续 $\ge 6$ 个非冗余哨兵包零重传）且零重传时将推断权重衰减至 `0.125×`，打破反向 ACK 丢包或延迟 ACK 合并造成的假正向丢包正反馈。
2. **无量纲冷启动与冷启动 ACK-Clocked 守恒**：`init_bw = 10 * MSS / RTT`（RFC 6928 IW10 常量下限），全程无任何链路速率硬编码；在连接前 `32` 个交付包（`tp->delivered < 32`）内对 `snd_cwnd` 上升执行 ACK-clocked 步进限幅，既防止热缓存短流瞬间拉爆窗口，又不阻碍高 BDP 丢包链路在 RTO 后即时恢复。
3. **弹性探测、主动限速器系统辨识与 BBRv3 风格队列控压**：
   - `EFEC_STARTUP`（`2.0×`）跟踪有效发送窗口 `min(snd_cwnd, snd_wnd/mss)`、接收窗增长与大流量断崖跌落（`delivered >= 64` 且丢包骤增 `>= 30%`）；
   - `EFEC_PROBE`（低丢包下支持多轮上探 `1.25× → 1.50× → 1.75×` 追踪高速振荡容量，高丢包 `>= 15%` 时限制为 `1.25×` 防止叠加补偿超发，且每次探针间隔加入每连接哈希抖动防止多流锁步）检验边际有效吞吐效率 $\eta = (\rho - 1)/0.25$ 与丢包激增判据，首轮即出现干净基线丢包飙升（`>= 12%`）时提前中止；对已验证外生线损链路避免被常规高丢包方差误踢回 `GUARD`，并在软 QoS 探针过冲无吞吐增益时阻尼回退基线丢包与探测频率；
   - `EFEC_GUARD` 有界两点主动系统辨识（`dp/dR` 导数核验）：冻结 `btl_bw` 更新、以 `0.90×` 零丢包放大排空 3 RTT 后清空污染滑窗，并在非乱序路径采用 `delta(tp->lost)` 统计核验期**新增丢包**（既避免排空此前突发重传积压时 `total_retrans/(acked+total_retrans)` 恒读 `~50%` 的假阳性，又比仅统计 ACK 内 SACK 检测的 `rs->losses` 完整覆盖 SACK、RACK 定时器与 RTO 全路径丢包）。硬性限定最多 2 阶降档（`guard_steps < 2`）并使用回合峰值 `round_bw`——若降速后丢包显著下降则确认为**硬丢包令牌桶限速器**（回退 `EFEC_CRUISE` 后启用 `0.98×` 零放大巡航律并指数退避）；若跨双速率点丢包仍 `>= 15%` 且无 `> 10%` 降幅（含 `55%–70%` 极端线损），确认为**外生线损**（置 `policer_verified = 1` 并恢复降档前 `est_bw`），彻底杜绝压死至 `131 Kbps` 地板；
   - `EFEC_DRAIN` 与 `min_rtt` 探底：在 10 秒 `min_rtt` 窗到期前执行 BBRv3 风格 `0.5× BDP` 深度排空，且仅在 `packets_out <= snd_cwnd` 确认队列排空后才重锚 `min_rtt`，防止物理抖动叠加队列膨胀时 `min_rtt` 棘轮漂移。
4. **解耦 Pacing 增益的连续排队驻留 CWND 增益**：
   - 窗口严格按不含 `pacing_gain` 的线速需求 `wire_bw = base_bw / ack_rate` 与受抖动感知上限 $\min\left(\text{srtt},\ \text{mrtt} + \max\left(\frac{\text{mrtt}}{2},\ 2 \cdot \text{mdev}\right)\right)$ 计算，避免启动/探测期 `cwnd` 双重叠加放大：

   $$
   G_{\text{cwnd}} = \mathrm{clamp}\left(2.0 + 0.5 \cdot \frac{p}{1 - p},\ 2.0,\ 3.5\right)
   $$

5. **连续突发丢包 TSO 分片**：在支持 `.tso_segs` 的内核上约束单次突发期望丢包 $N \cdot p \le 0.3$（受限速保护时上限 `<= 2 MSS`，早期/稀疏高丢包流 `1 MSS`）；在主线内核上通过 `.min_tso_segs` 允许 1-MSS 细粒度发包。
6. **闭式二项 Repetition-FEC 求解器与相关突发升级**：对不同优先级报文给定目标单跳残余失败率 $\varepsilon$（HoL/早期/稀疏 `4%`，真实交互尾包/FIN/SYN-ACK `8%`，非 HoL 大流重传 `22%`），零浮点开销求解最小 $r \in \lbrace 0, 1, 2 \rbrace$ 满足 $p^{1+r} \le \varepsilon$；当检测到连续相关突发断流（`burst_loss_streak >= 2` 且 `loss_pm >= 100‰`）时，自动将关键包提升至 2 副本并将哨兵间隔临时退避至 `1-in-32`（一旦链路出现首个干净哨兵立刻恢复 `1-in-10`）。
7. **突发自适应几何 EDT 时间分集与并发安全**：
   - 常态下 `k = 1` 偏移 `+0.75·dt`（快速修复随机丢包），`k = 2` 偏移 `+2.5·dt`；当观测到主动副本仍发生重传或大块突发丢包（`burst_loss_streak > 0`）时，自动将第 2 副本展宽至 `min(srtt + 20ms, 65ms)` 以跨越 50ms 级周期断流，并将衰减后的 `burst_streak` 写入 `/24` 前缀缓存保护同前缀新连接首包；
   - 副本 `dup->sk == NULL`，落入 `sch_fq` 1024 个孤儿哈希桶独立调度，不干扰原连接 `sk_wmem_alloc` 与原流 Pacing，也不持有任何指向模块代码/数据的指针，结合 `unregister_pernet_subsys` + `synchronize_net()` 确保 `rmmod` 绝对安全。

### 协议边界与编码理论分析：为何单端标准 TCP 不直接采用滑动窗口 RLNC / LDPC / RaptorQ

在实际弱网优化讨论中，常会提到 **滑动窗口网络编码（Sliding-Window RLNC，如 TCP/NC、CTCP、Tetrys）** 与 **分组/喷泉纠删码（LDPC RFC 5170、RaptorQ RFC 6330、QUIC-FEC）**。从信息论与传输层协议栈边界看，两类技术与本模块的定位完全互补而非替代：

| 方案维度 | 滑动窗口 RLNC / CTCP / Tetrys | 分组/喷泉码（LDPC / RaptorQ） | **`tcp_elastic_fec`（单端标准 TCP）** |
| :--- | :--- | :--- | :--- |
| **编码冗余效率** | 极高（渐近最优 $1/(1-p)$，单包纠错覆盖整个滑窗） | 极高（大块 MDS/近 MDS，开销仅 ~1%–5%） | 仅对关键小包/队头重传发送重复副本（大流本身靠无退避重传） |
| **线缆格式要求** | 需发送线性组合载荷 $c_1 P_1 \oplus c_2 P_2 \oplus \cdots$ 与编码系数头 | 需分块/携带 ESI 符号头与校验块 | **100% 原始 RFC TCP 段（字节级无改写）** |
| **对端兼容性** | **必须双端改造**（接收端需实现 GF($2^8$) 高斯消元解码器） | **必须双端改造**（接收端需实现解码与块重组） | **纯单端部署**：对端任意未修改浏览器/手机/OS 协议栈即开即用 |
| **中间件穿透** | 易被 NAT/防火墙/DPI TCP 状态检测丢弃或破坏 | 通常需承载于 UDP 隧道或 QUIC DATAGRAM | 100% 穿透标准 NAT / 防火墙 / 运营商中间件 |
| **短包交互延迟** | 滑窗即时解码，低延迟 | 块码受块长约束，稀疏小包等待凑块反增延迟 | 关键包即时零凑块注入，突发自适应 EDT 穿透 50ms 黑洞 |

因此，**代数纠删码（RLNC / LDPC / RaptorQ）的正确落点是双端可控的 UDP 隧道或 QUIC 承载层**；而在**必须与公网标准 TCP 客户端直接互通**的场景中，唯一满足单端零改造且不破坏字节流语义的 FEC 形式就是**关键报文时间分集 Repetition-FEC**。`tcp_elastic_fec v1.1.3` 将 CTCP / Elastic CC 中**不依赖对端解码的可迁移控制论机制**全部吸收到了内核单端实现中：外生丢包与拥塞退避解耦、有界两点 `dp/dR` 主动降速系统辨识、高丢包稳态防棘轮与软 QoS 过冲阻尼、突发感知自适应时间分集跨度以及按前缀共享的信道先验。

### 内存布局与热路径约束

- `struct efec` 总计 **104 字节**（主线 `ICSK_CA_PRIV_SIZE = 104` 字节，编译期 `BUILD_BUG_ON` 强校验）：
  - 带宽字段以 `64 B/s`（`>> 6`）定点存储为 `u32`，覆盖 `512 bps – 2.19 Tbps`；
  - RX 状态标志紧凑位域打包，独立 `u8 initialized` 避免 TX/RX 位域竞争；
  - 3 秒守恒滑窗 `efec_slot[3]` 共 `36` 字节，每槽 `12` 字节；
  - 前缀缓存采用 `256` 桶 × `16` 分片自旋锁（`EFEC_LOCK_STRIPES = 16`），每连接仅每 4 秒及断连时同步一次。

### 工程演进中经 A/B 实测否决的反例（供开发者参考）

- **BBRv3 式 `extra_acked` CWND 垫片**：在浅缓冲限速器（R4）与反向丢包（R7）下反而引起排队膨胀与额外重传，已移除（本算法 `cwnd_gain >= 2.0` 已足以吸收 ACK 聚合）。
- **`rwnd_limited` 时跳过 `PROBE`**：高丢包 SACK 空洞下会锁死对端 `rcvbuf` 自动扩窗导致吞吐腰斩，已移除。
- **`EFEC_DRAIN` 超时后直接将 `srtt` 重锚为 `min_rtt`**：在 A10（物理抖动叠加深队列）对抗测试中证实会在站立队列上形成 `min_rtt` 棘轮漂移（排队暴涨至 `417ms`）；`v1.1.0` 已彻底移除，改为 10 秒到期前执行 `0.5× BDP` 深度排空并严格要求 `packets_out <= snd_cwnd` 后才重锚。
- **无丢包仅延迟抬升时削减 `btl_bw`**：经 A7a（10 EFEC + 10 BBRv3）与 A2 实测证实会导致与 BBRv3 竞争时过度让渡带宽（份额跌至 `15%`）；`v1.1.0` 仅通过短 `EFEC_DRAIN` 排空队列，只在真实尾丢包或 ECN 标记下削减 `btl_bw`。
- **用 `tp->rttvar_us` 替代 `tp->mdev_us` 检测队列膨胀**：`rttvar_us` 会吸收缓慢爬坡的排队延迟，导致多流队列控制失效（A6 RTT 从 `53ms` 恶化至 `168ms`）；保持 `mdev_us` 3-sigma 判别并用 `reord_seen` 区分重排路径是更优解。

---

## 仓库目录结构

```text
.
├── tcp_elastic_fec.c   # 内核模块完整源码（拥塞控制 + Netfilter Repetition-FEC + sysfs）
├── Kbuild              # Kbuild 规则与跨内核版本头文件特征自动探测
├── Makefile            # 树外构建脚本（自动识别 GCC / Clang 内核）
├── dkms.conf           # DKMS 自动化安装配置
├── .gitignore
├── LICENSE             # GPL-2.0
└── README.md           # 用户与开发者文档
```

---

## 许可证

本项目遵循 **GNU General Public License v2.0 (GPL-2.0)** 协议发布，与 Linux 内核保持一致。
