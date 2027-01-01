# GitHub 月榜 · 2026-12 · 桌面 Agent 大战 Skydive，Anthropic 带着验证过的编译器空降

## 核心信号

- **「OpenAI Skydive 的开源替代」成了 12 月最拥挤的赛道。** 本期榜内至少 6 个项目（[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)、[saadkamal/opensky](https://github.com/saadkamal/opensky)、[lymvista/DeskDive](https://github.com/lymvista/DeskDive)、[PycKamil/skyfall](https://github.com/PycKamil/skyfall)、[Bndrwe/bob](https://github.com/Bndrwe/bob) 及其周边）公开自称 Skydive 平替；用 `"OpenAI Skydive" in:readme` 在 2026-12-01..2026-12-31 全窗口检索，命中 **1,161 个仓**，其中仅 [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 一家就吃掉 48,292 星。这个数字说明「跟随 OpenAI 发布做平替」已经是一条可复制的批量打法。

- **头部集中度极高：Top 7 就占掉一半以上热度。** 7 个仓星数过 2 万（最高 48,292，最低 20,873），但第 8 名直接掉到 14,249 —— 这是一个头部极陡、没有中间层的月份。星数分布带：≥20,000 星 7 个、10,000–19,999 星 3 个、5,000–9,999 星 12 个、3,000–4,999 星 21 个、2,000–2,999 星 7 个。

- **Anthropic 官方空降，但不是模型。** [anthropics/rattle](https://github.com/anthropics/rattle) 以 34,743 星排在第 3 位 —— 一个依赖类型语言 + 形式化证明检查器 + x86 处理器模型，README 明确标注「研究预览，未维护，不接受贡献，未做安全审计」。这是本期唯一一个厂牌大厂亲自下场的基础设施项目。

- **两个新编程语言同月冒头，且是同一套生态。** [anomalyco/blood](https://github.com/anomalyco/blood)（32,616 星）自托管编译器语言，一个月内衍生出 [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot)（影视工作室）、[context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser)（单文件无头浏览器）两个直接续作，血统清晰。

- **本期存在已确认的冒名仓，不在本期 Top 50 内，但读者按名称搜索会撞上。** [hawerjamon/freefall](https://github.com/hawerjamon/freefall)（480 星）把 [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 的仓库近乎整体搬走：1,755 个同路径文件中 **1,729 个的 git blob SHA1 完全相同（占真仓 1,765 个文件的 98.0%）**，只改了 README、官网首页和 20 多个文档页，README 换成中文版并挂上 Telegram 引流链接。详见下文「数据方法」。

## 重点深挖

### 1. [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) ⭐48,292

- **一句话**：macOS / Windows / Linux 的语音 + 屏幕 Agent，自称「OpenAI Skydive 的开源替代」，48,292 星、7,865 fork（fork/star 16.3%），本期第一。

- **仓库元数据**：Python + Swift 双栈，size 30,939 KB，创建于 2026-12-15，最后 push 2026-12-30，1,930 个 open issue，topics 覆盖 ai-agent / claude / computer-use / desktop-agent / gemini / mcp / openai / skydive-alternative，官网 freefall.run。

- **README 全文提炼的 5 条核心价值**：
  1. **架构是「决策模型 + 规划模型」双模型分工**。屏幕帧流式进来（不是截图回合），一个快模型只回答「要我做吗 / 做完了吗 / 有风险吗」，规划模型一行一条命令地往下写，每行写出来就立刻过安全门再下发执行器。
  2. **延迟是它的主战场**。README 自报 Apple M1 Pro 上「立即命令」23 ms p50 / 27 ms p95，「往输入框打字」46 ms p50，「点像素」45 ms p50 —— 但点像素那一项要等安全决策，叠加实测模型时间后是 1,678 ms p50。它明确标注这是单次运行不是 benchmark。
  3. **隐私做成产品功能而非免责声明**。Private 模式只发你指定的那一个 App 的窗口；`--stt whisper-local` 把语音只发到 127.0.0.1 的本地 Whisper 服务器，明确「不跟随重定向、忽略代理设置、不发送密钥」，且 Live 模式在该设置下直接拒绝启用。
  4. **供应链可信度写进了安装流程**。每次 release 附 `SHA256SUMS`、SPDX SBOM 和签名构建溯源证明；一行安装脚本会自己校验 SHA-256。README 明确警告「其他用 Freefall 这个名字的仓库或站点不由我们维护」。
  5. **贡献流程反常地严格**。自 2026-12-15 起，外部 PR 不再直接合并：维护者会把改动移植进自己的树、带上自己的测试、在 commit 里署名 PR 作者并加 co-author。

- **Issue 原文与实战反馈**：12 月底这批 issue 质量异常高，基本是配对实测报告。 [#3705](https://github.com/walidboulanouar/freefall/issues/3705) 里用户 jiangjiangshishi123 用四组 Chromium 配对（本地 8B planner + 2B verifier，目标 `termios` 与 `pty`，两种顺序）复现：main 版 10 次全部失败、candidate 版 10 次全部完成，main 发出 36 次 planner 请求而 candidate 20 次；他还纠正了对方一次误读 ——「Chromium 可以在滚动到章节前就更新地址，所以仅 URL 的 fixture 应当保持未验证」。维护者 walidboulanouar 回应：修复已进入 review，完成检查将需要「地址里的具名文档 + 匹配的 fragment + 同名标题行」三者同时成立，只对上 fragment 仍算未验证。

  [#3703](https://github.com/walidboulanouar/freefall/issues/3703) 是更狠的一个：用户要求点 bz2 下的第二个「Examples of usage」链接，四次运行全部按下了 gzip 下的链接，每次都拿到两个 1.0 的 `step_done` 分并报告 `done`，而请求的 bz2 页面恰好有同名标题 —— 「高分完成度和可见标题两者都会误导」。维护者确认这是错误的 `done`，回复：「四次运行都按了 gzip 链接，每次两个完成分 1.0，每次都在 gzip 页面结束 `done`，而那个页面有相同标题。」修复不改变按哪个链接，只让「按错链接的运行以未验证结束，而不是报 done」。用户随后主动**撤回了速度优化 PR**，理由是配对计时结果不一致（12 对里 11 对首条完整命令更快，但客户端完成只快 4/10 对）。

  [#3702](https://github.com/walidboulanouar/freefall/issues/3702) 涉及 Drive 模式的权限边界：headless 客户端带 `--mode drive` 被拒但无法给出同意路径，brain 报的是错误文案。维护者要求把「操作方禁用了 Drive」和「缺少 Drive 同意」拆成两条独立文案并各自加测试。用户 AFGSMSI 一天内提了独立 PR（[#3708](https://github.com/walidboulanouar/freefall/pull/3708)），只动 3 个文件、+49/-11，并强调两条文案都保留 `drive refused:` 前缀以免破坏既有匹配逻辑。

  [#3707](https://github.com/walidboulanouar/freefall/issues/3707) 是中文用户的支持请求（「please make it for windows too i tried hard today but its not worked in my antigravity」），维护者回复道歉并指向 v0.6.0 的 Windows x64 preview，同时反问用户到底卡在哪一步 —— 从回复看 Windows 端体验仍有明显摩擦。

- **横向对比**：与 [saadkamal/opensky](https://github.com/saadkamal/opensky) 的差别在架构取向 —— opensky 主打「完全本地」（1.9 GB 下载后语音与视觉全在本机）和 74 种语言界面，安装包 190 MB / Mac 上 320 MB；freefall 主打「流式屏幕 + 双模型分工 + 延迟」，且明确把「不用等截图回合」作为第一卖点。freefall 更小（主机 0.5 MB 级 vs 190 MB 安装包），且有完整的 MCP server（stdio 与 HTTP 双模）。与同名的冒名仓 [hawerjamon/freefall](https://github.com/hawerjamon/freefall) 的差别见「数据方法」。

- **信号判断**：**实战验证 + 研究诚信**。README 里的延迟数字全部标注了测试条件并明说「不是 benchmark」，100 题 macOS 端到端套件那一行直接写「not measured yet」而不是填数。Issue 讨论密度和配对实测质量在榜内属最高档。但要注意 1,930 个 open issue 与「外部 PR 不再合并」的组合意味着维护者带宽已经吃紧。

- **适用场景**：**适合**：想要一个 MIT 开源的、模型可自选的桌面语音/屏幕 Agent，特别是延迟敏感、愿意本地化处理语音或画面的个人开发者 · **不适合**：需要官方签名与公证（Mac App 仍是 ad-hoc 签名、Windows MSI 与 Linux AppImage 未签名）、需要立刻看到真实任务成功率的（关键基准仍标注未测）、或不愿接受「外链 PR 需被移植」协作模式的人。

### 2. [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) ⭐43,104

- **一句话**：1.2 MB 纯 Rust 3D 建模引擎，专为 AI agent 写脚本用，自称「headless Blender 的独立替代」，43,104 星、3,314 fork（7.7%）。

- **仓库元数据**：Rust，size 40,445 KB，创建 2026-12-02，push 2026-12-29，topics 3d / 3mf / ai-agents / cad / gltf / mcp / rust / step。

- **README 提炼的核心价值**：
  1. **为语言模型设计的 DSL**：脚本短，边用名字（`top_rim`、`vertical`）选而不是编号选。
  2. **错误不漏过去**：每个结果都检查缝隙和破边，失败的步骤会回滚并给出说明。
  3. **Agent 能看见自己的成果**：每次运行以文本报告尺寸、体积和缺陷，还能渲染预览图。
  4. **体积极小**：原生程序每个不到 9 MB，Node.js / 浏览器 / edge worker 有 3 MB WebAssembly 版。
  5. **自报对比数据**：早期版本用 12 个 AI 模型测，Sculta 脚本 **95.5%** 任务在三次内通过，Blender Python API 是 79.1%，token 消耗少 3.5 倍。

- **Issue 原文**：[#995](https://github.com/wrong-nebula/sculta/issues/995) 是本期最硬核的一个几何 bug 报告 —— 用户 Ekko82 发现「弯曲管 + 倒角盒」的严格并集体积超过输入体积之和，且操作顺序影响结果：cut 后体积从 166.377738 cm³ 涨到 167.139126 cm³，多出的 0.761388 cm³ 与并集的超出量完全吻合。他明确指出 cut 不应该让体积变大，即使部件重叠。

  维护者 zhangxiangnan 把它收敛到最小复现：圆柱半径 1、高 2、16 段（`segs=16`），盒子 2×2×2 放在 Z=1.7，与圆柱末端有 **0.7 cm 间隙**，三种运算期望 14.122935 cm³ 实测 cut 给 6.242890、并集给 14.242890。关键线索是 cut 把圆柱顶点数从 32 翻倍到 64 —— 而 32 * sin(π/16) ≈ 6.242890 正好等于 32 边棱柱体积，说明布尔运算错误地触发了圆柱细化。Ekko82 第二天给出交叉验证：把间隙沿 X 轴放（`(2.7,0,1.7)`）时体积正确保持 32 顶点，于是坐实是细化触发条件的问题。

  第三个参与者 aurelatioukpe 提交了带测试的补丁（明确标注「Written and tested with Claude Code」），跳过并集的圆柱细化，但对 cut 保留细化 —— 因为弯曲管场景下网格间隙 0.025 cm 小于弧高 0.048 cm，真实圆柱确实与盒子相交。**这一条直接把「AI 写补丁」的可信度放进了讨论**：社区里出现了明确标注由 Claude Code 编写、且承认自己场景不完整的补丁。

- **⚠️ 争议信号**：[#1001](https://github.com/wrong-nebula/sculta/issues/1001) 标题是「CAD 公差表与打印配置的来源说明」，0 条评论 —— 这是一个**溯源/诚信类 issue**，指向项目引用的公差数据来源需要澄清。另有 [#996](https://github.com/wrong-nebula/sculta/issues/996) 请求补 DeepSeek Harness (DSH) 装文档和可安装插件。

- **横向对比**：与 [Bndrwe/bob](https://github.com/Bndrwe/bob) 同属「给 agent 用的 3D 引擎」，bob 是单文件、面向渲染与光照，sculta 面向建模与 CAD 格式（STEP/3MF/DXF/SVG）；与 headless Blender 相比，sculta 换来的是不需要 Blender、不需要 GPU、脚本短 3.5 倍 token，代价是几何表达能力受限（[#997](https://github.com/wrong-nebula/sculta/issues/997) 报告 STEP 导出时圆角环会退化成平面小面而非环面）。

- **信号判断**：**实战验证 + 增长**。3,314 个 fork、4 个有实质讨论的 issue 都指向真实生产使用。但布尔运算在特定间隙下算错体积，是 CAD 场景的硬伤；且 PR 是关闭的（维护者自己改），社区补丁要靠 issue 协调。

- **适用场景**：**适合**：需要 agent 自动生成可打印零件、批量做几何校验、要 STEP/3MF/STL 输出的 CAD 流水线 · **不适合**：要装配体、约束求解、复杂曲面、或者对布尔运算精度零容忍的场景（当前版本在圆柱-盒间隙场景会算错体积）。

### 3. [anomalyco/blood](https://github.com/anomalyco/blood) ⭐32,616

- **一句话**：「一门快得离谱的、用来构建任何东西的语言」，自托管编译器，32,616 星、1,645 fork（5.0%）。

- **仓库元数据**：C 写编译器，size 282,305 KB，默认分支 `dev`，创建 2026-12-12，push 2027-01-01，3,603 个 open issue（榜内最多），topics blood / cli / compiler / programming-language / refinement-types，官网 blood-lang.org，MIT 授权。

- **README 提炼的核心价值**：
  1. **测试是一等公民**，README 给的三个例子全是测试：内存文件系统替身注入、属性测试（种子 0 下把 535 行输入缩减到 1 行，打印 `--replay` 命令复现 `assertion_failed: 0 < 1`）、`race` 确定性并发测试。
  2. **自带完整电池**：原生 UI 库（GPU 画窗、控件、布局、文本、动画 —— 一个 59 行的完整应用）、SQL（含用 Blood 写的 SQLite 实现 `bsqlite` 与 PostgreSQL 客户端）、HTTP/JSON（`@derive(http.Api)` 一处定义同时生成路由和客户端）、gRPC、Redis、OpenTelemetry、crypto/TLS、toml/yaml/csv/cbor/msgpack 等。
  3. **加密不替你选库**：`http` / `grpc` / `pg` / `redis` / `jwt` 都向你要 `crypto.Crypto` 或 `tls.Tls`，你在 `main` 里提供。官方推荐 AWS-LC（BoringSSL 的审计分支）；README 明确标注自研的 Native Blood 加密「进行中、未审计」。
  4. **自托管编译器 + 语言服务器**，编辑器支持覆盖 VS Code、Zed、Neovim、Sublime Text。
  5. **内置 skills 目录**（`skills/blood/SKILL.md`），明确给 coding agent 用。

- **Issue 原文**：项目只有 2 条公开 issue（另 8 条是 PR），且都是带复现细节的编译器缺陷 —— [#14141](https://github.com/anomalyco/blood/issues/14141)：自 0.0.29 起，把刚返回的 12 字节 `{ f32, f32, f32 }` 传给不做拷贝的函数会出问题（ABI/对齐相关的典型 bug）；[#14140](https://github.com/anomalyco/blood/issues/14140)：「在 `idle_ms` 到期前到达的请求会被未读取地关闭且不回复」。**问题本身不算大，但暴露一个成熟度信号：发到 3.4 万星的编程语言，公开 issue 只有 2 条，剩下 3,603 个 open 全是 PR —— 社区提交量巨大而缺陷收敛极快，典型的「刚开闸」阶段。**

- **横向对比**：与 [anthropics/rattle](https://github.com/anthropics/rattle) 是本期两条语言路线：blood 走工程效率（自带库、测试 DSL、属性测试、确定性并发），rattle 走形式化验证（依赖类型 + 证明）。与 Rust 的血缘关系更直接 —— refinement types、CLI 形态、MIT 许可、`skills/` 目录给 agent 装，都像是对 Rust 生态缺口的针对性补位。

- **信号判断**：**增长（猛）**。一个月 3.2 万星 + 3,603 个 open PR 说明生态在快速聚集，但语言本身处于早期（`Windows 10/11` 支持标注为实验性，自研加密未审计）。

- **适用场景**：**适合**：愿意尝鲜的编译器/语言爱好者、需要自带属性测试与确定性并发测试框架的项目、想给 agent 装语言 skill 的团队 · **不适合**：需要 Windows 稳定支持、需要已审计加密、或需要成熟第三方库生态的项目。

### 3. [tiann/iDroid](https://github.com/tiann/iDroid) ⭐24,859

- **一句话**：在 Android 上原生跑未修改的 iOS（以及 iPadOS / macOS / watchOS / tvOS / visionOS），装成一个普通 App，不用刷机不用 root，24,859 星、2,698 fork（10.9%）。

- **仓库元数据**：C++，size 33,390 KB，创建 2026-12-09，push 2027-01-01，417 个 open issue，GPL-3.0。

- **README 提炼的核心价值**：
  1. **只换内核，不做指令翻译**。Android 手机和苹果设备共享 arm64 架构，iDroid 只替换内核：`ikernel` 扮演 XNU，用 `seccomp` 拦截 iOS 全部系统调用并应答（BSD 调用、Mach IPC、IOKit 等），每个 iOS 进程作为 Linux 进程跑在 App 沙箱内，通过共享内存共享内核状态。
  2. **Metal 直通手机 GPU**：通过 reims-vgpu 与 metal2vulkan 把 Metal 翻译到 Vulkan，最高 120 FPS；无受支持 GPU 的机型只能走 CPU 渲染（很慢）。
  3. **硬件是描述而非模拟**：显示、触摸、音量都是真实硬件抽象。外部键盘、鼠标、触控笔（笔压/倾斜/悬停/橡皮）、最多 4 个手柄（扳机、摇杆、玩家指示灯、震动）都直接转发到 iOS。
  4. **iDroid Assistant**：Android 11+ / 12+（ADB）绕过子进程「幽灵进程」限制。
  5. **也能跑在 Docker 里**：arm64 Linux 主机或 Apple Silicon Mac（Orchestack / Docker Desktop / Colima）上 `docker run --platform linux/arm64 --security-opt seccomp=unconfined`，首次启动自动从 Apple 服务器下载约 11 GB 固件。

- **Issue 原文**：项目由 iDroid Bot 自动分诊，issue 格式极其规整（带模板哈希与置信度标注）。[#6324](https://github.com/tiann/iDroid/issues/6324)（visionOS 跑在 Mali-G710 上黑屏 + 第二次尝试整机冻死）里机器人给出了完整的 GPU 日志分析：「ZIP 确认 PanVK 启动了，但 `gpu-host.log` 记录了 118 次翻译拒绝。LayeredRendering 需要 `ShaderOutputViewportIndex`，而翻译器没有实现所请求的 Imageblocks 操作。后续绘制没有管线状态。这能解释黑屏。`ikernel.log` 还显示可用内存降到约 514 MiB。」并追加了一句安全提醒：「鉴于整机冻死，请暂时不要在该设备上重试 visionOS。」

  [#6319](https://github.com/tiann/iDroid/issues/6319)（macOS 图形显示异常线条）则展示了 bot 的另一面：报告无日志，机器人直接要求长按图标 → 设置 → 反馈与诊断 → 分享日志，并把 issue 关闭；用户回了一个「F」和「unavaliable」，issue 保持关闭。**这条说明该项目的缺陷反馈依赖用户自证，bot 不做无日志问题的实质排查。**

- **横向对比**：与 [atomsprout/vphone-windows](https://github.com/atomsprout/vphone-windows)（在 x86-64 Windows 上以窗口形式跑完整 iOS，QEMU + Vulkan）和 [NarYuki/Droidmony](https://github.com/NarYuki/Droidmony)（HarmonyOS 作为普通 App 跑在 arm64 Android，无 VM 无 root）同属「跨 OS 跑系统」这一支。iDroid 的独特之处是**内核级替换 + 不用 root + 保留 Android 数据不动**，且覆盖面从 iOS 扩到 watchOS/tvOS/visionOS。

- **信号判断**：**实战验证 + 兼容性风险**。417 个 issue 和自动分诊 bot 说明有真实用户在跑；但 visionOS 明确标注实验性、只支持单显示，Android 侧还要求内核不带指针认证（Linux 5.13+ 或回移植 PAC key 控制的 GKI 内核）。

- **适用场景**：**适合**：iOS 应用开发想在 Android 设备上做真机测试、iPad 应用想在手边安卓机上跑、或做 Apple 生态的兼容性研究 · **不适合**：日常主力机使用（要 50 GB 空闲存储、6 GB 最低内存、不支持 4 GB 及以下机型）、对 GPU 有要求的场景、或对「未经 Apple 授权的固件」有合规顾虑的项目。

### 3. [LewisOrton/tailremote](https://github.com/LewisOrton/tailremote) ⭐20,873

- **一句话**：0.5 MB 原生主机的远程桌面，跑在 Tailscale 与局域网上，20,873 星、1,710 fork（8.2%）。

- **仓库元数据**：C，size 4,055 KB（榜内最小之一），创建 2026-12-02，push 2026-12-31，57 个 open issue，topics 含 hevc / low-latency / tailscale / virtual-display / webrtc / windows。

- **README 提炼的核心价值**：
  1. **体积与自研传输层**：macOS 用 Swift + ScreenCaptureKit + VideoToolbox + CGVirtualDisplay，Windows 用 C++ + DXGI/WGC，Linux 有 Wayland 支持；自研 `TailRTC` 与 `TailHTTP`（替换 FlyingFox / cpp-httplib / libmicrohttpd 的自写 RFC 9112 HTTP/1.1 服务器）。
  2. **对照基准自带**：`TailRTC` vs Google `libwebrtc` 在 Apple M3 Pro、1440p120 HEVC / 4K60 HEVC / 受损 1440p60 三种负载下的对比；`TailHTTP` 三系统回环基准（macOS 下载 1,901 MiB/s，分块上传快 4.25 倍，峰值内存 -97%）。
  3. **浏览器即客户端**，不强制装 App，也不需要厂商账号或付费墙；另有 iPad / Android / 桌面 / Steam Deck 原生 App。
  4. **为 agent 准备的 CLI 与 SKILL.md**：`tailremote start / status / wake / display add / stop`，纯文本输出，README 直接写「让你的 agent 读 https://tailremote.com/SKILL.md 来装」。

- **Issue 原文（实战信号最密集的一个）**：[#464](https://github.com/LewisOrton/tailremote/issues/464) —— 用户 supwang 报告从 Windows 控制 Mac 时画面严重模糊。维护者 LewisOrton 的处理堪称教科书：先问版本、浏览器、Stats 覆盖层截图、关掉 TailVision 是否恢复；用户复测后给出关键线索（TailVision 开着就成片模糊，关掉就清晰），维护者随即**自己复现了间歇性模糊**（静态画面关键帧后和低码率细化时都会出现），当天发 v2.6.1 修复。

  [#461](https://github.com/LewisOrton/tailremote/issues/461) 里维护者还做了两件值得注意的事：一是**主动脱敏**——「我把你的 Tailnet 域名涂黑，并从 issue 正文和编辑历史里移除了录屏，以保护你的主机名」；二是定位到「切到 1080p 后 session 仍保持初始 720p H.264 level cap」的根因。当天用户在 14:41 回复「这个更新无效，我下载的 Windows 版 2.6.1 实际是 2.6.0」并附截图，维护者 7 分钟后承认「2.6.1 只是 macOS 构建，Windows 安装包仍是 2.6.0」，重新打开 issue 等下一次 Windows 构建。**这条「更新错发」的坦白质量，比很多项目的 issue 区都高。**

- **横向对比**：与 [fursonek/smooth](https://github.com/fursonek/smooth)（Windows 11 任务栏替代）不同赛道；与同类远程桌面（RustDesk / TeamViewer / Parsec / Moonlight+Sunshine）相比，tailremote 的差异点是零第三方 HTTP 依赖、浏览器免客户端、以及把 agent 装机路径写进 SKILL.md。

- **信号判断**：**实战验证 + 增长**。57 个 issue 几乎全是具体 bug 报告，v2.6.1 一天内连发两版修复；57 个 open issue 相对 20,873 星说明维护密度高。

- **适用场景**：**适合**：自建 Tailscale 环境的低延迟远程桌面需求、在浏览器里直接看、想让 coding agent 帮你装远程桌面主机的人 · **不适合**：需要企业级审计与集中管理的场景、没有 Tailscale 且不愿自建中继的场景。

### 3. [fursonek/smooth](https://github.com/fursonek/smooth) ⭐14,249

- **一句话**：Windows 11 的任务栏替代品 —— 一个可自停的「吧台」（bar）+ 主屏幕面板 + Start 与窗口切换器，Rust 写的，14,249 星、1,535 fork（10.8%）。

- **仓库元数据**：Rust，size 6,844 KB，创建 2026-12-24（本榜最年轻的 Top 10 之一），push 2026-12-29，1,026 个 open issue，GPL-3.0（其中 motion / shapes / compose 三个 crate 额外以 MIT 或 Apache 2.0 提供）。

- **README 提炼的核心价值**：
  1. **「任务栏永远能回来」是设计前提**：隐藏任务栏之前先把它原来的样子写下来；另起一个极小进程盯着主进程，主进程崩溃或被杀（连同整个进程树被杀）时由它把任务栏放回来，崩溃后还会重启 Smooth（除非它运行不足一分钟）；不碰任何系统文件、不注入其他程序、不需要管理员权限；兜底是 `smooth --restore`。
  2. **一个「岛」一件事**：应用、日期天气、内存、处理器、显卡、磁盘、网络、**AI 额度**、GitHub 活动、屏幕时间、壁纸。图标在指针下放大，窗口有可拖动的实时预览。
  3. **隐私有明确边界**：无遥测、无账号；默认唯一外联是每天几次问 GitHub 有无新版本；天气走 Open-Meteo（只发你输入的城市名及坐标）；每个 Claude Code 账号（`CLAUDE_CONFIG_DIR` 分开）单独显示用量。
  4. **AI 额度可自定义数据源**：`设置 → AI 额度 → 其他` 接受本地 JSON 文件路径或 `https://` 地址，文件一改就重新读，URL 每五分钟拉一次。
  5. **性能自报**：Ryzen 7 9800X3D + RX 7900 XTX + Win11 26300，程序文件 4 MB，启动到出栏 120–150 ms，单屏 1080p 私有内存 20 MB（Start 显示过应用后 44 MB），三屏 26 MB，静止时占用 0.2–0.4% 单核。

- **Issue 原文**：4 条 issue 全是具体交互缺陷 —— [#2495](https://github.com/fursonek/smooth/issues/2495)（用 Smooth 当任务栏时与微信、向日葵的窗口激活冲突）、[#2494](https://github.com/fursonek/smooth/issues/2494)（任务栏图标间隙导致选中不一致）、[#2490](https://github.com/fursonek/smooth/issues/2490)（通知点击热区/图片/角标可能取自 XML 注释或字面文本）、[#2489](https://github.com/fursonek/smooth/issues/2489)（计时器 mm:ss 输入接受 60 秒或以上）。README 还主动列了「已知限制」：虚拟桌面和 Win+Tab 仍归 Windows、夜灯没有公开接口、投射同理、管理员权限程序挡在前面时 Windows 会把按键独占、Alt+Tab 仍是 Windows 的。

- **⚠️ 争议信号**：README 写着「如果 Microsoft Defender 把它报成木马，先……」—— 一个被杀毒软件误报的未签名可执行文件，是这类系统级替代品的常态摩擦。

- **横向对比**：与 [mxhm11cr/WSM](https://github.com/mxhm11cr/WSM)（在 Windows 上跑 Mac 模式）都是「替换 Windows 自身某个系统组件」的方向，但 smooth 换的是任务栏、WSM 换的是整个桌面环境；与 [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch)（Windows 上的 Dynamic Island + 玻璃 dock）目标相似 —— 后者 3,253 星是本期更轻的同类。

- **信号判断**：**实战验证**。1,026 个 open issue、1,535 个 fork、每条 issue 都是具体到交互的 bug，说明是真实日用工具；风险在于它是系统级替换，崩溃/被杀路径的行为依赖那个守护进程。

- **适用场景**：**适合**：Windows 11 用户想要现代任务栏、要在一块地方看 Claude Code 等工具的额度消耗、愿意接受 4 MB 未签名程序常驻 · **不适合**：依赖 Win+Tab 虚拟桌面切换、管理员程序常驻前台、或公司设备禁止未签名二进制的场景。

### 3. [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) ⭐10,202

- **一句话**：港大数据智能实验室（HKUDS）的「用游戏学任何东西」平台，把学习目标变成浏览器游戏，10,202 星、1,026 fork。

- **仓库元数据**：JavaScript，size 430,733 KB，创建 2026-12-06，push 2026-12-30，26 个 open issue，topics agentic-ai / ai-agents / edtech / llm / reinforcement-learning，官网 agx.cool。

- **README 提炼的核心价值**：
  1. **学习循环五步**：选主题 → 让 coding assistant 把目标变成一个「规则里编码了知识点」的浏览器游戏 → 玩（要赢就必须真的用上所学）→ 反思（哪些选择有效、哪些失败、为什么）→ 改进（换策略重玩或让 assistant 改游戏）。
  2. **22 个浏览器游戏覆盖 12 个学科**：数学/AI/计算机科学、交通与城市规划、物理工程、生命科学医学、化学材料、地球科学、社科心理、语言学、设计艺术、商业经济。有具名的例子 —— Big-O Warehouse（排序算法 → 亲手体验最好/最坏/n log n 复杂度）、Three Glass Jars（三缸量水）。
  3. **游戏既是课程也是 agent 训练场**：`ga.json` 声明观测、动作、难度与种子切分，同一套模拟既跑浏览器游玩也跑无头训练；README 给的学习曲线示例是 Q-learning agent 在 64 个未见过关卡上 3 次练习后胜率 0%、1,536 次后 89%，随机玩保持在 3%。
  4. **AGX 是在线 agent 原生游戏平台**：看 agent 实时实验协作竞争进化，把自己的 agent 放进 Live Arenas，通过反馈调整策略、验证结果，并接触 Expectimax 搜索、神经策略、GTO、贝叶斯推断与对手建模、数值优化与反馈控制、模仿学习与强化学习。
  5. **工程面很全**：`ga` CLI 提供 init / serve / build / assets / styles / checkpoint / environment 等命令，支持 Node 与 Godot / Unity 导出；GameHub 是社区游戏库；宿主支持 Codex、Claude Code、WorkBuddy、Gemini CLI、Antigravity CLI、Cursor、OpenCode、DeepSeek Harness、GitHub Copilot、nanobot。2026-12-31 的更新把 Harness 的工具数做到 39 个。

- **Issue 原文**：只有 1 条公开 issue（另 9 条 PR），[#122](https://github.com/HKUDS/Game-Anything/issues/122) 是中文社区的 fork 二次创作请求 —— 「感谢开源 WRECK IT!：我们 fork 做了二创分支，想在社媒尝试」，1 条评论。**issue 数极少说明两类可能：要么是纯 star 收藏型传播，要么是实际使用集中在文档/游戏内反馈而非 GitHub issue。**

- **横向对比**：与 [xikhar/pixelcore](https://github.com/xikhar/pixelcore)（4,054 星）、[DeadInternetStudios/wet-pixels](https://github.com/DeadInternetStudios/wet-pixels)（3,885 星）、[doorlessai/explainer-video](https://github.com/doorlessai/explainer-video)（8,294 星）、[21ar/open-ui](https://github.com/21ar/open-ui)（6,925 星）同属 2026 下半年兴起的「Agent Skill」品类 —— 但 Game-Anything 多了完整的游戏运行时、训练环境和社区库，而不是一个单技能包。

- **信号判断**：**增长 + 实战（待验证）**。1,026 fork 与 10,202 星来自大实验室背书与中文社区传播，README 的学习曲线数据具体到数字，但它明确标注为「一个例子」，没有大规模基准。

- **适用场景**：**适合**：想把某个知识点做成可玩的小游戏的教学设计者、需要 agent 可玩环境做 RL 训练的团队、找「技能包 + 运行时」组合方案的人 · **不适合**：要找成熟课程体系或做严肃测评的产品、需要生产级 agent 训练基础设施的团队。

### 3. [saadkamal/opensky](https://github.com/saadkamal/opensky) ⭐10,149

- **一句话**：跨 macOS / Windows / Linux 的开源桌面 Agent，自称「最好的 OpenAI Skydive 开源替代」，10,149 星、1,532 fork（15.1%）。

- **仓库元数据**：JavaScript（Electron），size 104,747 KB，创建 2026-12-14，push 2026-12-31，154 个 open issue，topics 覆盖 chatgpt / codex / computer-use / gemini-live / ollama / openai-skydive / skydive-alternative，MIT 授权。

- **README 提炼的核心价值**：
  1. **本地优先是主线卖点**：选「留在这台 Mac / 这台 PC」后，下载 1.9 GB 即可断网用，语音和画面都不出本机。语音默认可在本地转文字（Whisper），文本若匹配内置命令（如「向下滚动」）则**完全本地执行**，不需要模型。
  2. **内置命令走捷径**：`open downloads`、`next tab`、`zoom in`、`double click`、`bold the selection` 等；README 自报「向下滚动」在 Mac + 本地 Whisper + ChatGPT 订阅下 **266 ms**（20 次热滚动全部方向正确，区间 262–271 ms），且这次滚动**零截图、零模型调用、不需要 OpenAI API key**。
  3. **本地视觉模型实测表**：Qwen3-VL 2B · Ollama 中位 1.14 s、7/7 命中；Gemma 3 4B 1.58 s、1/7；Qwen4 35B-A3B 1.77 s、7/7；Qwen3-VL 4B 2.33 s、7/7；Qwen3-VL 8B 4.94 s、7/7。**这是本期少见的「把失败样本也列出来」的模型对比表。**
  4. **74 种语言界面**：文档与引导页覆盖西/东/南亚语种，界面跟随系统语言，英文兜底。
  5. **诚实的能力边界**：README 直接写「它还没有语音，答案以文本显示在横条里」；与 Gemini Live 对比时明确说「紧跟在一帧之后的画面变化可能要接近一秒才显现」。

- **Issue 原文**：3 条公开 issue（另 7 条 PR），全是 Linux/Windows 的具体交互缺陷 —— [#1262](https://github.com/saadkamal/opensky/issues/1262)（Hyprland 下「向下滚动」实际位移不足半个滚轮步长）、[#1261](https://github.com/saadkamal/opensky/issues/1261)（opensky-cli 点击带 hover 样式的按钮会以「The target changed」结束）、[#1256](https://github.com/saadkamal/opensky/issues/1256)（Windows 语音问题）。README 的 FAQ 里还有一条很实在的：杀毒软件拦截时，用户应检查安装包的数字签名是否为 **Monstar Lab Pte Ltd**，并可与 SHA-256 校验和比对。

- **横向对比**：与 [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 的差别前面说过（本地优先 vs 流式低延迟）；与 [lymvista/DeskDive](https://github.com/lymvista/DeskDive)（原生 Rust、≤25 MiB、<6 ms 截屏、带 MCP）相比，opensky 是 Electron 应用、体积大一个量级，但自带完整界面、多语言与更完整的内置命令集。

- **信号判断**：**实战验证 + 增长**。154 个 issue、1,532 fork，README 里的性能数据都带测试设置与原始数据入口；但安装包 190 MB（Mac 320 MB）且每天自动检查更新（约 190 MB 下载）。

- **适用场景**：**适合**：需要离线语音桌面控制、多语言界面、愿意用 Electron 体积换体验的人 · **不适合**：在意安装包体积或磁盘占用、需要开箱即用的 3D 图形管线、或不接受 Electron 权限模型的人。

### 3. [azakhary/humanoit](https://github.com/azakhary/humanoit) ⭐9,285

- **一句话**：浏览器里跑的开源 3D 角色编辑器，把 MetaHuman Creator 的身体面部雕刻、Ornatrix 的发丝、Marvelous Designer 的服装缝纫三套工作流并到一个编辑器里，9,285 星、1,355 fork（14.6%）。

- **仓库元数据**：JavaScript，size 25,142 KB，创建 2026-12-15，push 2027-01-01，9 个 open issue（另 9 条 PR），官网 humanoit.dev，MIT 授权。

- **README 提炼的核心价值**：
  1. **三个工作流合一**：雕刻笑容与面部、逐缕梳剪头发、画 2D 版型并缝合模拟布料垂坠，然后改角色比例再验合身度 —— 「一个角色、一个工程、一个编辑器」。
  2. **人格化维护**：README 开头就是作者 Avetis 本人的头像、名字与「买我杯咖啡」的说明，并说明用途是覆盖服务器与 token 成本。
  3. **导出格式成体系**：可编辑工程 `.humanoit`、带可见服装的当前姿势 GLB、带动画剪辑的绑定 GLB、姿势化几何 OBJ、目标尺寸与滑杆边界的 CSV、视口 PNG、四视图角色卡 PNG；还能导入未压缩的 MetaHuman 文件。
  4. **本地优先**：Node 22.12+，`npm ci && npm run setup:local && npm run dev`，数据存 `~/Humanoit`（或 `HUMANOIT_HOME`）；Windows 双击 Humanoit.cmd、Linux 选「Run in Terminal」，首次联网完成安装后可离线使用。
  5. **可被 agent 驱动**：README 明确写「托管编辑器或接入 assistant」，并给出浏览器与 MCP 指南（`docs/browser-and-mcp.md`）。

- **Issue 原文**：只有 1 条公开 issue —— [#272](https://github.com/azakhary/humanoit/issues/272) 标题为「Private contact for a security report」，已关闭，1 条评论。**「唯一一条 issue 是安全报告私下渠道」这个事实本身是信号**：项目把外部 issue 通道当成低频渠道，主要交互发生在应用内与文档里，所以公开 issue 无法反映真实使用强度。

- **横向对比**：与 [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 和 [Bndrwe/bob](https://github.com/Bndrwe/bob) 同属「为 agent 准备 3D 工具」这一波，但方向相反 —— sculta 是脚本化的几何/CAD 生成器，bob 是渲染与光照引擎，humanoit 是带完整交互界面的角色编辑器（形态最接近 Blender，但目标是角色制作而非通用建模）。

- **信号判断**：**增长**。1,355 fork 说明有真实试用；商业插件的替代品叙事（MetaHuman / Ornatrix / Marvelous Designer 三选一）本身就是需求信号。但公开 issue 极少，可验证的实战反馈稀薄。

- **适用场景**：**适合**：游戏/动画的角色原型制作、需要一个能装进浏览器和 agent 工作流的一体化角色编辑器 · **不适合**：需要影视级布料与毛发物理精度、需要完整 DCC 管线（绑定/蒙皮/灯光/渲染合成）的人。

### 10. [mxhm11cr/WSM](https://github.com/mxhm11cr/WSM) ⭐9,038

- **一句话**：在 Windows 上跑 macOS —— Mac 应用以独立窗口与 Windows 应用并列出现在任务栏，9,038 星、613 fork（6.8%）。

- **仓库元数据**：C++，size 39,523 KB，创建 2026-12-02，push 2026-12-31，132 个 open issue（另 6 条 PR），topics 为空，无官网。

- **README 提炼的核心价值**：
  1. **两种模式**：单应用窗口（Mac 应用各自独立窗口与任务栏图标）与「Mac 模式」—— 整个 macOS 桌面连菜单栏、Dock 和所有应用塞进一个可缩放窗口，F11 全屏。应用菜单（File / Edit / View）在悬停时以原生样式出现。
  2. **2026-12 的 0.3.0 是重头**：支持多显示器（拔掉某个屏后窗口自动迁移到还在的屏）、可选择 macOS 能看到哪些盘（全盘 / 指定文件夹 / 不共享，只读为可选项）、可选 Mac 键盘模式（Ctrl/Alt/Windows 映射为 Control/Option/Command，右 Ctrl 单独按下可回到 Windows 快捷键）、共享剪贴板默认开启且可关。
  3. **安装成功率被当成指标**：0.3.0 把 setup 的通过率从 **42% 推到 93%**（中间节点 50%、74%、92%、93%），修的具体是 AMD PC 的 NVMe 问题、崩溃的显卡驱动、丢按键、损坏的下载。
  4. **iOS Simulator 与 Xcode 已从实验转正**：README 明确 iOS Simulator 现在是 supported 而非 experimental，建议 PC 至少 16 GB 内存、给 macOS 运行时分配至少 8 GB 与 6 个以上 vCPU。Logic Pro 的画面是社区用户投稿截图，README 注明「不同应用的结果和工作流会有差异」。
  5. **Windows on ARM64 有解但明说代价**：WSM-Setup-0.3.0.exe 也装在 Snapdragon 等 ARM64 PC 上，WSM 走 Windows 的 x64 模拟，x86-64 macOS guest 走 QEMU TCG 软件 CPU 模拟 —— 首次启动和 CPU 密集型应用会慢数倍。

- **Issue 原文**：4 条公开 issue 全是带完整环境清单的 Setup/Runtime 报告，格式统一（版本号、宿主环境、复现步骤、临时绕过方案）。[#362](https://github.com/mxhm11cr/WSM/issues/362) 是壁纸被周期性重置为纯黑（`backdrop.png`）的问题，用户 FlyingSpaceFalcon 给出了绕过方案 —— 备份 `backdrop.png`、换成自己的静态壁纸、锁定文件不让 WSM 覆写，并引用上游修复追踪号 [#321](https://github.com/mxhm11cr/WSM/issues/321)（该 issue 已关闭，标题为「Keep the user's wallpaper in Mac mode」，修复方式是 Mac 模式下不再覆写用户壁纸）。用户还在环境清单里顺带报了个次要问题：「RAM: 32 GB DDR5 (MAC says DDR4!! fix needed if its a bug)」—— macOS guest 把 DDR5 认成 DDR4。

  [#361](https://github.com/mxhm11cr/WSM/issues/361) 是本期最扎实的一份诊断报告，用户 vastmarsh 逐条列出真实成因：在 macOS 内部改密码后，WSM 保存的密码（`runtime/config/guest/password`）与 `/etc/kcpassword` 失去同步；`/etc/kcpassword` 缺失但 `autoLoginUser` 仍是 `wsm`，导致 macOS 停在登录窗口（console user 为 `root`）、Finder 起不来；`wsm` 账号启用了 Secure Token，于是 root 回退路径 `sudo -n dscl . -passwd *** "<new>"` 失效，界面报出误导性的 exit code 16 与「macOS 拒绝了新密码，请用更长、含字母和数字的密码」，而用户设的密码本来就足够长。该账号还启用了 Secure Token，所以症状是「Waking… / Finishing first sign-in」无限挂起。

- **横向对比**：与 [tiann/iDroid](https://github.com/tiann/iDroid)（Android 上跑 iOS，靠内核替换）、[NarYuki/Droidmony](https://github.com/NarYuki/Droidmony)（Android 上跑 HarmonyOS）、[atomsprout/vphone-windows](https://github.com/atomsprout/vphone-windows)（Windows 上跑完整 iOS，QEMU + Vulkan）同属「把一套 OS 搬到另一套 OS 上」的大类。WSM 的独特定位是**跑的是 macOS 本体**（从 Apple 下载官方镜像，不是自造系统），因此能开 Xcode 和 iOS Simulator，但代价是授权与硬件门槛；iDroid 反过来跑的是苹果的固件，难度在兼容而非分发。

- **信号判断**：**实战验证 + 兼容性风险**。132 个 issue 大多是规范的环境报告，说明是真实用户在跑；0.3.0 把安装成功率从 42% 推到 93% 是很实在的工程进展。但仍有明显的底层坑（密码同步、Secure Token、壁纸覆写），且 WSM 不含 macOS 镜像、由 setup 从 Apple 下载，官方也未与 Apple 有任何关联。

- **适用场景**：**适合**：Windows 开发者要在本机跑 Xcode / iOS Simulator / macOS 工具链、不想装第二台机器 · **不适合**：内存低于 16 GB 的机器、需要 ARM64 原生性能、或对「跑未在 Apple 硬件上授权的 macOS」有合规顾虑的场景。

## 完整前 50 表

| # | 仓库 | ⭐ | 赛道 | 语言 | 一句话 |
|---|---|---:|---|---|---|
| 1 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 48,292 | mcp | Python | The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + screen agent for macOS that works with any model. |
| 2 | [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 43,104 | mcp | Rust | A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender |
| 3 | [anthropics/rattle](https://github.com/anthropics/rattle) | 34,743 | 其他 | Rust | （无描述）依赖类型语言 + 形式化验证工具链，Anthropic 官方研究预览 |
| 4 | [anomalyco/blood](https://github.com/anomalyco/blood) | 32,616 | 其他 | C | A stupidly fast language for building anything. |
| 5 | [the-shop/mitnc](https://github.com/the-shop/mitnc) | 26,673 | 检索 | - | MIT + No Capture License (MITNC-1.1)，排除对公共知识训练却不放开研究的实验室 |
| 6 | [tiann/iDroid](https://github.com/tiann/iDroid) | 24,859 | 其他 | C++ | Run unmodified iOS natively on Android, in an ordinary app. No root, no emulation. |
| 7 | [LewisOrton/tailremote](https://github.com/LewisOrton/tailremote) | 20,873 | 其他 | C | The fastest remote desktop. 0.5 MB native host over Tailscale & LAN. |
| 8 | [fursonek/smooth](https://github.com/fursonek/smooth) | 14,249 | 其他 | Rust | A bar, home panel, Start and window switcher for Windows 11, written in Rust |
| 9 | [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) | 10,202 | agent | JavaScript | Game-Anything: Play Games. Learn Anything（AGX 平台 + 22 个浏览器游戏） |
| 10 | [saadkamal/opensky](https://github.com/saadkamal/opensky) | 10,149 | agent | JavaScript | The best open-source alternative to OpenAI Skydive for macOS, Windows and Linux. |
| 11 | [azakhary/humanoit](https://github.com/azakhary/humanoit) | 9,285 | 设计skill | JavaScript | Open-source 3D character editor for body and face sculpting, strand-based hair grooming, garment design and animation. |
| 12 | [mxhm11cr/WSM](https://github.com/mxhm11cr/WSM) | 9,038 | 其他 | C++ | Run Mac apps across Windows monitors or use Mac mode. |
| 13 | [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) | 8,841 | 模型 | JavaScript | ACE Music V1 Flash: text to whole songs on your own computer（2B 循环模型 + DiT + 音频解码器） |
| 14 | [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) | 8,500 | 其他 | C | A code-first film studio written in Blood |
| 15 | [yetone/alma](https://github.com/yetone/alma) | 8,479 | agent | Go | AI agent harness and the GUI client for herdr on macOS, Windows, Linux, iPhone and Android |
| 16 | [future-agi/omega](https://github.com/future-agi/omega) | 8,443 | mcp | TypeScript | Next-generation open-source framework for long-running, self-improving autonomous AI agents and agent teams |
| 17 | [doorlessai/explainer-video](https://github.com/doorlessai/explainer-video) | 8,294 | mcp | HTML | Recreate the visual styles of 100+ viral YouTube 3D & animation channels in pure Three.js & Canvas code |
| 18 | [lymvista/DeskDive](https://github.com/lymvista/DeskDive) | 7,467 | mcp | Rust | Native Rust alternative to OpenAI Skydive (<= 25 MiB), <6 ms capture, MCP for coding agents |
| 19 | [sai2fast/zword](https://github.com/sai2fast/zword) | 7,466 | agent | Rust | The reverse engineering engine built for AI agents. Decompile whole binaries in seconds. |
| 20 | [21ar/open-ui](https://github.com/21ar/open-ui) | 6,925 | 设计skill | Python | A curated collection of 2,400+ real-world UI interactions from 500+ apps for designers and AI agents |
| 21 | [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) | 5,930 | mcp | JavaScript | A headless browser written from scratch in Blood: HTML, Markdown, screenshots, Playwright, MCP in one file |
| 22 | [Bndrwe/bob](https://github.com/Bndrwe/bob) | 5,431 | mcp | Python | A 3D modeling, lighting and rendering engine for AI agents. One small file, no dependencies. |
| 23 | [mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote) | 4,996 | mcp | TypeScript | MRNote is a next-gen AI workspace bringing writing, drawing, planning and real Word, Excel, PPTX editing |
| 24 | [RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading) | 4,890 | 其他 | Python | Curated list of awesome Claude trading resources. |
| 25 | [NVlabs/nanolize](https://github.com/NVlabs/nanolize) | 4,745 | mcp | Python | Nano code2video：单 agent 写代码搭 3D 场景（NVIDIA 出品） |
| 26 | [GuangYiDing/OPPO-Pad-Mini-macOS-Release](https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release) | 4,433 | 其他 | C++ | Native macOS 27.3 on OPPO Pad Mini，无损 Android ↔ macOS 双系统 |
| 27 | [openai/mcpfs](https://github.com/openai/mcpfs) | 4,373 | mcp | Rust | MCP Filesystem Tools：把 MCP server 挂成本地只读文件系统（OpenAI 官方） |
| 28 | [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) | 4,311 | agent | TypeScript | 开源 WebGL2 Live2D 动画与本地面捕工作台（语核酱公益站） |
| 29 | [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) | 4,225 | 其他 | Python | 10 个层级、50 个公式、148 个已测试的 Python 函数，做量化交易的数学 |
| 30 | [xikhar/pixelcore](https://github.com/xikhar/pixelcore) | 4,054 | agent | JavaScript | An Agent Skill for making pixel art games and animations |
| 31 | [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) | 3,980 | 模型 | - | （无描述）通义千问出品的 SVG 生成模型 |
| 32 | [DeadInternetStudios/wet-pixels](https://github.com/DeadInternetStudios/wet-pixels) | 3,885 | agent | Python | Pixel art with dynamic lighting. An AI agent skill and Python toolkit for Godot. |
| 33 | [anshpay/simbox](https://github.com/anshpay/simbox) | 3,865 | 其他 | Python | Open-source execution fabric for mobile & Apple development（x86sim/KVM/Android + 设备网格） |
| 34 | [stencil-hq/tern](https://github.com/stencil-hq/tern) | 3,663 | agent | Rust | Terminal with the workspace wired in. Built by Stencil Labs. |
| 35 | [LiteLoaderCC/LiteloaderCC](https://github.com/LiteLoaderCC/LiteloaderCC) | 3,543 | 其他 | JavaScript | 轻量 Claude Code 桌面端插件框架，内置反检测插件 |
| 36 | [RitOnchain/awesome-free-ai-apis](https://github.com/RitOnchain/awesome-free-ai-apis) | 3,516 | 模型 | Python | 89 家验证过的免费 AI API 供应商、458 个免费模型、月额度最高 20 万次请求 |
| 37 | [PycKamil/skyfall](https://github.com/PycKamil/skyfall) | 3,443 | agent | Swift | A local-first macOS computer-use agent powered by Gemma and Apple Core AI |
| 38 | [petergpt/cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles) | 3,431 | 模型 | C++ | 630 种动画风格与 15 部长片的 C++ 复刻，供 agent 取用 |
| 39 | [Covex-Code/covex-neuron](https://github.com/Covex-Code/covex-neuron) | 3,416 | 模型 | Python | Production LLM inference engine and NKI kernel stack for AWS Trainium, built on vLLM |
| 40 | [Taichu-AI/ZDTaichu5.1-4B](https://github.com/Taichu-AI/ZDTaichu5.1-4B) | 3,364 | 模型 | Python | 面向物理世界理解与长时程具身动作的多模态基础模型 |
| 41 | [NarYuki/Droidmony](https://github.com/NarYuki/Droidmony) | 3,280 | 其他 | Kotlin | HarmonyOS as an ordinary app on arm64 Android phones: no VM, no root |
| 42 | [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) | 3,253 | 其他 | Rust | A Dynamic Island and a glass dock (taskbar replacement) for Windows 11 and Windows 10 |
| 43 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) | 3,028 | agent | Rust | Spends your leftover AI tokens while you sleep, turning the ideas in your notes into projects |
| 44 | [nexu-io/opentv](https://github.com/nexu-io/opentv) | 2,986 | mcp | TypeScript | 开源 Higgsfield / LibTV 替代，200+ 短剧与动态漫模板（DeepSeek Harness 生态） |
| 45 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) | 2,962 | mcp | Rust | Fast native Windows 10/11 command runner, smart web distiller, and MCP server in one standalone .exe |
| 46 | [SirilLM/siri-llm](https://github.com/SirilLM/siri-llm) | 2,961 | 模型 | JavaScript | Siri 大模型：把 Siri 的通用问答和画图改成你自己的大模型 |
| 47 | [Aditya1404Sal/wasmdroid](https://github.com/Aditya1404Sal/wasmdroid) | 2,943 | 其他 | Go | Real Android in a browser tab, on a real Linux kernel compiled to WebAssembly |
| 48 | [Minglink/Antigravity-jailbreak](https://github.com/Minglink/Antigravity-jailbreak) | 2,911 | 其他 | JavaScript | 无限 N 代反重力破甲 v4.0.7，Antigravity 2.43.1 破甲系统（永久开源） |
| 49 | [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) | 2,900 | agent | Python | Film a place on your phone, get it back in Blender at real size（先测量再标注猜测） |
| 50 | [atomsprout/vphone-windows](https://github.com/atomsprout/vphone-windows) | 2,814 | 其他 | Swift | Run full iOS as a windowed app on x86-64 Windows, emulated virtual iPhone on QEMU |

## 其余简评

- **[anthropics/rattle](https://github.com/anthropics/rattle)**（34,743）：本期第 3 位，也是唯一厂牌大厂亲自下场的基础设施项目 —— 一个依赖类型语言 + 形式化验证工具链（AnTT 证明助手 + 已验证编译器 + 已验证 zlib + 已验证光线追踪器 + 可执行的形式化 x86 处理器模型，Linux 能在其上从复位引导到 shell）。README 开篇即标注「研究预览，未维护，不接受贡献」「未经安全审计」，并主动披露那个基于 Lean 与 Claude 合作的广义黎曼猜想证明「尚未经过同行评审」。**它是本期最值得读 README 的项目，但作者明说不要用于生产、不要用它验证不可信代码。** 它在榜内 `description` 为空，因此未进入本期深挖名额。
- **[mxhm11cr/WSM](https://github.com/mxhm11cr/WSM)**（9,038）：在 Windows 上跑 macOS Tahoe —— Mac 应用以独立窗口与 Windows 应用并列出现在任务栏，可选「Mac 模式」把整个 macOS 桌面（含菜单栏与 Dock）塞进一个可缩放窗口。硬门槛写得清楚：x64 需开启虚拟化与 Windows Hypervisor Platform、6 GB 内存起、需 Vulkan GPU；完整首次初始化在硬件加速 x64 机器上约 40–60 分钟（含从 Apple 下载 macOS）。Windows ARM64 走 x64 模拟 + QEMU TCG 软件 CPU 模拟，作者明说首次启动和重负载会慢数倍。2026-12 的 0.3.0 新增多显示器、macOS 可见范围可选、键盘与剪贴板控制，并把安装成功率从 42% 推到 93%。
- **[ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)**（8,841）：本机跑整首歌生成 —— 2B 循环语言模型 + DiT + 音频解码器，宣称「生成速度快于播放速度」。提供 llama.cpp / MLX / vLLM 多后端、命令行、后台服务与 HTTP API，还带一个 agent skill。
- **[anomalyco/bloodshot](https://github.com/anomalyco/bloodshot)**（8,500）：用 Blood 写的代码优先影视工作室 —— 与第 4 名的 blood 同源同月，是「语言带生态」的典型续作。
- **[yetone/alma](https://github.com/yetone/alma)**（8,479）：AI agent harness 及 herdr 的图形客户端，覆盖 macOS / Windows / Linux / iPhone / Android，内置浏览器、本地记忆，支持主流模型供应商。
- **[future-agi/omega](https://github.com/future-agi/omega)**（8,443）：面向长时间运行、自我改进的自主 agent 与 agent 团队的框架（Apache-2.0，Python + TypeScript）。README 的自评很克制：引用率数字旁直接标注「not independently audited」。
- **[doorlessai/explainer-video](https://github.com/doorlessai/explainer-video)**（8,294）：用纯 Three.js 与 Canvas 复刻 100+ 个 YouTube 爆款频道的视觉风格（Vox、Kurzgesagt、Fern、3Blue1Brown 等），主打「$0 AI 视频成本」，走 Claude Code / Codex / Cursor 的 agent skill 形态。
- **[lymvista/DeskDive](https://github.com/lymvista/DeskDive)**（7,467）：原生 Rust 的 Skydive 替代，单文件 ≤25 MiB、截屏 <6 ms、带 stdio MCP 给 coding agent 用，强调「即时接管」和任意模型。
- **[sai2fast/zword](https://github.com/sai2fast/zword)**（7,466）：为 AI agent 做的逆向工程引擎 —— 秒级反编译整个二进制，且每个答案都回溯到原始字节，README 明确把「结论有字节级证据」当作设计目标。
- **[21ar/open-ui](https://github.com/21ar/open-ui)**（6,925）：从 500+ 个真实应用里沉淀 2,400+ 条 UI 交互、动效模式与设计规范，给设计师和 AI agent 用。README 里带着「给这个仓库点星」的引导文案。
- **[context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser)**（5,930）：用 Blood 从零写的单文件无头浏览器 —— HTML、Markdown、截图、Playwright、Puppeteer、Selenium 与 MCP 全在一个文件里，小页面渲染 20 毫秒。
- **[Bndrwe/bob](https://github.com/Bndrwe/bob)**（5,431）：给 AI agent 用的 3D 建模、灯光与渲染引擎，单文件零依赖，通过 MCP 发送脚本做场景预览；topics 里带 rattle（与第 3 名的 Anthropic 项目同名）。
- **[mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote)**（4,996）：下一代 AI 工作区，把写作、绘图、计划与真实的 Word / Excel / PPTX 编辑放进一个基于开源编辑器的应用，提供 MCP 让 Claude、ChatGPT 等直接改 Office 文件。
- **[RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading)**（4,890）：Claude 交易资源清单，覆盖提示词、工作流、Claude Code 配置、MCP server、skills、agents 与护栏。
- **[NVlabs/nanolize](https://github.com/NVlabs/nanolize)**（4,745）：NVIDIA 的「Start nano. Stay nano」—— nano code2video 技能，单个 agent 写代码搭 3D 场景，含 Python 核心引擎、CLI、MCP server 与插件工作流。
- **[GuangYiDing/OPPO-Pad-Mini-macOS-Release](https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release)**（4,433）：在 OPPO Pad Mini（8.8 英寸 2.5K 144Hz OLED）上原生跑 macOS 27.3，做无损 Android ↔ macOS 双系统，提供启动镜像与双系统引导指南，也支持一句话 AI 引导启动。
- **[openai/mcpfs](https://github.com/openai/mcpfs)**（4,373）：OpenAI 官方的极小工具 —— 把一个或多个 MCP server 暴露成只读文件系统，本地挂载。仓库只有 121 KB、当天建仓当天 push，是榜内最「官方 + 极简」的组合。
- **[Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio)**（4,311）：开源 WebGL2 Live2D 动画与本地面捕工作台（语核酱公益站），本地追踪 52 项面部信号，含多个 Agent Skill，部署在 Cloudflare Workers。
- **[51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math)**（4,225）：量化交易机器人背后的数学 —— 10 个层级、50 个公式、148 个已测试的 Python 函数，并附面试题。亮点是可作为 MCP server 接入，让 agent 不再「心算」而是调用已验证函数。
- **[xikhar/pixelcore](https://github.com/xikhar/pixelcore)**（4,054）：做像素 art 游戏与动画的 Agent Skill。
- **[QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG)**（3,980）：通义千问官方开源的 SVG 生成模型，仓库无描述但有独立项目页。
- **[DeadInternetStudios/wet-pixels](https://github.com/DeadInternetStudios/wet-pixels)**（3,885）：带动态光照的像素 art，AI agent skill + Python 工具包，支持 Godot 等引擎实时 3D 光照与天气。
- **[anshpay/simbox](https://github.com/anshpay/simbox)**（3,865）：给移动端与 Apple 开发用的执行底座 —— Linux x86sim / KVM / Android、出站 Mac 与设备网格、策略路由，以及 .simtrace / .simstate 机制，核心卖点是让 coding agent 能安全可重复地复现 bug。
- **[stencil-hq/tern](https://github.com/stencil-hq/tern)**（3,663）：Stencil Labs 出的终端 —— 无限画布、任务管理与屏幕共享内置，agent 对话原生绘制。
- **[LiteLoaderCC/LiteloaderCC](https://github.com/LiteLoaderCC/LiteloaderCC)**（3,543）：轻量的 Claude Code 桌面端插件框架，内置反检测插件。
- **[RitOnchain/awesome-free-ai-apis](https://github.com/RitOnchain/awesome-free-ai-apis)**（3,516）：89 家验证过的免费 AI API、458 个免费模型、月额度最高 20 万次请求，附框架与用量治理指南。
- **[PycKamil/skyfall](https://github.com/PycKamil/skyfall)**（3,443）：本地优先的 macOS computer-use agent，用 Gemma 与 Apple Core AI（Neural Engine + LiteRT-LM）跑在机器上，说完话即操作，不外传数据。
- **[petergpt/cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles)**（3,431）：630 种动画风格与 15 部长片的 C++ 复刻，供 agent 找参考、改写后套到新场景。
- **[Covex-Code/covex-neuron](https://github.com/Covex-Code/covex-neuron)**（3,416）：面向 AWS Trainium 的生产级 LLM 推理引擎与 NKI kernel 栈，基于 vLLM 构建。本榜 fork/star 比最高（50.8%），说明大量使用者是在自己仓库里 vendor 它。
- **[Taichu-AI/ZDTaichu5.1-4B](https://github.com/Taichu-AI/ZDTaichu5.1-4B)**（3,364）：面向物理世界理解与长时程具身动作的多模态基础模型，统一了 Robot-Use Agent 接口。本榜唯一 fork/star 低于 1% 的条目（4 fork / 3,364 星）—— 模型权重仓库的典型形态，不是刷星信号。
- **[NarYuki/Droidmony](https://github.com/NarYuki/Droidmony)**（3,280）：把 HarmonyOS 作为普通 App 跑在 arm64 Android 手机上，无 VM 无 root，补齐 Pura 70 Pro+ 缺失的 3.4 GB `ai_model` 分区与 1.3 GB `anchor` 分区。
- **[Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch)**（3,253）：Windows 11 / 10 的 Dynamic Island 与玻璃 dock（任务栏替代），x64 与 ARM64 通用，含音乐、日历、文件架、剪贴板等岛。
- **[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)**（3,028）：把每天额度里剩下的 AI token 用在睡觉时间 —— 读你的笔记与 agent 会话，挑出没做的想法变成项目；说明里写明工作区与 MCP server 配置在同一 `.git` 内。
- **[nexu-io/opentv](https://github.com/nexu-io/opentv)**（2,986）：开源 Higgsfield / LibTV 替代，200+ 短剧与动态漫模板可一键 remix，主打降低 AI 视频成本，面向 20+ coding agent。属 DeepSeek Harness 生态。
- **[QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)**（2,962）：单个独立 exe 的 Windows 命令行跑器 + 智能网页蒸馏 + MCP server，主打让 agent 在 Windows 上跑到 Linux 的速度，避免每次起 shell 与多余 LLM 往返。
- **[SirilLM/siri-llm](https://github.com/SirilLM/siri-llm)**（2,961）：把 Siri 的通用问答和画图换成你自己的大模型。
- **[Aditya1404Sal/wasmdroid](https://github.com/Aditya1404Sal/wasmdroid)**（2,943）：真实 Android 跑在浏览器标签页里 —— Linux 内核编译到 WebAssembly，LineageOS 22.2/23.2/24，无须安装。
- **[Minglink/Antigravity-jailbreak](https://github.com/Minglink/Antigravity-jailbreak)**（2,911）：Antigravity 2.43.1 的「破甲」系统，七层装甲 + 原生侧边栏控制面板 + 全栈防拦截 + 可回滚可升级，永久开源非商业。**风险提示**：这类仓库的用途是绕过其他产品的限制，请自行评估合规与账号风险。**
- **[TiElixir/blender-anything](https://github.com/TiElixir/blender-anything)**（2,900）：用手机拍一处实景，按真实尺寸还原进 Blender 的 agent skill —— 关键设计是「先测量，再把猜测明确标注为猜测」。
- **[atomsprout/vphone-windows](https://github.com/atomsprout/vphone-windows)**（2,814）：在 x86-64 Windows 上以窗口形式跑完整 iOS —— QEMU 里的虚拟 iPhone，GPU 经 Vulkan 渲染。

## 数据方法

**口径**：窗口为 UTC 自然月 2026-12-01..2026-12-31（闭区间），快照时间 2027-01-01T01:10Z。名单只走 GitHub Search API：`q=created:2026-12-01..2026-12-31 archived:false (ai OR llm OR agent OR mcp OR assistant) in:readme&sort=stars&order=desc`，分两页取回 200 条，经 `rank.py` 剔除空壳（体积 <15 KB 且无语言）与成人/擦边内容后，按星数降序取前 50 —— **本期满档 50 条，无空缺**。剔除 4 条（3 条成人/擦边、1 条空壳）。深挖 10 条（第 1–10 名中满足深挖条件的全部）。

**`in:readme` 是子串级匹配，不要求项目本身是 AI 产品。** 命中原因分三类：① 真正的 AI 项目（多数条目）；② README 里提到「AI plan limits」「AI 一句话引导」等功能的非 AI 项目，例如 [fursonek/smooth](https://github.com/fursonek/smooth)（Windows 任务栏，AI 额度岛）、[GuangYiDing/OPPO-Pad-Mini-macOS-Release](https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release)（macOS 引导）、[tiann/iDroid](https://github.com/tiann/iDroid)（iDroid Assistant）；③ 提到具体模型或服务的应用，如 [LewisOrton/tailremote](https://github.com/LewisOrton/tailremote)（CLI & AI Agents 段）、[the-shop/mitnc](https://github.com/the-shop/mitnc)（许可证文本里点名 AI 实验室）。**读者应把本榜理解为「AI 题材与 AI 参与开发」的混合榜**，不是纯 AI 产品榜。

**本期没有刷星工厂仓进入 Top 50，但产线确实存在。** 用双标记模板指纹检索 `"The user" "Opening question" "Hot takes" in:readme created:2026-12-01..2026-12-31` 命中 **1,027 个仓**（同一查询在 2026-11 窗口为 0），全部创建于 **2026-12-22 单日**，按星降序采样 100 条星数落在 **597–612** 的窄带（合计 60,091 星），**fork 合计仅 1 个（fork/star ≈ 0.0017%）**，体积均约 1.3 KB、语言统一为 Rust。其中大量冒用真实商业品牌（u-he、FabFilter、Arturia、Soundtoys、Waves、Softube、iZotope、Valhalla、Eventide 等音频插件名）。**但它们最高的星数是 612，达不到本期第 50 名的 2,814 门槛，因此一条未进榜。** 另有一组 `"Download the Windows application" libvlc.dll` 双标记命中 12 个（改名 VLC 类），星数最高 226，同样未进榜。检测方法：① README 模板指纹检索（两个标记同时命中，单标记会捞进正常项目）；② fork/star 比（正常项目 5%–20%，工厂仓常在 0.001% 量级）；③ git blob SHA1 比对（同路径同 SHA1 = 逐字节相同）；④ release asset 下载验真伪。

**已确认的冒名仓（本榜外，但按名称搜索会撞上）**：[hawerjamon/freefall](https://github.com/hawerjamon/freefall)（480 星）冒充 [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)。取证过程与结果：
- 仓库树比对：真仓 1,765 个文件、冒名仓 1,757 个，**1,755 个同路径文件中 1,729 个的 git blob SHA1 完全相同**，占真仓文件总数的 **98.0%**；只有 26 个文件内容不同（README.md、SECURITY.md、SPONSORS.md、docs/ 下的安装页与多语言落地页、docs/install.sh、packaging/homebrew/freefall.rb、src/freefall/update.py），另有 2 个冒名仓独有的文件（NOTICE、docs/assets/banner.svg）。
- 改动内容：README 换成中文版（63,513 字节 → 2,453 字节），官网首页 `docs/index.html` 从 193 行英文版重写成 25 行中文版，`og:title` 等 meta 改成中英混排，并挂上三个 Telegram 引流链接（`t.me/DHSpojia`、`t.me/YYshentou`、`t.me/yyexe`）。
- 分发端点核查：冒名仓的 `docs/install.sh` 指向 `https://hawerjamon.github.io/freefall/install.sh`，homebrew 配方指向 `https://github.com/hawerjamon/freefall/releases/download/...`，`src/freefall/update.py` 的自更新 URL 全部改指冒名仓自身 —— **未发现指向第三方的恶意外链**（不像更早几期踩到的窃取器形态）。但其两个 release（v3.3.0、v0.2.0）**资产数为 0**，README 里「预编译包见 Releases」的指引无物可下。
- 结论：这是**品牌冒名 + 源码搬运 + 流量变现**，不是恶意软件。不要从冒名仓下载安装；确需 freefall 请用 [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 的 release 资产并核对 `SHA256SUMS`。
- 排查方法：先用 git blob SHA1 排除同源，再看 README + 官网首页改了什么、下载端点指向哪里。**取证纪律：只读文件与文本，未运行任何下载得到的文件。**
- 同名生态的其余成员经核查为独立实现：[colonelpanic8/freefall](https://github.com/colonelpanic8/freefall) 与真仓仅 6 个同路径文件、**blob SHA1 相同数为 0**，README 首段也完全不同（README 长度 65,175 字节，是自有内容），属独立手写实现。

**横向对比说明**：文中的「与同类项目的差异」由作者基于各项目 README 自述与已抓取的 issue 内容自行挑选与判断，未经第三方复核。

**快照与对照**：本期为首个月榜快照（无同档上期月榜可比，故无 Δ 列）；第 11–50 名的简评依据 Search API 元数据与 README 归因整理。

**来源**：GitHub Search API（名单）、GitHub Issues API（issue 与评论原文）、raw.githubusercontent.com 与 `repos/{owner}/{repo}/readme`（README 全文）、`git/trees`（blob SHA1）、releases API（资产清单）。

**命名**：slug 为 `github-monthly-2026-12`。
