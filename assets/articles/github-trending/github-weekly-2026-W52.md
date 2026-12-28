# GitHub 周榜 · 2026-W52 · 单日 669 个「安装页」刷出 29 万星，Blood 语言四席进榜

## 核心信号

- **单日刷星产线空降**：2026-12-22 22:16 至 23:48（UTC）92 分钟内，[GitHub](https://github.com) 上批量生成 **668 个仓库**，共用同一套 README 模板与同一个下载后端。星数全部落在 **428–445** 区间（中位数 436），fork 几乎全为 0，合计 **291,287 星**。同模板检索在 2026-12-21..2026-12-27 窗口内共 **1,353 个仓**，往前翻到 2026-12-20 之前为 **0 个** —— 这是一条在本期窗口内才开张的新产线，不是历史遗留。
- **榜内三席同属这条产线**：本榜第 28、29、30 名 [putramartins6/opencode-ai](https://github.com/putramartins6/opencode-ai)、[krishnaghosh502/refact-ai](https://github.com/krishnaghosh502/refact-ai)、[GreenCoreFast/gpt-researcher](https://github.com/GreenCoreFast/gpt-researcher) 星数分别 443、441、441，与产线星数带完全重合。它们宣称是真实的开源项目，但仓库里没有源码，只有一个指向第三方域名的「安装页」。
- **产线主业是冒名商业软件**：1,000 个抽样仓里有 **265 个**冒用真实商业音频品牌（u-he、FabFilter、Arturia、Soundtoys、Waves、Softube、iZotope、Valhalla、Eventide），例如 [Loopabe/fabfilter-pro-mb](https://github.com/Loopabe/fabfilter-pro-mb)、[mun0zsean/u-he-presswerk](https://github.com/mun0zsean/u-he-presswerk)。同时有 257 个仓名/描述带 AI 关键词，是本榜 `in:readme` 口径的主要供给方之一。
- **Blood 语言一周占四席**：[anomalyco/bloodshot](https://github.com/anomalyco/bloodshot)（代码优先电影工作室）、[context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser)（单文件浏览器）、[danielwh2/dormer](https://github.com/danielwh2/dormer)（macOS 渲染引擎）、以及 [21ar/open-ui](https://github.com/21ar/open-ui)（UI 交互库）都围绕 Blood 生态。Blood 本体 [anomalyco/blood](https://github.com/anomalyco/blood) 已 16,537 星，周内生态项目同时冒头。
- **研究者与工程兵的正面交锋**：[Symbolia-Assurance/hybrid-cls-v2](https://github.com/Symbolia-Assurance/hybrid-cls-v2) 本期最热的一篇讨论，是一位外部审稿人直接说「这看起来更像营销而不是严肃研究」，作者随后重写引擎、换成朴素命名并附上原始实验记录。这是本期最有价值的学术诚信样本。

## 重点深挖

### 1. [fursonek/smooth](https://github.com/fursonek/smooth) ⭐8,732

- **一句话**：用 Rust 写的 Windows 11 外壳，把任务栏、开始菜单、Alt+Tab、快捷设置合并成一条玻璃质感的浮动栏，中间那颗「药丸」按需长成任意功能面板。
- **仓库元数据**：Rust / GPL-3.0 / 5,076 KB，2026-12-24 创建，2026-12-26 有推送，**919 fork**、**1,007 个 open issue**、39 subscribers，零 topics。创建第三天就攒到 8,732 星，fork/star 比 10.5% —— 这是本期少数带真实社区结构的项目。
- **README 全文提炼的 5 条核心价值**：
  1. **一条栏替四个系统入口**。栏上每个「岛」对应一件事：应用、日期天气、内存、CPU、磁盘、网络、AI 套餐额度、GitHub 动态、屏幕使用时间、壁纸。岛可拖拽排序，图标在指针下放大，窗口带实时预览可直接拖到目标位置。
  2. **AI 套餐额度是一个环**。README 明确写了「all your accounts 的 AI plan limits」——每个账户一个环，用掉多少空多少。配套还有 GitHub 活动、屏幕时间这类「消耗型资源」的可见化思路，这是它区别于其他任务栏替代品的核心。
  3. **药丸 = 上下文聚合点**。点开变成主面板：播放器（可拖进度）、计时器、专注模式、剪贴板 stash（拖出去直接进任意程序）、待办、通知、日历。往药丸里丢一张截图会停留几秒，可以直接拖进聊天窗口或文件夹。
  4. **它答应用摸**。按下时图标让位、打开时跳动，按钮从点击点亮起，岛升起迎向指针；另有一套无回弹的冷静风格和三档速度。
  5. **状态自曝是 0.6 early**，并提供 `smooth --try` 与原任务栏并行启动、不改任何东西的试用模式；崩溃后有守护进程自动拉起，兜底还有 `smooth --restore`。
- **issue 原文与实战反馈**：
  - [#1235](https://github.com/fursonek/smooth/issues/1235)「Is there a way to disable the pill? I dont want it showing my name 全天候 24 小时」—— 用户 [hastdupaper](https://github.com/hastdupaper) 直接指出药丸常驻显示用户自己名字的隐私顾虑。这类反馈说明产品已经进入「长期开着」的日常使用阶段，用户关心的是默认可见性而不是能不能用。
  - [#1234](https://github.com/fursonek/smooth/issues/1234)「为什么总是在请求麦克风权限，多次被我的卡巴斯基拦下」—— 用户 [yuangenping](https://github.com/yuangenping) 被杀毒软件反复拦截。这是国产环境下非常典型的落地摩擦：常驻音频采集能力 + 安全软件误报。
  - [#1233](https://github.com/fursonek/smooth/issues/1233)「I can't scroll in the touchscreen of the laptop」—— 用户 [benaissazaki0-dotcom](https://github.com/benaissazaki0-dotcom) 反馈触屏笔记本上窗口菜单内无法滚动，附带复现描述。
  - [#1232](https://github.com/fursonek/smooth/issues/1232) 是需求型 issue 的标准范式：用户 [izymaker](https://github.com/izymaker) 希望在开始菜单搜索框旁加键盘布局指示（УКР/ENG），并明确说明切换语言后应实时更新。
  - PR 侧 [#1231](https://github.com/fursonek/smooth/pull/1231)「Show unread Codex results and open agent chats from the AI limits island」、[#1228](https://github.com/fursonek/smooth/pull/1228)「Ask Claude Code for its limits」—— 项目正在把「AI 套餐额度岛」从静态数字升级成真的 agent 会话入口。这解释了它为什么能以一个非 AI 产品杀进 AI 主题榜。
- **横向对比**：与 [Flow-Launcher/Flow.Launcher](https://github.com/Flow-Launcher/Flow.Launcher) 的差别是 Flow 走经典启动器路线，Smooth 走的是「系统外壳接管」；与 [microwin10/About-Windows-11](https://github.com/microwin10/About-Windows-11) 这类美��工具相比，Smooth 是原生程序、能拿到窗口实时预览和媒体会话信息。这个定位目前没有直接的同类替代品。
- **信号判断**：**实战**（1,007 个 open issue 意味着真实装机量在涨）· **增长**（三天 8.7k 星、fork/star 10.5%）· **风险**：常驻悬浮窗 + 音频采集 + 全键盘/触摸交互，权限与误报是落地前必须验证的点。
- **适用场景**：**适合**：Windows 11 重度用户，想把任务栏换成带资源可视化的一体化外壳，且愿意接受 0.6 版本的不成熟 · **不适合**：Windows 10 用户、对外设与隐私敏感的企业终端，或者不接受常驻悬浮窗的场合。

### 2. [yetone/alma](https://github.com/yetone/alma) ⭐6,888

- **一句话**：跨平台的 AI agent harness —— 把散落在 Claude Code、Codex、pi 上的所有 agent 收进一个聊天界面，告诉你哪一个正在等你，并允许你从手机回复。
- **仓库元数据**：Go / MIT / 406,189 KB（约 400 MB，仓库体量极大），2026-12-24 创建，**1,066 fork**、**563 个 open issue**，主页 https://alma.now ，同时提供 macOS / Windows / Linux 安装包、Android APK 与 iPhone TestFlight beta。
- **README 全文提炼的 5 条核心价值**：
  1. **多 agent 统一收件箱**。所有 Claude Code、Codex、pi agent 都以对话形式呈现，明确显示「哪个需要你」，支持从桌面或手机作答。
  2. **自带完整 agent 能力**：自带各主流模型 provider 的 agent、skills、MCP、内置浏览器和本地记忆 —— 不只是别人的 GUI 壳。
  3. **六端一体的工程结构**：`desktop-native/`（Go + Mygo 桌面端）、`electron/`（Node 后端 alma-server）、`server-go/`（Go 移植版）、`ios-native/`（Swift 6 + SwiftUI）、`android-native/`（Kotlin + Compose）、`relay-server/`（端到端加密转发，把手机和桌面连起来）。Go server 持有端口，未移植部分由 Node 子进程兜底。
  4. **有事故复盘目录**：`postmortem/` 存放事故记录，README 明确要求「改某个区域之前先读相关的那几篇」。这是成熟工程团队的标志，比「star 数好看」更能说明问题。
  5. **赞助位表格写死在 README 里**，六格按上线顺序排列，新赞助商占第一个空位 —— 一个用 README 做商业化的直白做法。
- **issue 原文与实战反馈**：[#775](https://github.com/yetone/alma/issues/775) 是本期质量最高的一篇 bug 报告，用户 [changAngod](https://github.com/changAngod) 在 Alma 0.4.3152 + Windows + DeepSeek V4.1 环境下定位出一个静默失败：房间线程的 `reasoning_effort` 已被改成 `xhigh`，但每个 bot 实际回合跑在各自的 lane 线程上，而 **5 条 lane 线程创建时固定为 `medium` 且不跟随房间设置变化**；DeepSeek V4.1 不接受 `medium`，于是每次 bot 回合立即失败，**界面上没有任何报错提示**，当天 native.log 里反复出现 70 次。用户还给出了逐个调用 API 临时同步 lane 线程的规避方案。这是典型的「多 agent 架构里状态继承没做对」的问题，排查过程完整到可以复现。
  另有 [#773](https://github.com/yetone/alma/issues/773)（用户 [luxxon1223](https://github.com/luxxon1223) 报告 iOS 1.69 选词页面只有「引用」没有「拷贝」）和 PR [#774](https://github.com/yetone/alma/pull/774)（Claude Code 提问时显示问题卡片）。
- **横向对比**：与 [anthropics/claude-code](https://github.com/anthropics/claude-code) 的差别是 Alma 管的是**多个异构 agent 的统一收件箱**（Claude Code + Codex + pi），而不是单厂商会话；与 [sst/opencode](https://github.com/sst/opencode) 这类终端 agent 相比，Alma 提供的是跨端图形化 + 手机回复 + 加密 relay。
- **信号判断**：**实战**（563 个 open issue、跨 6 端发布、作者 yetone 在中文开发者圈有长期产出）· **增长**（创建 4 天 6.9k 星）· **风险**：400 MB 仓库体量说明工程复杂度和维护成本都不低；同时仓库有赞助商席位和 `modelflare.dev` 引流链接，商业化色彩明显。
- **适用场景**：**适合**：同时跑 Claude Code / Codex / pi 多条 agent 流水线、需要手机侧介入审批的开发者 · **不适合**：只想安静用单个终端 agent 的人，或者对第三方 relay 中转隐私敏感的团队。

### 3. [21ar/open-ui](https://github.com/21ar/open-ui) ⭐5,474

- **一句话**：把 500+ 个真实 App 的 2,400+ 个 UI 交互录成「样本库」，每个交互配一份 DESIGN.md 说明触发条件、锚定元素和过渡收尾方式，供设计师和 AI agent 直接复用。
- **仓库元数据**：Python / 5,250,030 KB（约 **5.2 GB**，本期体量最大的仓库）/ **551 fork** / 2026-12-21 创建，主页 https://openui.lol/ 。README 本身 90,849 字符，内嵌上千张应用截图链接。
- **README 全文提炼的 5 条核心价值**：
  1. **录屏 → 设计文档的流水线**。不是截图集合，而是「watch how real interfaces respond to a tap, swipe, or drag, then use the accompanying DESIGN.md guide to adapt the pattern」。每个交互有独立参考码，可直接定位到 `guides/references/<code>/DESIGN.md`。
  2. **给 agent 的现成提示词**。README 直接给出一段可粘贴的 agent 指令：读 AI.md、用 guides/index.json 找两个相关例子、研究录像与 DESIGN.md、识别触发/锚定/收尾、适配现有组件与设计 token、测试触摸与键盘与 reduced-motion、报告改了什么并链接所用样例。这是把「设计规范」变成 agent 可执行任务书。
  3. **按应用 / 标签 / 动效多轴索引**：`APPS.md`（A–Z 目录）、`browse/tags.md`（交互标签）、`browse/motion.md`（动效）、`browse/appsites.md`（对应官网）、`library/index/inventory.csv`（全量清单）、`library/index/reference-codes.csv`（参考码表）。
  4. **具体到可迁移的细节**：例如 Bevel 的性格选择器，每次滑动会改头像与描述文字，`guides/references/1641945550/DESIGN.md` 讲清了这个模式，其他同类轮播可从 `browse/tag-carousel-f1f842e1.md` 对照。
  5. **开放 index 与 CSV 供程序消费**，`guides/index.json` 是机器可读入口。
- **issue 与信号**：issue 极少（[#4](https://github.com/21ar/open-ui/issues/4) 只有一条俄语「Надо」，即「太需要了」），但 PR 侧很活跃 —— [#2](https://github.com/21ar/open-ui/pull/2)「feat(cli): Open UI CLI + MCP server for AI harnesses」直接把库接成 MCP server 给 agent harness 用，[#5](https://github.com/21ar/open-ui/pull/5) 修图库与 CI 预提交检查问题。这说明项目正从「给人看的图库」转向「给 agent 用的接口」。
- **横向对比**：与 [Mobbin](https://mobbin.com) 这类付费设计参考站相比，Open UI 免费开源、且额外产出 DESIGN.md 与可编程索引；与 [awesome-design-systems](https://github.com/awesome-design-systems) 类清单相比，它的颗粒度是「一段交互的完整时序」而非「一套色板规范」。
- **信号判断**：**兼容**（MCP + CLI + JSON 索引，对 agent harness 友好）· **增长**（5.2 GB 仓库 + 551 fork 表明素材采集成本高但需求真实）· **风险**：素材来源与合规（截取 500+ 商业 App 界面）需要留意，README 未说明采集授权方式。
- **适用场景**：**适合**：做移动端/桌面端交互设计的团队，以及需要「给 agent 喂 UI 参考」的 AI 开发者 · **不适合**：只要一套现成设计 token 或组件库的人；5.2 GB 体量也不适合轻量 clone。

### 4. [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) ⭐4,587

- **一句话**：用 Blood 语言写的「代码优先电影工作室」——3D 建模、光线追踪、仿真、2D 动效、合成、剪辑、混音全部在一个代码库里，每部片子编译成约 5 MB 的原生二进制。
- **仓库元数据**：C / 37,596 KB / **230 fork** / 2026-12-25 创建，默认分支 `dev`，MIT 许可。属 [anomalyco](https://github.com/anomalyco) 组织，即 Blood 语言本体所在组织。
- **README 全文提炼的 5 条核心价值**：
  1. **一部片子 = 一个代码库 = 一个二进制**。README 明确写：instead of clicking through five different apps。每帧独立渲染且**输出确定**，因此任意帧可以预览、验证，或拆到不同机器上按任意顺序渲染并得到相同的像素与音频。
  2. **全流程在代码里**：车削、扫掠、放样、样条、细分、并行稀疏 SDF 雕刻与布尔运算（最高 1024³）、16-bit 程序化 PBR 贴图与 HDR 环境烘焙、glTF 与 GLB 导入导出。
  3. **渲染栈是实的**：Apple Silicon 上走硬件加速 MetalRT，Linux 走无头 CPU 与 WGSL；OpenPBR 材质、色散、次表面散射、湿表面、毛发纤维、物理相机（景深 + 快门运动模糊）、AgX 与 OCIO 胶片调色，可选 Open Image Denoise。
  4. **仿真与 FX 覆盖流体、碎裂、头发、程序化树、粒子、电弧、绑定与唇形**；2D 侧有动力学排版、遮罩、平面与点跟踪、自定义 GPU shader、线性 EXR 底片。
  5. **明确为 agent 优化**：可在 CPU 上毫秒级逐帧检查削波、重叠、爆音；`--pick` 检视任意像素、`catalog` 搜 API、`measure` 与 `qa` 量渲染、`--set` 直接改类型化参数而不重编译。安装脚本会校验 macOS 代码签名或 Linux ed25519 签名，并写 `install.json` 收据。
- **issue 原文与实战反馈**：[#371](https://github.com/anomalyco/bloodshot/issues/371) 与 [#370](https://github.com/anomalyco/bloodshot/issues/370) 是同一位用户 [bitfrost](https://github.com/bitfrost) 在 Ubuntu 24.04.5 / Linux arm64 / NVIDIA GB10 上跑出的两份高水平复现报告，均给出精确到 commit 的版本（`3a29196` dev 分支，`blood 0.0.23`）与可直接跑的复现命令（`./scripts/bloodshot test --only src/host/tests/...`），并明确标注「我没有 Mac 可比对，以下 expected 来自仓库自带测试与文档」。
  - [#371](https://github.com/anomalyco/bloodshot/issues/371) 指出：嵌套玻璃默认 `dielectric_priority` 相同时，光线似乎只记得最后进入的实体 —— 球体嵌在同折射率平板里本应无可见差异（差值 < 0.0001），实测差值最高 **9.69**；带色平板里含一个透明气泡时，绿光残留从应有的 0.033 变成 0.169；水箱里液体同时与两壁重叠、`bounces: 5` 时应 > 0.80。
  - [#370](https://github.com/anomalyco/bloodshot/issues/370) 指出：路径追踪器接受了一个在快门中途塌缩的实例，以及一个法线翻转的 groom 底部。
  这两份报告的价值在于**用仓库自带的测试套件作为 expected 基线**，而不是拿印象流对比 —— 社区在替项目做回归防线。
- **横向对比**：与 [blender/blender](https://github.com/blender/blender) 的差别是 Blender 是 GUI + Python 脚本，血片全流程是纯代码、编译成单一二进制且逐帧确定；与 [remotion-dev/remotion](https://github.com/remotion-dev/remotion) 这类 React 视频框架相比，血片下沉到 3D 与物理渲染层。官方主页明确标注「early (`0.1.0`），1.0 前无向后兼容」，且 Blood 语言本体自己写着「early pre-alpha，加密与 TLS 未审计，不要用于生产」。
- **信号判断**：**研究诚信**（issue 里有精确到 commit 的复现与量化差值）· **兼容**（Rust/C 之外用 Blood 写，属于新语言生态的早期押注）· **风险**：Blood 本体自曝 pre-alpha 且密码学未审计，血片自己也声明 0.1.0 无兼容保证 —— 生产环境不可用。
- **适用场景**：**适合**：研究确定性渲染、程序化电影、AI 驱动的视觉内容管线，以及愿意试新语言的人 · **不适合**：需要稳定生产渲染或需要成熟插件生态的团队。

### 5. [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) ⭐3,295

- **一句话**：从零手写的无头浏览器，整个浏览器塞进一个 26 MB 单文件里，内置 MCP server，让 Claude Code / Codex / Cursor 直接用它抓取和自动化。
- **仓库元数据**：JavaScript / 12,578 KB / **225 fork** / 2026-12-25 创建，主页 https://bloodbrowser.context.dev ，topics 含 automation、blood、browser、cdp、headless-browser、mcp、playwright、puppeteer、selenium、web-scraping。
- **README 全文提炼的 5 条核心价值**：
  1. **自带 MCP server**。README 明确：An MCP server is built in, so Claude Code, Codex and Cursor can browse with it。另有 `serve --cdp` 模式可作为独立 CDP 服务被外部 agent 驱动。
  2. **性能是主卖点，且给了对照口径**。README 表格把 Blood Browser 与 `chrome-headless-shell` 151 并列：933 页爬取内存 29 MB vs 1,011 MB（**34×**）、耗时 3.8 s vs 14.5 s（3.8×）、CPU 时间 1.3 s vs 21.2 s（16×）、100 次跑 Puppeteer 脚本 0.58 s vs 4.4 s（7.6×）、启动到出图 20 ms vs 144 ms（7×）、磁盘体积 26 MB vs 273 MB（10×），并注明爬取脚本与 Puppeteer 脚本是公开脚本、未经改动。
  3. **兼容性优先**：同时支持 Playwright、Puppeteer、Selenium 三家现有脚本，不要求改写。命令覆盖 html / markdown / links / extract（`--spec '{"about":"p"}'`）/ eval / screenshot。
  4. **跨平台有明确边界**：Linux x64 需 AVX2，Arm64 需 Armv8.2 dot-product 指令、glibc 2.28+；Apple silicon Mac 支持；**Armv8.0/Armv8.1（含树莓派 4）不支持已发布二进制，源码构建也未验证**。这类限制写得很坦白。
  5. **安装路径完整**：Windows 用 release 里的 `install.ps1`，Linux/macOS 用 `curl | sh`，Node 用户可 `npx -y @context-dot-dev/blood-browser`。
- **issue 原文与实战反馈**：[#510](https://github.com/context-dot-dev/blood-browser/issues/510) 由用户 [felixzsh](https://github.com/felixzsh) 提交，场景极具代表性 —— 在 headless Linux 主机上以独立系统用户 `blood` 跑 `blood-browser serve --cdp --shared`，agent（他写明是 Hermes）跑在另一个 Unix 用户下，两边只共享一个受控交换目录。他的痛点具体到 API 细节：`Browser.setDownloadBehavior` 是**按 context** 设置的，每建一个 `Target.createBrowserContext` 都要重新配一次 `downloadPath`，agent 必须记住每次会话都调这个 CDP 命令，否则文件根本不会被保存。他明确指出：MCP 工具有 `--download-dir`，但 `serve --cdp` 不接受它 —— 对应 PR [#509](https://github.com/context-dot-dev/blood-browser/pull/509)「Add --download-dir to save downloads in every context」。
  另 [#508](https://github.com/context-dot-dev/blood-browser/issues/508)（用户 [austinm911](https://github.com/austinm911)，macOS 27.3.1 arm64）指出 CDP 打开的页面时区被忽略、永远显示 UTC，是此前 [#326](https://github.com/context-dot-dev/blood-browser/issues/326) 修复 HTTP/命令行任务时区后留下的缺口。
- **横向对比**：与 [Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/) 生态现有方案（Playwright 自带 Chromium、Puppeteer、browserless）相比，它的差异是**不依赖任何浏览器内核**，单文件 + 内置 MCP；与 [lightpanda-io/browser](https://github.com/lightpanda-io/browser) 这类无头浏览器相比，它把 Playwright/Puppeteer 兼容层做进去了。
- **信号判断**：**实战**（issue 里是生产环境的多用户隔离方案讨论，不是玩具反馈）· **兼容**（MCP + 三种自动化框架）· **增长**（发布 3 天 3.3k 星）· **风险**：从零实现的浏览器要覆盖真实世界的 CSS/JS 边缘情况，比 benchmark 表显示的复杂；README 自己也承认 heavy site 上 Chrome 仍会赢。
- **适用场景**：**适合**：给 agent 批量抓取网页、做爬虫或要在受限环境里塞一个轻量浏览器 · **不适合**：需要完整浏览器语义（复杂登录、扩展、DevTools 协议全覆盖）的场景。

### 6. [pingdotgg/t3os](https://github.com/pingdotgg/t3os) ⭐1,622

- **一句话**：给 agent 用的无头操作系统 —— 本质是 Ubuntu 26.04 之上的一堆 hack，把旧电脑改造成 agent 的执行农场，作者称已让 agent 遇到的机器类错误减少约 70%。
- **仓库元数据**：Python / 762 KB / **124 fork** / 2026-12-21 创建，主页 https://t3os.dev ，topics 含 ai-agents、autoinstall、claude-code、codex、computer-use、homelab、mini-pc、self-hosted、ubuntu。作者 [pingdotgg](https://github.com/pingdotgg) 是知名独立开发者。
- **README 全文提炼的 5 条核心价值**：
  1. **目标用户定义得极其明确且反直觉**：README 用一整节写「t3os is not for you. It's not for me either. t3os was built for your agents.」如果你只有一台电脑、不要经常看着这台机器、想要外部维护良好的东西 —— 都别用。它是「无头 OS」，刷完那台机器就并入你的 agent 舰队。
  2. **痛点清单极其具体**：agent 缺少工具、浪费 token 调你 Mac 不支持的语法、什么都撞权限错误、截不了图给你看、多线程互相踩、资源被随机权限系统白白吃掉一半 CPU。
  3. **安装流程本身由 agent 驱动**：在自己电脑上开个 T3 Code / Claude Code / Codex，粘一段命令拉 `t3os.tar.gz`，agent 会看你的机器情况、给一份短计划、你说「go」它就做 stick、告诉你该在 PC 上按什么、然后连起来。计划 30–60 分钟，大半时间在等。没有 agent 也能[手动装](https://github.com/pingdotgg/t3os/blob/main/docs/setup-by-hand.md)。
  4. **「The Slop Line」自我标注**：README 明确写「Everything below this was written by my LLMs, not me」—— 这一节以下全是 LLM 写的。把自己的产出结构化标注来源，这在 AI 工具项目里不常见。
  5. **日常路径完整**：给活、盯 agent、升级 PC、卸载 t3os 都有文档；发行版是 `t3os.tar.gz`，可由 agent 自更新。
- **issue 原文与实战反馈**：[#267](https://github.com/pingdotgg/t3os/issues/267) 由用户 [LoganHCDE](https://github.com/LoganHCDE) 提交：有人在 TigerVNC 里以较小窗口看主屏后，`stick/desktop.sh` 第二次运行中途停住 —— 窗口管理器、面板、屏幕服务都不重启，5999 端口不在 tailnet 上共享，最后「把桌面工具加进 Claude Code 和 Codex」这几步也不跑。他精准定位到原因是 TigerVNC 默认让屏幕跟随窗口尺寸且关闭后尺寸残留，脚本再 `xrandr --newmode 1440x900` 时因同名模式已存在而失败，`set -e` 直接终止脚本。他还指出文档 `daily-use.md` 恰恰要求用户在 Tailscale 接通后重跑这个脚本。
  [#266](https://github.com/pingdotgg/t3os/issues/266) 同一位用户报告：`/etc/t3os/AGENTS.md` 里一个 emoji 会让 Codex 在下次 `sudo t3os-desktop-setup` 后全面报错 —— setup 用 `json.dumps` 写入 `/etc/codex/managed_config.toml`，emoji 被转成 `\ud83d\udea8` 这样的转义，而 **TOML 不允许这种转义**；setup 退出码仍是 0，doctor 还说 Codex 配置正常。这两条 issue 的价值在于：既暴露了真 bug，也暴露了**错误处理缺失**（静默失败 + doctor 误报健康）。
- **横向对比**：与 [docker/docker](https://github.com/docker/docker) 类容器沙箱相比，t3os 是整机级的（agent 直接操作真实桌面、真实 GPU、真实网络），而不是隔离环境；与 [proxmox/proxmox](https://github.com/proxmox/proxmox) 这类虚拟化相比，它不提供虚拟化，只提供一套「为 agent 优化的 Ubuntu 镜像 + 配置注入」。作者自己说「it's literally just a bunch of hacks on top of Ubuntu 26.04」—— 定位是实用主义而非平台化。
- **信号判断**：**实战**（issue 来自真实部署者的真实故障）· **兼容**（Claude Code / Codex 双向集成）· **风险**：README 顶部就挂着 `[!WARNING]`「early alpha release, use with caution」；刷机会擦掉机器，作者自己也写「This erases the spare PC」。
- **适用场景**：**适合**：手里有闲置旧电脑、想把它变成并行 agent 执行节点的人 · **不适合**：只有一台主力机、或需要图形界面日常办公的机器。

### 7. [adaptyteam/paywall-expert](https://github.com/adaptyteam/paywall-expert) ⭐1,239

- **一句话**：一个 Claude Code skill，把订阅产品的付费墙与定价决策变成带账的计算题 —— 上线、观望、还是回滚，并且给出背后的钱。
- **仓库元数据**：Python / **35 KB**（本期体积最小的深挖对象）/ **77 fork** / 2026-12-24 创建，topics：claude-code、claude-skills、paywall、pricing、subscriptions。由 [adaptyteam](https://github.com/adaptyteam) 这个订阅管理商业公司出品，所以不是个人玩具。
- **README 全文提炼的 4 条核心价值**：
  1. **给出的是判据而非建议**。README 的例子：把周价从 6.99 美元涨到 8.99 美元并随机分流，输出是「**HOLD: the new price looks better, but it has not won yet.**」理由写得很硬：转化率从 8.0% 掉到 7.1%，人均净收入从 0.48 涨到 0.54（+13.7%），但可能区间仍然包含 0；下一步是两组各跑到约 12,000 用户再按人均净收入决定。
  2. **明确点出两种片面判据各自的失败模式**：只看转化率会砍掉一个可能更赚钱的价格；只看收入会过早上线。
  3. **数字有出处**：README 注明「Figures come from the bundled calculator, with 15% store fee removed」，且措辞每次运行会变 —— 承认这是引导式输出而非固定答案。
  4. **安装路径照顾多个 harness**：Claude Code 走 `/plugin marketplace add` + `/plugin install`，纯 skill 走 `git clone` 到 `~/.claude/skills/`，Codex / Cursor 等走 `npx skills add`。calculator 只需 Python 3.8+ 且零第三方包。
- **issue 与信号**：只有一个 issue —— [#1](https://github.com/adaptyteam/paywall-expert/issues/1)，用户 [VirilePeak](https://github.com/VirilePeak) 说「a skill that makes paywall/pricing calls with the revenue math attached beats the usual vibes-based pricing advice by a wide margin」，同时推销自己的 skill 商店 https://github.com/VirilePeak/pnlagents-mcp 。**这条 issue 本身就是推广**，但它同时也是一条真实的正面反馈。
- **横向对比**：与纯粹的 prompt 集合类 skill 相比，它带了一个可复算的计算器，输出可审计；与 [adaptyteam](https://github.com/adaptyteam) 自家的商业 SDK 相比，它不含任何 proprietary 数据源，纯本地推算，不绑定订阅系统。
- **信号判断**：**实战**（由做订阅商业化的团队出品，判据带样本量与区间概念）· **研究诚信**（主动说明数字来源与措辞随机性）· **风险**：这是营销驱动的开源，付费转化是隐藏目的；且「LLM 给了个答案」不等于决策正确。
- **适用场景**：**适合**：做订阅制产品、需要给涨价决策找第二个意见的人 · **不适合**：没有真实流量样本的公司（所有结论都依赖用户自己的数据），以及期待它给出行业基准值的场景。

### 8. [khang99kl/ai-pentest](https://github.com/khang99kl/ai-pentest) ⭐1,197

- **一句话**：面向授权资产的 Web 安全评估工具包（ShopSec Editable Edition），被动检查 + SPA/JS AST 端点枚举 + 参数 fuzzing + OpenAPI 测试 + 验证重放，导出 HTML/JSON/DOCX/SARIF/PDF 报告。
- **仓库元数据**：Python / 355 KB / **17 fork** / 2026-12-22 创建，主页 https://khang99kl.github.io/ai-pentest/ ，中文项目，topics 覆盖 ai-pentest、ai-security、owasp、penetration-testing、vulnerability-scanner。
- **README 全文提炼的 5 条核心价值**：
  1. **覆盖链路完整**：被动检查 / SPA·JS AST / 参数 fuzzing / OpenAPI / 越权 / XSS·DOMXSS / OAuth / 竞态 / WS / 缓存 / 限速 / 账号池，README 自称 13 个模块全部覆盖。
  2. **强调误报可复核**：自带 verify 与 replay 两个模块，误报可以重放验证 —— 这是渗透工具与玩具扫描器最大的区别。
  3. **报告格式齐全**：HTML / JSON / DOCX / SARIF / PDF 五种，SARIF 意味着能直接接进代码扫描流水线。
  4. **双轨发布**：主线每日推送，公开版 v3.4.2；更强预置与私有探针集放在 Telegram 群里的「内测版（免费）」。
  5. **明确自测口径**：README 写了「对抗测试通过率（自测）100%」「模块覆盖 13/13」「回归零失败 PASS」，并**自己标注了**「以上为 v3.4.2 本地自测基准（非第三方评测，结果随环境/版本变化，仅供对比参考）」。
- **issue 与信号**：issue 只有 2 条 —— [#1](https://github.com/khang99kl/ai-pentest/issues/1) 是用户 [amitsad9087-arch](https://github.com/amitsad9087-arch) 的感谢与求反馈（附一条后续评论），[#2](https://github.com/khang99kl/ai-pentest/issues/2) 是用户 [ujjwaljaiswal369](https://github.com/ujjwaljaiswal369) 提交的「No issue」—— 即占位 issue。**这类「无实质 issue + 自测 100%」的组合，是本期最需要打问号的一项**。
- **横向对比**：与 [projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei) 相比，它多了 AST 级端点枚举与 verify/replay 闭环；与 [PortSwigger/burp-suite](https://github.com/PortSwigger/burp-suite) 相比，它更偏自动化批量。真正的差异点是「AI 渗透」这个包装 —— README 里真正的执行主体是脚本化的模块，而不是模型自主决策。
- **信号判断**：**成长**（4 天 1.2k 星，中文安全工具少见）· **风险（最高）**：「自测 100%」是自评而非第三方评测；「内测版在 Telegram 群领取」是典型的低门槛分发渠道；授权测试的边界需要使用者自己把握，工具本身不提供目标授权校验。**这类仓库在榜上不要因为「AI 渗透」四个字就当作安全研究看待。**
- **适用场景**：**适合**：有明确书面授权的自有资产，做批量 Web 面扫描与报告归档 · **不适合**：任何未经授权的目标；以及期待「AI 自动渗透」而非「规则引擎 + 报告生成」的场合。

### 9. [Symbolia-Assurance/hybrid-cls-v2](https://github.com/Symbolia-Assurance/hybrid-cls-v2) ⭐1,082

- **一句话**：把混合线性/全注意力 LLM 的 KV cache 从显存挪到 NVMe L4，用 4 KiB 对齐 `O_DIRECT` + Triton 反量化，让 35B 模型在 48 GB L40S 上把常驻显存压到约 109 MiB。
- **仓库元数据**：Python / 18,597 KB / **104 fork** / 2026-12-25 创建，MIT 许可，目标模型 `Qwen4-35B-A3B-TableFree`。作者自述是构建在 [ashhart/HKV](https://github.com/ashhart/HKV)（HorizonKV，MIT）之上。
- **README 全文提炼的 5 条核心价值**：
  1. **核心指标可核对**：active GPU session 全量 **108.9–109.7 MiB**，从 `16k` 到 `133k` 上下文恒定（`hot=5.00` + `tail=5.00` + `dec=37.0–37.8` + `ssm=61.88 MiB`）；query peak VRAM `20.86 GiB`，README 说在 8× 上下文增长下「小数点后两位完全一致」；host RAM LRU 模式 0 B 索引；NVMe L4 约 **10.5 KiB 每 token**（16k 时 231.5 MiB → 133k 时 1,424.5 MiB）。
  2. **架构比喻非常清楚**：VRAM 是桌面，NVMe L4 是文件柜，冷 DB 是储藏室，post-training 只是提前把要用的页搬到桌面上。**关键是 fail-closed** —— 预读没命中或稠密查询需要更多上下文时，干净地退回精确同步 `O_DIRECT` 读取，而不是猜。
  3. **编辑路径是工程亮点**：`update_diff()` 用 Git 式 diff，旧文件页先被 mask 成 `-inf` 再做 topk，只预填变更文件，README 称比全量重算快最多 **116×**、stale ghosting 0%。`v1.1.0` 还把各层热钉块与滚动尾块打包成单个 SHA-256 与 HMAC 封口的 `hot_state.bin`，冷会话打开变成 1 次顺序 `O_DIRECT` 读而不是 1,280 次散读。
  4. **不依赖自研索引**：直接用 Qwen4 冻结的 `index_qk_proj`、`q_layernorm`/`k_layernorm` 与 group-start RoPE 选 top-512 块，避免 softmax 稀释。`v1.1.0` 加了不可变 per-segment `B=64` Super-Boxes（`.sbox`，1M token 下每层 1.01 MiB）。
  5. **冷存储是有损压缩的极致版**：高熵噪声（base64 块、hex 墙、压缩后单行 bundle）被前置剥离成 `# L<line>: [noise_shed:... sha256=...]` 指针，README 称避免约 **2,700×** 的 text-to-KV 膨胀且「零信息丢失」，需要时可由工具调用原样取回。
- **issue 原文与实战反馈 —— 本期最有价值的一段学术诚信记录**：
  - [#2](https://github.com/Symbolia-Assurance/hybrid-cls-v2/issues/2) 标题直接是「This looks more like marketing than serious research」。用户 [jazir555](https://github.com/jazir555) 的判断相当克制但精准：「仓库的实现肯定有 bug，效果与宣称相反且损害性能，但目前 Gemini 和 GPT 都认为还有可救的骨架，作者显然是把模型的话当成了已验证的结果，这大概是最开始没做独立验证就跑了的结果。……目前这个仓库确定就是营销。」他还指出用「neocortex」「hippocampus」这类神经科学词汇会让同行直接把你的项目归类为不靠谱，建议全部改掉。
  - 作者 [Veloc1tyE](https://github.com/Veloc1tyE) 在同一 issue 的回应（12-27）：承认「Christmas v0.5-v0.6 的 PoC 跑得太急，框架和生物命名的包装跑在了零样本在线 TTT 实际能力前面」，并在 v1.0.0–v1.1.0 里**换掉了整个主动引擎**（改为 hkv_cuda_l4）、改用朴素工程命名、附上 48 GB L40S 的原始实验收据，把 issue 标记为已在 v1.1.0 处理。
  - [#3](https://github.com/Symbolia-Assurance/hybrid-cls-v2/issues/3)（用户 [biggs-100](https://github.com/biggs-100)）标题是「README claims "0 spills"/"0 escalations" for hybrid RULER, but the committed rec...」，他把问题拆成三块：spill 与 escalation 的**具体 bug**、benchmark 本身、以及 narrative。诉求写成了可验证的验收标准 —— 例如 `WholeSymbolSpillBoundary.evaluate(query_symbols=...)` 在 `query_symbols` 非空且未命中 Bloom 时必须返回 `status == "WITHIN_CAPACITY"`、`should_escalate_to_ol == False`，即使 `excess_dropped_bits >= 48.0`；全局溢出要单独暴露而不是混进 per-query 判定。
  - 作者在 [#3](https://github.com/Symbolia-Assurance/hybrid-cls-v2/issues/3) 确认了这个 bug 并给出修复：旧逻辑在 `excess_dropped_bits >= 48.0` 时**全局**触发 `CAPACITY_EXCEEDED`，导致 v0.4.0 收据里 16 条 RULER 全记 `escalated: true`，而实际上 16/16 都是严格从 O(1) session 解码出来的（`span_retained_in_hippocampus: true`，KL 0.0087–0.0172）。修复后 targeted 查询只在 `bloom_saturated` 或 `evicted_symbol_hit` 时升级，untargeted 查询仍保守 fail-closed，并补了单元测试。
  - [#4](https://github.com/Symbolia-Assurance/hybrid-cls-v2/issues/4) 是关于 INT8 post-pack Frobenius cap 与不可预算边界的两个反例；[#5](https://github.com/Symbolia-Assurance/hybrid-cls-v2/issues/5) 指出 `apply_diff` 可能截断先前保留的绑定却不触发 fallback；[#7](https://github.com/Symbolia-Assurance/hybrid-cls-v2/issues/7) 指出 benchmarks 把预期答案当 `query_symbols` 传进去（例如 `symbol=k10` 而 `expected=k10`），使 fail-closed 保证在评测里失去意义。
  - [#1](https://github.com/Symbolia-Assurance/hybrid-cls-v2/issues/1) 的收尾最有说服力：用户追问的独立事实召回测试，作者跑了，结果是**零样本在线 TTT 在无 KV 上下文时逐字 ID 命中 0 / 3**（续写 NLL 恢复约 11–17%）。基于这个负面结果，作者把开发方向从「用快速权重替代 KV」整个转向「在 NVMe L4 之上做 post-training 带宽加速」，并把旧包标记为向后兼容保留。
  - 这条 issue 的评论序列里有用户 [flufy3d](https://github.com/flufy3d) 提出两条待补测试：独立事实召回（关掉 hippocampus 与 full-KV fallback 的自由生成 QA）与长程能力保持（128K、理想 1M token 连续更新后对比基座）。
- **横向对比**：与 [vllm-project/vllm](https://github.com/vllm-project/vllm) 的 paged attention 相比，二者目标相近（把 KV 从显存挪走），差别是 vLLM 换到 CPU 内存，本项目直接落到本地 NVMe 并用 `O_DIRECT` 绕过页缓存；与 [NVIDIA/kvpress](https://github.com/NVIDIA/kvpress) 这类 KV 压缩研究相比，本项目的卖点是**无损**（压缩只作用于可重建的噪声段，且随时可回取原文）。它与 [ashhart/HKV](https://github.com/ashhart/HKV) 是同一思路的两代实现，作者在 README 里明说是「builds on」。
- **信号判断**：**研究诚信（正面）** —— 负面结果被公开、被用来决定路线，而不是藏起来；benchmarks 的设计缺陷被外部指出后改成了可验证的验收标准；commit 级修复带单元测试 · **风险**：早期叙事（neocortex/hippocortex、fast weights 替代 KV）已被作者自己承认跑偏，v1.1.0 换了引擎，等于前 10 天的宣称的适用范围要重新界定；[#2](https://github.com/Symbolia-Assurance/hybrid-cls-v2/issues/2) 那条 issue 是「营销 vs 研究」的活教材，值得当反面教材读。
- **适用场景**：**适合**：要在单卡/单节点上跑超大混合架构模型、且预算卡在显存上的人；以及研究 KV cache 落盘与 fail-closed 设计的读者 · **不适合**：需要开箱即用稳定 API 的生产环境；也不适合把它当成「快速权重能替代 KV」的依据 —— 作者自己的实测已经否掉了这个结论。

### 10. [canaone-ca/canada-one](https://github.com/canaone-ca/canada-one) ⭐1,056

- **一句话**：面向新移民加拿大的九个迷你应用 + 英俄双语指南，把落地前几周要办的事（省份清单、租房、找工作、本地服务、路况摄像头）做成免安装的离线优先 PWA。
- **仓库元数据**：JavaScript / 55,489 KB / **3 fork** / 2026-12-24 创建，主页 https://canaone.ca/demo/ ，topics 含 accessibility、canada、city-guide、classifieds、english-language、local-news、newcomers、offline-first、progressive-web-app。Guides 授权 CC BY 4.0，Apps 授权 MIT。
- **README 全文提炼的 5 条核心价值**：
  1. **双语是核心而非附赠**：英文与俄文两套完整指南（`README_RU.md`、俄文 PDF），页面可 `?lang=en/ru` 切换。
  2. **清单化落地**：选省份 → 勾选任务 → 进度实时变化，不必注册账号、不必安装任何东西。
  3. **可离线可打印**：Guides CC BY 4.0，PDF 可下载，手机电脑都能打开，还能打印或转发给需要的人；全部文件可从 Code 按钮下 ZIP 一次取走，**不需要 GitHub 账号**。
  4. **路况是硬需求不是花活**：多伦多路线图含施工封路与摄像头标注（`en/15-toronto-road-map.md`），并配 YouTube 视频版与播放列表。
  5. **给开发者留了接口**：README 提到配套的 [canaone-ca/cityguide-mcp](https://github.com/canaone-ca/cityguide-mcp) —— 让 AI 助手能基于你自己的城市指南作答并给出页面链接。
- **issue 与信号**：**这个仓库没有任何公开 issue**（issues 列表为空），也没有可引用的用户反馈。按本榜口径，深挖只写元数据 + README 定位 + 适用场景，不凑字数。唯一的间接信号是 fork/star 比仅 **0.28%**（3/1056）—— 对一个面向新移民的公益性质工具而言偏低，可能意味着使用者直接从官网而非仓库获取。
- **横向对比**：与各类「immigration checklist」Notion 模板相比，它的差别是**可交互的小应用 + 离线 PWA + 双语**，而不是静态清单；与 [canada.ca](https://www.canada.ca/en.html) 官方站点相比，它把分散的官方信息按「你第一个月要做什么」重新组织。
- **信号判断**：**兼容**（PWA + MCP 双接口）· **实战**（具体到路况与清单，说明是给真实新移民做的）· **风险**：仅 3 个 fork，仓库无人值守风险高；内容时效性（政策、租房市场）依赖作者维护。
- **适用场景**：**适合**：准备移居加拿大、或帮别人做落地清单的人；以及需要「双语 + 离线 + 可打印」清单的社区 · **不适合**：需要法律或政策权威结论的场景（这是指南不是法律意见），以及指望它覆盖除多伦多外所有城市的人。

## 完整前 30 表

| # | 仓库 | ⭐ | Δ | 赛道 | 态 | 语言 | 一句话 | 信号 |
|---|---|---:|---:|---|---|---|---|---|
| 1 | [fursonek/smooth](https://github.com/fursonek/smooth) | 8,732 | 新上 | 其他 | 新上 | Rust | Rust 写的 Windows 11 外壳，合并任务栏/开始菜单/Alt+Tab/快捷设置 | 实战·1,007 open issue |
| 2 | [yetone/alma](https://github.com/yetone/alma) | 6,888 | 新上 | agent | 新上 | Go | 跨平台 AI agent harness，统一收件箱 + 手机回复 | 实战·1,066 fork |
| 3 | [21ar/open-ui](https://github.com/21ar/open-ui) | 5,474 | 新上 | 设计skill | 新上 | Python | 2,400+ 真实 UI 交互库，每个配 DESIGN.md 与可编程索引 | 兼容·MCP PR 在途 |
| 4 | [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) | 4,587 | 新上 | 其他 | 新上 | C | 用 Blood 语言写的代码优先电影工作室，输出确定性 | 研究诚信·复现到 commit |
| 5 | [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) | 3,295 | 新上 | mcp | 新上 | JavaScript | 26 MB 单文件无头浏览器，内置 MCP server | 实战·多用户隔离方案 |
| 6 | [pingdotgg/t3os](https://github.com/pingdotgg/t3os) | 1,622 | 新上 | agent | 新上 | Python | 给 agent 用的无头 OS，旧电脑改造为执行农场 | 实战·真实部署故障 |
| 7 | [adaptyteam/paywall-expert](https://github.com/adaptyteam/paywall-expert) | 1,239 | 新上 | 设计skill | 新上 | Python | Claude Code skill，把付费墙定价变成带账可算的判据 | 实战·商业团队出品 |
| 8 | [khang99kl/ai-pentest](https://github.com/khang99kl/ai-pentest) | 1,197 | 新上 | 其他 | 新上 | Python | 授权资产 Web 安全评估工具包，AST 端点枚举 + 验证重放 | ⚠️自评 100%·需警惕 |
| 9 | [Symbolia-Assurance/hybrid-cls-v2](https://github.com/Symbolia-Assurance/hybrid-cls-v2) | 1,082 | 新上 | 其他 | 新上 | Python | KV cache 落 NVMe L4，35B 模型常驻显存压到约 109 MiB | 研究诚信·负面结果公开 |
| 10 | [canaone-ca/canada-one](https://github.com/canaone-ca/canada-one) | 1,056 | 新上 | 其他 | 新上 | JavaScript | 加拿大新移民九个小应用，英俄双语 + 离线 PWA | 实战·无公开 issue |
| 11 | [imetn/homelab-os](https://github.com/imetn/homelab-os) | 1,009 | 新上 | 其他 | 新上 | Go | OpenWrt 自托管网关控制台，含默认关闭的无状态 MCP 接口 | 同生态衍生 |
| 12 | [erfanzar/inferrax](https://github.com/erfanzar/inferrax) | 957 | 新上 | 模型 | 新上 | Rust | Apple Silicon 上独立 Rust+Metal 推理引擎，95B MoE 约 23 GiB 内存 | 兼容·OpenAI API |
| 13 | [ConnorAILaurent/PawMuse](https://github.com/ConnorAILaurent/PawMuse) | 802 | 新上 | agent | 新上 | — | 3D/2D 活体键鼠同步桌宠，47 首 Yamaha C5 四手联弹 | 成长·无语言标注 |
| 14 | [context-dot-dev/slopsans](https://github.com/context-dot-dev/slopsans) | 718 | 新上 | 其他 | 新上 | Python | OpenType 字体，随输入给 AI 陈词滥调画波浪线 | 同生态衍生 |
| 15 | [zeeekh35k/deepseek-pojia](https://github.com/zeeekh35k/deepseek-pojia) | 709 | 新上 | 模型 | 新上 | Python | DeepSeek 破甲提示词预设 v4.2.0，首轮 Low 手选 Max | 成长·自测口径 |
| 16 | [ashhart/HKV](https://github.com/ashhart/HKV) | 680 | 新上 | 其他 | 新上 | Python | HorizonKV，KV cache 落 NVMe 的前作，MIT | 同生态衍生·被第 9 名引用 |
| 17 | [OnlyTerp/TerpPilot](https://github.com/OnlyTerp/TerpPilot) | 660 | 新上 | mcp | 新上 | Python | Windows 开源语音助手，操作你的桌面应用并交给其他 agent | 实战·本地 LLM |
| 18 | [devzeroo/PacketTriage](https://github.com/devzeroo/PacketTriage) | 621 | 新上 | 其他 | 新上 | JavaScript | 从 PCAP 看网络问题，300+ 签名 + 取证关系图 | 实战·DFIR 场景 |
| 19 | [Abomination81/magic-scraper](https://github.com/Abomination81/magic-scraper) | 601 | 新上 | mcp | 新上 | Python | 本地网页抓取器，抽取 JSON/CSV 并支持断点续采 | 兼容·MCP server |
| 20 | [houlong-xiong/Harmonic-Reasoning](https://github.com/houlong-xiong/Harmonic-Reasoning) | 552 | 新上 | 其他 | 新上 | Python | 连续时间滚动去噪的异步 VLA 策略，源自 Generalist AI GEN-0 | 研究·明确声明非官方 |
| 21 | [samyin999/busy-clawd](https://github.com/samyin999/busy-clawd) | 550 | 新上 | 其他 | 新上 | TypeScript | Claude 桌面版消息框里演出的迷你 Clawd | 成长·实验性 |
| 22 | [cscsearching/ai-api-price-calculator](https://github.com/cscsearching/ai-api-price-calculator) | 544 | 新上 | 模型 | 新上 | JavaScript | AI 中转站比价与费用计算器，含可用率与首字延迟 | ⚠️中转站生意 |
| 23 | [AgentlyLabs/OpenFactory](https://github.com/AgentlyLabs/OpenFactory) | 534 | 新上 | agent | 新上 | JavaScript | AI 工厂开放标准，一个 AI 写另一个 AI 审 | 兼容·多 harness |
| 24 | [realMatthewhsu/folkbench-mcp](https://github.com/realMatthewhsu/folkbench-mcp) | 489 | 新上 | mcp | 新上 | TypeScript | 中转站测评 MCP server，含降智检测记录 | ⚠️中转站生意 |
| 25 | [Ping-2o/lara-f2](https://github.com/Ping-2o/lara-f2) | 488 | 新上 | 其他 | 新上 | Objective-C | lara 定制工具箱移植到 ANE 内核读写漏洞 | ⚠️研究·自有硬件 |
| 26 | [ZackO2o/WenFeng](https://github.com/ZackO2o/WenFeng) | 479 | 新上 | 模型 | 新上 | Rust | 零依赖 Rust + Blackwell GB10 跑 DeepSeek-V4.1-Flash 引擎 | 兼容·DGX Spark |
| 27 | [danielwh2/dormer](https://github.com/danielwh2/dormer) | 470 | 新上 | agent | 新上 | Rust | Rust 确定性渲染引擎，macOS 上带 WebKit 视图 | 同生态·Blood 生态 |
| 28 | [putramartins6/opencode-ai](https://github.com/putramartins6/opencode-ai) | 443 | 新上 | agent | 新上 | Rust | 宣称 Windows 终端 AI 编码 agent，实为安装页 | ⚠️工厂·无源码 |
| 29 | [krishnaghosh502/refact-ai](https://github.com/krishnaghosh502/refact-ai) | 441 | 新上 | agent | 新上 | Rust | 宣称 AI 代码审查与重构助手，实为安装页 | ⚠️工厂·无源码 |
| 30 | [GreenCoreFast/gpt-researcher](https://github.com/GreenCoreFast/gpt-researcher) | 441 | 新上 | agent | 新上 | Rust | 宣称 AI 研究工具，实为安装页 | ⚠️工厂·无源码 |

## 其余简评

- **[imetn/homelab-os](https://github.com/imetn/homelab-os)**（1,009⭐，Go）：OpenWrt 家用网关的自托管控制台，覆盖换出口、测速、磁盘健康、Samba、Docker 与宿主机服务登记。README 写明支持受控作用域令牌、**默认关闭**的无状态 MCP 接口（`/mcp`）与标准 Agent Skills（见 `docs/AI_ADAPTATION.md`），把 AI 接入做成可开关的附加能力而非默认开启，是本期对「AI 接入安全」处理较克制的一个。
- **[erfanzar/inferrax](https://github.com/erfanzar/inferrax)**（957⭐，Rust）：面向 Apple Silicon 的独立 Rust + Metal 4.1 推理与服务引擎，README 称 95B MoE 模型可在约 23 GiB 内存里跑起来。提供 `.rax` 预打包格式、与 Hugging Face Hub 对接，以及 Ollama 风格的 agent launcher（`launch <harness>` / `--harness <name>`），topics 同时挂 anthropic-api 与 openai-api 两套接口。同期榜内 [ZackO2o/WenFeng](https://github.com/ZackO2o/WenFeng) 走的是另一条路：零依赖 Rust 直跑 Blackwell sm_121a 上的 DGX GB10，两者是同一诉求的两种硬件取向。
- **[ConnorAILaurent/PawMuse](https://github.com/ConnorAILaurent/PawMuse)**（802⭐）：中文桌宠项目 PawMuse 爪语 v2.2.4，卖点是 40 款 3D/2D 活体键鼠同步桌宠 × 47 首 Yamaha C5 四手联弹 × 318px 苹果磨砂悬浮坞，自称「0 字节本地隐私」。本期唯一一个没有任何 language 标注的深挖目标（rank.py 判为不可深挖）。功能密度高到像功能清单而非产品说明。
- **[context-dot-dev/slopsans](https://github.com/context-dot-dev/slopsans)**（718⭐，Python）：同属 [context-dot-dev](https://github.com/context-dot-dev) 的第二个上榜项目（另见第 5 名 blood-browser）。它是一套 OpenType 字体，随你打字给 AI 陈词滥调画红色波浪线 —— 输入「Let that sink in」会触发，接上「to the sand」变「into」波浪线即消失，靠 OpenType contextual alternates 实现。编辑器只在浏览器里保存草稿、只检查前 160 词（草稿 ≥45 词时），可选加载从 [ecogpt/dualdet-v3-9b](https://huggingface.co/ecogpt/dualdet-v3-9b) 蒸馏的段落评分器。
- **[zeeekh35k/deepseek-pojia](https://github.com/zeeekh35k/deepseek-pojia)**（709⭐，Python）：DeepSeek 破甲提示词/预设/规则，首轮 Low 手选 Max、多轮重锚、冷启动预热加宿主清场，README 自称 v4.2.0 且「自测 100% 通过」。它的 topics 明确带 `jailbreak` 与 `uncensored prompt` 关键词，是典型的提示词越狱包。这类项目对做模型安全评估的人有参考价值，对把它当生产力工具的人风险自负。
- **[ashhart/HKV](https://github.com/ashhart/HKV)**（680⭐，Python）：HorizonKV，本期第 9 名 [Symbolia-Assurance/hybrid-cls-v2](https://github.com/Symbolia-Assurance/hybrid-cls-v2) 的直接前作 —— 后者在 README 里明写「builds on the NVMe L4 paging architecture pioneered in Ash Hart's MIT-licensed HorizonKV」，并在 v1.0.0 把开发重心整个搬到 `hkv_cuda_l4/` 之上。HKV 本身也在本期窗口内新建，两代同门同时进榜。
- **[OnlyTerp/TerpPilot](https://github.com/OnlyTerp/TerpPilot)**（660⭐，Python）：Windows 开源语音助手，思路是「对着 PC 说话，它跟着你一起操作你的应用」，并把活儿转交给你的其他 AI agent 继续干，鼠标全程归你。支持 llama.cpp / LM Studio / Ollama 本地模型，topics 挂满 chatgpt、claude、computer-use、mcp。
- **[devzeroo/PacketTriage](https://github.com/devzeroo/PacketTriage)**（621⭐，JavaScript）：从 PCAP 入手看网络哪里不对，300+ 签名覆盖排障与 DFIR，带根因分析、调查关系图、流量世界地图、资产清单与事件时间线。README 明确写了两条边界：不抓实时流量，签名匹配的是行为而非报文 —— 监控代理、CDN 更新与真实攻击在行为上难分。
- **[Abomination81/magic-scraper](https://github.com/Abomination81/magic-scraper)**（601⭐，Python）：本地网页抓取器，跑在终端里或通过 MCP 接到 AI 助手上，网站、API、文档都能抽成 JSON 与 CSV，能追踪商品字段、跨页维护目录、检查哪些行已采到。抓取中断可续采 —— 这个「resume interrupted collections」的设计对批量采集是刚需。
- **[houlong-xiong/Harmonic-Reasoning](https://github.com/houlong-xiong/Harmonic-Reasoning)**（552⭐，Python）：把「思考与行动同时发生」做成连续时间滚动去噪的异步 VLA 策略，灵感来自 Generalist AI 的 GEN-0 博文（2026-11-20）。README 里有一句值得抄的免责声明：明确声明与 Generalist AI、Physical Intelligence 无隶属关系、非其官方发行。
- **[samyin999/busy-clawd](https://github.com/samyin999/busy-clawd)**（550⭐，TypeScript）：Claude 桌面版消息框里住着一个小 Clawd，会演出 Claude 正在做什么（`docs/agents.gif` 展示三个小 Clawd 抱着笔记本出现、干活、跳走、离开）。它明确要求 Claude Code 2.x 才能跑。README 用表格逐项对比了 VS Code 聊天面板、Cowork、claude.ai、手机等场景，明确写「No, mods can't draw him there」。
- **[cscsearching/ai-api-price-calculator](https://github.com/cscsearching/ai-api-price-calculator)**（544⭐，JavaScript）：中文 AI 中转站比价与测评站，按 GPT / Claude / Gemini / DeepSeek 列出中转站排名、可用率、首字延迟与 API 单价，并结合 token 消耗、缓存命中与重试成本算实际费用，附检测记录表与每月实测报告。README 里给了个具体方法论：折扣能否抵消重试开销要单独看。**这类榜单站同时是流量生意，本榜中它与第 24 名的 folkbench-mcp 是同一赛道的两个独立玩家**（前者主站 getcheapai.dev，后者主站 folkbench.com，README 文本相似度仅 4.2%，非同源）。
- **[AgentlyLabs/OpenFactory](https://github.com/AgentlyLabs/OpenFactory)**（534⭐，JavaScript）：「AI 工厂的开放标准」，直接跑在你已经付费的 AI 套餐上，把 Claude Code、Codex、Grok 接进同一个终端 —— 一个 AI 写、另一个审，人做决策。README 提到 `AGENTS.md` 约定与 coding-agents 生态，这是把多 agent 流水线从脚本推向组织约定的一步。
- **[realMatthewhsu/folkbench-mcp](https://github.com/realMatthewhsu/folkbench-mcp)**（489⭐，TypeScript）：把中转站测评做成 MCP server，可在 Claude Code、Codex、Cursor、VS Code 里直接查 GPT / Claude / Gemini 中转站排名、可用率、首字延迟与降智检测记录，支持 agent-skills 与按 token 用量比价。和第 22 名同属「中转站推荐」生意，但站点与实现完全独立。
- **[Ping-2o/lara-f2](https://github.com/Ping-2o/lara-f2)**（488⭐，Objective-C）：lara 定制工具箱移植到 ANE 内核读写漏洞上。README 开头就把话说得很清楚：这是 AI 生成的安全研究，仓库与文档由自主 AI agent 写就，面向的是项目所有者自己拥有的硬件与 Apple 的设备，credits 与 licenses 单独列出。属于合规研究披露做得比较规范的一例。
- **[danielwh2/dormer](https://github.com/danielwh2/dormer)**（470⭐，Rust）：macOS 上的确定性渲染引擎，带 WebKit 视图与硬件媒体支持。topics 里同时挂着 `blood-lang` 与 `mcp` —— 让 AI agent 打开网页、点按钮、检查布局、截图，并可读 `--json` 或通过 MCP 调 `preview_check`，还能对比两个构建做回归。它是本期 Blood 生态的第四席。
- **[putramartins6/opencode-ai](https://github.com/putramartins6/opencode-ai)**（443⭐，Rust）：**属于上述刷星产线，非真实项目。** 仓库 20 个 blob 里没有任何产品源码，只有 README、MIT LICENSE、CHANGELOG、一套 `files/*.rs` 与 `app/config.ts` 桩文件，以及一个指向 `https://file-installer.cc/v1/...` 的「安装页」静态站。README 是「The user / Opening question / On the workflow / Hot takes / Closing question」这套统一模板。**不适合安装。**
- **[krishnaghosh502/refact-ai](https://github.com/krishnaghosh502/refact-ai)**（441⭐，Rust）：**同一产线的第二个仓。** 17 个 blob，与 opencode-ai 同路径同尺寸的文件有 8 个（`docs/assets/site.*.css` 8808 vs 8806、`docs/index.html` 2731 vs 2727、`files/errors.rs` 1125 vs 1123），MIT LICENSE 的 git blob SHA1 与 opencode-ai 完全相同（`245a8bf6d4c0`）。同样没有源码。**不适合安装。**
- **[GreenCoreFast/gpt-researcher](https://github.com/GreenCoreFast/gpt-researcher)**（441⭐，Rust）：**同一产线的第三个仓。** 20 个 blob，与 opencode-ai 同路径同尺寸文件 11 个（`docs/assets/dom.*.js` 10107 字节对 10107，`files/logger.rs` 1371 对 1371），LICENSE blob SHA1 同样相同。README 模板完全一致。**不适合安装。**

## 数据方法

- **口径**：GitHub Search API `created:2026-12-21..2026-12-27` + `archived:false` + `(ai OR llm OR agent OR mcp OR assistant) in:readme`，按 stars 降序，不设 stars 下限。搜索端点返回 `total_count = 460,812`，本次取回前 100 条进入 `rank.py` 过滤与排序。
- **排序与过滤**：经 `rank.py` 剔除 3 个（2 个 adult 词命中、1 个空壳：size < 15 KB 且无 language），保留 30 条即 Top 30（本期供给充足，取满档位）。
- **快照与对照**：本期快照写入 `weekly--2026-12-21..2026-12-27.json`。上期快照 `weekly--2026-12-14..2026-12-20.json` 存在但**本期 30 席全部为「新上」** —— 因为周榜口径是「窗口内新建仓按当前总星排序」，每周窗口不重叠，上期 30 个仓（[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)、[anthropics/rattle](https://github.com/anthropics/rattle)、[jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) 等）自然全部掉出。这不是「热度退潮」，是口径决定的必然结果，Δ 列统一记为「新上」。
- **语言分布**：Rust 7 / Python 11 / JavaScript 5 / Go 2 / TypeScript 2 / C 1 / Objective-C 1 / 无标注 1。中文项目 3 席（[khang99kl/ai-pentest](https://github.com/khang99kl/ai-pentest)、[cscsearching/ai-api-price-calculator](https://github.com/cscsearching/ai-api-price-calculator)、[realMatthewhsu/folkbench-mcp](https://github.com/realMatthewhsu/folkbench-mcp)），其余为英文项目。
- **`in:readme` 是子串级匹配（口径披露）**：该关键词匹配 README 任意位置的 ai/llm/agent/mcp/assistant，**不要求项目本身是 AI 产品**。本期有 3 席属于「AI 相关但非 AI 产品」：
  - [fursonek/smooth](https://github.com/fursonek/smooth) 命中原因是 README 里的「AI plan limits」与「Agents」两处功能描述 —— 它是 Windows 11 外壳，但确实把 AI 套餐额度做成了核心功能，算真命中；
  - [Symbolia-Assurance/hybrid-cls-v2](https://github.com/Symbolia-Assurance/hybrid-cls-v2) 的 README 中**没有任何独立的 ai/llm/agent/mcp/assistant 词**，命中全部来自子串（例如 `fail-closed`、`maintain`、`cabinet` 里的 "ai"）—— 这是纯误召，它进榜是因为 `in:readme` 的子串匹配把 `Qwen4`、`Triton` 等无关上下文里的 "ai" 也算上了；
  - [canaone-ca/canada-one](https://github.com/canaone-ca/canada-one) 命中原因是配套的 [canaone-ca/cityguide-mcp](https://github.com/canaone-ca/cityguide-mcp) 项目说明里的「AI assistants」一词 —— 项目本体是移民指南小程序。
- **工厂仓检测（四步，全部可复现）**：
  1. **README 模板指纹检索**：`"The user" "Opening question" "Hot takes" in:readme` 在窗口内命中 **1,353 个仓**（搜索端点 `total_count`），其中 2026-12-22 单日 668 个、12-27 单日 331 个；同一查询在 `created:2026-12-01..2026-12-20`、`created:2026-12-14..2026-12-20`、`created:2026-12-07..2026-12-13` 三个历史窗口的 `total_count` **均为 0** —— 这是一条在本期窗口内才出现的新产线。
  2. **star/fork 比例**：12-22 那 668 个仓的星数全部落在 428–445（中位数 436），合计 291,287 星，而 fork 合计只有 **2 个**（fork/star ≈ 0.0007%）。正常项目这个比例是 5%–20%。
  3. **git blob SHA1 比对**（`git/trees/HEAD?recursive=1` 返回的 blob sha 即 git blob SHA1，不需下载任何文件）：榜内三个仓两两比对，同路径同 SHA1 的文件各只有 1 个（LICENSE，SHA1 `245a8bf6d4c0`），但**同路径同尺寸**的文件有 8–11 个（`docs/assets/dom.*.js` 10107 字节、`files/errors.rs` 1123–1128 字节、`docs/index.html` 2620–2731 字节、`assets/Click-dark.svg` 均为 439,660 字节），说明是同一套生成器按不同产品名批量产出后仅替换了文本。
  4. **payload 验证**：三个仓的 `docs/index.html` 里 `<meta name="install-link">` 用字符码编码了同一个下载端点前缀 `https://file-installer.cc/v1/6b9ajgy63r`（后半段各仓不同），四个不同仓的该端点返回内容 **SHA256 完全相同**（`27759a646211acf5…`，182 字节），内容是一段 PowerShell 文本：打印「Windows component check」、循环 100 次进度、最后输出「No issues found.」—— 是一段假扫描动画，**不是任何真实软件的安装包**。另外抽查同产线的 [jia-jeffrey-1997/relab-vsr-s24](https://github.com/jia-jeffrey-1997/relab-vsr-s24)、[Loopabe/fabfilter-pro-mb](https://github.com/Loopabe/fabfilter-pro-mb)、[Amina3266/ray-serve](https://github.com/Amina3266/ray-serve)、[Adelcetin/openhands](https://github.com/Adelcetin/openhands)，install-link 前缀一致。
  - **取证纪律**：以上全部通过读取文件与文本内容完成，**没有运行任何下载得到的脚本或可执行文件**。
  - **判定**：本榜第 28、29、30 名属于该产线，**不适合安装**。该产线在 1,000 个抽样仓里有 265 个冒用真实商业音频品牌名（u-he、FabFilter、Arturia、Soundtoys、Waves、Softube、iZotope、Valhalla、Eventide），257 个仓名或描述带 AI 关键词 —— 后者正是本榜 `in:readme` 口径的主要供给方式。
- **残留扫描**：W48 的 VLC 小工具工厂在本窗口内的同指纹命中仅 **19 个仓、合计 4 星**，未进 Top 30，已基本停摆；W50 的 Blender 插件产线同指纹命中 95 个仓但合计仅 47 星、未进 Top 30；W51 的 Skydive 平替家族（[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)、[saadkamal/opensky](https://github.com/saadkamal/opensky)、[lymvista/DeskDive](https://github.com/lymvista/DeskDive) 等）本期全部掉出榜单。
- **取证方法**：README 全文通过 `raw.githubusercontent.com` 逐仓取回（不占 API 配额）；仓库元数据、issue 列表、issue 评论、git tree 通过 REST API 取回；issue body 与评论原文均已译为中文并保留作者登录名。
- **本期快照时间**：2026-12-28T00:40Z 起跑，榜单数据截止 2026-12-28T00:47Z。
