# 化繁为简 · 信手拈来——金泰 AI 影视艺术全栈智算平台能力全景方案（2026-12-11 实时校准版）
**面向河北传媒学院（河传）师生创作与产教融合的「A/B 双机智算集群 × 金泰 1–3 号模型 × 955 项双轨 Skills × 414.6 万+ 考证与镜头词库 × 54 组严选工作流 × `hcfilm.top` 教学平台」全景白皮书**

> 线上动态展映台：`https://aikingtai-ctrl.github.io/jintai-hbcm-ai-platform/`（手机版：`/m.html`）
> 河传影视艺术学院正式教学流水线平台：`https://www.hcfilm.top/`（TLS 1.3 + PWA · 7 本科 + 5 MFA + 2 院管）

---

## 一、 核心定位：从「盲盒抽卡工具」跃迁为「懂电影语言的智能制片厂」

在传统 AI 创作中，创作者往往困于「提示词玄学、跨镜头人物变脸、三维空间穿模、打斗动作绵软、多软件割裂」的**抽卡焦虑**。

**金泰 AI 影视艺术全栈智算平台**专为专业影视艺术创作与高校产教实战而生。它不仅汇聚了顶尖合规多模态大模型，更依托**金泰自有本地高性能 GPU 算力集群（`8×H100 + 4×RTX 5090` 专卡化编排 + `206 架 / 5,520 kW` 自建智算机房三级数字资产底座）**，通过 **金泰 1–3 号模型（`JTα` / `JTβ` / `JTΔ`）分级路由**、**`955` 项双轨三层专业 Skills（十大领域 344 路零记忆中文路由）**、**突破 `414.6 万+` 的每日扩库考证与影史镜头资产库**，以及 **A 机 ComfyUI 0.45.0 常驻 `394` 套工作流（`54` 组严选工作流族）**，将复杂的底层算力调度与参数工程彻底隐形化。

---

## 二、 算力与模型底座：本地智算集群 ×「金泰 1–3 号模型」全模态矩阵

| 核心层级 | 底座模块与模型配置 | 影视工业专精定位与 2026-12-11 实测指标 |
| :--- | :--- | :--- |
| **1. 智算服务器与安全底座** | **A 机主力集群（`8×H100 80GB` · ComfyUI `0.45.0`）**<br>**B 机专卡化集群（`4×RTX 5090`）**<br>**`206 架 / 5,520 kW` 三级存储 + `:4300` 防火墙** | • **A 机 `8188–8195` 八卡并发**：BF16 算力 `3.80 PFLOPS`、HBM3 带宽 `14.45 TB/s`，`5,734` 个零冗余节点与 **`394` 套常驻工作流**（`54` 组严选族 / `149` UI `.json` + `117` API），8 卡 LPT 工作窃取并发；<br>• **B 机专卡化编排**：`Qwen4-35B-A3B-NVFP4`（128K 上下文 + 4 图 1024px 高清 VLM + 4 并发 `597.28 tok/s`）+ Blender 5.x 双卡 OptiX + Topaz Video TensorRT 解锁 `18` 套旗舰预设；<br>• **`:4300` 内容安全防火墙 v3.0**：接入 B 机 `Qwen4-35B` VLM 后图像审查由 `26.78s` 骤降至 **`5.89s`（提速 4.5×）** + 国标 `GB 45438-2025` 双重水印；<br>• **透明计价**：`1 金泰 TOKEN = 1 分钱（¥0.01）` 统一调度与双钱包透明计费。 |
| **2. 语言与认知中枢<br>（金泰 1–3 号模型）** | **金泰 1 号（`JTα` · Astra / Sol）**<br>**金泰 2 号（`JTβ` · Argon / Carbon）**<br>**金泰 3 号（`JTΔ` · Opus 5.5）** | • **金泰 1 号（`JTα` 工业控制中枢）**：直接控制 Blender、达芬奇、Tripo 3D、VFX 节点与复杂跨软件参数编译；<br>• **金泰 2 号（`JTβ` 编剧与主控总导演）**：统筹剧本结构、整片多模态拉片与 7 人制双盲对抗审计；<br>• **金泰 3 号（`JTΔ` 文学精修与代码视觉引擎）**：负责潜台词打磨、去 AI 味台词精修（`stop-slop` / `unslop` CJK）及 `Three.js r186` / `HyperFrames` / `Remotion` 60fps 三维视效大片生成。 |
| **3. 电影级图像生成矩阵** | **云端：`Image 2.5` + `NanoBanana Pro`**<br>**本地：`H3-Image 33.1B` + `Qwen 2.1` + `Edit 2511` + `OpenMOSS 13B` + `Flux-2-Klein` + `SeedVR 2.5 TTP`** | • **`MiniMax-H3-Image`（33.1B 6步 PDD · 4MP–16MP 4K+）**：支持 `<Picture 1>..<Picture 16>` 16 图参考与本地 `7,000+` CC0 库 5/13 视图控骨定妆；<br>• **本地 `Qwen-Image-2.1`（RGBA / 40 步） & `Edit-2511`**：28s 直出 2K RGBA 透明道具，89s 直出中文匾额/古籍零乱码剧照；<br>• **`Flux-2-Klein` & `SeedVR 2.5 TTP`**：15.8s 精修真实织物毛孔细节，单块切片无损超分 4K/8K 电影静帧。 |
| **4. 电影级视频生成矩阵** | **本地：`Open-H3 2K IC` + `SelfLift-HD` + `Veda v0.3.1` + `H3-Continuum` + `Viggle Remake` + `FeiHou Easy H3 v17` + `LTX-2.3 IC-Clean`**<br>**云端画布：`Seedance 2.5`（`https://172.16.0.114:3000`）** | • **`Open-H3 2K IC` (`2560×1440`) & `Veda v0.3.1`**：3 步原生 2K 重生成 + Triton INT8 稀疏注意力（10s 镜采样 **`2.39×` 提速** / 跳过 `86.8%` 注意力）；<br>• **`H3-Continuum v3.10.2` & `DenoMix v3`**：潜空间无缝无限续接长视频（Chunk2 复用提速 `1.90×`）；<br>• **无痕换角、救脸与去水印**：`Viggle Remake`（`swap`/`edit` + `RemakePrefix 17`）+ `FeiHou Easy H3 v17` + `H3FaceTrackCrop/MVEx/VOSR 2.0` 两阶段小脸修复（锐度 `2.53×`，原生净肤零可见蒙版）+ `:3910 FaceFusion 3.9.2`（80 份 ONNX）+ `LTX-2.3 IC-Clean` 免遮罩净除硬字幕与平台水印。 |

---

## 三、 终结「抽卡烦恼」：ASTRA 跨软件工业控制链（部分核心模块专利申请中）

金泰以 **ASTRA 工业控制中枢** 将“随机抽卡”升级为“确定性影视工业管线”：

1. **ASTRA × 空间锚点三维预演 & 手机无线联动系统（🔒 专利申请中）**
   - 🔒 涉及「手机无线联动体感运镜与动作捕捉」、「空间锚点三维预演」及「多机位实时导播与轴线保护」未公开技术方案，为保护专利新颖性，此处仅展示模块标题，具体技术参数与算法细节暂予隐藏（**国家发明专利申请中 · Patent Pending**）。
2. **ASTRA × Tripo 3D / 混元 3D 三维数字资产即刻构建**
   - 概念美术设定图一键转化为带 PBR 材质贴图的标准 3D 模型（GLB/FBX），解决复杂古建与器物跨镜头透视变形问题。
3. **ASTRA × DaVinci Resolve 达芬奇 AI 调色与 VFX 特效合成**
   - 自然语言影调指令直接映射为 ACES 色彩空间校色、二级肤色隔离与胶片颗粒节点；联动 `Genjutsu` 四大幻术、`BlackBG` 黑底特效包与 `MiniMax-Remover` / `LTX-2.3` 实现确定性合成与净除。

---

## 四、 传统「编、导、摄、录、美、武」全专业与三大工作组（955 项 Skills）

1. **双轨三层 Skills 架构 V2.0（`ensure_skills_global.py --check` 核验 `955` 项有效 / `0` 待处理问题）**
   - `L1` 常驻主力 `41/45`、平台纯影视白名单 `31/35 (+59 隐藏路由)`、`L2` 路由子库 `347`、`L3` 冷库 `567`；
   - **`6+4` 十大领域零记忆中文大白话自动路由（`route_any_skill.py` `344/344 PASS`）** + 公网总典 `https://aikingtai-ctrl.github.io/jintai-skills-handbook/`。
2. **核心专业赋能与 AI 工作组**：
   - **编剧与表演**：`JT Screenwriter Agent`（32 部佳片机制 + 56 导演 × 6 款胶片 + 13 层门禁）+ `h3-micro-expression-control`（`<d>` 隔离微表情）+ 去 AI 腔 CJK 套件；
   - **导演与摄美**：56 位中外名导库 + `analog-film-6stocks` + `Story2Board`（250 名片 / 58,610 母镜）+ 128 部奥斯卡摄影 + 10 项 HEC 实验 + 六轴物理摄影变量 + 2027 四大反 AI 审美；
   - **武指与动效**：`douyin-combat-skill-system`（42/42 PASS）+ 四问因果链 + 资产打底链；`jintai-motion-3d-router`（`Three.js r186` 13 件套 / `GLSL` / `HyperFrames`）+ `OpenMontage` 12 条制片线；
   - **三大隔离工作组**：7 人对抗审计剧组 + `1+5` 分夹隔离工作组 + 做动画做视频 5 步工作组。
3. **全栈音频集群**：A 机 `:3900 VoiceStudio` + `:8808 VoxCPM` + `:7868 Breeze-TTS-2` + `MelBandRoFormer + Seed-VC` 歌声换声 + `HDemucs` 拟音剥离 + `LatentSync 1.6` 椭圆锁相 + `MiniMax Music 3` / `ACE-Step 1.5` 整轨配乐（`-14.0 LUFS`）。

---

## 五、 `414.6 万+` 每日扩库双图库 × 十大在线互证平台矩阵

| 平台模块 | 2026-12-11 实时规模 | 公网直达入口 |
| :--- | :--- | :--- |
| **河传影视艺术学院教学平台** | `7` 本科 + `5` MFA + `2` 院管 · `6,000+` 学生 · `90` 部获奖短片（`25` 部可播） | `https://www.hcfilm.top/` |
| **四大视听资源库国内总门户** | 统一门禁一次验证四站通用（`:18890` 本机网关毫秒直连） | `https://aikingtai-ctrl.github.io/jintai-domestic-portal/?jt_ok=6e95ff3e` |
| **《影视参考图集》** | **`68,000` 部 · `3,691,485` 镜（369.1万镜）· 140 体系 + 400 流派** | `https://aikingtai-ctrl.github.io/jintai-history-image-library/film.html?jt_ok=6e95ff3e` |
| **《中国历史文化图库》** | **`116,000` 条目 · `454,420` 提示词（45.4万词） · `48,000` 名人 · 全网 `197,000` 条 · 1,134 分片** | `https://aikingtai-ctrl.github.io/jintai-history-image-library/index.html?jt_ok=6e95ff3e` |
| **《声仓（Shengcang）》** | **`72,619` 条影视声音素材 · `12` 大声效分类** | `https://aikingtai-ctrl.github.io/shengcang-sound-library/?jt_ok=6e95ff3e#sound-library` |
| **《纪录片库》&《中华文明影像库》** | **`20,533` 部已发布纪录片（`40,191` 总目）+ `76,325` 条文物（`24,310` 图 · `12` 断代专卷）** | `https://aikingtai-ctrl.github.io/jintai-domestic-portal/?jt_ok=6e95ff3e` |
| **Story2Board AI 分镜台** | `250` 部影史名片蒸馏 · `58,610` 精标母镜 · 自动拆镜场记单 | `https://aikingtai-ctrl.github.io/jintai-story2board/` |
| **JT Screenwriter Agent 编剧台** | `32` 部世界佳片机制 · `56` 导演 × `6` 胶片 · 实渲小样 | `https://aikingtai-ctrl.github.io/jt-screenwriter-agent/` |
| **A 机 54 组严选工作流检索台** | `54` 组核心工作流 · `149` UI `.json` + `117` API（`查工作流.py` 1秒反查） | `https://aikingtai-ctrl.github.io/jintai-workflow-hub/?jt_ok=6e95ff3e` |
| **955 项 Skills 总典 & NEXUS & 秒搜** | 955 Skills 总典 / NEXUS 3D 实时算力大屏 v6 / 全局 4.5ms 双轨秒搜 | `jintai-skills-handbook` / `jintai-compute-nexus` / `jintai-global-cockpit` |

---

## 六、 后台实时守护与全生命周期闭环

- **全栈 MCP + 30+ CLI**：`comfyui-mcp`（5,734 节点 / 394 工作流）+ `jintai-b-media`（15 工具）+ `Cua-Driver`（63 桌面控制工具）+ `Craft-Anything` + `viggle-remake-mcp` + A 机 8 卡 LPT 动态工作窃取与短探针优先策略。
- **四时段自动化巡检**：`00/08/16` A 机 8×H100 硬件巡检 + `01:00` 三重查修守护 + `20:00` RunningHub 防毒优选 + `21:00/23:00/24:00` 百万双图库扩库。
- **S1/S2/S3 三级资产金库**：审核经过 `:4300`（`5.89s` Qwen4-35B VLM + GB 45438-2025 双签）与 `06/07` 读写隔离双盲审计（`≥9.0 PASS`）后，自动沉淀入 `206 架 / 5,520 kW` 存储底座并实时同步 `:18899` 与云端全局秒搜驾驶舱。
