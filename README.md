> # 🛑 本项目已停止更新
> # 🛑 THIS PROJECT IS DISCONTINUED
>
> **原因：已经有可用的移植发布——[kyokoxdev/mw2nx](https://github.com/kyokoxdev/mw2nx)。**
> **Reason: a working port has been released — [kyokoxdev/mw2nx](https://github.com/kyokoxdev/mw2nx).**
>
> cod6-nx 从 2026-10-26 做到 2026-11-05，共 332 轮实机测试，做到了能启动、能进关卡、小场景 35~60 fps，
> 但**贴图崩坏问题始终没有解决**，最终定位到 Switch 上的 NVK 图形驱动，而不是本项目的代码。
>
> 既然 [mw2nx](https://github.com/kyokoxdev/mw2nx) 已经发布了可用版本，**本项目不再继续开发**。
> 仓库里的源码、文档、314 轮实测记录**全部保留**，供后来者参考——尤其是[交接文档](docs/记录/08-交接与总结/交接文档-2026-11-05.md)
> 和[开发历程](docs/开发历程.md)里记录的那些死路，能帮别人少走弯路。
>
> **请改用 [kyokoxdev/mw2nx](https://github.com/kyokoxdev/mw2nx)。**
>
> cod6-nx ran from 2026-10-26 to 2026-11-05 over 332 on-console test rounds. It boots, loads levels
> and reaches 35-60 fps in small scenes, but **the texture corruption was never fixed**; the evidence
> finally pointed at the NVK graphics driver on the Switch, not at this project's code.
>
> Since a working port now exists, **development stops here**. The sources, documents and all 314
> recorded test rounds stay in the repository for reference. **Use [kyokoxdev/mw2nx](https://github.com/kyokoxdev/mw2nx) instead.**

---

<!-- HELP-WANTED -->
> # 🙌 欢迎广大开发者一起参与 · CONTRIBUTORS WELCOME
>
> **我卡住了，一个人做不下去了。** 贴图在运行中持续崩坏这个问题，我已经绕了很多很多轮还没绕出来
> ——**开源就是想让愿意一起弄的人进来。**
>
> 现在**最需要帮忙**的四件事（按想知道答案的程度排序）：
>
> 1. **贴图在运行中崩坏**（当前卡点）：已上传的贴图会在显存里被小段改写，越玩越糟。
>    已经用日志排除了 fetch 常量解码、图像对象别名、显存池块复用、原地重写、录制线程、
>    memexport、mip 链上传、非确定性渲染 —— 完整记录见
>    [CHANGELOG 2026-11-05-355](CHANGELOG.md)。
> 2. **光照体积（lightgrid）未移植**：目前只有角色附近是亮的。
> 3. **memexport 写入通路未完成**：枪焰 / 尘土显示成巨型方块。
> 4. **帧数与显存回收**：显存只增不减，长时间游玩后新贴图分配失败。
>
> 欢迎 **Issue**（附日志 + `cod6.toml` + 截图）、**Pull Request**、或者只是来讨论思路：
> [Issues](https://github.com/GreenieSparkles/COD6-NX/issues)　｜　[CONTRIBUTING.md](CONTRIBUTING.md)
>
> A problem I have not been able to solve for many rounds: **textures keep breaking down while
> the game runs.** That is why this is open source — if you want to dig in, please do.
> Issues with logs, pull requests and plain discussion are all welcome.
<!-- /HELP-WANTED -->

<!-- AI-TOOL -->
> # 🤖 本项目使用 AI 开发工具：**DeepSeek-V4.1-Flash**
>
> 代码、诊断记录与文档**由 AI 参与完成**（大量排查轮次、补丁与文档出自 AI）。
> AI 工具来源：[deepseek-ai](https://github.com/deepseek-ai)。
> AI 参与开发**不代表** AI 对可用性负责 —— 本项目依然是**半成品**，详见下方声明。
<!-- /AI-TOOL -->

<!-- AUTHOR-BANNER -->
> # ⛔ 严禁把开发版打包成“完整游戏”分发
> # ⛔ DO NOT PACKAGE THIS DEVELOPMENT BUILD AS A COMPLETE DISTRIBUTION
>
> **任何组织和个人，严禁将本开发版擅自打包成“完整文件 / 解压即玩”的形式分发。**
> **这并不是版权原因**（仓库本身不含任何游戏数据，见下方免责声明），
> **而是因为本开发版本严重不可玩**：贴图会随着游玩持续崩坏，帧数在剧情关卡会掉到个位数，
> 大量功能尚未完成。把它包装成“成品”交给别人，是不负责任的。
>
> **No organisation or individual may repackage this development build as a “complete,” “extract-and-play” distribution.** This is **not** about copyright — the repository contains no game data, see the disclaimer below. It is because **this build is severely unplayable**: textures keep breaking down as you play, the frame rate collapses to single digits in campaign missions, and large parts are unfinished. Presenting it as a finished product is irresponsible.
>
> 想要转发，请**只转发仓库链接**，并如实写明：半成品、有大量 bug、不保证能玩。
> If you want to share it, share **the repository link only**, and state plainly: work in progress, many bugs, no guarantee it is playable.
>
> ---
>
> ### 🛑 三条底线 / Three bottom lines
>
> 1. **把话说清楚。** 你附不附游戏数据我不管，但必须写明：**半成品、未经完整测试、有大量 bug**。
> 2. **必须写明：半成品、有大量 bug、不保证能玩、非商业。**
> 3. **必须保留作者署名（BILIBILI UID 122607497）与仓库链接。**
>
> 1. **Say it straight.** I do not care what you attach, but you must state: **work in progress, not fully tested, many bugs**.
> 2. **State it plainly:** work in progress, many bugs, no guarantee it is playable, non-commercial.
> 3. **Keep the author credit (BILIBILI UID 122607497) and the repository link.**
>
> ---
>
> # ⚠️ 半成品 · 严禁商用 · 严禁盗用
> # ⚠️ WORK IN PROGRESS · NO COMMERCIAL USE · DO NOT REUPLOAD AS YOUR OWN
>
> **作者 / Author：** BILIBILI（B站）**一个没有人看的UP主**　UID **122607497**
> ｜ GitHub **GreenieSparkles**
>
> - 🚧 **这是半成品 / This is a work in progress.** 大量已知与未知 bug，参数和实现随时会变，不保证能通关、能玩完。
>   Expect plenty of known and unknown bugs; parameters and implementation change without notice. No guarantee that it is playable to the end.
> - 💰 **严禁商业用途 / NO COMMERCIAL USE.** 不得售卖、不得用于付费内容、不得捆绑进任何收费产品或服务、不得用于引流变现。
>   May not be sold, paywalled, bundled into any paid product or service, or used for monetised traffic.
> - 🪪 **严禁盗用与冒名 / DO NOT REUPLOAD AS YOUR OWN.** 转载、搬运、二次打包必须保留本署名与声明，并注明来源仓库。
>   Any repost, mirror or repack must keep this attribution and notice, and must link back to the source repository.
>
> ---
>
> ## 📜 免责声明 / Disclaimer
>
> **中文**
>
> 1. 本项目**仅供学习与技术研究**，目的是研究 Xbox 360 程序的重编译与图形 API 的移植，不提供、不包含、不分发任何游戏数据。
> 2. 使用本项目需要你**自己合法拥有**《使命召唤：现代战争2》的正版游戏。请自行准备游戏文件。
> 3. **相关作品与权利归属（均与本项目无关）：**
>    - **原版 / Original**：*Call of Duty: Modern Warfare 2*（**2009**）——开发 **Infinity Ward**，发行 **Activision Publishing, Inc.**
>    - **战役重制版 / Campaign Remastered**：*Call of Duty: Modern Warfare 2 Campaign Remastered*（**2020**）——开发 **Beenox**，发行 **Activision Publishing, Inc.**
>    - **引擎技术**：IW Engine（源自 id Tech 3），游戏内含经 **id Software** 授权的 id Technology（id Technology © 1999-2009 id Software, Inc.）
>    - **在线服务**：**Demonware**（Activision 旗下）
>    - **视频编码**：**RAD Game Tools** 的 Bink Video（游戏数据中的 `.bik` 文件即 Bink）
>    - **原版平台 / Original platform**：**Xbox 360** —— **Microsoft Corporation** 的 game console
>    - **现权利归属 / Current ownership**：Activision Blizzard 自 **2023 年 10 月** 起为 **Microsoft Corporation** 旗下，上述开发与发行单位均为其子公司
>    - **本移植的目标平台**：**Nintendo Switch**（Nintendo 与本项目无关）
>
>    本项目与 Microsoft Corporation、Activision Blizzard、Activision Publishing, Inc.、Infinity Ward、Beenox、Demonware、id Software、Nintendo **均无关系**，未获其授权或认可；所有商标与版权归各自所有者。
> 4. 本项目**按现状提供，不附带任何担保**，包括但不限于可用性、稳定性、特定用途适用性。使用风险由使用者自行承担。
> 5. 因使用本项目导致的**任何直接或间接损失**（存档损坏、主机异常、账号问题、数据丢失等），作者**不承担责任**。
> 6. 本项目**可能随时停止更新**，作者没有义务修复任何问题、回复任何提问或提供任何支持。
> 7. 若权利人认为本项目侵犯其权益，请联系删除，本项目会立即配合处理。
>
> **English**
>
> 1. This project is **for study and technical research only** — it explores recompiling Xbox 360 code and porting a graphics API. It does not provide, contain or distribute any game data.
> 2. You must **legally own** a genuine copy of *Call of Duty: Modern Warfare 2*. Supply the game files yourself.
> 3. **Related titles and rights ownership (none of them affiliated with this project):**
>    - **Original:** *Call of Duty: Modern Warfare 2* (**2009**) — developed by **Infinity Ward**, published by **Activision Publishing, Inc.**
>    - **Campaign Remastered:** *Call of Duty: Modern Warfare 2 Campaign Remastered* (**2020**) — developed by **Beenox**, published by **Activision Publishing, Inc.**
>    - **Engine technology:** IW Engine (derived from id Tech 3); the game contains id Technology licensed from **id Software** (id Technology © 1999-2009 id Software, Inc.)
>    - **Online services:** **Demonware** (an Activision company)
>    - **Video codec:** **RAD Game Tools**' Bink Video (the `.bik` files in the game data are Bink)
>    - **Original platform:** **Xbox 360** — a game console of **Microsoft Corporation**
>    - **Current ownership:** since **October 2023**, Activision Blizzard has been part of **Microsoft Corporation**; all the developers and publishers listed above are its subsidiaries
>    - **Target platform of this port:** **Nintendo Switch** (Nintendo has no involvement in this project)
>
>    This project is **not affiliated with, authorised by, or endorsed by** Microsoft Corporation, Activision Blizzard, Activision Publishing, Inc., Infinity Ward, Beenox, Demonware, id Software or Nintendo. All trademarks and copyrights belong to their respective owners.
> 4. Provided **“as is”, without warranty of any kind**, express or implied, including but not limited to availability, stability or fitness for a particular purpose. You use it at your own risk.
> 5. The author **accepts no liability** for any direct or indirect damage arising from its use (corrupted saves, console anomalies, account issues, data loss, etc.).
> 6. Development **may stop at any time**. The author is under no obligation to fix anything, answer questions or provide support.
> 7. If a rights holder believes this project infringes their rights, please get in touch and it will be removed promptly.
>
> ---
>
> 仓库 / Repository：https://github.com/GreenieSparkles/COD6-NX
<!-- /AUTHOR-BANNER -->

<div align="center">

# cod6-nx

**《使命召唤：现代战争2》(COD6) 的 Nintendo Switch 移植**

Xbox 360 代码重编译为 ARM64 · 自研原生 Vulkan 渲染器 · 不含任何游戏数据

**🤖 使用 AI 开发工具：DeepSeek-V4.1-Flash**

[![状态](https://img.shields.io/badge/状态-WIP-yellow)]()
[![帧数](https://img.shields.io/badge/实机-20~60%20fps-blue)]()
[![平台](https://img.shields.io/badge/平台-Switch%20(NVK)-red)]()
[![授权](https://img.shields.io/badge/授权-GPL--3.0-green)](LICENSE)
[![AI](https://img.shields.io/badge/AI%20开发-DeepSeek--V4.1--Flash-8a2be2)]()

[简介](#简介) · [状态](#当前状态) · [安装](#安装) · [配置](#配置) · [诊断](#诊断) · [构建](#构建) · [已知问题](#已知问题) · [授权](#授权)

</div>

---

## 简介

把 Xbox 360 版 **Call of Duty: Modern Warfare 2** 带到 Switch 上运行。

不是模拟器套壳：游戏的 Xbox 360 可执行代码由 **ReXGlue**（[Xenia](https://xenia.jp/) 血统）
重编译为 ARM64；绘制由一套**自己写的原生 Vulkan 渲染器**完成——它直接读游戏的
PM4 命令环，自己管理纹理、管线和渲染目标，不经过模拟器的通用图形路径。

> [!IMPORTANT]
> **本仓库不含任何游戏数据。** 你需要自备正版游戏本体，并自行提取 `game_root/`。
> 仅供学习与技术研究。

---

## 当前状态

实机：Switch，NVK / Mesa 26.x；CPU 1785 MHz / GPU 768 MHz。

| 项目 | 状态 | 说明 |
|---|:---:|---|
| 启动 / 进入游戏 | ✅ | 初始化 9 个阶段全过，可进入关卡与选枪界面 |
| 帧数 | 🟡 | 默认画质 22~32 fps；`very_low` 预设实测 **35~60 fps** |
| 静态贴图 | 🟡 | DXT1 / DXT5 / DXN **上传本身正确**（逐块验证），但运行中已上传的贴图会**在显存里被小段改坏**，未解决 |
| 着色器缓存 | ✅ | SPIR-V 翻译落盘复用，二次启动读回 700+ 条目 / 98 MB |
| 顶点数据 | ✅ | 按绘制范围拷贝，约 **0.1 MB/帧**、哈希 0.7 ms |
| 法线 / 平表面 | ❌ | 部分平表面出现蓝紫噪纹，**未解决** |
| 动态阴影 | ❌ | 当前关闭（`sm_enable 0`） |
| 枪焰 / 尘土粒子 | ❌ | 显示为巨型方块（memexport 通路调试中） |
| 远距离光照 | ❌ | 仅角色附近明亮，光照体积（lightgrid）未移植 |
| 长时间游玩 | 🟡 | 显存持续增长，触顶后新贴图失真 |

图例：✅ 可用　🟡 部分可用　❌ 未完成

---

## 安装

### 包结构

```
sdmc:/switch/cod6-nx/
├── cod6.nro              主程序
├── cod6.toml             配置
├── game_root/            游戏数据（自备，不随包提供）
├── update/               标题更新设备（自动创建）
├── user/                 存档与设置（自动创建）
├── cache/                着色器与管线缓存（自动创建）
└── cap/                  诊断导出（可选）
```

> [!TIP]
> `update/`、`user/`、`cache/` 由程序自动创建。**不要手动删除它们**——
> 着色器缓存在目录缺失时会静默失败（日志表现为 `0 cached`）。

### 启动

把游戏数据放进 `game_root/`（即 `default.xex` 等文件所在目录），
在 hbmenu 里选择 `cod6.nro`。

---

## 配置

全部配置在 `cod6.toml`，与 NRO 同级。**改配置不需要重新编译。**

### 画质预设

`very_low`（实测帧数提升最明显的一组 dvar）：

```toml
cod6_dvar_set = "r_picmip 2; r_picmip_bump 2; r_picmip_spec 2; r_lodScaleRigid 6; r_lodScaleSkinned 6; r_lodBiasRigid 4000; r_lodBiasSkinned 4000; sm_enable 0; sm_sunShadowScale 0; sm_maxCascades 1; r_shadowMapSize 256; r_distortion 0; r_glow 0; r_glow_allowed 0; r_dof_enable 0; r_bloom 0; r_drawSun 0; r_specular 0; r_specularMap 0; r_fog 0; r_zfeather 0; r_detail 0; r_drawDecals 0; r_drawWater 0; r_texFilterMipMode 0; r_texFilterAnisoMin 1; r_texFilterAnisoMax 1; cg_brass 0; fx_marks 0; fx_marks_ents 0; fx_marks_smodels 0; ragdoll_enable 0; ragdoll_max_simulating 0; ai_corpseCount 0; r_cacheModelLighting 1; r_cacheSModelLighting 1"
```

| 组 | dvar | 效果 |
|---|---|---|
| 贴图锐度 | `r_picmip*` | 降纹理分辨率，省带宽 |
| 模型细节 | `r_lodScale*` / `r_lodBias*` | 远处模型降级 / 不显示 |
| 阴影 | `sm_enable` / `r_shadowMapSize` | 关闭阴影 |
| 屏幕特效 | `r_glow` / `r_bloom` / `r_dof_enable` / `r_distortion` | 全关 |
| 非必要绘制 | `r_drawDecals` / `r_drawWater` / `fx_marks*` / `ragdoll_*` | 减少绘制次数 |

### 渲染器与关键项

| 键 | 默认 | 说明 |
|---|---|---|
| `cod6_renderizador` | `"nativo2"` | 原生 Vulkan 渲染器。`"xenos"` 走 SDK 通用路径——**正确但极慢**（实测 6 fps → 0.1 fps），仅作对照 |
| `cod6_native_texture_pool` | `true` | 纹理显存池：32 MB 块，预热 384 MB，上限 800 MB |
| `cod6_native_texture_budget_mb` | `768` | 纹理预算 |
| `cod6_native_texture_evict_frames` | `100000000` | 淘汰阈值（帧）。极大值 = 关闭回收；长期游玩建议 `600`（约 20 秒） |
| `cod6_native_ranged_vertices` | `true` | 按绘制范围拷顶点（约 0.1 MB/帧）；`false` 为整块拷贝，正确但慢 |
| `cod6_native_memexport_copy` | `false` | CPU 补做 memexport 写入（拷贝前先比对，未变则不写） |
| `cod6_native_full_texture_hash` | `false` | 每帧全量哈希纹理，诊断用，开销大 |
| `cod6_native_max_anisotropy` | `1` | 各向异性过滤，1 = 关闭 |
| `cod6_native_gpu_backend` | `"any"` | GPU 后端；PC 上需设 `"vulkan"`，否则会选 D3D12 |

---

## 诊断

渲染问题难定位，工程里保留了一套可开关的诊断手段，全部通过 `cod6.toml` 打开。

### 抓帧与贴图导出

```toml
cod6_debug_capture_dir   = "sdmc:/switch/cod6-nx/cap"
cod6_debug_capture_every = 300    # 每 300 帧一个抓取点
cod6_debug_capture_max   = 2      # 抓 2 张画面
cod6_debug_tex_album     = 128    # 每帧最多导出 128 张被绑定的贴图
cod6_debug_album_frames  = 2      # 抓 2 个抓取点
cod6_debug_album_skip    = 4      # 跳过前 4 个点
cod6_debug_draw_table    = 2      # 记录这两帧的每个绘制与绑定的贴图地址
```

产物：

```
cap/frame_000300.rgbx          画面：8 字节头 + R8G8B8X8
cap/tex_f000300_0B434000.img   贴图：16 字节头 = 宽, 高, VkFormat, 每像素/块字节数
```

`[dtab]` 行把「哪个绘制 → 绑定哪些 guest 地址 / 什么尺寸」写进日志，
与导出的贴图文件名一一对应，用来定位「这个面为什么花」。

### 日志标记

| 标记 | 含义 |
|---|---|
| `[native] renderer: N drawn, M skipped …` | 每 10 秒绘制统计 |
| `[native] skipped by reason: …` | 被跳过的绘制及原因编号 |
| `[texmon] subidas=… hash: X cambio, Y igual` | 纹理上传次数与内容变化次数 |
| `[writes] …` | 写入戳（4 KB 页）命中 / 失配统计 |
| `[evict] frame N: … expulsadas` | 纹理淘汰情况 |
| `[dtab] …` | 绘制表（需开启） |
| `[native] SPIR-V cache: N translations …` | 着色器缓存加载情况 |

### 报问题请附

1. `logs/rex/rex_stderr.log` 与 `logs/rex/rex_perfil.log`
2. 使用的 `cod6.toml`
3. 出问题位置的截图（含 HUD 更好定位）
4. 版本行：`[cod6] VERSION 2026-…`

---

## 构建

Linux（推荐 WSL2 Ubuntu）+ devkitPro 的 devkitA64：

```bash
# 依赖：devkitPro (devkitA64 + switch-tools)、cmake、ninja
cd cod6-ng
ninja -C out/nx cod6          # 产物：out/nx/cod6.nro
```

版本号只有一处，NACP 版本由它派生：

```
sdk/src/core/exception_handler_switch.cpp  →  COD6_VERSION
```

### 目录

```
src/            应用层：启动、配置、渲染器选择
src/native/     原生渲染器（PM4 环、绘制、纹理、管线）
sdk/            ReXGlue SDK（Xenia 派生的运行时、重编译器、内核）
generated/      由 XEX 重编译生成的 PPC 代码（不入库）
```

开发与调试细节见 [docs/BUILD.md](docs/BUILD.md)。

---

## 已知问题

1. **贴图在运行中持续崩坏** — 选枪台显示成武器零件图集、墙面出现绿条纹、
   手里的枪材质变黑，而且**越玩越糟**。已经用日志排除：fetch 常量解码、
   图像对象别名、显存池块复用、原地重写、录制线程、memexport、mip 链上传、
   非确定性渲染。剩下的判据是"guest 侧本来就没有数据"还是"上传拷贝没落地"，
   见 CHANGELOG 2026-11-05-355 一节。
2. **枪焰 / 尘土显示为巨型方块** — memexport 写入通路未完成。
3. **仅角色附近被照亮** — 光照体积（lightgrid）打包未移植。
4. **长时间游玩后新贴图失真** — 显存只增不减，触顶后新纹理分配失败。
5. **动态阴影** — 目前关闭。

排查过程与结论见 [CHANGELOG.md](CHANGELOG.md)。

---

## 授权

本项目以 **GPL-3.0** 分发（源码树中已含 `GPL-3.0-or-later` 文件）。见 [LICENSE](LICENSE)。

`ReXGlue` / `Xenia` 派生部分为 **BSD-3-Clause**，声明见 `sdk/LICENSE`，必须保留。
第三方库的授权见 [NOTICE](NOTICE)。

**不包含任何游戏数据**；游戏本体、`.ff`、`.bik` 等资源的版权属于其权利人。

## 致谢

- [Xenia](https://xenia.jp/) — Xbox 360 模拟器，ReXGlue 的前身
- ReXGlue — Xbox 360 代码重编译框架
- devkitPro / devkitA64 — Switch 自制程序工具链
- NVK / Mesa — Switch 上的 Vulkan 驱动
- [deepseek-ai](https://github.com/deepseek-ai) — AI 辅助开发工具（DeepSeek-V4.1-Flash）
---

## 开发历程

这个移植做过 **314 次实机测试**，每一次的时间、版本、日志都在这里：

- [开发历程（全部 314 次实机测试）](docs/开发历程.md) — 按日期分组，标北京时间，含里程碑与专题索引
- [PC 软解环境 · 已知陷阱](docs/PC软解-已知陷阱.md) — 多开进程伪装成渲染 bug、呈现模式、backing store、键盘注入格式等
- [构建与调试](docs/BUILD.md)
- [项目记录（63 份原始笔记）](docs/记录/README.md) — 开发日记、每轮排查记录、里程碑、避雷清单，原样收录
