<div align="center">

# MiXPlay - 隔空妙播

**打破生态壁垒的局域网音频中枢**

[![PyPI](https://img.shields.io/pypi/v/mixplay-hub?style=for-the-badge&logo=pypi&logoColor=white&label=PyPI&labelColor=17212b&color=3b82f6)](https://pypi.org/project/mixplay-hub/)
[![Docker](https://img.shields.io/docker/v/juneix/mixplay?sort=semver&style=for-the-badge&logo=docker&logoColor=white&label=Docker&labelColor=17212b&color=237a57)](https://hub.docker.com/r/juneix/mixplay)
[![Python](https://img.shields.io/badge/Python-3.12-17212b?style=for-the-badge&logo=python&logoColor=fbbf24)](https://www.python.org/)
[![Rust](https://img.shields.io/badge/Rust-Native-17212b?style=for-the-badge&logo=rust&logoColor=f97316)](https://www.rust-lang.org/)

<img src="https://img.shields.io/badge/Platform-Linux_%7C_macOS_%7C_Windows-334155?style=flat-square&logo=openmediavault&logoColor=fbbf24&labelColor=17212b" alt="多平台支持">
<img src="https://img.shields.io/badge/Arch-amd64_%7C_arm64-334155?style=flat-square&logo=linux&logoColor=38bdf8&labelColor=17212b" alt="双架构支持">
<img src="https://img.shields.io/badge/Deploy-Desktop_%7C_Docker_%7C_fnOS-334155?style=flat-square&logo=rocket&logoColor=f97316&labelColor=17212b" alt="桌面端、Docker 与飞牛">

<br/>

<img src="./img/rooms.svg" width="720" alt="MiXPlay 多房间场景">

<br/>

<a href="#-功能特色"><img src="./img/nav-features.svg" height="34" alt="功能特色"></a>
<a href="#-玩法场景"><img src="./img/nav-play.svg" height="34" alt="玩法场景"></a>
<a href="#-快速开始"><img src="./img/nav-install.svg" height="34" alt="快速开始"></a>
<a href="#-协议对比"><img src="./img/nav-compare.svg" height="34" alt="协议对比"></a>
<a href="./speaker.md"><img src="./img/nav-speakers.svg" height="34" alt="支持音箱"></a>
<a href="https://github.com/juneix/MiXPlay/releases"><img src="./img/nav-releases.svg" height="34" alt="更新日志"></a>

</div>

<br/>

MiXPlay（隔空妙播）是一个面向局域网的`开放式音频中枢`，它融合了 `AirPlay` 隔空播放、`MiPlay` 小米妙播、`DLNA`、通用 API 等多种音频协议，搭载独家定制的`全屋播放引擎`，打破生态壁垒：除了**米果互通**，普通安卓与传统音箱也能解锁新玩法！

![mixplay-1.webp](./img/mixplay-1.webp)

## ✨ 功能特色

<table>
<tr>
<td width="33%" valign="top"><h3>📡 多协议融合</h3>AirPlay、MiPlay、DLNA、API 等</td>
<td width="33%" valign="top"><h3>💿 无损音质</h3>最高 44.1kHz / 16bit CD 级立体声</td>
<td width="33%" valign="top"><h3>🏠 音乐串流</h3>普通音箱独立推流，全屋音箱同步播放</td>
</tr>
<tr>
<td width="33%" valign="top"><h3>🎚️ 节点热切换</h3>音箱随时进出家庭分组、切换声道</td>
<td width="33%" valign="top"><h3>🌐 网页音箱</h3>浏览器变身副音箱、全屋播放遥控器</td>
<td width="33%" valign="top"><h3>⚡ 轻装上阵</h3>Python + Rust 原生桥接，低延迟轻负载</td>
</tr>
<tr>
<td width="33%" valign="top"><h3>🎛️ 操作简单</h3>网页控制台开箱即用，米家扫码一键登录</td>
<td width="33%" valign="top"><h3>🩺 可视化图谱</h3>实时查看音频流转、延迟补偿与设备状态</td>
<td width="33%" valign="top"><h3>📦 多平台通用</h3>支持 Linux (Docker、fnOS)、PC、Mac 部署服务端</td>
</tr>
</table>

## 🎯 玩法场景

MiXPlay 与苹果、小米公司无关，作为局域网音频中枢必须运行`服务端`(推荐 NAS、Arm 盒子)，覆盖多种音频协议和音箱设备，可玩性强但不适合所有人。

### 1. 你适合怎么玩？

<img src="./img/pipeline.svg" alt="MiXPlay 音频链路" width="100%">

<br/>

| 家里有什么设备 | 推荐玩法 | 实际体验 |
| :--- | :--- | :--- |
| **NAS➕有线音箱** | **三协议兼容** | 支持隔空播放、小米妙播、DLNA 输入源，比`shairport-sync` 适用面更广 |
| **小米 / DLNA 音箱** | **变身 AirPlay / 系统直传** | 苹果控制中心 1v1 直连；安卓用手机助手免蓝牙系统级无损直传（仅投正版 AirPlay 音箱推荐下方独立发射器） |
| **多品牌手机➕音箱** | **全屋背景音乐⭐** | 打破生态壁垒，混搭小爱、HomePod、DLNA、声卡与网页音箱一起响，自动对齐延迟 |

```mermaid
flowchart LR
    Apple["🍎 苹果设备<br/>(原生缺小米/DLNA 入口)"] -->|免费 1V1 桥接| Hub["MiXPlay 音频中枢"]
    Android["🤖 安卓设备<br/>(小爱/DLNA 缺系统级直传)"] -->|手机助手 1V1 内录| Hub
    Hub -->|免费单播| Free["🔊 本机声卡 · 小米 · DLNA"]
    Hub -->|Pro 全屋聚合| Pro["🏠 全屋多端同步<br/>(含正版 AirPlay 音箱 · 网页音箱)"]
```


> 💡 MiXPlay 主打常见协议与国内生态互联；如果你想折腾更专业的多房间同步或全能音乐库，推荐尝试 [Snapcast](https://github.com/badaix/snapcast) 或 [Music Assistant](https://www.music-assistant.io/)。

### 2. 跨生态支持

**音质格式**
- **CD 级无损规格**：中枢统一以 `44.1kHz / 16bit` 立体声流转，音频输出均不做二次有损压缩
- **音源决定上限**：无损音源直出，低码率 MP3 不会假升级，Hi-Res 或多声道下混为立体声
- **小爱直连点播**：支持 `.mp3` / `.flac` / `.m4a` / `.wav` / `.m3u8` 在线直链，由音箱硬件自行拉取解码

**同步生态**
- **生态完善度**：🍎 苹果 > 🌾 小米 > 🤖其他安卓 > 🪟  Win
- **同步可控度**：服务端声卡 > 自研节点 (⌛️规划中) > DLNA > 小米音箱
- **全屋对齐原理**：小米音箱受云端 API 与机身缓冲影响最慢，以其为基准让快端“等一等”
- **同步延迟局限**：跨协议对齐约 50~150ms 偏差，适合全屋背景音乐，不建议游戏观影
- **DLNA 双模式**：支持单播变 AirPlay，也支持全屋播放并手动微调延迟
- **小米妙播限制⚠️**：单机单 IP 仅能模拟 1 个妙播端（普通模式直出声卡，全屋模式带动全屋）

> 🤖 特殊玩法
> - **接收端**：安卓使用 [FusionPlay-Android](https://github.com/rosienosiesie/FusionPlay-Android)，支持 AirPlay 2、小米妙播、DLNA 接收功能
> - **发射端**：
>   - 安卓使用 [centuryplay](https://github.com/g8row/centuryplay)，安卓 10+ 支持串流系统音频到 AirPlay 音箱
>   - 鸿蒙使用 [音桥·阿西西](https://appgallery.huawei.com/app/detail?id=cn.axi.audio)，支持串流系统音频到 AirPlay 音箱

## 🖼️ 界面预览

### 🖥️ 网页控制台

<table>
<thead>
<tr>
<th width="50%" align="center">音箱列表</th>
<th width="50%" align="center">音频链路图</th>
</tr>
</thead>
<tbody>
<tr>
<td width="50%" align="center" valign="middle"><img src="./img/mixplay-2.webp" alt="音箱列表" width="370"/></td>
<td width="50%" align="center" valign="middle"><img src="./img/mixplay-3.webp" alt="音频链路图" width="408"/></td>
</tr>
</tbody>
</table>

### 📱 原生系统入口

<table>
<thead>
<tr>
<th width="50%" align="center">苹果</th>
<th width="50%" align="center">小米</th>
</tr>
</thead>
<tbody>
<tr>
<td width="50%" align="center" valign="middle"><img src="./img/cast-ios.webp" alt="隔空播放" width="175"/></td>
<td width="50%" align="center" valign="middle"><img src="./img/cast-mi.webp" alt="小米妙播" width="178"/></td>
</tr>
</tbody>
</table>

### 🔊 串流节点

<table>
<thead>
<tr>
<th width="50%" align="center">网页音箱</th>
<th width="50%" align="center">全屋遥控器</th>
</tr>
</thead>
<tbody>
<tr>
<td width="50%" align="center" valign="middle"><img src="./img/pod-1.webp" alt="网页音箱" width="368"/></td>
<td width="50%" align="center" valign="middle"><img src="./img/pod-2.webp" alt="全屋遥控器" width="153"/></td>
</tr>
</tbody>
</table>

---

## 🚀 快速开始

MiXPlay 目前支持以下主流平台和架构：

| 平台/架构 |  x86_64 | arm64 |
| :---: | :---: | :---: |
| Linux | ✅ | ✅ |
| macOS | ❌ | ✅ |
| Windows | ✅ | ❌ |

### 1、NAS（飞牛 & Docker）
飞牛 NAS 在应用中心搜【🔍MiXPlay - 隔空妙播】，其他 NAS 可使用 Docker 版。
> 2026.12.6 飞牛商店审核中，可加群获取内测版 fpk 文件手动安装

```yaml
services:
  mixplay:
    image: juneix/mixplay                  # Docker Hub
    # image: ghcr.io/juneix/mixplay        # GitHub源
    # image: docker.1ms.run/juneix/mixplay # 国内镜像加速
    container_name: mixplay
    network_mode: host
    restart: unless-stopped
    environment:
      WEB_PORT: 8820 #访问端口
    devices:
      - /dev/snd:/dev/snd #设备声卡
    volumes:
      - ./conf:/app/conf #配置文件
```

### 2、桌面端

a. 安装 uv 环境   
🍎 macOS / 🐧 Linux
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```
🪟 Windows
```bash
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```
b. 安装 mixplay
```bash
uv tool install --python 3.12 mixplay-hub
```

打开终端输入 `mixplay-desktop`，自动后台运行，系统托盘可快速打开控制台、查看日志或退出。

> ⚠️ **Linux 无头环境要求**：  
> Linux 无头服务器 / NAS / Docker 容器若需使用物理声卡输出，**必须先安装 ALSA 音频驱动**：`sudo apt install alsa-utils`，且 Docker 需映射 `/dev/snd:/dev/snd`。

---

## 🎈 版本区别

| 功能 | 普通用户 | 头号玩家 | 备注 |
| :--- | :---: | :---: | :--- |
| Audio Hub 音频中枢 | ☑️ | ✅ | 统一调度音频分发与多端延迟对齐 |
| 小米、DLNA 音箱 ➡️ AirPlay 1 | ☑️ | ✅ | 勾选的音箱启用独立 AirPlay 1 接收端 |
| 服务端音箱 ➡️ AirPlay 1 / 妙播 / DLNA | ☑️ | ✅ | 普通模式下的小米妙播固定输出至服务端声卡；受逆向协议限制，单机单 IP 仅能模拟 1 个妙播设备（⚠️暂不做 macvlan 多开） |
| 服务端、小米、DLNA 音箱 ➡️ AirPlay 2 | ❌ | ✅ | 启用 AirPlay 2 接收端，提升苹果设备连接与缓冲体验，支持原生多房间播放 |
| 全屋播放 / 串流节点（PWA、APK） | ❌ | ✅ | 支持通过 AirPlay / 小米妙播 / DLNA 统一带动多台音箱；全屋分组可实时加入或退出 n 台音箱 |
| AirPlay 1 发送端 | ❌ | ✅ | 通过 MiXPlay 统一调度 AirPlay 认证音箱  |

---

## 📊 协议对比

### 1. 系统级原生协议

| 对比维度 | MiXPlay | AirPlay 1 | AirPlay 2 | 小米妙播 | DLNA |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **系统级音频投射** | ✅ 苹果、小米 | ✅ 苹果 | ✅ 苹果 | ✅ 小米 | ❌ 部分 App |
| **多房间同步播放** | ✅ 支持 | ☑️ 仅限 iTunes | ✅ 支持 | ✅ 支持 | ❌ 不支持 |
| **音频通信链路** | ☑️ 同步串流 | ☑️ 同步串流 | ✅ 独立协同 | ✅ 独立协同 | ☑️ 分离遥控 |
| **小爱音箱** | ✅ 全系音箱* | ☑️ Sound 系列 | ☑️ Sound 系列 | ☑️ 部分音箱 | ☑️ 部分音箱 |
| **DLNA** | ✅ | ❌  | ❌  | ❌ | / |
| **安卓 / WIN** | ✅ | ❌     | ❌  | 🔒️小米电脑  | ✅ |
| **硬件改造门槛** | ✅ 无门槛 | ☑️ 苹果授权 | ☑️ 苹果授权 | 🔒小米独占 | ✅ 无门槛 |

> 🔊 **MiXPlay 支持音箱列表** ➡️ [点我跳转查看](./speaker.md)

### 2. 第三方音频方案

| 对比维度 | MiXPlay | Snapcast | Music Assistant | OwnTone |
| :---: | :---: | :---: | :---: | :---: |
| **核心定位** | 局域网音频中枢 | 多房间同步引擎 | 全生态音频中控 | 轻量多房间推流 |
| **音频输出** | ✅ 5 种 | ☑️ 自定义 | ✅ 20+ 种 | ✅ 7 种 |
| **AirPlay** | ✅ | ☑️ 需外挂 | ✅ | ✅ |
| **DLNA** | ✅ | ❌ | ✅ | ❌ |
| **小米妙播** | ✅ | ❌ | ❌ | ❌ |
| **自研同步协议** | ⏳ 规划中 | ✅ Snapcast | ✅ Sendspin | ❌ |
| **跨协议管控** | ✅ | ❌ | ✅ | ✅ |
| **音箱零改造** | ✅ | ☑️ 需客户端 | ✅ | ✅ |
| **媒体库管理** | ❌ | ❌ | ✅ 多平台聚合 | ☑️ 自建媒体库 |
| **同步精度** | 约 50~150ms | < 1ms | < 2ms | 约 5~50ms |

> 💡 追求亚毫秒专业同步推荐 **Snapcast**，需要完整音乐库与插件生态推荐 **Music Assistant**

---

## ❤️ 支持项目

- 打赏鼓励：支持我开发更多有趣应用
- 互动群聊：加入 💬 [QQ 群](https://qm.qq.com/q/ZzOD5Qbhce) 可在线催更
- 更多内容：访问 ➡️ [谢週五の藏经阁](https://5nav.eu.org)

<div align="center">
  <table>
    <tr>
      <td align="center">
        <img src="./img/wechat.webp" width="128" /><br/>
        <sub>微信</sub>
      </td>
      <td align="center">
        <img src="./img/alipay.webp" width="128" /><br/>
        <sub>支付宝</sub>
      </td>
    </tr>
  </table>
</div>

---

## 📢 上游鸣谢与合规说明

本项目的基础协议、桥接能力整合了以下优秀的开源组件：
- **小米云服务**：[miservice](https://pypi.org/project/miservice/) (MIT)
- **小米妙播（MiPlay）**：[FusionPlay-Android](https://github.com/rosienosiesie/FusionPlay-Android) (AGPL-3.0)
- **隔空播放（AirPlay）**：[shairplay-rust](https://github.com/metaneutrons/shairplay-rust) (LGPL-3.0)

> **💡 灵感与思路参考**：  
> 本项目在开发与设计过程中，还参考了以下社区项目的思路并进行了重构与自用优化，在此特别致谢：
> - [MiAir](https://github.com/KiriChen-Wind/MiAir) / [miair-next](https://github.com/deerwan/miair-next) / [XiaoMusic](https://github.com/hanxi/xiaomusic)

**📌 功能边界与授权说明**：
- **基础免费能力**：基于上述上游组件实现的基础功能**免费开放使用**。
- **自研定制模块**：本项目自研的 `Audio Hub 音频中枢`、`MiXPlay 全屋播放`、`串流节点延迟对齐` 等组合玩法属于定制扩展包，仅供**头号玩家预览体验**。
- **第三方开源许可全文**：详见项目中的 [THIRD-PARTY-NOTICES.md](./THIRD-PARTY-NOTICES.md) 与 [LICENSE](./LICENSE)。