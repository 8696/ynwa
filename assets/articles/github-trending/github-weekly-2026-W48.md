# GitHub 周榜 · 2026-W48 · 108 个 Windows 小工具批量刷星冲进周榜，VIctory 兼容层四分天下

## 核心信号

- **一个 Windows 小工具工厂在 2026-11-23..2026-11-29 内批量产出 108 个仓库、累计 38,139 星，Top 30 里占了 2 席。** 用 README 模板指纹（同时含 `Download the Windows application` 与 `libvlc.dll`）做检索，窗口内命中 108 个仓库，其中 22 个星数破千，最高 1,842 星。**这是一条刚起势的产线**：同样的指纹在 9 月、10 月、以及 11-01..11-15 均为 **0 个**，11-16..11-22 只有 11 个，11-23..11-29 直接跳到 108 个，11 月整月 119 个——不到两周翻了十倍。窗口内生产分四批：11-23 一批 10 个（8 个有星，合计 10,210 星）、11-26 一批 21 个（**全部 0 星**）、11-27 一批 14 个（合计 21,077 星，单批最猛）、11-28 一批 1 个、11-29 一批 62 个（合计 6,852 星）。**108 个仓库的 fork 合计只有 9 个**（fork/star = 0.024%）——真实项目被大量 fork 不会是这个比例。更说明问题的是**同一批应用名被不同 owner 反复占用**：`Lift6289/windows-dwm-blur-glass-customizer`（11-26，0 星）与 `Riven-639/windows-dwm-blur-glass-customizer`（11-27，1,294 星）、`waft7482/windows-clipboard-sync-manager`（11-26，0 星）与 `Codelab781/windows-clipboard-sync-manager`（11-27，1,773 星）——先占位、再由另一个账号顶上去冲星，是典型的话术式抢注。
- **决定性证据：这些仓库发出来的 exe 是同一个二进制。** [flint63-code/gitdesk-windows](https://github.com/flint63-code/gitdesk-windows)、[Red2076-arch/waifu2x-image-upscaler-windows](https://github.com/Red2076-arch/waifu2x-image-upscaler-windows)、[Leaf82770/windows-mica-backdrop-customizer](https://github.com/Leaf82770/windows-mica-backdrop-customizer)、[quartzdev666/windows-pdf-editor](https://github.com/quartzdev666/windows-pdf-editor)、[Ash793318/windows-hardware-monitor](https://github.com/Ash793318/windows-hardware-monitor) 五个仓库的 `latest.exe` SHA256 完全相同（`63d0d02df6e466d6`，1,050,048 字节），`libvlc.dll` 也完全相同（`a55aba415647b159`，2,153,063 字节）。解开这个 exe 的字符串，里面写着 **VLC media player 3.0.24** 的崩溃上报代码。换句话说：所谓「waifu2x 图像放大器」「Windows PDF 编辑器」，发出去的其实是改了名字的 VLC 播放器。三个仓库的 release zip 里的 exe 内容也逐字节相同（同一个 `63d0d02d…`）。
- **真正的 AI 含量集中在前四名。** [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)（3,706 星）用纯 x86-64 NASM 手写 Qwen3 推理、裸机 OS 和 Mini-GPT 训练器；[nexu-io/opengame](https://github.com/nexu-io/opengame)（3,548 星）把 22 个本地编码 agent 变成全栈 AI 游戏工作室；[DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill)（2,308 星）和 [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers)（1,957 星）分别是「形式化验证型工程 skill」和「批量数据删除函工具」。**Top 30 里只有 7 个项目的描述里真的带 AI 词**，其余 23 个是靠 README 顺带提到 agent / AI 才被 `in:readme` 捞进来的（详见文末口径披露）。
- **VIctory（Xbox Series 兼容层）生态独占一整条赛道。** [stellarr-studio/kelvaroq](https://github.com/stellarr-studio/kelvaroq)（650 星）、[ProjectLeonidaL/leonida](https://github.com/ProjectLeonidaL/leonida)（601 星）、[TaynanGT/Vice-Tay](https://github.com/TaynanGT/Vice-Tay)（453 星）、[pragyaangaur/VIctory-macOS](https://github.com/pragyaangaur/VIctory-macOS)（385 星）四个 fork 同源项目挤进 Top 30，另有 [readmet3xt-lab/foxhound](https://github.com/readmet3xt-lab/foxhound)（269 星）在第 43 位。**这是本期唯一有真实用户共建痕迹的生态**——每个 fork 都有几十上百条 issue/PR，讨论具体到 GPU 驱动、内存布局、Wine 兼容性。
- **对照上期（W47，2026-11-16..2026-11-22）：30 条全部是新上榜，0 条留存。** 上期 Top 30 里的 10 个 `*-pro-win` 克隆仓（filmora-win、topaz-denoise-ai-win、descript-pro-win 等）本期全部掉出，星级整齐落在 356–363 之间。**注意这是另一种命名族**：它们用的是 `XX-pro-win` 命名、载荷是从 `windows-installer.pro` 拉 PowerShell 脚本，而本期工厂用 `windows-*` 命名、载荷是改名 VLC。同类打法、不同批次——而且这 10 个仓现在**已全部 404 下架**（仓库与 tree 接口均取不到），说明对方在上期被识破后直接弃号。

## 重点深挖

### 1. [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)

**3,706 星**｜Python（主语言标注，实际产物是 NASM 汇编）｜topics: assembly / avx2 / bare-metal / llm / nasm / osdev / qwen / transformer / x86-64｜MIT｜创建 2026-11-25，仓库 530 KB

**一句话**：把大模型推理塞进「不该塞的地方」——裸机 x86-64 汇编、Ring -1 虚拟机监控器、Linux 内核 eBPF，全程零 libc、零运行时依赖。

这个仓库分成 5 个阶段，每阶段都刻意压到几十 KB：

| 阶段 | 产物 | 体积 | 技术栈 | 头条指标 |
|---|---|---:|---|---|
| 01 | Qwen3-0.6B 静态 ELF 推理 | 15.1 KB | 纯 x86-64 NASM | 126.8 tok/s，较 [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) CPU 快 18%–36% |
| 02 | 可启动裸机 OS | 25.4 KB | 纯 x86-64 NASM | 74–94 ms 启动，KVM 16 vCPU 下 134.9 tok/s，Proxmox 磁盘 0 GB |
| 03 | Mini-GPT 训练器 + 盲文 TUI | 33.9 KB | 纯 x86-64 NASM | 27,662 tok/s，梯度余弦与 PyTorch 一致到 1.0000000000 |
| 04 | Ring -1 SVM 虚拟机监控器 | 75.4 KB | NASM + 零 libc C | MiniCPM5-2B 内核内崩溃补丁 97.54% pass@1，危险继续率 0% |
| 05 | Linux 6.12 eBPF LSM | 21.3 KB | eBPF C + INT8 RNN | 中位钩子 5.65 µs，500/500 零 LSB 一致，支持原子热替换 |

设计上值得记的三点：一是 INT8×INT8 AVX2+F16C 内核（`vpmaddubsw`/`vpmaddwd`）+ FP16 block scale，把 Qwen3-0.6B 塞进 15 KB 的静态 ELF；二是「裸机 OS 与用户态逐字节一致」的验证方式——Phase 2 在 1–32 个 KVM vCPU 和真实 Proxmox VE 上与 Phase 1 token 级完全一致；三是 Phase 4 直接在 ring 0 打补丁修内核崩溃，122 个未见过的场景里通过 119 个。

**⚠️ 争议信号**：[#29](https://github.com/alesha-pro/llm.asm/issues/29) 是一份**独立第三方复现报告**，作者在 Zen 4（8C/16T，3D V-Cache）上逐字节复现了构建结果，确认裸机一致性没问题，但指出 `FAST_Q8=1` 的输出**与仓库自己的 Q8_0 参考实现不一致**——报告里直说「README 的基准表里有一部分站不住」。这类「作者自己贴出可被证伪的独立复现」的 issue，在 AI 开源项目里不多见。同样值得注意的是 [#26](https://github.com/alesha-pro/llm.asm/issues/26)：Windows 上用 MSYS/UCRT64 构建 Phase-2 能跑但性能只有约 2 tok/s，作者回复阶段 1 因需要更复杂的 Windows 可执行代码改造而未尝试。

**✅ 实战信号**：[#20](https://github.com/alesha-pro/llm.asm/issues/20) 里开发者 tcsenpai 已经基于它做出了 [tcsenpai/ringzero](https://github.com/tcsenpai/ringzero)——一个 Rust `no_std` 的 Limine OS，把 llm.asm 引擎放进 ring 0 当系统代理，Qwen3.5-4B 在 shell 里应答并调用类型化内核工具。作者把这行写进了 README 的 Ecosystem 段，说明外部移植是真实存在的，不是 PPT。

**横向对比**：同类项目要么是 [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) 这种「C/C++ + SIMD 的高性能库」，要么是 [ml-explore/mlx](https://github.com/ml-explore/mlx)、[tinygrad/tinygrad](https://github.com/tinygrad/tinygrad) 这类「Python 层的张量框架」。llm.asm 走的是第三条路——**把「可形式化验证的最小体积」当成第一指标**，代价是只能用 x86-64 且必须手写汇编。相似定位的还有 [tcsenpai/ringzero](https://github.com/tcsenpai/ringzero)（同一作者的下游 OS）。

**适用场景**：**适合**做嵌入式推理极限优化、教学 x86-64 汇编与裸机编程、或研究「LLM 推理进内核 / 进 ring 0」这种非常规路径 · **不适合**生产环境部署——性能只在 0.6B 小模型上成立，且强绑 x86-64 + AVX2/FMA/F16C 指令集。

### 2. [nexu-io/opengame](https://github.com/nexu-io/opengame)

**3,548 星**｜TypeScript｜topics: ai-agents / claude-code / codex / deepseek-harness / dsh / game-engine / indie-game / mcp / threejs / unity / unreal-engine / vibe-coding / wechat-minigame｜Apache-2.0｜组织账号，创建 2026-11-25，仓库 1.6 GB

**一句话**：把 DeepSeek / Claude Code / Codex / Gemini 等 22 个本地编码 agent 变成「AI 版 Unity + Unreal」，从一句话到可上架的 3D 游戏与 9:16 小游戏广告。

核心设计是 **Game-as-Code**：把「已验证的游戏工程」和「主题 / 美术 / 内容」拆开。每个模板都是干净的源码（`index.html` + 确定性 `logic.js` + 内置 Three.js），外加结构化设计文档（`design/plan.md`、`style.md`、`assets.csv`、`verification.md`）。Remix 时只换皮不改物理和胜负规则，所以便宜模型（DeepSeek）也能用；要做 AAA 级 3D 再上 Claude Fable 5.2 / Opus / Codex / Gemini。仓库内自带 **25 个可直接玩的模板**（Tidebreaker 3D 竞速、Starlight Bastion 体素射击、Glyph Garden 动画三消、Slime Swell 9:16 竖屏等），完整源码可查可改。

**MCP 是它的骨架**：提供 12 个 `openmotion_game_*` 工具，五个工具构成自动化工序闭环——

1. `openmotion_game_validate`：静态检查 + 50 tick 逻辑冒烟测试（每 tick < 5 ms）
2. `openmotion_game_simulate`：三层确定性平衡性模拟（高手路线必须能赢、弱路线要吃力、挂机玩家要干净地输，上限 2500 tick）
3. `openmotion_game_playtest`：无头 Chromium 真实键鼠/触控驱动，1–4 客户端，检查 3C 响应、`390×844` 移动端布局、控制台与网络零报错
4. `openmotion_game_capture_cover`：隔离环境截 `1280×720` 封面
5. `openmotion_game_trailer`：录 3 段 5 秒真实游玩片段，合成约 19 秒可编辑 MP4

多模态走 Model Gateway（BYOK，密钥本地保存）：GPT Image 2.6 / Seedream / FLUX 出素材，ElevenLabs Music v2 + Suno v4 出音乐，ElevenLabs v3 + BytePlus TTS 出语音，Wan 2.7 / Seedance 2.5 出运镜，音效直接在 Web Audio 里合成。**全部有零密钥兜底**——程序化 Canvas 精灵、程序化贴图、Web Audio 合成配乐，所以可以 100% 不花 API 钱做完整游戏。

**实战信号**：这个仓库的 100 条 issue 拉回来一看 **0 条 issue、100 条全是 PR**，其中 `Afloat16` 一人提了 50 条，PR 标题全是 `feat(game-publish): …` / `feat(game-cloud): …` 这种工程化措辞，跨度只有 2026-11-27 到 11-29 三天。**83 个 open issue 的数字全部来自 PR**（GitHub 把 open PR 也计入 open_issues_count）。这是典型的「内部多团队并行 + 外部贡献者几乎没有」的形态：产品化程度高，社区讨论深度低。

**横向对比**：同类是 [stability-ai/stable-diffusion-webui](https://github.com/stability-ai/stable-diffusion-webui)、[bmaltais/ComfyUI](https://github.com/bmaltais/ComfyUI) 系的「AI 出图」路线，以及 [Tencent-Hunyuan/Hunyuan3D](https://github.com/Tencent-Hunyuan/Hunyuan3D) 这类「模型出 3D」路线。opengame 反过来——**不赌某个生成模型，而是赌「游戏是可验证的工程」**，把模型换成 DeepSeek 也照样能出可玩的成品。

**适用场景**：**适合**独立游戏 / 互动广告 / 小游戏工作室做快速原型与批量换皮，或做「AI 生成 + 自动 QA」工具链 · **不适合**严肃 3A 项目——仓库 1.6 GB、依赖 Git LFS、要求 Node 22.18+，且模板风格高度统一，容易做出同质化产品。

### 3. [DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill)

**2,308 星**｜JavaScript｜topics: agent-skills / claude-code / codex / skills｜MIT｜beta 版本，创建 2026-11-23，仓库 7.8 MB

**一句话**：一个前 Cursor 工程师写的 agent skill，主张把「工程最后 10% 的收尾工作」用形式化验证 + 第二模型交叉评审的方式补上。

作者的说法很具体：「我用它每个月往生产环境发 1000+ 个 PR，回滚率低于 2%」——这个数字没有第三方佐证，README 里配的图是「30 天 136B tokens、1.6K 本地 agent、0 云端 agent」，属于自我陈述。

方法论的核心是**小块分解 + 六问**。每个代码块都要用平实语言回答六个问题：State（能存在什么）、Transitions（怎么变）、Preconditions（一步何时允许发生）、Postconditions（一步之后什么为真）、Invariants（永远成立的）、Liveness（最终必须发生什么、依赖什么假设）。然后 100x 建一个跑真实函数的小模型，检查器遍历模型可达的每个状态，出错时打印能复现的最短步骤序列。**关键在于「接缝也要验」**——块与块之间交接的东西必须满足下一块的规则，作者明说「块不替接缝免检，所以两边都查」。

**「它会保持为真」的实现是这套东西里最硬的部分**：账本 `verify/ledger.tsv` 存在仓库里跟着分支走，每行存覆盖代码的 hash；代码一改，该行立刻变 stale，直到有人读了改动、跑了检查、重新同步。**每条性质必须先在植入的 bug 上失败过一次才算数**——`100x finish` 会拒绝 stale、broken 或从没失败过的性质。README 给的示例就是手改 `Math.floor` 为 `Math.round` 分账，验证立刻报「有一分钱多出或少出」。

作者把 agent 常见的三个失败模式也对上了：没人写清「works」是什么意思（所以先花 1000 字写 prompt）、agent 自己检查自己会漏自己的错（所以第二个模型分轮评审，构建方要么修要么写明为什么不改）、总结来自记忆（所以证据边跑边存，最后由代码从文件生成总结，缺证据就不让写）。README 自己就是个例子——评审员第一轮标出 9 个问题（20 条失效语言链接、手机端标签太小），7 个已修 2 个留到公开发布。

**实战信号**：拉回 20 条 issue/PR，**0 条 issue、20 条 PR**，其中 16 条来自作者本人 `DeadInternetStudios`，外部贡献者只有 `AlexanderWillner`（2 条）和 `leninworld`（1 条）。PR 里有实打实的工程内容：安全加固（信任边界、watchdog 门禁、SECURITY.md）、依赖升级、release 打包与校验和固定。说明这是**单人主导、持续迭代的内部工具开源化**，不是社区共建。

**横向对比**：同类有 [anthropics/claude-code](https://github.com/anthropics/claude-code) 的 hook/子代理机制、以及各类「代码审查 agent」类 skill。100x 的差异在于**形式化验证是默认开启且有账本做 stale 追踪**，而不是可选的「让另一个模型看一眼」。

**适用场景**：**适合**用 agent 做批量生产代码、又担心「差不多能跑就交付」的团队，或想给 agent 加可审计验证层的人 · **不适合**一次性脚本和探索性开发——它要求你先把需求写成有验收条件的 brief，流程成本远高于收益。

### 4. [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers)

**1,957 星**｜Python｜MIT｜单文件无依赖，创建 2026-11-26，仓库 741 KB

**一句话**：一个 Python 文件，自动向 600 多家数据经纪商写好带法律依据的删除函 / 退出函，从你自己的邮箱发出去。

作者的动机写得很直白：GPT-4 之后数据经纪商产能涨了约 1000 倍，而要替所有人清理干净，算力成本估计要一万亿美元，他付不起，所以写成脚本给你自己跑。**工具本身零依赖、零账号、零订阅、不需要 AI**。

工作流是菜单式的：填姓名 / 邮箱 / 城市（**不收街道地址、生日、证件号**，只给经纪商最小必要信息）→ 拉取已注册经纪商名单 → 每次写 20 封信 → 用 `send.html` 打开浏览器逐个点发送，或 `send` 子命令用自己的邮箱（Gmail/Outlook/Yahoo/iCloud，自动识别，需要 app password，用一次不保存）→ 收到回信后粘进 `reply`，工具判断对方在打什么太极并写回信 → `auto` 子命令把刷新名单、写信、写催告、生成发送页串成一条命令，可挂 cron（作者给的例子是 `0 9 * * 1`），且**永不向同一个经纪商写两次信**。

法律部分的密度很高。作者逐国引用具体法条：日本 APPI 第 27 条第 2 段的 opt-out 路径 + PPC 公告、第 35 条第 5 段的停止使用与删除、第 37 条；南非 POPIA 第 11(2)(b)/11(3)(b)/24(1)/24(2) 段，**并特别指出法律未规定天数，所以信里只写「as soon as reasonably practicable」**；墨西哥 2025 年 LFPDPPP 的 ARCO 权利、第 24 条取消、第 31 条「20 个工作日 + 15 个工作日」的时限（并按第 2 条只按工作日计）。作者也划了红线：**遇到要求上传身份证件的表单，直接让你关掉页面**，这类公司卖你数据，不该再给他们。

**✅ 实战信号**：这套东西在 issue 里被逐国补全。[#34](https://github.com/gary23w/f-ck_data_brokers/issues/34) 是贡献者 `cantwalkwontrun` 补的非洲/中东/中亚 32 条数据经纪商与法律路径表，附上《信用信息法》《消费者保护法退出登记册》等引用；作者回「三个地区 32 条，把信用档案和营销名单分开处理，这次排序很顺」。[#33](https://github.com/gary23w/f-ck_data_brokers/issues/33) 是亚太首批 28 条（日韩新港），贡献者提醒「2026 年 APPI 修正案何时生效要先查再引用」——作者回「你这个提醒正好，我确实去查了」。[#30](https://github.com/gary23w/f-ck_data_brokers/issues/30) 是美国部分，贡献者拿佛蒙特州现行注册记录逐条对，并**明说佛蒙特检索结果无法验证**；作者回「把 625 个加州 ID 全对一遍活注册表、并直说佛蒙特那条查不到，正是这份清单需要的严谨」。这种「贡献者补法条、作者补事实」的协作质量在这类工具里罕见。

**⚠️ 争议信号**：[#35](https://github.com/gary23w/f-ck_data_brokers/issues/35) 标题就是「contact@join5x5.com 不好使」，即邮件送达是实打实的漏斗。

**横向对比**：同类有 [EFForg/privacybadger](https://github.com/EFForg/privacybadger)、各类 GDPR 删除邮件生成器、以及浏览器插件式的 tracker 拦截。差异在于这个工具**只做一件事、且要求你自己发信**——不用把身份信息交给任何第三方服务器。

**适用场景**：**适合**在美/欧/日/墨西哥等地被数据经纪商困扰、愿意自己发几十封合规函的个人 · **不适合**没耐心逐封跟进的人——作者自己也说「你不能替我读收件箱」，而且商业版 Agent Garrett 卖的就是这件事的自动化。

### 5. [flint63-code/gitdesk-windows](https://github.com/flint63-code/gitdesk-windows)

**1,474 星**｜C#｜topics: git-client / git-gui / git-lfs / ssh / windows 等 18 个｜MIT｜创建 2026-11-27 15:14:35 UTC

**一句话**：Windows 图形化 Git 客户端——**但它发出去的安装包是改名后的 VLC 播放器，本期最典型的工厂产物。**

先说它宣称的功能，因为这部分本身是完整的：可视化提交图、分支增删改查与对比、完整 Git 工作流（clone/fetch/pull/push/commit/merge/rebase/reset/revert/cherry-pick）、SSH 认证、amend/改写消息/squash/交互式 rebase、逐行 diff、Git LFS 与 submodule、stash/tag/worktree、多远端（GitHub/GitLab/Gitea/Gitee/Bitbucket）、以及 AI 提交信息建议。仓库 822 个条目，`src/AI/` 下有独立的 `Agent.cs` 和 `ApiKey.cs`，看起来是个正经 C# 工程。

**⚠️ 争议信号（决定性）**：它 15:14:35 创建，15:15:14 就发出第一个 release，整个仓库从建仓到发版**不到一分钟**。8 条 commit 里 7 条是机器人（`bors[bot]`、`gitpod-io[bot]`、`azure-pipelines[bot]`、`dependabot-preview[bot]`、`deepsource-autofix[bot]`、`netlify[bot]`、`depfu[bot]`），只有 1 条是作者本人的 "Initial commit"。四个 release（v1.3.6 / v2.4.3 / v3.3.5 / v4.4.1）发布间隔各 3–6 秒，**每个 release 的 zip 大小都精确等于 1,980,687 字节**。

我下载了 v4.4.1 的 release asset 解开看：里面只有两个文件——`GitDesk – Windows Git GUI Client 4.4.1.exe`（1,050,048 字节，SHA256 `63d0d02df6e466d6`）和 `libvlc.dll`（2,153,063 字节，SHA256 `a55aba415647b159`）。这个 exe 的字符串里写着 `VLC media player`、`VLC media player just crashed`、`VideoLAN and x264 are registered trademarks`、版本 `3.0.24`。**它就是 VLC 播放器本体改名**。仓库根目录的 `GitDesk--Windows-Git-GUI-Client.zip` 同样是 1,864,495 字节，与另外两个「不同」应用的 zip SHA256 完全一致（`3e48b04233060c23`）。

**这个仓库是批量工厂，不是孤例**。用 README 模板指纹检索，`2026-11-23..2026-11-29` 窗口内命中 **108 个**同类仓库、合计 38,139 星，fork 只有 9 个。其中 [Red2076-arch/waifu2x-image-upscaler-windows](https://github.com/Red2076-arch/waifu2x-image-upscaler-windows) 排在第 7 位（1,176 星），和它是同一套产物；[Leaf82770/windows-mica-backdrop-customizer](https://github.com/Leaf82770/windows-mica-backdrop-customizer)（1,842 星）、[quartzdev666/windows-pdf-editor](https://github.com/quartzdev666/windows-pdf-editor)（1,808 星）、[Ash793318/windows-hardware-monitor](https://github.com/Ash793318/windows-hardware-monitor)（1,215 星）的 `latest.exe` 与 `libvlc.dll` 与它逐字节相同。**下载安装这些软件等同于装一个改了名的 VLC。**

**适用场景**：**适合**只把 README 当文档读、或者拿它当工厂样本做研究 · **不适合**下载安装——发出来的二进制不是它宣称的功能，且无代码签名。

### 6. [sol1560/Captae](https://github.com/sol1560/Captae)

**1,183 星**｜Rust + Tauri｜topics: browser-extension / downloader / mcp / media-library / video-downloader / yt-dlp｜AGPL-3.0｜创建 2026-11-26，仓库 14 MB

**一句话**：macOS / Windows / Linux 的本地媒体下载与素材库工具，带浏览器插件和给 AI 助手用的 MCP 服务器。

功能密度高且边界清晰：下载覆盖 YouTube / B 站 / X / 抖音 TikTok / Instagram，网页交给 yt-dlp（上千站点），支持 M3U8（HLS）、只下一段时间段、录直播（AI 助手调用时默认上限 10 分钟、最多 180 分钟）。**登录态处理是诚实的**：在 Captae 自带窗口登录一次，或用浏览器插件带登录状态；Windows 上读浏览器登录态**只支持 Firefox**（Chrome/Edge 有自己的加密），README 直接写明这个限制。素材库能按标题、标签、字幕内容检索，能用你自己的模型（DeepSeek / OpenAI / 本地 Ollama，自填密钥）自动分类打标签——**发出去的只有标题、简介和来源，看不出内容时附封面和字幕开头最多 300 字**。语音转文字用本地 faster-whisper，声音不上传。

**版权边界划得很干净**：**不做 DRM**，Netflix / Disney+ / Spotify / Apple Music 等受保护内容识别出来直接说不能下、不尝试绕过；不自动识别或代填验证码，碰到人机验证打开网页让你自己点；结尾明确「请只下载你有权下载的内容」。

**✅ 实战信号**：[#3](https://github.com/sol1560/Captae/issues/3) 用户 `chinadamai` 报了两个真问题——macOS 15.7.8 上自带 aria2 报 `Symbol not found: _pipe2`、`libcares.2.dylib (built for macOS 27.0 which is newer than running OS)`。作者 `sol1560` 回了原因：「发布的时候依赖是从我的 Mac 直接来的，所以会限制 macOS 27 上才可以，会在今明两天修复一下（会变成 macOS 11 以上）」。同一 issue 里还暴露了第二个问题：下载 HuggingFace 语音识别模型失败，报 `Unknown argument(s): {"name":"huggingface_hub snapshot_download"}`。作者在 [#4](https://github.com/sol1560/Captae/issues/4) 回应片段下载的请求时只回了三个字「可以的,这2天加」。

**MCP 侧的细节值得注意**：AI 助手默认**看不到你的登录状态（cookie）**，但它让 Captae 下载时和你自己下载一样会带上你在 Captae 登录过的网站；每次调用都有记录，页面上可整体关闭或只开放部分工具，高级模式打开后 AI 才能自己传 yt-dlp/aria2/ffmpeg 参数。

**横向对比**：同类有 [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp)（纯 CLI）、[imputnet/cobalt](https://github.com/imputnet/cobalt)（服务化下载）、[PCSX2/PCSX2](https://github.com/PCSX2/PCSX2) 系的媒体工具。Captae 的差异是**本地优先 + 素材库 + MCP 三合一**，且隐私承诺写进了实现细节（模型可自选、声音不出本机）。

**适用场景**：**适合**做本地视频素材库、需要让 Claude/Cursor 直接调工具下载和整理素材的自媒体与开发者 · **不适合**需要下载 DRM 内容或想省事一键批量抓取的人。

### 7. [Red2076-arch/waifu2x-image-upscaler-windows](https://github.com/Red2076-arch/waifu2x-image-upscaler-windows)

**1,176 星**｜C++｜topics: artificial-intelligence / computer-vision / deep-learning / ncnn / super-resolution / vulkan / waifu2x｜MIT｜创建 2026-11-27 15:17:56 UTC

**一句话**：宣称是 Windows 版 waifu2x AI 图像放大器——**但它的发行物和第 5 名那个 Git 客户端是同一个改名 VLC。**

功能描述本身是像模像样的：Vulkan GPU 加速（NVIDIA / AMD / Intel 通用，不需要 CUDA、Caffe 或额外神经网络运行时）、可调降噪强度（noise0–noise3）、2x / 4x 放大倍率、批量处理整个目录、JPG / PNG / WebP 输入输出、可配模型目录与 tile 大小与线程数。README 给了推荐参数表（干净动画 2x+降噪 0、有噪插画 2x+降噪 1–2、压缩图 2x+降噪 2、细节图 4x+降噪 0–1、无噪图 2x+降噪 -1），也给了命令行用法 `waifu2x-ncnn-vulkan.exe -i input.jpg -o output.png -n 2 -s 2`。仓库 83 个条目，`models/models-cunet/` 下确实放的是**真实的 waifu2x 模型权重**（cunet 的 noise0–noise3 各档 `.bin` + `.param`）。

**⚠️ 争议信号**：创建于 15:17:56，比第 5 名的 GitDesk 晚 3 分 21 秒，两者产线特征完全一致——7 条 commit 里 6 条是机器人（`Copilot`、`github-learning-lab[bot]`、`depfu[bot]`、`fossabot`、`step-security-bot`、`pre-commit-ci[bot]`），四个 release 在 14 秒内发完（v1.0.7 / v2.0.5 / v3.3.6 / v4.1.5），**每个 release zip 精确 1,980,693 字节**（与 GitDesk 的 1,980,687 差 6 字节，差的正是文件名长度）。

我下载 v4.1.5 的 release asset 解开：里面是 `Waifu2x AI Image Upscaler for Windows 4.1.5.exe`（1,050,048 字节，SHA256 `63d0d02df6e466d6`）和 `libvlc.dll`（2,153,063 字节，SHA256 `a55aba415647b159`）——**和 GitDesk 发的是同一个二进制**。仓库根目录的 `latest.exe` 同样是 `63d0d02d…`，`libvlc.dll` 同样是 `a55aba41…`。也就是说：**下载这个「AI 图像放大器」装到电脑上的是 VLC 播放器**，而 ncnn 的模型权重就静静躺在仓库里但根本没被装进 release。

补充一个反证：它的 release 资产实际下载量只有 27 次（v4.1.5）、7 次（v3.3.6）、3 次、4 次；而 [flint63-code/gitdesk-windows](https://github.com/flint63-code/gitdesk-windows) 的 v4.4.1 是 37 次。**1,176 个星对应 27 次下载**——星不是用户给的。

**适用场景**：**适合**当反面样本研究 GitHub 星标操纵 · **不适合**安装使用——release 里根本没有放大器。

### 8. [chanke17/KuroCat](https://github.com/chanke17/KuroCat)

**860 星**｜C++ / Swift｜topics: bongo-cat / desktop-pet / mcp / mcp-server / obs-overlay / streamer-tools / vtuber｜MIT｜官网 kurocat.cc，创建 2026-11-23，仓库 10 MB

**一句话**：802 KB 的原生桌面猫宠物，能在游戏里抓到真实按键，还能当 OBS 叠加层。

技术选型是这份 README 里最硬的部分——**三平台三套完全不同的输入捕获栈**：macOS 用双层 `IOHIDManager`（内核 HID 层）+ `CGEventTap`，不受输入法切换影响；Windows 用原生 `Raw Input API (RIDEV_INPUTSINK)` 硬件扫描码捕获，在 DirectX / Vulkan 游戏里也能追到按键和鼠标微动；Linux / UOS / 麒麟用 `XInput2` + 内核 `evdev`，在 UOS / 深度 / Ubuntu X11 上免 sudo 直接可用（Wayland 需把用户加进 `input` 组）。对比表里直言 Electron / Web 系方案体积 80–150 MB 且常被输入法、游戏焦点、UAC 挡住。

**2.5D 头部追踪**是球面透视而非贴图切换：头、耳、眼、胡须朝鼠标方向做真实球面旋转，键盘侧与鼠标侧分 180°；快速甩鼠标触发「捕猎模式」，瞳孔放大成大圆眼。另有三键后爪 / 四键尾压、键盘 RGB 追光走马灯、摸头闭眼与睡觉 `z`、透明区域点击穿透、登录自启。皮肤工坊（workshop.kurocat.cc）提供社区 `.kurocat` 皮肤与 `.kurokb` 键盘。

**✅ 实战信号**：[#1](https://github.com/chanke17/KuroCat/issues/1) 用户说「这个项目的猫性能不错！比其他几个简直是降维打击」，然后提了三个细节改进（点击时浮现气泡、键盘显示字符、键盘黑边太大），并说「已经疯狂安利同事了，特别是那种可可爱爱的小女生」。[#8](https://github.com/chanke17/KuroCat/issues/8) 用户想要「鼠标键盘 30 秒不动就自动隐藏」功能，理由是「观看视频和电影时有点影响观感」。[#51](https://github.com/chanke17/KuroCat/issues/51) 是一份质量很高的多屏 bug 报告：macOS 27.2.1 + M4 Pro 双屏（内置 Liquid Retina XDR 3024×1964 + 外接 T27p-10 3840×2160），焦点切到外接屏后小猫消失，用户还**自己检索了全仓库 issue/PR（含 closed）和中英文社区，确认没有相同症状**，并补充「怀疑与 macOS 的多屏焦点管理有关」。

**作者响应也快**：[#69](https://github.com/chanke17/KuroCat/issues/69) 报键盘按键图标显示不对，作者回复修复已在 main 的 [#71](https://github.com/chanke17/KuroCat/pull/71)、下个版本发布，并解释「按键图标使用当前键盘布局的基础符号，可用时显示对应字符——比如 Q 位在标准俄语布局下显示 Й，特殊键保持原标签，猫爪仍然跟随物理键位」。[#66](https://github.com/chanke17/KuroCat/issues/66) 是用户提交鸿蒙 PC 移植版并「已经同步到最新版且支持了皮肤广场的拖入加载」。

**横向对比**：同类是 [bongo-cat/bongo-cat](https://github.com/bongo-cat/bongo-cat)（Web/Electron 实现）和 [ayangweb/BongoCat](https://github.com/ayangweb/BongoCat)。KuroCat 的差异就在那份对比表上——**原生三平台 + 真硬件级输入捕获 + 802 KB**。

**适用场景**：**适合**直播主、VTuber、桌宠爱好者，或需要 Windows 全局键盘钩子的开发者 · **不适合**Wayland 用户（需手动加 input 组）和 macOS 外接屏用户（多屏焦点 bug 未修）。

### 9. [dazacode/vilauncher](https://github.com/dazacode/vilauncher)

**806 星**｜Rust｜GPL-3.0-or-later｜创建 2026-11-27，仓库 73 MB，36 个 issue

**一句话**：社区游戏项目（VIctory 系）的启动器——负责用 Git + Cargo 编译、更新、回滚和排查问题。

VILauncher 是 [TheGameOnAddict/mandyhub-sinkfinger](https://github.com/TheGameOnAddict/mandyhub-sinkfinger) 的 fork，由 VIPortLive 团队重做扩展。它不只管 VIctory 系项目——任何有 Git URL 的 Rust 项目、任何预编译 ZIP、任何本机已有构建都能纳入管理。法律边界写在最前面：**不含任何游戏文件、不下载游戏文件、不与 Rockstar / Take-Two 有任何关联**，用户必须自带正版。

功能里比较硬的几项：**适配性预警**（读你的显卡、内存、CPU，对比项目作者报告的配置，不匹配就警告，并明确说「这是作者的使用记录，不是最低要求」）；**已知问题自动修复**（Agility SDK 文件从微软 NuGet 拉取并按固定的 SHA-256 校验，缺文件自动搜、工具自动装、缓存清理、显存溢出或设备丢失后自动降图形设置，每一步结果都回读确认）；**存档保护**（更新或回滚前自动创建带 SHA-256 校验的检查点，备份失败则中止变更）；**着色器预热**（启动前把游戏着色器编译进缓存，避免进游戏后卡顿）；**会话帧率报告**（给平均、中位数、5% 和 1% low，以及各帧率区间时长占比）。

**✅ 实战信号**：[#1](https://github.com/dazacode/vilauncher/issues/1)「Linux 支持」是个高赞 issue，说明当初社区就要求跨平台，fork 后补上了 AppImage 与 `.deb`；[#3](https://github.com/dazacode/vilauncher/issues/3) 报 WASDeKeys 低配 fork 装完 Agility 后 victory.exe 仍在启动崩溃；[#66](https://github.com/dazacode/vilauncher/issues/66) 是 NVIDIA RTX 4060 上「游戏打开 5 秒后自己关闭」；[#62](https://github.com/dazacode/vilauncher/issues/62) 是 cachyOS 上 AppImage 画出黑窗口；[#60](https://github.com/dazacode/vilauncher/issues/60) 是 Fedora 上 AppImage 画空白窗口，附带 `libicudata.so.78` 缺失和 WebKit DMA-BUF 渲染器告警。

**作者的排查方式很专业**：[#101](https://github.com/dazacode/vilauncher/issues/101) 里作者 `dazacode` 读完日志后直接定位：「日志末尾显示是什么打断了游戏——玩了大约 8 分钟后 Windows 重置了显卡驱动（`device removed`，`0x887A0007` / 退出码 `0x887A0005`）。显卡一重置游戏就没法继续，所以自己关了。这发生在构建的渲染器端，在 GPU 上，不在启动器里，而 4 GB 显存的 RX 6500 XT 对 VIctory LITE 来说已经贴边，重场景能把驱动压过去。」然后给出更新 Adrenalin 驱动等步骤。[#104](https://github.com/dazacode/vilauncher/issues/104) 里他发现报告链接太长超出 Windows 接受的长度导致打开了「文档」文件夹，改为短链接 + 全量日志复制到剪贴板。

**⚠️ 争议信号**：[#28](https://github.com/stellarr-studio/kelvaroq/issues/28) 同类项目的社区里有用户抱怨「they aint show nothing they just laping asf. they dont update idk why」（什么都不展示只是在刷屏，也不更新）——作者 antt0n 回复说内部重构内存管理和渲染系统、宁可晚发也要稳定，并承认「目前没有具体 ETA」。

**横向对比**：同类是 [Heroic-Games-Launcher/HeroicGamesLauncher](https://github.com/Heroic-Games-Launcher/HeroicGamesLauncher)（通用游戏库 + Wine/Proton 管理）。VILauncher 的差异是**它管的是「构建」而非「安装包」**——Git 拉源码、Cargo 编译、缓存预热、失败回滚，是开发项目管理者而非启动器。

**适用场景**：**适合**跟社区游戏项目（GTA VI 的 PC 移植等）的人，需要自动编译、适配检查与一键回滚 · **不适合**普通玩家——它假定你会用 Git 和 Rust，且游戏文件得自己合法拥有。

### 10. [stellarr-studio/kelvaroq](https://github.com/stellarr-studio/kelvaroq)

**650 星**｜Python（仓库）/ Rust（引擎）｜GPL-3.0｜组织账号，创建 2026-11-24，仓库 3.1 MB，33 个 issue

**一句话**：用 Rust 写的 Xbox Series X|S 兼容运行时，目标是 4K 30fps 稳定帧率——本期技术叙事最完整、争议也最真实的一个。

作者的技术论证很硬。核心论点是**「每个项目都会撞到的墙」**：游戏是原生 x64 代码，在测试机上不画任何东西时它自己就能锁 30 fps（5,331 个重帧，99 分位 33.9 ms），但走兼容层画同一场景要约 130 ms/帧。**多出来的 100 ms 不是游戏的，也不是 GPU 的**（GPU 大部分时间闲着），其中约三分之二是每帧维护两份内存副本的开销——看着页面、把改过的拷给 GPU、把 GPU 写的拷回来。Xbox 有一份内存，PC 有两份。作者点名批评其他项目的做法：「AI 生成的 switch 集、更多线程、再给拷贝路径打一个补丁，每一轮挪走几毫秒、弄坏点别的，开放世界还是 2 到 12 fps。**一个本不该存在的循环是调不好的。**」

方案是**把 GPU 内存搬到显存里**，放在显卡自己的页表后面（含别名），只有 CPU 真正触碰的页面才来回搬。实测数据：开放世界一帧 GPU 工作 22 ms（显卡有余量跑 30 fps），拷贝循环同机约 140 ms 且几乎全在 CPU 上；每帧内存记账从约 18 秒降到约 5 ms（3,000 倍）；驱动命令内存从 GB 级降到 MB 级；1.21 亿条 descriptor 行对真实录像校验零错误；原生 DirectX 12 光追（DXR）已实现。README 里还有一段 11-27 的更新日志：GPU 直接命中自己内存的查找从「0」涨到 6,400 万 / 1.15 亿。

**✅ 实战信号**：[#29](https://github.com/stellarr-studio/kelvaroq/issues/29) 是社区玩家用 8 GB 显存的 RTX 5070 Laptop 跑 Series X dump 时报的「title traps at +0x29DEFB1」；[#27](https://github.com/stellarr-studio/kelvaroq/issues/27) 里用户 `123ddd111111` 给出了极硬的排查——**不是层的问题，是 payload 损坏**：「我对整个包做了哈希而不是数流，比对官方文件清单（`game/xbox-1.0.2.1.json`，108 个文件，223.88 GB）：替换前 105/108 匹配（3 个文件大小对、内容错、全零填充），替换后 108/108 匹配。决定性的那个是 `pack/story000_restofworld/story000_restofworld.rpf`，**前 16 MiB 被清零**，连 `9FPR` 头都没了，所以挂不上，409 桶表一直只有一项，标题就卡在 `+0x29DEFB1`。」

**⚠️ 争议信号**：[#36](https://github.com/stellarr-studio/kelvaroq/issues/36) 里用户 `kole07139` 抱怨「they aint show nothing they just laping asf. they dont update idk why」。作者 `antt0n` 的回复很坦率：「有人建议开个实验分支，我们暂时把更新留在内部仓库。我们是个小志愿团队，早期构建会产生大量测试请求和 AI 生成的报告，审这些会挤占修现有问题的时间。等构建足够可靠可以给社区测试了，我们会推到公开仓库。」——**明确承认存在「早期构建 + AI 生成报告」刷 issue 的问题**。同 issue 里 [#28](https://github.com/stellarr-studio/kelvaroq/issues/28) 有用户问更新进度，回复是「新的内存系统已经可用，但测试又暴露出 CPU 处理时间的瓶颈，我们在处理」「目标是让 Kelvaroq 在包括普通 PC 在内的广泛硬件上可玩，所以需要时间在高端开发机之外做验证」。

[#2](https://github.com/stellarr-studio/kelvaroq/issues/2) 是最高赞 issue（10 条评论）：启动时引擎立刻失败退出，报 `0x80070005`（打开 Windows 事件日志被拒），社区给出的解法是「用 cmd 打开并 `kelvaroq-cli.exe play "<你的 .exe 路径>"`」。

**横向对比**：同一赛道的兄弟项目本期有四个进榜——[ProjectLeonidaL/leonida](https://github.com/ProjectLeonidaL/leonida)（静态重编译路线，601 星）、[TaynanGT/Vice-Tay](https://github.com/TaynanGT/Vice-Tay)（VIctory 面向 RTX 4090 的调优分支，453 星，196 个 open issue）、[pragyaangaur/VIctory-macOS](https://github.com/pragyaangaur/VIctory-macOS)（macOS + Metal，385 星）、[readmet3xt-lab/foxhound](https://github.com/readmet3xt-lab/foxhound)（VIctory 的 NVIDIA RTX 调优分支，加 DLSS 超分与帧生成，269 星）。**Kelvaroq 的差异是它把「为什么之前都失败」讲成了可测量的工程结论，而不是继续打补丁。**

**适用场景**：**适合**研究 Xbox 兼容层、DirectX 12 内存管理、或想跟社区一起推进 PC 移植的技术爱好者 · **不适合**期待立即可用——作者自己说公开构建仍停在旧引擎上，新内存层要等稳定才开放，且必须有自己合法拥有的游戏文件。

## 完整前 30 表

| # | 仓库 | ⭐ | Δ | 赛道 | 态 | 语言 | 一句话 | 信号 |
|---|---|---:|---:|---|---|---|---|---|
| 1 | [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | 3,706 | - | 模型 | 新上 | Python | 纯 x86-64 NASM 手写 Qwen3 推理 + 裸机 OS + Mini-GPT 训练器 | ⚠️有争议 |
| 2 | [nexu-io/opengame](https://github.com/nexu-io/opengame) | 3,548 | - | mcp | 新上 | TypeScript | 把 22 个本地编码 agent 变成全栈 AI 游戏工作室 | ✅实战 |
| 3 | [DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill) | 2,308 | - | agent | 新上 | JavaScript | 前 Cursor 工程师写的形式化验证型工程 skill | ✅实战 |
| 4 | [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) | 1,957 | - | mcp | 新上 | Python | 单个 Python 文件批量向 600 家数据经纪商发删除函 | ✅实战 |
| 5 | [flint63-code/gitdesk-windows](https://github.com/flint63-code/gitdesk-windows) | 1,474 | - | 其他 | 新上 | C# | Windows 版 Git GUI 客户端（发行物见深挖） ⚠️工厂 | ⚠️争议 |
| 6 | [sol1560/Captae](https://github.com/sol1560/Captae) | 1,183 | - | mcp | 新上 | Rust | 本地媒体下载器 + 素材库 + MCP 服务 | ✅实战 |
| 7 | [Red2076-arch/waifu2x-image-upscaler-windows](https://github.com/Red2076-arch/waifu2x-image-upscaler-windows) | 1,176 | - | 其他 | 新上 | C++ | Windows 版 waifu2x 图像放大（发行物见深挖） ⚠️工厂 | ⚠️争议 |
| 8 | [chanke17/KuroCat](https://github.com/chanke17/KuroCat) | 860 | - | mcp | 新上 | C++ | 802 KB 原生桌面猫宠物 + OBS 叠加层 | ✅实战 |
| 9 | [dazacode/vilauncher](https://github.com/dazacode/vilauncher) | 806 | - | 其他 | 新上 | Rust | 社区游戏项目启动器，管编译、更新与回滚 | ✅实战 |
| 10 | [stellarr-studio/kelvaroq](https://github.com/stellarr-studio/kelvaroq) | 650 | - | 其他 | 新上 | Python | Rust 写的 Xbox Series 兼容运行时 | ✅实战 |
| 11 | [Moh4696/inkworks-skill](https://github.com/Moh4696/inkworks-skill) | 643 | - | agent | 新上 | JavaScript | 交互式 3D 原理页 skill，工程图纸风格 | — |
| 12 | [eelbaz/Recursive-Self-Improving-Loopers](https://github.com/eelbaz/Recursive-Self-Improving-Loopers) | 613 | - | 模型 | 新上 | Python | 多代递归自改进（SelfWrite）实验 | — |
| 13 | [ProjectLeonidaL/leonida](https://github.com/ProjectLeonidaL/leonida) | 601 | - | 其他 | 新上 | Rust | 静态重编译把 GTA VI 从 Xbox 搬到 PC | — |
| 14 | [erkamyaman/rea-games](https://github.com/erkamyaman/rea-games) | 531 | - | agent | 新上 | JavaScript | 逆向任意游戏并重建到别的引擎 | — |
| 15 | [Dgkncn/g1-acq-plus](https://github.com/Dgkncn/g1-acq-plus) | 478 | - | 其他 | 新上 | Python | Google One 隐藏试用/折扣 SKU 模块 | — |
| 16 | [agentnativeinc/v2](https://github.com/agentnativeinc/v2) | 478 | - | agent | 新上 | Go | 给编码 agent 用的视频项目版本控制 | — |
| 17 | [TaynanGT/Vice-Tay](https://github.com/TaynanGT/Vice-Tay) | 453 | - | 其他 | 新上 | Rust | VIctory 面向 RTX 4090 的调优分支 | — |
| 18 | [EL4CTEO/shrink-anything](https://github.com/EL4CTEO/shrink-anything) | 446 | - | mcp | 新上 | Rust | 删死代码、删文件、删依赖并保持测试通过 | — |
| 19 | [kido-sh/kido](https://github.com/kido-sh/kido) | 427 | - | 其他 | 新上 | Rust | Apple Silicon / ARM64 上的轻量 macOS 微虚机 | — |
| 20 | [Root0ne/gguf-radar](https://github.com/Root0ne/gguf-radar) | 406 | - | 模型 | 新上 | Python | 不运行就检测 GGUF 模型里的恶意载荷与投毒模板 | — |
| 21 | [ChatAndBuild/conjectures](https://github.com/ChatAndBuild/conjectures) | 399 | - | 其他 | 新上 | TeX | 黎曼猜想 RH/GRH 的 Lean 形式化总集 | — |
| 22 | [xuliang2024/video-watermark-remover](https://github.com/xuliang2024/video-watermark-remover) | 395 | - | 其他 | 新上 | TypeScript | AI 视频水印与硬字幕去除 | — |
| 23 | [pragyaangaur/VIctory-macOS](https://github.com/pragyaangaur/VIctory-macOS) | 385 | - | 其他 | 新上 | Rust | 在 macOS 上跑 GTA VI | — |
| 24 | [kevintngo/cinderwatch](https://github.com/kevintngo/cinderwatch) | 348 | - | 其他 | 新上 | HTML | AI 指挥官网页版塔防 | — |
| 25 | [51bodila/Gemini-TradingAgents](https://github.com/51bodila/Gemini-TradingAgents) | 333 | - | agent | 新上 | Python | Gemini 驱动的多智能体交易研究 | — |
| 26 | [forguse/ref-to-pptx-skill](https://github.com/forguse/ref-to-pptx-skill) | 329 | - | 设计skill | 新上 | Python | 从视觉参考反推可编辑 PowerPoint 的 skill | — |
| 27 | [Arekejoker/sprite-turntable](https://github.com/Arekejoker/sprite-turntable) | 321 | - | 其他 | 新上 | Python | 一张定妆图做 72 帧可拖动 360° 转台 | — |
| 28 | [brainintelli/BioSignal-Guided-LLM-Reinforcement-Learning](https://github.com/brainintelli/BioSignal-Guided-LLM-Reinforcement-Learning) | 299 | - | agent | 新上 | Python | 用类器官神经信号离线引导 LLM 策略 | — |
| 29 | [SilverFeit/StikSound](https://github.com/SilverFeit/StikSound) | 294 | - | 其他 | 新上 | TypeScript | 给 WhatsApp 表情 PNG/GIF 加 5 秒音效 | — |
| 30 | [Aenvo/MuseLink](https://github.com/Aenvo/MuseLink) | 293 | - | 检索 | 新上 | Rust | 远程连多台设备操控电脑的本地 agent 网关 | — |

**⚠️工厂**标记表示该仓库属于 2026-11-23..2026-11-29 窗口内批量刷星的 Windows 小工具工厂（README 模板指纹命中 108 个，合计 38,139 星、仅 9 个 fork），发行物为改名的 VLC 播放器。

## 其余简评

第 11 到 30 名的整体画像是「**桌面工具、skill 和游戏移植三块**」：

- **第 11 名 · [Moh4696/inkworks-skill](https://github.com/Moh4696/inkworks-skill)**（643 星）——把交互式 3D 原理页画成工程图纸风格的 agent skill，适合做产品说明和技术文档的可视化。
- **第 12 名 · [eelbaz/Recursive-Self-Improving-Loopers](https://github.com/eelbaz/Recursive-Self-Improving-Loopers)**（613 星）——多代递归自改进实验，自称 SelfWrite，是自我改进研究里少见的可运行实现。
- **第 13 名 · [ProjectLeonidaL/leonida](https://github.com/ProjectLeonidaL/leonida)**（601 星）——静态重编译路线把 GTA VI 从 Xbox 搬到 PC，与 Kelvaroq 的动态兼容层路线形成对照，另有 15 个 issue 在跑。
- **第 14 名 · [erkamyaman/rea-games](https://github.com/erkamyaman/rea-games)**（531 星）——逆向任意游戏、重建到 web / Rust / Godot 等任意引擎，并证明重建版确实可玩，工具链相当硬核。
- **第 15 名 · [Dgkncn/g1-acq-plus](https://github.com/Dgkncn/g1-acq-plus)**（478 星）——Google One（iOS 小火箭与 Android MuMu）隐藏试用与折扣 SKU 模块，Pro 18M/15M/12M、Ultra 1M 等档位；README 里全是 Google AI Pro / Ultra 套餐 SKU 串，命中 AI 词但本质是订阅白嫖工具。
- **第 16 名 · [agentnativeinc/v2](https://github.com/agentnativeinc/v2)**（478 星）——给编码 agent 用的视频项目版本控制，Go 写的，思路是把 agent 的产物纳入类似 Git 的管理。
- **第 17 名 · [TaynanGT/Vice-Tay](https://github.com/TaynanGT/Vice-Tay)**（453 星）——VIctory 面向 RTX 4090 的调优分支，196 个 open issue 是本榜最活跃的单仓社区之一。
- **第 18 名 · [EL4CTEO/shrink-anything](https://github.com/EL4CTEO/shrink-anything)**（446 星）——删死代码、删文件、删依赖和资源，且保证测试仍然通过；Rust 实现。
- **第 19 名 · [kido-sh/kido](https://github.com/kido-sh/kido)**（427 星）——Apple Silicon 与 ARM64 Linux 上的轻量 macOS 微虚机，内置 agent 在 VM 里跑你的命令，通信加密认证。
- **第 20 名 · [Root0ne/gguf-radar](https://github.com/Root0ne/gguf-radar)**（406 星）——**不运行模型**就检测 GGUF 权重里的恶意载荷与被投毒的 chat template，并给出干净版本，供应链安全方向的实用工具。
- **第 21 名 · [ChatAndBuild/conjectures](https://github.com/ChatAndBuild/conjectures)**（399 星）——黎曼猜想 RH/GRH 的 Lean 形式化总集，TeX 仓库，是数学机器验证社区的公共基础设施。
- **第 22 名 · [xuliang2024/video-watermark-remover](https://github.com/xuliang2024/video-watermark-remover)**（395 星）——AI 视频水印与硬字幕去除，TypeScript。
- **第 23 名 · [pragyaangaur/VIctory-macOS](https://github.com/pragyaangaur/VIctory-macOS)**（385 星）——把 GTA VI 搬到 macOS，走 Metal + Wine 路线，103 个 open issue。
- **第 24 名 · [kevintngo/cinderwatch](https://github.com/kevintngo/cinderwatch)**（348 星）——网页版塔防，AI 指挥官从页面加载就开始指挥，玩家随时接管，仓库 93 MB 以 HTML 为主。
- **第 25 名 · [51bodila/Gemini-TradingAgents](https://github.com/51bodila/Gemini-TradingAgents)**（333 星）——Gemini 驱动的多智能体交易研究框架，仓库仅 146 KB。
- **第 26 名 · [forguse/ref-to-pptx-skill](https://github.com/forguse/ref-to-pptx-skill)**（329 星）——从视觉参考反推可编辑 PowerPoint 的制作 skill，是本榜少见的「设计 skill」类目。
- **第 27 名 · [Arekejoker/sprite-turntable](https://github.com/Arekejoker/sprite-turntable)**（321 星）——用一张定妆图做出可拖动的 360° 角色转台，含 72 帧透明素材与离线展示页，全链路用本地 ComfyUI + SAM 2.1。
- **第 28 名 · [brainintelli/BioSignal-Guided-LLM-Reinforcement-Learning](https://github.com/brainintelli/BioSignal-Guided-LLM-Reinforcement-Learning)**（299 星）——用类器官神经记录的离线数据直接当策略信号来强化 LLM agent，交叉学科方向，仓库 19.7 MB。
- **第 29 名 · [SilverFeit/StikSound](https://github.com/SilverFeit/StikSound)**（294 星）——给 WhatsApp 表情 PNG 与动画 GIF 加最长 5 秒音效，西语界面。
- **第 30 名 · [Aenvo/MuseLink](https://github.com/Aenvo/MuseLink)**（293 星）——本地优先的远程操控网关，从任意设备连回你的电脑执行命令，带项目级免打扰审批、目录白名单、Cloudflare 隧道与凭据目录权限收紧。

## 数据方法

**数据源**：GitHub Search API（`search/repositories`），查询式 `created:2026-11-23..2026-11-29 archived:false (ai OR llm OR agent OR mcp OR assistant) in:readme`，按 stars 降序取 50 条原始结果，再经本 skill 的 `rank.py` 做空壳 / 擦边过滤后取前 30，写入快照供下期对照。**窗口为 UTC 闭区间**，两端都含当天。

**排序**：按当前总星数降序，不设 star 下限。剔除规则：命中成人 / 脱衣生成词的仓库直接出榜；`size < 15 KB` 且无语言的说明页 / 外链壳出榜。**本期原始 50 条 → 保留 48 条 → 列出 30 条**，剔除 2 条，均为成人内容（[papajaan1234/jenny-mod-remap](https://github.com/papajaan1234/jenny-mod-remap)、[zsedrtgyhjn/ai-nsfw-art-generator](https://github.com/zsedrtgyhjn/ai-nsfw-art-generator)）。

**对照上期**：上一期快照为 W47（2026-11-16..2026-11-22）。本期 **30 条全部「新上」、0 条留存、30 条掉出**。周榜的窗口彼此不重叠（每周只看该周新建的仓库），因此留存天然接近零，真正的信息在掉出名单的形态上——上期掉出的 10 个 `*-pro-win` 克隆仓（[bo-design8152/filmora-win](https://github.com/bo-design8152/filmora-win)、[PatriciaIo/topaz-denoise-ai-win](https://github.com/PatriciaIo/topaz-denoise-ai-win)、[G4rdner26/luminar-neo-win](https://github.com/G4rdner26/luminar-neo-win)、[Juanlabs1989/descript-pro-win](https://github.com/Juanlabs1989/descript-pro-win) 等）星数整齐落在 356–363 之间，且现在全部返回 404（已下架）。

**工厂识别方法**（可复现）：① 用 README 模板指纹检索——同时含 `Download the Windows application` 与 `libvlc.dll` 的仓库，窗口内命中 108 个（同一指纹在 9 月、10 月、11-01..11-15 均为 0 个，11-16..11-22 为 11 个，11 月整月 119 个；只加 `stars:>500` 过滤则窗口内 22 个，即破千的那批）；② 拉取 git tree 比较根目录文件名，发现 `latest.exe`（1,050,048 B）、`libvlc.dll`（2,153,063 B）、`<AppName>.zip`（1,864,495 B）三件套在不同仓库中尺寸完全一致；③ 下载 `latest.exe` 与 release asset 做 SHA256 比对，`63d0d02df6e466d6` 在 5 个仓库中完全相同；④ 解出 exe 的 UTF-16 字符串，确认包含 `VLC media player`、`VideoLAN and x264 are registered trademarks`、版本 `3.0.24`。**108 个仓库合计 38,139 星、仅 9 个 fork（0.024%）**，创建时间集中在 11-23、11-27、11-29 三批。

**口径披露：`in:readme` 是子串级匹配，不要求项目本身是 AI 产品。** 本期 Top 30 里只有 8 个项目的描述含 AI 词，其余 22 个是 README 顺带提及才被捞进来，已逐条核对命中上下文：

- **纯顺带提及**（项目本体与 AI 无关）：[flint63-code/gitdesk-windows](https://github.com/flint63-code/gitdesk-windows)（唯一命中是功能列表里的「AI 提交信息建议」一项）、[ProjectLeonidaL/leonida](https://github.com/ProjectLeonidaL/leonida)（2 次）、[erkamyaman/rea-games](https://github.com/erkamyaman/rea-games)（2 次）、[kido-sh/kido](https://github.com/kido-sh/kido)（1 次，「A small agent in the VM runs your commands」）、[Aenvo/MuseLink](https://github.com/Aenvo/MuseLink)（5 次，全部是 `/agent/v1/...` 这类 API 路径）。
- **AI 相关但不是 AI 产品**：[kevintngo/cinderwatch](https://github.com/kevintngo/cinderwatch)（网页塔防，AI 指挥官是真功能）、[Arekejoker/sprite-turntable](https://github.com/Arekejoker/sprite-turntable)（用本地 ComfyUI + SAM 2.1 生成素材）、[Dgkncn/g1-acq-plus](https://github.com/Dgkncn/g1-acq-plus)（Google AI Pro/Ultra 套餐）。
- **真命中**：[alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)、[nexu-io/opengame](https://github.com/nexu-io/opengame)、[DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill)、[gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers)（其 README 大篇幅讨论 AI 时代数据经纪商的产能问题）、[sol1560/Captae](https://github.com/sol1560/Captae)（34 次，含 MCP 集成）。

**分布**：仓库描述或名称含中文的有 5 个（[chanke17/KuroCat](https://github.com/chanke17/KuroCat)、[Dgkncn/g1-acq-plus](https://github.com/Dgkncn/g1-acq-plus)、[xuliang2024/video-watermark-remover](https://github.com/xuliang2024/video-watermark-remover)、[forguse/ref-to-pptx-skill](https://github.com/forguse/ref-to-pptx-skill)、[Arekejoker/sprite-turntable](https://github.com/Arekejoker/sprite-turntable)），其余 25 个为纯英文。语言分布：Python 10、Rust 8、TypeScript 3、JavaScript 3、C++ 2、C# 1、Go 1、TeX 1、HTML 1。赛道分布（取自 `rank.py` 的 track 判定）：其他 14、agent 6、mcp 5、模型 3、设计 skill 1、检索 1。

**深挖覆盖**：Top 10 全部拉取了 README 全文、issue 列表与活跃 issue 的评论原文。其中 [nexu-io/opengame](https://github.com/nexu-io/opengame)（100 条）、[DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill)（20 条）、[flint63-code/gitdesk-windows](https://github.com/flint63-code/gitdesk-windows)（2 条）、[Red2076-arch/waifu2x-image-upscaler-windows](https://github.com/Red2076-arch/waifu2x-image-upscaler-windows)（0 条）的 issue 接口返回**全部为 PR、无真实 issue**，因此这几条以元数据 + README 定位 + 发行物取证为主，未虚构 issue 内容。

**slug 命名**：`github-weekly-2026-W48`（对应窗口所属 ISO 周，周数为窗口周的周一所属周，不是跑任务当天）。

**未做的部分**：GitHub Trending 页对无 JS 客户端返回 0 字节，未使用；star 历史（star-history.com）限流，未取；HN / Reddit / X 作为社区讨论源本次未采用（Reddit 公开接口返回空，HN 偶发非 JSON）。「窗口内新创建仓库按当前总星排序」是本榜口径，**不等于**「窗口内涨星最多的仓库」。
