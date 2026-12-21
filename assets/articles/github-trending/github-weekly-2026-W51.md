# GitHub 周榜 · 2026-W51 · OpenAI Skydive 炸出 8 个开源平替 + 免费流媒体账号出现专门的中转站排行榜

> 数据窗口：2026-12-14..2026-12-20（UTC 闭区间，窗口内新创建仓库按当前总星排序）｜快照时间：2026-12-21T00:41:07Z｜榜单 30 条全部为新上、零连榜

## 核心信号

- **一个商业产品空降，炸出 8 个互不相干的独立实现。** OpenAI Skydive 这个屏幕/语音 agent 显然刚开源或刚发布，本期 GitHub 上同时冒出 8 个自称"OpenAI Skydive 的开源替代"的项目，分散在 **8 种语言**里：[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)（Python，36,127⭐）、[saadkamal/opensky](https://github.com/saadkamal/opensky)（JavaScript，6,600⭐）、[lymvista/DeskDive](https://github.com/lymvista/DeskDive)（Rust，4,513⭐）、[web-casa/divemakeup](https://github.com/web-casa/divemakeup)（Go，1,183⭐）、[EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive)（Python，537⭐）、[icodehq/icode-dive](https://github.com/icodehq/icode-dive)（Go，570⭐）、[DanielOu1208/stardive](https://github.com/DanielOu1208/stardive)（Swift，573⭐）、[Valen-Team/open-skydive](https://github.com/Valen-Team/open-skydive)（JavaScript，476⭐）。**这不是刷星工厂**——逐文件比对 git blob SHA1，8 个仓共 3,190 个文件里只有 `docs/.nojekyll`（空文件）三项 SHA1 相同，源码零重合，fork/star 比从 4.4% 到 21% 不等，是各自手写的独立实现。这是本期最值得看的一件事：一个"平替"赛道正在被真实需求填满。
- **但榜首第一名被 malware 冒名顶替了，而且被一个第三方用户当场抓包。** [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 的 issue [#2629](https://github.com/walidboulanouar/freefall/issues/2629) 里，用户 `sbavila` 报告 `freefall-desktop/freefall` 这个组织仓照抄 README 和部分源码、然后把下载链接指向一个**不是 Freefall 的 Windows 程序**。本期实测复现：该仓 2026-12-17 建立，唯一 release 资产 `freefall-x64.7z` 的 SHA256 是 `1885a28bbb2eaef4413f70bc73090149ee8d6839d5b473f3b0e02ba100334c95`（74,616,041 字节），解包出 86,063,104 字节的 `freefall-x64.exe`（SHA256 `fecec369c64786285806e6b28c0218a12f16f4a752b121a64f21c8fd056256b2`），两者哈希与报告完全一致。读 exe 字符串，里面硬编码着 `cuckoomon.dll` / `SbieDll.dll` / `SxIn.dll` / `cmdvrt32.dll` / `ollydbg.exe` / `x64dbg.exe` / `wireshark.exe` / `fiddler.exe` 等一整串沙箱与调试器探针，还有 `BOT/SANDBOX DETECTED - BLOCKING`、`[TIER0] Critical: Sandbox DLL detected`、`ipconfig 10.0.2.15`（VirtualBox 默认 NAT 段）、`[TOKEN] Fetching access token from server` 等逻辑——**这是一个带反沙箱逃逸的信息窃取器，不是 Freefall**。
- **Anthropic 放出了一个能形式化验证程序的东西。** [anthropics/rattle](https://github.com/anthropics/rattle) 25,721⭐ 冲到榜二：一种 Rust 风格、依赖类型的语言，配 AnTT 证明助手和一个 x86 处理器形式模型。它的 README 里那句 "We believe formal verification of programs is a critical technology for enabling the correct and secure development of software when LLMs write most code" 是本期唯一一句有底层突破感的话。
- **"免费"和"中转"成了独立赛道，而且开始出现排名与比价基础设施。** 本期有 4 个仓在做同一件事的不同切面：[TestingSpecialist999/Global-AI-API-Gateway-Rankings](https://github.com/TestingSpecialist999/Global-AI-API-Gateway-Rankings)（868⭐，收录 84 个中转站分 6 档比价）、[xuliang2024/lowb](https://github.com/xuliang2024/lowb)（850⭐，聚合 1,440+ 自助小店与 170+ 中转站做行情监控）、[51bodila/101-percent-of-astra-6.3](https://github.com/51bodila/101-percent-of-astra-6.3)（1,433⭐，把 GPT-6.3 Astra 配成 16 个 Codex skill）、[RitOnchain/awesome-free-fable](https://github.com/RitOnchain/awesome-free-fable)（525⭐，蒸馏一份免费本地编码模型）。其中 `51bodila` 这位作者在 6 天里同时经营着 `all-uncensored-ai`（8,259⭐）、`quant-trading-math`（4,116⭐）、`awesome-chatgpt-trading`（1,211⭐）等一串同质账号，是本榜可读性最差的一处。
- **头部三条里有两条是"把成熟能力包装成交付物"，只有榜二是底层突破。** 榜首的桌面 agent（36,127⭐，6,152 fork）、榜三的 5 美元 LTE 基站（7,616⭐，925 fork）都不是新模型或新算法，而是把语音控制、屏幕点击、软件定义无线电这些既有能力做成可下载、可安装、可交付的产品。反过来，[Bndrwe/bob](https://github.com/Bndrwe/bob) 用 1.15 MB 单文件做出比 Blender 快 218 倍的建模引擎、[TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) 从手机视频反推真实尺寸的 Blender 场景，才是这周真正在啃硬骨头的东西。

## 重点深挖

### 1. [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) ⭐36,127

- **元数据**：Python，11,100KB，770 个文件，2026-12-15T00:03:35Z 创建，MIT 许可，主页 `freefall.run`，17 个 topics 里有 `skydive-alternative` / `computer-use` / `screen-agent` / `desktop-agent`。fork 6,152，fork/star 比 17.0%——**一个刚建立 6 天就拿到 6,152 个 fork 的项目，比值完全健康**，不是刷星形态。最新 commit 停在 2026-12-18T07:10Z，open issue 2,213 条。
- **README 定位**：一个"语音 + 屏幕"桌面 agent，Mac/Win/Linux（Win 与 Linux 处于 preview），支持 OpenAI / Anthropic / Gemini / OpenRouter 或本地任意模型。架构上最值得抄的是它的**双模型分工**：屏幕流与语音喂给一个"决策模型"判断"要不要做、做完了吗、危不危险"，只有"要做什么"才交给大模型做规划——README 的说法是"hands quick judgments to a fast decision model so the big model only plans"。执行链路是 `屏幕流 → 规划模型（每行一条命令） → 安全闸门（规则/风险/二次确认） → 执行器 → 新帧回流`。它把四种模式写得很清楚：Dry-run（只规划不点击）、Background（在你操作别的 app 时后台动）、Drive（真动手）、Guide（只讲解指路，绝不代替你动手）。
- **安全设计的诚意**：一行安装脚本先校验 release 的 `SHA256SUMS` 再清 quarantine 标记；首次启动不用任何 key 也能跑——先执行 "scroll down" 干跑，不联网、不采集。模型 key 存 macOS 钥匙串。`readiness.json` 会列出缺哪个系统权限（录屏 / 辅助功能 / 麦克风），但**明确不写 key 也不写你的语音文本**。README 里还有一节专门叫 "What leaves your computer"。
- **Issue 实战反馈（本期最有价值的一条）**：[#2629](https://github.com/walidboulanouar/freefall/issues/2629) 是用户 `sbavila` 在 2026-12-20 23:28 UTC 提交的冒名仓举报，报告写得很专业——给出 7z 与 exe 的 SHA256、指出 exe 是"没有 Freefall 代码的 86MB 打包 Rust 二进制"、列出它检测的沙箱组件（`cuckoomon.dll`、`SbieDll.dll`、`SxIn.dll`）、指出构建时间 2026-12-12 **早于本仓存在**，并说明"仓库与组织创建于 2026-12-17，作者 `quatzmarsq`"，最后说 "Checked by reading the files only. Nothing was run."（只读文件、没有运行任何东西）。**本期实测完全复现**：7z 的 SHA256 与 exe 的 SHA256 都与报告一字不差；exe 字符串里确实同时含有 `cuckoomon.dll`/`SbieDll.dll`/`SxIn.dll`/`cmdvrt32.dll`/`cmdvrt64.dll`/`ollydbg.exe`/`x32dbg.exe`/`x64dbg.exe`/`windbg.exe`/`ida.exe`/`processhacker.exe`/`procexp.exe`/`wireshark.exe`/`fiddler.exe`/`charles.exe`/`sandboxie.exe`/`vmtoolsd.exe`/`vmwaretray.exe`/`vmwareuser.exe`/`vboxservice.exe`/`vboxtray.exe` 这一串探针，以及 `malware`/`virus`/`sandbox`/`sand box` 这几个关键词连成的黑名单，还有 `TIER0` 分级逻辑（黑名单用户名、黑名单主机名、机器人农场主机名模式、VM 主板型号、VM MAC 前缀、黑名单进程、VirtualBox 默认 NAT IP 10.0.2.15）。同时它带 `[EXTRACT] Using password-protected extraction`、`[TOKEN] Fetching access token from server`、剪贴板 API（`OpenClipboard`/`GetClipboardData`）以及一整套 GPU 型号指纹表（RTX 3060/4060/5060/5070、RX 5/6/7 系…）。**"读文件不运行"这个取证纪律值得学。**
- **另一条高质量 issue**：[#2630](https://github.com/walidboulanouar/freefall/issues/2630)（`jiangjiangshishi123`，2026-12-20）是一个带状态转移表的 MCP 并发缺陷复现：本地 dry run 任务在 app 连接后调 `freefall_tasks` 拿到空数组时，`Bridge.call` 会关闭本地 session，进而 `Session.close` 停掉正在跑的任务，调用方**从未看到 stopped 状态**，再查原 ID 只得到 `unknown task`。报告直接指到了 `src/freefall/mcp/__init__.py` 的 L99-L111 和 `src/freefall/server/session.py` 的 L1700-L1712。
- **社区活跃度实证**：最新 20 个 open PR 来自 8 个不同作者（`jiangjiangshishi123` 8 个、`Theskr142` 4 个、`ADanMan` 3 个），全是带测试的正经修复（"Report a rejected instant command without waiting for a new one"、"Distinguish an accepted link from a visible page"、"Rust clients: require object data for known events"）。**36,127 星不是空壳**。
- **横向对比**：同类是 [saadkamal/opensky](https://github.com/saadkamal/opensky)（Electron，6,600⭐）和 [lymvista/DeskDive](https://github.com/lymvista/DeskDive)（Rust 单二进制，4,513⭐）。本质差异在于：freefall 用 Python 后端 + macOS 原生 app 外壳、**做模型无关**（可换 provider，可接本地模型）；DeskDive 是纯 Rust 单文件、**做 MCP 优先**（可直接挂进 Claude Code / Codex / Cursor，并且高危动作必须本地点击确认，外部 MCP 客户端无法代批）；opensky 走 Electron 且 Mac/Win 安装包**已签名并做了 Apple 公证**。三者都是"任意模型 + 屏幕 + 鼠标键盘"，差别在形态而非能力。
- **信号判断**：**实战 + 高增长，附带一个必须警惕的冒名风险**。项目本身有真实社区、有安全设计、有代码可查；风险来自生态里已经出现同名冒名仓且携带窃取器，读者下载时务必认准 `walidboulanouar/freefall` 与 `freefall.run`。
- **适用场景**：**适合**：想用语音+屏幕操作自己电脑、又不想被绑死在某一家模型上的 macOS 用户；想给 coding agent 换一个"能点按钮"的执行器 · **不适合**：需要 Windows 稳定版（仍是 preview、MSI 未签名）、在 Intel Mac 上用（官方明确不支持）、以及任何会误触生产环境按钮的场景——它默认是"你说啥它就点啥"

### 2. [anthropics/rattle](https://github.com/anthropics/rattle) ⭐25,721

- **元数据**：Rust，151,161KB，2026-12-17T15:10:54Z 创建，Apache-2.0，Copyright 2026 Anthropic PBC，**topics 为空**（官方仓不挂标签）。fork 1,974，fork/star 比 7.7%——**官方项目该有的样子**：star 远多于 fork，说明是被围观而不是被二创。open issue 453，last push 2026-12-17T18:59Z（发布后约 4 小时即停更，与 README 写的 "Not maintained and not accepting contributions" 一致）。
- **README 定位**：一种 Rust 风格、**依赖类型**的语言，目标是端到端形式化验证——"all the way down to its executable's bytes running on the target processor"。三个子产物：`rattle/` 是语言本体（编译器、程序逻辑、标准库），`antt/` 是 AnTT（写契约与证明的依赖类型论与证明助手），`x86-model/` 是 x86 处理器与 Linux 进程的形式模型（Lean 与 AnTT 双份）。
- **技术要点摘出来**：函数用 `requires` / `ensures` 注解，契约用 AnTT 表达。编译器**直接从 AnTT 自举**（bootstrapped directly from AnTT）。Rust 那套 `Vec` 访问器例子最能说明设计意图——`requires { index < length self.now }`，于是函数体里**不需要边界检查**，因为每个调用者都证明了下标合法。Rattle 在自己的 MIR 上有完整形式语义，契约被提升成对 MIR 的证明义务，再由**已验证的后端**降级到 x86 Linux 可执行文件，每个后端都必须证明自己保持了语义。
- **四个 demo 的分量**：① 一个从小型表达式语言到 x86 可执行文件的**已验证编译器**，规格就一个解释器，定理就一句话；② 一个**已验证的 zlib**，解整文件比 libdeflate（最快的未验证库）还快约 1.5 倍，三个实现共享同一份 500 行规格，连内联 AVX-512 汇编都被证明了；③ 一个**已验证的光线追踪器**，从实数物理一路证到浮点、SIMD 和线程，规格被证明收敛到渲染方程；④ AnTT 里**几乎全部 Lean Mathlib**——23 万个定理被翻译并检查通过；甚至有人把基于 Claude 的**广义黎曼猜想证明**翻成 1.4GB 的 AnTT 证明项并检查通过（README 注明该证明**尚未经同行评审**）。x86 模型上能启动 Linux 并跑 GCC、Python、带 JIT 的 Java、nginx 和 Doom，Lean 甚至能在模型上跑、在模型上检查关于模型的证明。
- **Issue 实战反馈**：453 条 issue 里混着大量噪声——[#1465](https://github.com/anthropics/rattle/issues/1465) 是一整段中文讽刺长文，[#1464](https://github.com/anthropics/rattle/issues/1464) 标题是 "Please go hell Dario Amodei"，[#1463](https://github.com/anthropics/rattle/issues/1463) 正文只有一行粗口。真正有价值的是 [#1466](https://github.com/anthropics/rattle/issues/1466)（`Joseph-Blue`，中英双语）：作者原计划用 Claude 做迁移，但"出于对达里奥·阿莫代伊先生及 Anthropic 地区政策的尊重，我决定改用 OpenAI Codex"，结果发现"**Rust 不支持 Rust**"——因为 Rattle 的 Hello World 本来就是 Rust 写的。开发者贡献则是实打实的工程：最新 20 个 PR 里 `melnykai` 修 `antt-text` 读数溢出（拒绝超过 u64::MAX / u128::MAX 的数字），`ibrahimafridi7` 修 `mathlib` 的 macOS 兼容，`Yassir-aykhlf` 修 `antt-elab` 的检查逻辑，`hvckfy` 放宽 `TcpListener` 的 backlog 上限。还有一条 PR 标题是 "fix: change license to MITNC-1.0"——**第三方试图改官方许可证**，这类改动通常会被拒，但从它出现在 open 列表能看出社区在抢主导权。
- **README 自己列出的信任基漏洞（罕见地坦诚）**："Rattle is not security audited"；"AnTT 和 Rattle 都有已知漏洞，可能还有更多，**请不要用于生产**"；自举链上 Rattle 依赖 AnTT，AnTT 依赖 Rust 工具链，而**关于 Rattle 编译器的定理并不严格传递到 `rattle` 可执行文件**（它静态链接了 AnTT 和 musl）；证明止步于 x86 与 Linux 的模型，**它们与真实硬件的匹配是被测试的，不是被证明的**——运行时没人检查"处理器和内核没有 bug、没有调试器挂上、没人通过 /proc 写它的内存"；"不要与不可信的作业共享 AnTT 或 Bazel 的缓存"。作者还列了九个公开问题，从 effect 系统、契约可读性、栈堆溢出的 abort-freedom，一直列到"如何证明 FFI"和"如何规模化到分布式系统"。
- **横向对比**：同类是 Lean（Coq / Isabelle / Idris 一系）、Rust 的 verification 子项目（Creak、Verus）、以及 dependently-typed 语言（Idris、Agda）。Rattle 的差异在于**同时交付语言、证明助手和硬件模型三件套，并且把"从源码到目标字节"整条链都纳入验证范围**——Verus 验证 Rust 语义但不覆盖编译后端，Lean 是纯逻辑层不做代码生成。同时它给了两份 Agent Skills（README 明说"给 AI 模型用的话，把这两个 skill 给它，它们遵循 Agent Skills 格式"），**这是把验证工具直接交给 LLM 去写证明的尝试**。
- **信号判断**：**研究诚信 + 高关注度**。这是本期唯一有底层突破感的东西，而且作者主动把"不能用于生产"写在最前面。它 4 小时内星到 25,721、fork 1,974，**但 star 数不构成可信度**——真正的判断依据是它自曝的信任基漏洞清单，以及 23 万个定理被实际检查通过这件事本身。
- **适用场景**：**适合**：研究形式化验证、编译器可信基、LLM 辅助证明的工程师与学生；想搞明白"证明能覆盖到机器码这一层"意味着什么的读者 · **不适合**：想拿来写生产代码的人（作者自己说不行）、需要稳定工具链的人（不维护、不收贡献）、以及期待"装上就能用"的普通用户

### 3. [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) ⭐7,616

- **元数据**：C，915KB，2026-12-17T08:51:46Z 创建，无 topics。fork 925，fork/star 比 12.1%——对硬件项目来说很高（做板子的人需要复刻），属正常。README 里唯一的 AI 相关词是一句给 coding agent 看的注意事项（"**Note for AI coding agents:** before building, flashing, or changing anything..."），所以它是被 `in:readme` 顺带捞进来的——但它是**真项目，不是误召**。
- **README 定位**：用 5 美元的 ESP32-S3 做一个 LTE 调制解调器——**没有调制解调器芯片、没有 SIM 卡**，把 Wi-Fi 无线电变成一个软件定义的无线电。对比：真 LTE 基站芯片要几十美元且有运营商锁定，这个方案只要 5 美元板子加天线。发射默认**关闭**，只做接收。
- **Issue 实战反馈（本条是榜三最亮的部分）**：作者 `jonathanmuller` 本人开的 [#34](https://github.com/jonathanmuller/NoModem/issues/34) 记录了社区反复追问的"能不能反过来当基站用"，作者的回答很干脆："Several people asked if NoModem could act as an LTE cell instead of a phone（[#4](https://github.com/jonathanmuller/NoModem/issues/4)、[#7](https://github.com/jonathanmuller/NoModem/issues/7)）. **Not today, but I'm looking into it. No promise, no date.** Transmitting is lab only, same rules as the rest of the project."——**给了方向但不给承诺和时间表**，这是很健康的维护者姿态。
- **两条高技术密度的社区报告**：[#32](https://github.com/jonathanmuller/NoModem/issues/32) 是用户 `alphafox02` 报告自己在新的 ESP32-S31（Function CoreBoard）上跑通了：接在自建的 srsRAN 实验室基站上（band 7、10MHz），能附着、拿到 IP、做 DNS/UDP/TCP，链路断了会自己重连；他说 S3 的部分原封未动，只是 `set-target` 换芯片，每个提交仍然能干净构建 S3 版本，目前只在实验室 10MHz 测过、需要 IDF master，并主动问 "Want a PR?"。[#27](https://github.com/jonathanmuller/NoModem/issues/27) 是 `disclaimer8` 提交的 Waveshare ESP32-S3-Touch-LCD-1.28 板子报告：交代了 CH343 转 UART0、2MB PSRAM、16MB flash、40MHz 晶振、**用板载 PCB 天线而非 WROOM 模块**、晶振补偿无需调整（因为没找到基站所以 `xtal` 从未存值）、扫 band 1/3/7 都没找到小区，以及自检数据 `selftest: 30 cells, 0 wrong; noise only: 0 phantoms of 10; per burst: search 41 ms, identify 534 ms`，还贴出 `scan 3/1/7` 各 401/601/701 点、耗时 95/170/199 秒的表格，并记录了 `phy: error: pll_cal exceeds 2ms!!!` 和长扫描中两次重启。**这种带固件版本号、实测数据和失败模式的报告，是硬件项目的硬证据。**
- **横向对比**：同类是 srsRAN / OpenAirInterface 这套完整的软件定义无线电栈（重、要编译、要跑在 x86 上）。NoModem 的差异是**把栈压进一块 5 美元 MCU**，用固件而非主机程序跑，换来的是极低成本和极低功耗，代价是能力边界窄得多——只能收不能发。
- **信号判断**：**实战 + 社区驱动**。作者一人维护但社区在自发做移植、提交板级报告，issue 数量少但每条都有数据。这是本期"最不像 AI 项目、却最硬"的一个。
- **适用场景**：**适合**：做 SDR / 蜂窝研究、教学、需要极低成本 LTE 接收硬件的人 · **不适合**：想发信（作者明确只做实验室接收）、需要商用网络可用性、或期待它有完整协议栈的人

### 4. [saadkamal/opensky](https://github.com/saadkamal/opensky) ⭐6,600

- **元数据**：JavaScript，96,213KB，625 个文件，2026-12-14T22:23:08Z 创建，MIT，20 个 topics（`skydive-alternative` / `gemini-live` / `ollama` / `omarchy` / `hyprland` 等）。fork 951，fork/star 比 14.4%。最新 release v0.9.8。README 有 **74 种语言**的本地化。
- **README 定位**：Electron 桌面 agent，macOS/Windows/Linux，语音或文字驱动，能开 app、指按钮、点击、滚动、输入。**三档接法**：直接用 ChatGPT 订阅登录、用自己的 API key、或者完全本地跑模型（Linux 侧配 Whisper）。它有独立的站点（saadkamal.github.io/opensky）、33 秒演示、`ANNOUNCEMENT.md` 里作者写的"我想把 Opensky 带去哪里"、以及 `GOVERNANCE.md`（决策怎么定）——**8 个仓的平替赛里，它的产品化文档最完整**。
- **工程细节值得抄**：Mac 与 Windows 安装包**已签名**，Mac 还做了 Apple 公证；更新走 GitHub releases，每次约 130–190MB，**在你退出时安装、绝不自己重启**；可以选 "Decide later" 不填任何 key 就跑 `label Hello` 这类本地命令；Linux 上分别给了 Omarchy/Hyprland、GNOME/Wayland 桌面门户、niri/Sway 的专门指引（后者标为实验模式，禁键盘命令与语音）。README 里还写明"语音在 Mac 上默认在本机转文本，对话时才发给 AI；`Settings → Voice` 会告诉你谁在听"。
- **Issue 实战反馈（本期维护者响应质量最高的一个）**：作者 `saadkamal` 在 issue 区的回复几乎每次都给出根因、commit 和可直接下载的修复版。三个真实例子：① 用户 `mzajer` 报告 Mac 上点麦克风仍被要求授权、权限检查却显示就绪，作者查出是**签名版 Mac app 缺了麦克风 entitlement**，当天发 0.6.2 并给出完整替换步骤；② 用户 `weeLzy` 追查出 Windows 键盘检测**把手柄按键和摇杆方向误判成打字**，于是命令莫名暂停，作者在 commit `8611c6c` 里让检测跳过 24 个手柄输入，但保留"手柄绑定会发键盘键仍算按键"；③ 用户 `Femmyscout` 抱怨 Ollama 下"新增自己的服务器"会先把本地所有模型全部测一遍、耗时数小时且无法跳过，作者把它当 bug 收下。
- **安全类反馈**：[#576](https://github.com/saadkamal/opensky/issues/576)（`danieliyahu1`）请求把 OpenCode Go 加为一等 provider，并给出了完整实现路径（`GET https://opencode.ai/zen/go/v1/models`、默认模型 `deepseek-v4.1-flash`）；[#577](https://github.com/saadkamal/opensky/issues/577)（`ARaminco`）请求把 Gisoo 加为一等 provider，附了 `sk-gisoo-` 前缀、`GISOO_API_KEY` 环境变量和 `GET /api/v1/me` 余额检查的设计，还补了一句"我知道新功能要等到 12 月 31 日之后"——**外部贡献者主动按项目节奏排队**。
- **未解决的硬 bug**：[#580](https://github.com/saadkamal/opensky/issues/580)（`dstarr716`，2026-12-20）是双扩展屏下的暂停循环：Windows 11 + 两台 2560×1440@125% 屏 + AMD RX 9060 XT，用 Gemini Live 时每次命令刚启动就弹 "Paused, click the window on the shared screen, then carry on"，点继续后同样报错、命令永不完成；单屏或只选第二屏都正常。作者确认这是他正在修的问题。**这类"只在特定多屏配置触发"的 bug 是桌面 agent 最难啃的部分。**
- **横向对比**：与榜首 [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 的核心差异是 **freefall 用 Python + macOS 原生外壳、模型无关；opensky 用 Electron 跨三平台、且把 ChatGPT 订阅登录做成零配置入口**，并有签名公证与 74 语言。相对 [lymvista/DeskDive](https://github.com/lymvista/DeskDive) 的差异是 **DeskDive 是给 coding agent 用的 MCP 后端（10–14MB 单二进制、无 Electron），opensky 是给人用的独立桌面应用**。
- **信号判断**：**实战 + 兼容**。三平台、签名、公证、74 语言、更新通道、74 种本地化，这些是"能长期用"和"能演示"的区别。风险是 Electron 体积（更新包 130–190MB）和多屏场景的硬 bug。
- **适用场景**：**适合**：想要一个开箱即用、已签名公证、支持 74 语言的跨平台语音桌面 agent；或想用 ChatGPT 订阅直接跑而不想另买 API key 的人 · **不适合**：多扩展屏重度用户（当前有暂停循环 bug）、对 Electron 资源占用敏感的人、以及需要 Linux 上完整语音体验的人（Linux 需自备 Whisper）

### 5. [azakhary/humanoit](https://github.com/azakhary/humanoit) ⭐5,424

- **元数据**：JavaScript，19,073KB，2026-12-15T16:09:30Z 创建，MIT，topics 为空。fork 810，fork/star 比 14.9%。作者是 `azakhary`（Avetis Zakharyan），README 里写"我是自己一个人做的"，并放了 buy-me-a-coffee 链接，说明服务器与 token 成本要自己扛。线上版在 humanoit.dev，桌面端 Chrome/Edge，Node.js 22.12+。
- **README 定位**：浏览器里的 3D 角色编辑器，把三套工作流合一——**MetaHuman Creator 的身体与面部雕刻 + Ornatrix 的发丝梳理 + Marvelous Designer 的版片式服装设计**。关键差异是"改完角色比例后能立刻检查服装合不合身，不用在多个软件间搬文件"。导出 GLB / OBJ，编辑器用 Three.js 构建，demo 是 1 分 16 秒的真人演示。
- **Issue 实战反馈（8 条，全是具体到工序的产品意见）**：[#1](https://github.com/azakhary/humanoit/issues/1) 要求"Game GLB 导出时保留标准 Mixamo 骨骼名（mixamorig:Hips）"——这是要接入游戏引擎的人提的兼容性硬需求；[#3](https://github.com/azakhary/humanoit/issues/3) 是版片设计要能加袖片（影响手臂摆放）；[#4](https://github.com/azakhary/humanoit/issues/4) 与 [#5](https://github.com/azakhary/humanoit/issues/5) 都是内容库缺男装短款剪裁；[#6](https://github.com/azakhary/humanoit/issues/6) 要求"让 Companion 提供项目文件夹，因为 headless 环境下 `showDirectoryPicker` 不可用"；[#7](https://github.com/azakhary/humanoit/issues/7) 是**最有价值的一条**——用户报 "humanoit_garment_bake_status hides the real bake error"（烘焙状态把真正的错误吞了），这属于"工具报喜不报忧"的经典缺陷。
- **横向对比**：同类是 Blender（免费但要会 Python/节点操作）、MetaHuman Creator（免费但绑定 Unreal 生态、不能改版型）、以及各种商用角色编辑器。Humanoit 的差异是**纯浏览器 + 纯前端 + MIT + 服装版片可改**，代价是渲染质量与资产库规模远不及 Blender，且单人维护。
- **信号判断**：**增长 + 单人维护风险**。5,424⭐ 与 810 fork 对一个"浏览器里做角色"的工具是相当高的关注度；8 条 issue 无一灌水，全是带工序细节的真实需求，说明有真实用户在用它做真活。风险是作者一人、服务器与 token 成本自付。
- **适用场景**：**适合**：需要在浏览器里快速改角色比例、试版型和导出 GLB 给游戏引擎的人；做概念角色草稿的美术 · **不适合**：追求 Blender 级渲染质量、需要完整绑定/动画系统、或要求商业级支持的项目

### 6. [lymvista/DeskDive](https://github.com/lymvista/DeskDive) ⭐4,513

- **元数据**：Rust，12,739KB，398 个文件，2026-12-15T09:45:49Z 创建，MIT OR Apache-2.0。fork 491，fork/star 比 10.9%。topics 里 `mcp` / `gui-agent` / `computer-use` / `skydive-alternative` 齐全。最新 release v0.4.1。README 提供 **8 种语言**（英/简中/日/韩/西/葡/俄 + 本地化目录）。
- **README 定位**：**Rust 写的原生桌面控制**，Linux/macOS/Windows 通用，**一个 10–14MB 二进制**，不需要 Electron 外壳、不需要 CUDA。三个关键词：低延迟屏幕观察、指针/键盘控制、**点击穿透式 overlay**（HUD 本身不会进入截图帧）。安全设计是它最硬的部分：**物理鼠标或键盘输入立刻暂停执行**，高危动作要等本地 `Confirm` 点击，而**外部 MCP 客户端无法批准或绕过这个确认**。
- **性能有实测数字**：README 的 demo 说明里直接写 "10.74 ms Stop ack" 与 "15.89 ms Cancel ack"——停止和取消的应答延迟都是毫秒级实测值，不是"低延迟"这种形容词。它还能通过 `npx skills add lymvista/DeskDive` 或 `deskdive connect <claude-code|codex|opencode|cursor>` 直接挂进现有 coding agent。
- **Issue 实战反馈**：只有 2 条，但都指到点上。[#1](https://github.com/lymvista/DeskDive/issues/1) 是 Hyprland 下的原生 Wayland 点击与 Unicode 输入原型，作者在 seek 物理键位方案的指引；[#2](https://github.com/lymvista/DeskDive/issues/2) 是"Ollama 挂在路径前缀后面时聊天能用，但 provider test 和 doctor 报 HTTP 错误"——典型的**路径拼接 bug**，聊天走一条 URL 而健康检查走另一条。
- **横向对比**：与 [Bndrwe/bob](https://github.com/Bndrwe/bob)（1.15MB）同属"极小单二进制"路线，但定位完全不同：**bob 是给 agent 用的 3D 引擎，DeskDive 是给 agent 用的手（鼠标键盘 + 屏幕）**。与 [web-casa/divemakeup](https://github.com/web-casa/divemakeup)（Go，~30MB）比，DeskDive 更小更硬，但 divemakeup 的本地模型后端更多（内置/Ollama/LM Studio/Lemonade/oMLX 五种）。
- **信号判断**：**实战 + 安全意识强**。把"物理输入即暂停"和"高危动作本地确认、MCP 无法代批"做成硬机制，比任何宣传语都更能说明它想过 agent 失控怎么办。风险是 Wayland 支持仍在原型阶段、issue 少说明用户基数还小。
- **适用场景**：**适合**：想把屏幕与鼠标键盘控制接进 Claude Code / Codex / Cursor 的开发者；Linux 上要低延迟、无 Electron 负担的方案 · **不适合**：需要 Wayland 完整原生支持的人、需要现成多模型后端选择的人、以及希望开箱即用不想读文档的人

### 7. [SirilLM/siri-llm](https://github.com/SirilLM/siri-llm) ⭐2,390

- **元数据**：JavaScript，1,279KB，2026-12-16T14:01:50Z 创建，无 topics。fork 287，fork/star 比 12.0%。README 只有简中与英文两版。**这是一个中文项目**：把 Siri 的通用问答和画图换成你自己的大模型，兼容 Surge / Loon / Quantumult X / Stash / Shadowrocket 五家代理工具。
- **README 定位**：通过 MITM 抓包改写 Siri 请求，把通用问答、写作工具的"撰写"和视觉智能都接管，**每一项都能单独开关，关掉的原样交给千问**。支持 Grok / Claude / GPT / Gemini / DeepSeek，以及 OpenAI 兼容和 Claude 格式的中转，还能自己加服务商；Grok、ChatGPT、Gemini、Claude、DeepSeek 及两类中转可开联网搜索（回答带来源卡片）；Gemini、ChatGPT、Grok 支持基于照片或刚画的图改图。安装方式是先开 MITM 并信任证书，再按所用工具装对应模块（Surge/Egern 用 `.sgmodule`，Loon / Quantumult X / Stash / Shadowrocket 各有对应格式）。**全部本地运行，不需要服务器。**
- **Issue 实战反馈（6 条，全是中文一线用户的实操问题）**：[#1](https://github.com/SirilLM/siri-llm/issues/1) "大佬能否支持下 Clash 的配置呢"——说明用户里 Clash 比例不低；[#2](https://github.com/SirilLM/siri-llm/issues/2) "小火箭可打开管理界面但是好像没接入 gpt"；[#3](https://github.com/SirilLM/siri-llm/issues/3) 是**最有产品价值的一条建议**——"增加备用服务商自动切换：主服务商不通时自动用备用模型回答"；[#4](https://github.com/SirilLM/siri-llm/issues/4) "设置页账号名应跟随面板里实际用的服务商，而不是显示模块默认的 Grok"——这是一个典型的配置一致性问题；[#5](https://github.com/SirilLM/siri-llm/issues/5) 报 Surge iOS 27.3 模块加载无效（已关闭）；[#6](https://github.com/SirilLM/siri-llm/issues/6) 提"中转增加 responses"（已关闭）。**6 条 issue 没有一条灌水，全是真用户在折腾代理链路。**
- **横向对比**：同类是 [yushu-ing/MacOverseas](https://github.com/yushu-ing/MacOverseas)（1,170⭐，本榜第 13 位）的"千问桥接（Siri 使用任何模型）"功能——后者在 README 里**明确致谢并链接了本仓**，说 macOS 27.3+ 千问扩展 SSE 协议字段兼容参照 [SirilLM/siri-llm](https://github.com/SirilLM/siri-llm)（MIT License，完整声明位于 `Helper/NOTICE-QwenBridge.txt`）。**这是本期少见的一处明确的致谢与许可继承**，比那些互相不致谢的镜像仓干净得多。
- **信号判断**：**实战 + 隐私友好**。MITM 抓包是这套方案的技术前提，也意味着它要求用户装自签证书并信任——**这本身就是安全风险面**，需要用户自己判断。本仓的贡献在于把 Siri 请求全留在本机、可换任意服务商。
- **适用场景**：**适合**：想把自己的模型接进 Siri 的 iOS 用户；用 Surge/Loon/Stash/Shadowrocket 的人；不想给第三方服务器传语音的人 · **不适合**：不懂 MITM 与证书信任的普通用户、在意设备安全等级的企业设备、以及需要原生 Siri 全部能力（离线能力、长尾指令）的人

### 8. [Bndrwe/bob](https://github.com/Bndrwe/bob) ⭐2,377

- **元数据**：Python，30,408KB，2026-12-18T20:56:48Z 创建。fork 206，fork/star 比 8.7%。topics 有 `3d` / `agents` / `cad` / `llm-tools` / `mcp` / `path-tracing` / `rattle`（**注意：它把 Anthropic 的 Rattle 列为技术依赖**）。
- **README 定位**：**给 AI agent 用的 3D 建模、灯光与渲染引擎**，单个 1,150,624 字节静态文件、零依赖。核心设计是"为 agent 而建"：你告诉 agent 想要什么，agent 写一小段 Bob 脚本，读 Bob 回传的检查结果，自己修错，最后交出模型/图/视频。语言小到 `bob spec` 约 1,000 token 就能看完；每个零件回来都带**紧凑的检查结论**——是否闭合实体、有几个洞、体积多大、哪些零件"几乎贴到一起但没连上"，agent 看得懂就能自己修。错误信息给出行号、列号和修法，`--preview` 可以不渲染就检查场景。
- **性能是硬数据**：README 给出 32 个测试零件、每个跑 5 次、4 核共享机器，31 个零件的几何平均：**整体（启动+建模+存 GLB）Bob 2.41ms vs Sculta 4.58ms（慢 1.9 倍）vs Blender 4.0.2 526ms（慢 218 倍）**；只算建模步是 0.89ms vs 1.90ms vs 23.5ms；**峰值内存 1.99MB vs 6.19MB vs 220MB（省 110 倍）**；冷启动 0.81ms vs 1.37ms vs 382ms；程序体积 1.15MB vs 4.06MB vs 149MB（Blender 另需 467MB 库）。README 也诚实地标注了基准的局限——"棋兵被排除，因为 Blender 的脚本对它不用布尔运算，那就不是同一件活"。另外声称通过 MCP 批量出 20 个变体，比 20 次单独调用**每个模型少约 70% token**。
- **Issue 实战反馈**：**这个仓一条 issue 都没有**（0 条）。按 skill 的口径，没有公开 issue 就短写，不能为了凑够字数注水。这本身也是一个信号：一个刚建立 3 天、2,377 星的 3D 引擎，还没有任何人提出过问题——**既可能说明质量过硬，也可能说明用户还没真正用它做活**。
- **横向对比**：同类是 Blender（免费、完整、生态巨大，但 149MB + 467MB 库、冷启动 382ms、建模慢 218 倍）、Sculta（4MB，比 Blender 快，是最直接的对标）、以及各种云端 3D 生成 API。Bob 的差异是**不是给设计师用的，是给 agent 用的**——语言小、错误可读、结果可校验、可批量省 token；代价是**功能面远小于 Blender**（是建模+灯光+路径追踪，不是完整 DCC）。
- **信号判断**：**实战（性能实测可信）+ 生态新（无 issue，验证不足）**。作者给了可比环境下的完整基准表并主动标注局限，可信度较高；但"比 Blender 快 218 倍"这类数字来自作者自己的机器，需要读者自行判断场景等价性。
- **适用场景**：**适合**：想让 coding agent 直接产出 3D 资产的人；要为大量变体省 token 的流水线；资源受限环境里要一个真能跑的建模器 · **不适合**：需要 Blender 全功能（绑定、动画、几何节点）的人、要可直接进生产管线的成熟工具的人、追求 DCC 生态与教程的人

### 9. [nexu-io/opentv](https://github.com/nexu-io/opentv) ⭐1,786

- **元数据**：TypeScript，127,143KB，2026-12-14T16:35:31Z 创建，Apache-2.0，18 个 topics 含 `dsh` / `deepseek-harness` / `dsh-plugin` / `higgsfield-alternative` / `libtv-alternative` / `reelshort` / `short-drama`。fork 370，fork/star 比 20.7%（本榜最高之一）。**这是本期唯一的 `dsh`（DeepSeek Harness）生态项目。**
- **README 定位**：开源、本地优先的 **Higgsfield 与 LibTV 替代品**，主打短剧、动态漫、lip-sync 广告的批量生产与变现，宣称成本是官方价的 1/10。四个具体能力：**① BYOA 原生**——直接用 coding agent 驱动脚本拆解、无限画布 DAG、关键帧、视频、口型同步和 FFmpeg 母带，支持 GPT-6.3 Astra、Codex、Claude Code、DeepSeek (DSH)、Antigravity、WorkBuddy，走 **49 个 Headless MCP 工具**；**② 210+ 一键可改写的短剧/动态漫/对口型广告/A/B 测试工作流**；**③ 全球变现路径**——用 MiniMax H3、HappyWan、MAGI-2、Nano Banana 3 制作，再本地化出 EN/JA/KO/ES 配音与 SRT，同时分发到 ReelShort、DramaBox、PineDrama、BUMP、Vigloo、Hongguo、TikTok、Instagram Reels；**④ 本地优先 + 并发不限**——纯本地目录 + Electron 桌面端，100% 免登录 BYOK（631+ 模型）。
- **Issue 实战反馈**：[#1](https://github.com/nexu-io/opentv/issues/1) "自定义的视频模型不认"——**9 条评论，是本榜评论最多的 issue**，说明这个项目有真实的深度使用和答疑。其他 [#2](https://github.com/nexu-io/opentv/issues/2) 是问是否支持 Tela。作者响应充分说明确实有人在拿它跑生产。
- **横向对比**：同类是 Higgsfield、LibTV 这类闭源商业 AI 视频平台，以及 ComfyUI 系的本地工作流。OpenTV 的差异是**把"AI 视频平台"做成 MCP 可编排的本地工程**（49 个 headless 工具 + 无限画布 DAG + 210 个模板 + 分发渠道清单），而不是又一个网页端生成器。它的商业模式（导流到自己的 OpenDesign Go 订阅页、多处折扣链接）也比纯工具更重。
- **信号判断**：**实战 + 商业化**。49 个 MCP 工具与 210 个工作流是有实打实工程量的活；评论密度说明有用户在跑。风险是**商业导流很重**——README 里反复出现 OpenDesign Go 的订阅链接与折扣码，读的时候要分清哪些是功能、哪些是推销。
- **适用场景**：**适合**：做短剧/动态漫/口型广告的批量生产，需要 MCP 编排与模板化复用的人；想用本地 BYOK 替代闭源 AI 视频平台的人 · **不适合**：只想生成单条视频的普通用户、在意数据完全不出本地的人（模型调用仍走各家 API）、以及分不清工具价值与订阅推销的人

### 10. [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) ⭐1,607

- **元数据**：Python，20,062KB，2026-12-16T12:56:18Z 创建，MIT，topics 有 `3d-reconstruction` / `agent-skills` / `camera-tracking` / `claude-code`。fork 116，fork/star 比 7.2%。要求 Blender 5、Python 3.10+，是 **Claude Code 插件**。
- **README 定位**：**给 coding agent 一段真实场所的视频，它算出相机位置、测量场景、在 Blender 里重建、匹配光线，并告诉你哪些是量出来的、哪些是猜的。** 交付五样东西：**① 解算好的相机**（每个标记帧的相机位置，与墙、地、屋顶、物体一起解算）；**② 真实尺寸**（以米为单位，从地砖、砖块或一个已知门高缩放）；**③ 匹配的光线**（拟合手机变化的曝光与镜头炫光，再按 footage 校色）；**④ 同一机位**（场景里的相机跟着手机的路径走）；**⑤ 证据**——每个物体都标注为**已测量 / 已估算 / 已猜测**，有误差的还给出厘米级误差。**"给出证据并标注不确定性"是它最独特的设计。**
- **README 的诚实之处**：它明确写了"你的 agent **确实会看到**它查看的画面帧，所以你的服务商的隐私条款同样适用于这些帧"——不假装本地。demo 说明也写清成果是"用 Claude Opus 5.5 在 xhigh effort 下做出来的"。
- **Issue 实战反馈**：只有 2 条，且都是**已关闭的、被接受的请求**。[#1](https://github.com/TiElixir/blender-anything/issues/1) "Have the agent install Python packages in a per-project virtual environment"（让 agent 把 Python 包装进项目级 venv），[#2](https://github.com/TiElixir/blender-anything/issues/2) "Support 3D scans (lidar or photogrammetry) as an optional input"（支持激光雷达/摄影测量扫描作为可选输入）。**两条都被接收并合并**——对一个 3 天大的仓，这是很好的闭环速度。
- **横向对比**：同类是 [Bndrwe/bob](https://github.com/Bndrwe/bob)（agent 驱动的 3D 生成，但**从零建模、不理解真实场景**）、Polycam / Luma AI（扫描重建，但**无 agent 接入、无不确定性标注**）、以及各种 photogrammetry 工具链。Blender-Anything 的差异是**输出的是可编辑的普通几何体**（README 强调"普通的、能被选中、能再编辑和重新打光的几何体"），而且**每个数字都有出处**。这直接对上 agent 时代的核心痛点：模型不怕生成，怕的是不知道自己编的。
- **信号判断**：**实战 + 研究诚信**。把"measured / estimated / guessed"写进交付物、把隐私边界写进 README、把请求合并得很干脆，这个仓的做法比它 1,607 的星数更有参考价值。风险是精度上限取决于单目视频求解，室内小房间够用、大场景未必。
- **适用场景**：**适合**：要把实景照片/视频变成可编辑 Blender 场景的游戏与影视团队；需要"带不确定性的重建"来做 AI 数据标注的人 · **不适合**：要求厘米级精度的大型外景重建、需要 LiDAR 精度的人、以及不想让画面帧上云的团队

## 完整前 30 表

| # | 仓库 | ⭐ | Δ | 赛道 | 态 | 语言 | 一句话 | 信号 |
|---|---|---:|---:|---|---|---|---|---|
| 1 | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 36,127 | - | mcp | 新上 | Python | OpenAI Skydive 的开源平替，语音+屏幕 agent，模型无关 | ⚠️ 有冒名仓发窃取器 |
| 2 | [anthropics/rattle](https://github.com/anthropics/rattle) | 25,721 | - | 其他 | 新上 | Rust | Anthropic 的依赖类型语言 + AnTT 证明助手 + x86 形式模型 | ✅ 有实测定理 |
| 3 | [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) | 7,616 | - | 其他 | 新上 | C | 5 美元 ESP32-S3 软件定义 LTE 接收器 | ✅ 社区实测 |
| 4 | [saadkamal/opensky](https://github.com/saadkamal/opensky) | 6,600 | - | agent | 新上 | JavaScript | 跨平台语音桌面 agent，已签名公证 + 74 语言 | ✅ 维护者响应快 |
| 5 | [azakhary/humanoit](https://github.com/azakhary/humanoit) | 5,424 | - | 设计skill | 新上 | JavaScript | 浏览器内 3D 角色编辑器，MetaHuman+Ornatrix+Marvelous 三合一 | ✅ 单人硬扛 |
| 6 | [lymvista/DeskDive](https://github.com/lymvista/DeskDive) | 4,513 | - | mcp | 新上 | Rust | 10–14MB 单二进制桌面控制，物理输入即暂停 | ✅ 安全机制硬 |
| 7 | [SirilLM/siri-llm](https://github.com/SirilLM/siri-llm) | 2,390 | - | 模型 | 新上 | JavaScript | MITM 改写 Siri，把 Siri 接到你自己的大模型 | ✅ 本地运行 |
| 8 | [Bndrwe/bob](https://github.com/Bndrwe/bob) | 2,377 | - | mcp | 新上 | Python | 1.15MB 给 agent 用的 3D 引擎，比 Blender 快 218 倍 | ✅ 基准有对照组 |
| 9 | [nexu-io/opentv](https://github.com/nexu-io/opentv) | 1,786 | - | mcp | 新上 | TypeScript | Higgsfield/LibTV 开源平替，49 个 MCP 工具 + 210 短剧工作流 | ✅ 评论最多 |
| 10 | [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) | 1,607 | - | agent | 新上 | Python | 手机视频反推真实尺寸 Blender 场景，标注 measured/estimated/guessed | ✅ 不确定性透明 |
| 11 | [51bodila/101-percent-of-astra-6.3](https://github.com/51bodila/101-percent-of-astra-6.3) | 1,433 | - | agent | 新上 | PowerShell | 16 个 Codex skill + AGENTS.md 规则，配好 GPT-6.3 Astra | ⚠️ 同作者多账号 |
| 12 | [web-casa/divemakeup](https://github.com/web-casa/divemakeup) | 1,183 | - | mcp | 新上 | Go | 约 30MB 的 Skydive 平替，五种本地模型后端 | ✅ 根因分析极细 |
| 13 | [yushu-ing/MacOverseas](https://github.com/yushu-ing/MacOverseas) | 1,170 | - | 其他 | 新上 | Swift | macOS 国行区码解锁体检启动台，附千问桥接 | ✅ 隐私脱敏明确 |
| 14 | [RitOnchain/opentick](https://github.com/RitOnchain/opentick) | 1,015 | - | 其他 | 新上 | HTML | 用 Anthropic Rattle 写的 TradingView 平替，130KB 单二进制 | ✅ 安全响应快 |
| 15 | [xzx34/PaperDraw](https://github.com/xzx34/PaperDraw) | 992 | - | agent | 新上 | Python | 论文图表绘制 harness，agent 写代码出图 | — |
| 16 | [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) | 898 | - | mcp | 新上 | Rust | Rust 软件应用商店与包管理器，附本地/远程 MCP | — |
| 17 | [huizhi-ai/AI-IAM](https://github.com/huizhi-ai/AI-IAM) | 872 | - | mcp | 新上 | Java | 面向人与 AI agent 的企业身份、RBAC 与网关治理 | — |
| 18 | [TestingSpecialist999/Global-AI-API-Gateway-Rankings](https://github.com/TestingSpecialist999/Global-AI-API-Gateway-Rankings) | 868 | - | 模型 | 新上 | — | 收录 84 个 AI 中转站分 6 档比价，宣称排名不接受付费调整 | ⚠️ fork 比 2.6% |
| 19 | [xuliang2024/lowb](https://github.com/xuliang2024/lowb) | 850 | - | agent | 新上 | TypeScript | 聚合 1440+ 自助小店与 170+ 中转站的行情与采购 CLI | ⚠️ 灰色地带 |
| 20 | [Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index) | 835 | - | mcp | 新上 | TypeScript | Markdown 优先的预训练知识库与 lite-graph，13 个只读 MCP 工具 | — |
| 21 | [IdentityCop/car-negotiation-skill](https://github.com/IdentityCop/car-negotiation-skill) | 833 | - | 设计skill | 新上 | — | 把买车谈判变成跨十家经销商的邮件研究与比价操作 | — |
| 22 | [naklecha/caramel-2](https://github.com/naklecha/caramel-2) | 808 | - | 模型 | 新上 | Python | 1.1B 语音模型，会笑、会迟疑、会口吃，MacBook 本地跑 | — |
| 23 | [A7s-AI/a7s-builder](https://github.com/A7s-AI/a7s-builder) | 703 | - | mcp | 新上 | TypeScript | 把一句愿望变成 Cloudflare 上的生产级 AI 产品 | — |
| 24 | [jd-opensource/AnyDive](https://github.com/jd-opensource/AnyDive) | 671 | - | agent | 新上 | JavaScript | 京东 Joy Future 学院出品，统一 CUA 与 RUA 的 agent 框架 | — |
| 25 | [voyager-so/physika](https://github.com/voyager-so/physika) | 574 | - | agent | 新上 | C++ | 给 AI agent 用的物理引擎，Blender 里烘布料与破碎 | — |
| 26 | [DanielOu1208/stardive](https://github.com/DanielOu1208/stardive) | 573 | - | agent | 新上 | Swift | iPhone 上实时运行的语音 agent，能操作手机 | — |
| 27 | [icodehq/icode-dive](https://github.com/icodehq/icode-dive) | 570 | - | agent | 新上 | Go | 语音优先、完全本地的 Skydive 平替 | ⚠️ fork 比 4.4% |
| 28 | [EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive) | 537 | - | mcp | 新上 | Python | 号称完全本地免费的 Skydive 平替第一把交椅 | ✅ fork 比 21% |
| 29 | [RitOnchain/awesome-free-fable](https://github.com/RitOnchain/awesome-free-fable) | 525 | - | 模型 | 新上 | Python | 蒸馏自 Fable 5 编码轨迹的免费本地编码模型，Qwen4-35B-A3B | — |
| 30 | [alesha-pro/weird-silicon](https://github.com/alesha-pro/weird-silicon) | 509 | - | 其他 | 新上 | Python | 六个把神经网络塞进 H.264 解码器等硬件层的实验 | — |

## 其余简评

**11. [51bodila/101-percent-of-astra-6.3](https://github.com/51bodila/101-percent-of-astra-6.3)**（1,433⭐，PowerShell，181 个文件）把 GPT-6.3 Astra 的官方文档与工程师建议打包成 16 个 Codex skill、10 条 AGENTS.md 规则和一个 `codex -p astra` 配置档，每个 skill 配一张截图，规则来源全部列在 SOURCES.md 里并把自创的部分标为 OURS，安装脚本用 PowerShell 与 shell 双版本。设计上是"小任务不打开任何 skill，大任务由 AGENTS.md 指向对应 skill"，这个渐进披露的思路不错。**但要说清楚**：作者 `51bodila` 在 6 天里并行经营着一串同质账号（`all-uncensored-ai` 8,259⭐、`quant-trading-math` 4,116⭐、`awesome-chatgpt-trading` 1,211⭐、`jailbreak-ai` 361⭐），而本期与上期都确认过 `51bodila/awesome-chatgpt-trading` 与 `RitOnchain/awesome-claude-trading` 是同一套内容的镜像、双方互不致谢。**这个仓本身没有 issue（0 条），内容也没法验证作者是否原创，建议当配置样例看，不要当可信教程用。**

**12. [web-casa/divemakeup](https://github.com/web-casa/divemakeup)**（1,183⭐，Go，约 30MB）主打"约 30MB 的 Skydive 平替"，五后端本地引擎（内置/Ollama/LM Studio/Lemonade/oMLX）、自动探测 oMLX 的 `:13305` 端点、本地 STT/TTS、8 种界面语言。**它的 issue 区是本期质量最高的之一**：维护者 `yeagoo` 对每条报告都给出根因行号并说明修在哪个版本——比如用户报告 macOS 上"已授权显示器"仍报错，他定位到 `internal/platform/observe/darwin_observe.go:587` 把宏 `kCGSSessionOnConsoleKey` 写成了 `kCGSessionOnConsoleKey`，导致 `hasOnConsole` 恒为 false、fail-closed 检查永远返回 `LockStateUnknown` 从而在活跃会话下阻止采集，**这是 v0.5.3 引入的 P0 回归**，随即发 v0.5.4 热修；另有一条报告指出 `DisableThinking` 发送的是 Ollama 专属的 `"think": false`，在 oMLX 上被静默忽略（且 `turn_judge.go` 只有 48 token 预算，会整个被推理 token 吃掉），修复方案是按后端能力分派 `chat_template_kwargs.enable_thinking`。它还有一条"渲染后秘密扫描命中会触发一次有界重渲染"的自愈机制，扫描时同时看原始 HTML 与 `html.unescape()` 后的内容。**但 fork/star 比 6.9%、且 `--mcp-stdio` 在 Windows 上因 owner-only DACL 失败（[#1](https://github.com/web-casa/divemakeup/issues/1)）**，落地前要测自己的平台。**

**13. [yushu-ing/MacOverseas](https://github.com/yushu-ing/MacOverseas)**（1,170⭐，Swift）做 macOS Apple 生态的国行区码解锁体检与启动台：只读体检、实时纯净度显示、防卡 13%、一键装区码解锁、免重启热切语言，隐私上做得相当讲究——**完整公网 IP 只在内存里做分流比对后立刻脱敏成 `a.b.*.*` 并丢弃**，界面、脱敏报告与 AI 提示词都不含完整 IP、经纬度、密码、API Key 或订阅链接；"交给 AI 全搞定"写入的脱敏指令文件权限是 `0600`。它同时是 macOS 上千问桥接的提供方，并在 README 里明确致谢 [SirilLM/siri-llm](https://github.com/SirilLM/siri-llm) 的协议兼容参考与 MIT 声明位置。issue 里也有真实的翻车反馈：[#3](https://github.com/yushu-ing/MacOverseas/issues/3) "花了非常多的时间和小火箭的规则做对抗"、[#2](https://github.com/yushu-ing/MacOverseas/issues/2) "哎呀，出了一點問題。請再試一次。"。**它涉及修改系统区域码与 SIP 配置，风险等级明显高于同榜其他工具，建议只在备用机折腾。**

**14. [RitOnchain/opentick](https://github.com/RitOnchain/opentick)**（1,015⭐，HTML）是**用 Anthropic 的 Rattle 写的** TradingView 替代品：整个终端 UI 只有 130KB，4 个市场 30 天实时行情约占 8MB 内存、零依赖，单个原生二进制，8 个时间周期 + 8 个指标 + 11 个绘图工具 + 价格警报 + bar replay + 盘口 + 模拟交易。**它是本榜唯一把榜二的新语言真正用起来的项目**——用 dependently-typed 语言写一个交易终端，本身就是 Rattle 的一次现实检验。安全上做得出色：用户 `jsawyerdev` 报告的一组问题被一次性修完——POST 现在需要 `X-OpenTick` 头加同源 `Origin`，防止别的网站恶意交易或重置账户；无 token 时服务端只接受 `localhost` 或 IP 地址的请求以阻断 DNS rebinding；超出 loopback 且没设 `OPENTICK_TOKEN` 会警告；连接数上限 64、直播流上限 16、超出返回 503，每个 socket 有读写超时；`side` 字段变成必填，非 LONG/BUY 或 SHORT/SELL 一律 400。**注意**：这些回复全部标注 "Generated by Claude Code"。

**15. [xzx34/PaperDraw](https://github.com/xzx34/PaperDraw)**（992⭐，Python）是给论文画图和画表的 harness，安装方式是让 agent 读 INSTALL.md 后自动完成，安装过程中 agent 会为本地环境写好模型接口并做测试，流程与图示规范都固定下来。它把"学术插图的常见错误"（配色、字体、图标、信息密度、以及**AI 惯用的坏习惯**）整理成检查项供 agent 规避，还要求 agent 在第一次调用前先列出在用的模型服务并征得作者许可。**这类"把审美规范工程化成可执行规则"的尝试，是 agent 时代少见的题材。**

**16. [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard)**（898⭐，Rust）做 Rust 软件的应用商店与包管理器，定位是"给 Rust 生态的替代品目录"——VS Code 的替代、grep 的替代、TeamViewer 的替代各是什么，容器里一目了然。对 agent 友好得很具体：提供**只读 MCP server**（网页端与本地 `rustyard mcp` 两种），以及一句提示词让 agent "发现项目里的旧工具、找到替代品、经你批准后安装"。**它还是本榜少数把 MCP 定位成"只读 + 需批准"而非"任意执行"的实现。**

**17. [huizhi-ai/AI-IAM](https://github.com/huizhi-ai/AI-IAM)**（872⭐，Java）做面向人与 AI agent 的企业身份、RBAC 与网关治理，带 CI、CodeQL 扫描与 release 流程，中英文双文档。定位很对——企业里最先崩的往往不是模型能力，而是**"哪个 agent 有权调哪个接口"**。**但 fork/star 比只有 4.6%，是本榜除中转站类外最低的，说明关注度远大于实际使用沉淀，落地前建议先看它怎么处理密钥轮转与审计日志。**

**18. [TestingSpecialist999/Global-AI-API-Gateway-Rankings](https://github.com/TestingSpecialist999/Global-AI-API-Gateway-Rankings)**（868⭐，无语言标记，95KB）收录 **84 个 AI 中转站**、分 6 个档位，对比 GPT 6.2 Sol、GPT 6.3 Astra、Claude Opus 5.5 的按量计费价格（统一换算成美元/百万 Token，斜线左输入右输出），并列出各家官方原价作为基线，声明"收录免费，排名不接受付费调整"。**但要提醒的是**：仓库描述里堆了近 60 个 SEO 关键词（"国内AI中转站排行榜""全网最全AI中转站""Codex中转"…），fork/star 比仅 2.6%，账号名 `TestingSpecialist999` 也很像一次性账号。**中转站本身就是灰色地带（数据经它过一手就可能被看到），排行榜值得读，价格与隐私风险要自己判断。**

**19. [xuliang2024/lowb](https://github.com/xuliang2024/lowb)**（850⭐，TypeScript）做 AI 订阅与账号的行情聚合：1,440+ 自助小店、39,500+ 在售商品、170+ API 中转站，覆盖 ChatGPT Plus/Pro/Team、Claude Pro/Max、Gemini、Grok、Cursor、API 额度、海外邮箱与接码服务，提供 90 天调价追踪、30 天心跳监控，还有零依赖的采购 CLI 和 `llms.txt`（为 GEO/AI 搜索优化）。**技术上做得挺认真**（有 llms.txt、有 CLI、有心跳监控），**但它聚合的标的本身包含"卡网""海外邮箱""接码服务"——这些是账号灰产的上游，把它当比价工具看没问题，当采购渠道就要自己想清楚。**

**20. [Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index)**（835⭐，TypeScript）是一份 Markdown 优先、面向 agent 的预训练技术索引与 lite-graph，覆盖经典到前沿的模型训练方法，**39 条端到端组合的里程碑复现路径**，并提供 `AGENTS.md` 玩法手册、`/api/v1/manifest.json` 等静态产物、13 个只读 MCP 工具（stdio 与 Streamable HTTP 双通道）、Scalar OpenAPI 3.1 文档与本地 CLI。最诚实的一处是它自己写明："v0.1 语料由 AI 辅助的文献研究原创合成（CC0 1.0），**未复制粘贴任何论文 tex**"，并且提供 `npm run verify:sources` 做 arXiv API 标题匹配与 DOI 句柄校验的实时验证脚本。**fork/star 比 27.5%，是本榜最高——说明大家是真的在 fork 它做二次加工。**

**21. [IdentityCop/car-negotiation-skill](https://github.com/IdentityCop/car-negotiation-skill)**（833⭐，无语言标记，17KB）是一个 Claude skill，思路很聪明：**把买车谈判从"展厅里坐四个小时"搬进邮件，一次对十家经销商同时操作**，让"厂家补贴、库存成本、费用空间"这些经销商的优势方变成你的信息优势。README 写它"源自一次真实购买，然后泛化到任意品牌型号配置"。核心那条建议也写得实在："在价格定下来之前，不要对车产生感情牵绊。"

**22. [naklecha/caramel-2](https://github.com/naklecha/caramel-2)**（808⭐，Python）是一个 **1.1B 参数的文本转语音模型**，跑在消费级硬件上（Apple Silicon 的 MacBook），主打"听起来像人"——会笑、会迟疑、会像人一样卡顿，两个英文音色（一女一女/一男），**完全离线运行**，README 说它是我们所知的当前人声合成 SOTA。两个英文音色、完全离线、1.1B 能跑在 MacBook 上，这组合在 2026 年是实打实的进步。

**23. [A7s-AI/a7s-builder](https://github.com/A7s-AI/a7s-builder)**（703⭐，TypeScript）宣称"把一句愿望变成 Cloudflare 上的生产级 AI 产品"，给 coding agent 用的入口是一句 `/start.md` 提示词，文档有 10 篇指南 × 8 种语言，附 Cloudflare 原生与 `cf` CLI 两条路，本地预览标 $0。**fork/star 比 46.5%，是本榜最高**——这类"给 agent 用的脚手架"被大量 fork 使用是正常的，但也要留意：脚手架类项目的真实价值取决于背后的托管服务是否长期可用。

**24. [jd-opensource/AnyDive](https://github.com/jd-opensource/AnyDive)**（671⭐，JavaScript）是京东 Joy Future 学院出品的**统一 Anything-Use Agent (AUA) 框架**，一句话概括其野心："Any OS. Any device. CUA and RUA."——CUA 是 Computer Use Agent（看屏幕点鼠标），RUA 是另一类更宽的设备操作抽象。**它是本期唯一有大型企业背景的项目**，也是"平替赛"里最晚入场、却选择了做框架而非做应用的一个。

**25. [voyager-so/physika](https://github.com/voyager-so/physika)**（574⭐，C++）是给 AI agent 用的开源物理引擎，从 Blender 起步：把 Blender 的布料烘焙、刚体、破碎等能力暴露成 agent 可调用的接口，三种用法分别是给 agent/CLI（描述镜头或跑无头烘焙，产出 JSON 报告）、给 Blender（烘焙绑定与刚体）、给流水线（`npx skills add voyager-so/physika` 装 skill）。**JSON 报告 + skill 安装这个组合，是把传统 DCC 能力接进 agent 生态最省事的路径。**

**26. [DanielOu1208/stardive](https://github.com/DanielOu1208/stardive)**（573⭐，Swift）做 iPhone 上运行的语音 agent："告诉 iPhone 你想干什么，看着它发生"，支持 iOS 27+，附 IPA 下载与源码构建，模型自选。它把**隐私**写成了独立章节而不是附录，README 顶部标注 "status: experimental"——在 agent 能操作手机这件事上，敢标 experimental 反而是负责。

**27. [icodehq/icode-dive](https://github.com/icodehq/icode-dive)**（570⭐，Go）自述为"语音优先、完全本地的 Skydive 平替"，走的是与 freefall 相同的技术路线但用 Go 实现，主打不依赖云。**需要留意的是它的 fork/star 比只有 4.4%**（30 fork 对 570 星），在 8 个平替项目里最低——关注度与真实使用沉淀之间可能有落差，选型时建议先跑起来再决定。

**28. [EschatiaLabs/localdive](https://github.com/EschatiaLabs/localdive)**（537⭐，Python）自我标榜是"完全本地、免费、开源的 Skydive 替代品第一把交椅"，支持在自己的 Mac / Windows / Linux 上跑模型完成听、答、指、点，**npm 包名就是 `localdive`**，README 里嵌了 `mcp-name: io.github.EschatiaLabs/localdive` 声明，并提供 npm 与 brew 两条安装路径、8 个语言本地化与 Sponsor 区。**它的 fork/star 比 21.0%，在平替赛 8 个仓里最高**——这个比例对"本地工具型"项目是健康信号（意味着有人真的 clone 下来改）。

**29. [RitOnchain/awesome-free-fable](https://github.com/RitOnchain/awesome-free-fable)**（525⭐，Python）提供一份**从 Fable 5 编码轨迹蒸馏出来的免费本地编码模型**：Qwen4-35B-A3B 的 Fable-5-Distill 版本，GGUF 格式，跑在 llama.cpp 上，模型许可证标 Apache 2.0，权重挂在 HuggingFace。README 结构是典型的 awesome 仓风格（深浅色 banner + 徽章 + 目录锚点），并提供 pip 与 brew 两条路径。**注意与上期的关联**：同作者的 `awesome-claude-trading` 在本期掉出榜单（已跌到 30 名开外），且该作者与 `51bodila` 之间的镜像问题在 W50 已被实测确认（9 个同名文件里 1 个完全相同、6 个相似度 0.90–0.95，差异几乎全是 Claude→ChatGPT 替换，两仓互不致谢）。

**30. [alesha-pro/weird-silicon](https://github.com/alesha-pro/weird-silicon)**（509⭐，Python）做六个"把神经网络塞进硅片里"的实验，每个都有完整复现材料：H.264 运动补偿引擎里跑 GRU、用 7.4kbps 驱动一个说话头像（零客户端 AI）、把训练好的情感 RNN 直接编译进 1.27MB 的 `.otf` 字体（SST-2 达 85.83%，零 JS，HarfBuzz 与 CoreText 都能渲染）、CPU MMU 4KiB 页表里做 PTE 调优（`mmap MAP_FIXED` 实现 0 字节权重差的 LLM adapter）、GPU SM86 L1 I-Cache 与 LOP3.LUT 里的网络、以及 OpenType GSUB 文本整形器里的网络；其中一项宣称比 C++ cuBLAS FP16 快 25.7x–119.8x，同时保持 98.8%–100.3% 的并发 256MB LLM 解码带宽。**它是上期榜一 [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) 的姊妹仓**——同一个作者，同一套"裸金属 + 手写汇编"的路线。

## 数据方法

**口径**：本期窗口为 **2026-12-14..2026-12-20**（UTC 闭区间，日期由 `scripts/windows.py --route weekly` 生成）。数据源是 GitHub Search API，查询式 `created:2026-12-14..2026-12-20 archived:false (ai OR llm OR agent OR mcp OR assistant) in:readme`，按 `stars` 降序取满 100 条后交 `scripts/rank.py` 过滤与排序，取前 30。**口径是"窗口内新创建仓库按当前总星排序"，不是"窗口内涨星数"**——这一点决定了榜单的性质：它衡量的是一周内涌现的新项目，而不是老项目的热度增量。

**过滤与剔除**：原始 100 条，`rank.py` 剔除 8 条后保留 92 条，取前 30。剔除明细：`the-shop/mitnc`（4KB 且无语言标记，说明页空壳）、`IA-pour-adultes/ai-best-video-tool`、`arkanapatrick/AI-Waifu-Generator`、`erlansandi76/AI-Futa-Manhwa-Generator`、`anbianpatrick/AI-Manga-Girl-Generator`、`kesnsandi/Uncensored-AI-Image-Video-Generator`、`julianpatrick73/Anime-AI-Image-Video-Generator`（7 条命中成人/脱衣生成关键词）。**榜单 30 条全部为新上、零连榜**——因为窗口内新建的仓库不可能出现在上期窗口里，与上期快照的交集天然为空。

**`in:readme` 是子串级匹配，不是 AI 项目判定**：匹配 README 里任何位置出现的 ai / llm / agent / mcp / assistant 独立词。本期 30 条里，**至少 4 条并非 AI 产品**：[jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem)（唯一命中是一句"给 AI coding agent 的注意事项"）、[anthropics/rattle](https://github.com/anthropics/rattle)（命中来自"proof assistant"一词与"给 AI model 的两个 skill"）、[IdentityCop/car-negotiation-skill](https://github.com/IdentityCop/car-negotiation-skill)（命中来自 "Claude.ai"）、[yushu-ing/MacOverseas](https://github.com/yushu-ing/MacOverseas)（命中来自 Apple 智能 / Siri AI 功能名与"交给 AI 全搞定"按钮）。这 4 条都是真项目、都是好项目，但读者应自行判断"这是 AI 题材"还是"AI 参与开发"。

**工厂仓检测（四步，本期全部实测）**：

1. **README 模板指纹检索**——用 W48 的 Windows 小工具指纹（同时含 "Download the Windows application" 与 `libvlc.dll`）扫本期窗口，只命中 3 个仓（`zoran382/PrismLauncher-Multi-Instance-Manager` 67⭐、`Nova9757/PrismLauncher-Batch` 72⭐、`void75109/PrismLauncher-Easy-Instances` 139⭐，fork 均为 0），**比 W50 的 13 仓继续衰减、且全部未进 Top 30**。用 "awesome trading" 扫本期窗口只命中 1 个 0 星仓，**W50 发现的量化课程镜像家族本期基本消失**。
2. **fork/star 比**——Top 30 里绝大多数落在 4.6%–21% 的健康区间（`A7s-AI/a7s-builder` 46.5% 最高，因其是可复用脚手架；`Sudhendra/pretrain-index` 27.5% 次高，因其是被二次加工的知识库）。**最低的三个是 `TestingSpecialist999/Global-AI-API-Gateway-Rankings` 2.6%、`icodehq/icode-dive` 4.4%、`huizhi-ai/AI-IAM` 4.6%**，已在上表标注。
3. **git blob SHA1 逐文件比对**——对 8 个"Skydive 平替"仓做全量树比对（8 仓共 3,190 个文件），**同路径同 SHA1 的只有 `docs/.nojekyll`（空文件）一项，源码零重合**。这一条直接排除了"平替赛是刷星工厂"的猜测：它们是 8 个语言栈上的独立实现。对 `freefall-desktop/freefall`（冒名仓）与真 `walidboulanouar/freefall` 做同名文件尺寸比对，**47 个文件中 44 个尺寸完全一致**（含全部 12 个 assets 二进制与 `src/freefall/` 下 26 个源码文件），只有 `README.md`（41,591 vs 51,363）、`src/freefall/commands.py`（28,401 vs 28,760）、`src/freefall/console.py`（7,022 vs 1,756）三处不同——**冒名仓抄的是源码，但发的是另一个程序**。
4. **release asset 下载验真伪**——冒名仓唯一资产 `freefall-x64.7z`（74,616,041 字节）SHA256 `1885a28bbb2eaef4413f70bc73090149ee8d6839d5b473f3b0e02ba100334c95`，解包得 `freefall-x64.exe`（86,063,104 字节）SHA256 `fecec369c64786285806e6b28c0218a12f16f4a752b121a64f21c8fd056256b2`，**两个哈希与用户 `sbavila` 在 issue 里报的一字不差**；exe 内字符串含 `cuckoomon.dll`/`SbieDll.dll`/`SxIn.dll`/`cmdvrt32.dll`/`ollydbg.exe`/`x64dbg.exe`/`wireshark.exe`/`fiddler.exe` 等沙箱探针串，以及 `BOT/SANDBOX DETECTED - BLOCKING`、`[TIER0]` 分级检测、`ipconfig 10.0.2.15`（VirtualBox 默认 NAT）、`[TOKEN] Fetching access token from server`、剪贴板 API 与 GPU 型号指纹表。**全程只读文件与字符串，未运行该 exe。**（下载 release asset 不占 GitHub API 配额。）

**本期未取到的信号**：star history 因 star-history.com 限流未取；HN / Reddit / X 讨论因无凭证未取；免费平替赛 8 个仓之间的横向性能对比无统一测试台，只做了文件级与 fork 比级的对比。

**样本构成与偏差**：语言分布 Python 8、JavaScript 4、TypeScript 4、Rust 3、Go 2、Swift 2、无语言标记 2、C 1、PowerShell 1、HTML 1、Java 1、C++ 1；**描述含中文 5 条**（`siri-llm`、`opentv`、`MacOverseas`、`Global-AI-API-Gateway-Rankings`、`lowb`），其余 25 条为英文。**偏差提示**：其一，`in:readme` 子串匹配会把非 AI 项目带进来（本期 4 席）；其二，榜单只覆盖**窗口内新建**仓库，因此成熟项目的更新不会出现在这里；其三，匿名调用配额为 60 次/小时且本期 PAT（`~/.private/gh-trending-token`）返回 **401 Bad credentials**，全程走匿名配额，深挖数据在配额耗尽前完成，深度未能再扩。

**slug 命名**：`github-weekly-2026-W51`（窗口所属 ISO 周，用该窗口周一的 ISO 年周，而非跑任务当天）。
