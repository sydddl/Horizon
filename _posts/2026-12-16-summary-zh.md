---
layout: default
title: "Horizon Summary: 2026-12-16 (ZH)"
date: 2026-12-16
lang: zh
---

> From 128 items, 19 important content pieces were selected

---

1. [苹果未回应，研究员公开 iOS 零日漏洞利用代码](#item-1) ⭐️ 9.0/10
2. [Krebs on Security：AI 攻击工具正在对多年技术债“追加保证金”](#item-2) ⭐️ 8.0/10
3. [comma.ai 发布 OpenPilot 1.0：用 1000 万分钟人类驾驶数据训练的端到端开源辅助驾驶系统](#item-3) ⭐️ 8.0/10
4. [Elliptic Curve Discrete Logarithms in L(1/2) Time](#item-4) ⭐️ 8.0/10
5. [Go 项目为 LLM 时代制定新的贡献者政策](#item-5) ⭐️ 8.0/10
6. [Anthropic 与 OpenAI 的 Go SDK 使二进制体积膨胀 75 MB](#item-6) ⭐️ 8.0/10
7. [OpenAI 承诺人类主导 AI 研究，排除完全递归自我改进](#item-7) ⭐️ 8.0/10
8. [shadow-utils 与 AccountsService 配合使用时存在本地提权漏洞](#item-8) ⭐️ 8.0/10
9. [亚马逊发布 Ergo：1.1 万亿参数开放权重智能体模型](#item-9) ⭐️ 8.0/10
10. [Rtings 发现电视固件能识别其测试并作弊](#item-10) ⭐️ 7.0/10
11. [谷歌发布面向决策场景的 Gemini Decision 2 模型](#item-11) ⭐️ 7.0/10
12. [Open Intelligence Foundation 向美国国会请愿，呼吁保护开放权重模型](#item-12) ⭐️ 7.0/10
13. [医院关闭将患者转至更优医院，降低死亡率](#item-13) ⭐️ 7.0/10
14. [ZRuby：Aaron Patterson 用 Zig 编写的实验性 Ruby 实现](#item-14) ⭐️ 7.0/10
15. [Dedalus Machines：按用量计费、可休眠并实时扩缩容的虚拟机](#item-15) ⭐️ 7.0/10
16. [Harbor 正成为 AI 智能体评测基础设施的事实标准](#item-16) ⭐️ 7.0/10
17. [OpenAI 推出 Skydive：ChatGPT 可实时查看并操控你的 Mac](#item-17) ⭐️ 7.0/10
18. [Phoronix：Oracle VirtualBox 或已接近开发终点](#item-18) ⭐️ 7.0/10
19. [在解释型语言中实现快速的软件渲染 3D 图形](#item-19) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [苹果未回应，研究员公开 iOS 零日漏洞利用代码](https://github.com/lostfnm/hotd0g) ⭐️ 9.0/10

安全研究员 lostfnm 在向苹果报告后未获回应，于是将 iOS 零日漏洞利用代码公开发布在 GitHub（仓库名 "hotd0g"）上，证明任意应用都可能在没有权限、没有 entitlements 的情况下读取其他应用以及 Apple 照片、文件等系统自带应用的数据。该研究员表示他并未发邮件反复催促，认为苹果有足够的时间和资源来扩充其漏洞赏金项目的人员配置。 这一披露直击 iOS 应用沙盒这一核心机制——苹果一直将其作为重要隐私保障来宣传——并且无论用户是否开启 Lockdown Mode 都会受到影响，涉及每一台 iPhone。同时它也放大了外界关于问责的讨论：这家市值 5 万亿美元的公司是否履行了在漏洞赏金与负责任披露规范下应尽的义务。 据社区讨论，常见的用户缓解措施都无效：开启 Lockdown Mode、卸载快捷指令（Shortcuts）应用、关闭 Siri 都无法阻止该攻击，而且目前也不清楚 App Store 的上架审核检查能否发现带有此类行为的恶意应用。研究者将此次发布定性为在苹果毫无回应之后的完全披露决定，评论者则指出用户唯一剩下的自保手段就是不要在设备上存放敏感文件。

hackernews · edent · Dec 15, 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50906571)

**背景**: iOS 应用运行在沙盒之中，各自处于独立的容器内，只有获得 Apple 在代码签名时授予的 entitlements，才能访问容器以外的数据。零日漏洞是指厂商尚未掌握的漏洞，而负责任（协调）披露的通行惯例是给厂商大约 90 天时间发布修复，之后才公开细节。Lockdown Mode 是 iOS 16 引入的可选极限防护设置，主要面向高风险用户，它限制部分应用行为、减少攻击面，但并未堵上这一特定缺口。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://support.apple.com/en-us/105120">About Lockdown Mode - Apple Support</a></li>
<li><a href="https://mobdojo.com/learn/inside-ios/the-sandbox-entitlements">The Sandbox & Entitlements · Inside iOS · MobDojo</a></li>
<li><a href="https://www.yazoul.net/learn/resource/how-zero-day-exploits-work-technical-deep-dive-with-historical-examples/">How Zero - Day Exploits Work (Technical Deep Dive with Historical...)</a></li>

</ul>
</details>

**社区讨论**: Hacker News 讨论异常热烈，研究者亲自为自己的披露时机辩护，评论者则指出苹果是市值 5 万亿美元的公司，完全有资源及时做出回应。一条高赞评论将其与 1983 年在 comp.sys.unix-wizards 上公开 Berkeley Unix 键盘记录攻击的历史相类比——那次披露直接导致 /dev/kmem 对 root 变为只读——认为公开披露是促进安全的正当贡献；也有人认为苹果应当直接支付赏金并道歉。

**标签**: `#security`, `#ios`, `#zero-day`, `#apple`, `#responsible-disclosure`, `#privacy`

---

<a id="item-2"></a>
## [Krebs on Security：AI 攻击工具正在对多年技术债“追加保证金”](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/) ⭐️ 8.0/10

Krebs on Security 发表分析文章指出，AI 驱动的攻击工具正在迅速把企业多年积累的技术债“武器化”，使高度自动化的攻击与仍以人工为主的防御之间形成越来越大的不对称。该文并非报道某个具体漏洞，而是把这一问题框定为一个影响互联网基础设施的系统性风险。 这一论点把关注点从单个漏洞转向长期积累的遗留系统、未修补的依赖和被遗忘的互联网暴露服务——这些正是自动化智能体如今可以大规模探测和利用的对象。如果攻击可以自主迭代而修复仍靠人工，防御方或许需要重新思考暴露面管理与攻击面收敛，而不仅仅是“更快打补丁”。 文章的核心论点是“技术债即潜在攻击面”，所讨论的缓解路径集中在减少互联网暴露与收敛攻击面。它属于分析评论类文章而非漏洞披露，因此提供的是风险框架，而非具体的漏洞编号或量化数据。

hackernews · notfried · Dec 16, 03:26 · [社区讨论](https://news.ycombinator.com/item?id=50914441)

**背景**: 技术债指的是长期积累下来的“捷径”——过时的软件、遗留系统、拖延的补丁和脆弱的集成——它们以安全风险的形式不断“计息”。如今，PentestGPT 之类的 AI 渗透测试工具和商业化的自主平台已经能够自动化地完成侦察、利用和报告，而防守方通常仍依赖人工研判。与此同时，攻击面收敛工作需要借助 Shodan、Censys 这类全网扫描服务来发现暴露资产，而许多组织难以跟上这一节奏。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mindgard.ai/blog/top-ai-pentesting-tools">Best AI Pentesting Tools in 2026 (Top 12 Compared) - Mindgard</a></li>
<li><a href="https://stackcyber.com/posts/tech-debt">How Technical Debt Becomes a Cybersecurity Risk | STACK ...</a></li>
<li><a href="https://bugpilot.io/2026/02/02/technical-debt-and-security-vulnerabilities-actionable-solutions/">Technical Debt and Security Vulnerabilities: Actionable ...</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认同文章的核心判断，并进一步追问其含义：有人问五年之后是否只有减少互联网暴露——把敏感系统物理隔离、回到本地部署、不再信任云与物联网设备——才是保持安全的唯一道路；也有人表示自己所在的组织就曾花大量时间处置这类 AI 辅助的攻击事件。还有评论质疑为何没有出现与 ARTEX 这类工具相对应的自动化防御产品，猜测前沿安全模型多为闭源限制了防御研究，并指出攻击数量远比技术债规模更容易量化。

**标签**: `#security`, `#ai`, `#tech-debt`, `#vulnerability-management`, `#infrastructure`

---

<a id="item-3"></a>
## [comma.ai 发布 OpenPilot 1.0：用 1000 万分钟人类驾驶数据训练的端到端开源辅助驾驶系统](https://blog.comma.ai/openpilot1.0/) ⭐️ 8.0/10

comma.ai 发布了 OpenPilot 1.0，这是其开源辅助驾驶系统的首个重大版本里程碑；官方称该系统是端到端地从 1000 万分钟人类真实驾驶数据中学习而来的。该消息在 Hacker News 上获得 886 分和 312 条评论，既有长期用户的热烈好评，也有针对安全记录与数据规模的尖锐质疑。 OpenPilot 是目前最有影响力的开源辅助驾驶平台，而 1.0 版本采用端到端学习得到的驾驶模型，标志着从手写控制逻辑向数据驱动的模仿学习路线转变。由于它可以后装改造数百款车型，它的安全记录和监管待遇将影响公众与监管机构对整个 ADAS 及自动驾驶行业的评价。 OpenPilot 运行在 comma 自有的 comma 3/3X 硬件上，仍然明确属于 Level 2 辅助驾驶系统——官方强调驾驶员警觉性“必要但不充分”，且不提供任何适用性担保；强制执行安全模型的代码位于用 C 语言编写的 panda 中，comma 表示其遵循 ISO 26262 指南并按照 FMVSS 要求设计。备受关注的“1000 万分钟”训练数据量遭到质疑，评论者还引用了 NHTSA 的一项调查（PE26007），该调查涉及至少 2 起碰撞和 3 人死亡事故。

hackernews · aghuang · Dec 15, 19:14 · [社区讨论](https://news.ycombinator.com/item?id=50909348)

**背景**: 高级辅助驾驶系统（ADAS）利用摄像头等传感器帮助驾驶员完成自适应巡航（ACC）、自动车道居中等任务，并按 SAE Level 0–5 分级——openpilot 属于 Level 2，意味着人类驾驶员必须全程监督。openpilot 是一个开源系统，可通过 comma 3/3X 设备和车辆线束后装到 350 多款车型上，提供 ACC、车道居中、变道辅助、前向碰撞预警和驾驶员监控等功能。“端到端学习”意味着驾驶行为来自用人类驾驶录像训练出的神经网络（模仿学习），而不是工程师手写的规则，因此训练数据的规模与多样性直接决定了它应对罕见极端场景的能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://comma.ai/openpilot">openpilot — comma.ai</a></li>
<li><a href="https://github.com/commaai/openpilot">GitHub - commaai/openpilot: openpilot is an operating system ... Safety · openpilot docs openpilot/docs/SAFETY.md at master · commaai/openpilot Architecture Documentation | commaai/openpilot-docs | DeepWiki commaai/openpilot | DeepWiki comma - What is openpilot? · openpilot docs</a></li>
<li><a href="https://en.wikipedia.org/wiki/Advanced_driver-assistance_system">Advanced driver-assistance system - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 社区情绪分化明显：多位多年用户在评论中给出强烈好评，称其为性价比最高的生活质量提升，并表示以后只买受支持车型；另一些人则对安全记录和致死事故提出严重担忧。一项反复出现的技术批评是，1000 万分钟的数据量不足以覆盖各类极端场景；还有评论者建议先将其定位为面向新手驾驶员的“驾驶教练”工具，再逐步建立信任以用于自动驾驶。

**标签**: `#autonomous-driving`, `#ADAS`, `#open-source`, `#comma.ai`, `#safety`

---

<a id="item-4"></a>
## [Elliptic Curve Discrete Logarithms in L(1/2) Time](https://github.com/kzoacn/math/tree/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026) ⭐️ 8.0/10

An unreviewed preprint claims a subexponential L[1/2] time algorithm for elliptic curve discrete logarithms, sparking cautious but serious discussion about its validity and whether it constitutes a cryptographically significant breakthrough.

hackernews · vedanshbhartia · Dec 16, 03:48 · [社区讨论](https://news.ycombinator.com/item?id=50914594)

**标签**: `#cryptography`, `#elliptic-curve-discrete-logarithm`, `#algorithms`, `#research-preprint`, `#number-theory`

---

<a id="item-5"></a>
## [Go 项目为 LLM 时代制定新的贡献者政策](https://go.dev/blog/llm-era) ⭐️ 8.0/10

Go 项目发布了一项新的贡献政策，明确今后贡献者在请求维护者审查之前，必须先自行审查并完全理解自己提交的代码、提交信息、文档或缺陷报告，其中包括按需对 LLM 生成的内容进行筛选整理。该公告引发了 157 条评论的广泛讨论，议题是开源审查流程应如何适应 AI 辅助开发。 Go 是最早就 AI 辅助贡献正式确立规范的主流语言项目之一，其表态可能影响其他基础性开源项目制定自身政策。该政策把责任重新推回给贡献者，明确只有在人类真正理解的前提下使用 LLM 才是可接受的，而不是把理解工作外包给模型。 该政策以「期望」而非强制技术规则的形式提出，并没有自动检测「AI 垃圾内容」的机制，审查者仍被要求以善意假设对待提交者，因此维护者可能在发现提交质量低劣之前就已经投入了审查时间。政策适用范围较广，涵盖代码提交、文档乃至缺陷报告，而不只是补丁。

hackernews · Lobsters · Dec 15, 14:53 · [社区讨论](https://news.ycombinator.com/item?id=50905666)

**背景**: Claude Code 这类 LLM 编码代理让批量生成看起来像样的代码变得非常容易，开源维护者如今抱怨收到大量低质量 AI 生成拉取请求，消耗了本就稀缺的审查精力。近期一个著名案例是 OCaml 编译器维护者拒绝了一个包含 13000 多行 AI 生成代码的拉取请求，理由是版权顾虑和审查资源不足。「氛围编程」（vibe coding），即用自然语言描述任务并让 LLM 自动生成代码，已成为流行做法，但它与基础性基础设施项目重视严格审查的惯例存在冲突。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://go.dev/blog/llm-era">Expectations of and policy for LLM - generated contributions to Go.</a></li>
<li><a href="https://en.wikipedia.org/wiki/Vibe_coding">Vibe coding - Wikipedia</a></li>
<li><a href="https://www.linkedin.com/pulse/youre-writing-code-anymore-signing-primal--jxasc">You’re Not Writing Code Anymore, You’re Signing It</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认为 Go 团队在「氛围编程」盛行的当下采取了合理且宽松的立场，不少人预测结合 LLM 优势与人类理解力的折中路线将成为主流。主要的质疑集中在执行层面：有人指出善意假设意味着审查者可能在发现提交是垃圾之前就已经耗费了时间，还有人认为若不引入某种声誉机制，就不存在强有力的执行手段。一个被广泛认同的观察是，AI 怀疑论的基础性开源基础设施开发与无人阅读代码的「软件工厂」式应用开发之间正在出现越来越大的分野。

**标签**: `#Go`, `#LLM`, `#open source`, `#code review`, `#AI-assisted development`

---

<a id="item-6"></a>
## [Anthropic 与 OpenAI 的 Go SDK 使二进制体积膨胀 75 MB](https://jo3-l.dev/posts/chonky-sdk/) ⭐️ 8.0/10

一位开发者在博客中实测发现，在 Go 程序中引入 Anthropic 和 OpenAI 的 Go SDK 会让编译后的二进制文件增大约 75 MB，其中 Anthropic SDK 约贡献 25 MB，OpenAI SDK 约贡献 51 MB。文章传播后，一位 OpenAI API 工程师回复称已提交补丁，立刻将 OpenAI SDK 带来的二进制体积削减了 20%，并正在研究进一步的优化方案。 Go 二进制文件通常只有几 MB，并且常以单文件形式分发，因此两个 HTTP API 客户端带来 75 MB 的额外负担，对命令行工具和桌面应用而言是实实在在的成本。这件事也促使 SDK 厂商把二进制体积当作一项质量指标，OpenAI 已在回应中提交了修复。 作者证明，仅移除 html/template 包（它会禁用 Go 链接器裁剪未使用接口方法的能力），就能让 Anthropic SDK 的体积贡献从 25 MB 降到 8 MB，OpenAI SDK 从 51 MB 降到 25 MB。一位评论者指出共有四类因素会禁用方法裁剪，其中包括 gRPC 相关依赖；另一位则称，手写的 REST 客户端覆盖七家服务商只需 4,331 行代码，仅增加约 0.2 MB。

hackernews · jo3_l · Dec 15, 16:19 · [社区讨论](https://news.ycombinator.com/item?id=50906767)

**背景**: Go 会把每个程序编译成单一的静态二进制文件，链接器会执行死代码消除（dead code elimination），剔除不可达的函数和包。但当某个包通过反射等方式动态查找接口方法时（html/template 就是典型例子），链接器就必须保守地保留所有满足接口的类型的所有方法，从而把庞大的依赖树一并拖入。大型 REST API 的 SDK 往往带有大量自动生成的类型层级和依赖，因此这种保守策略会让最终二进制体积大幅膨胀。

<details><summary>参考链接</summary>
<ul>
<li><a href="/go/v1/AS4XnePwtLYCayJrcAFLDeSaihBy_eX8OUODYxvfgAbBSZ5BU5Gkz-n4rx3PwSGnaJ1W1O7e-i44vdzmPitFd59M4UgP78tPIbfdtZd-XgehDLlgWrWLp7czXv5VNKQfWS9zwazFpYdNHU_05KvHuXegNhIjAPkmCQepwEvaz3hgbkRIiatcNxdmQk84Bnr5KWFNidQF">The Anthropic and OpenAI SDKs blew up my Go binary size by 75 MB | Joe's Blog</a></li>
<li><a href="/go/v1/AQm1lgIrUSb2ayJrcAHrF0-EjM1mETtPPBJPkQyJgSy_bBokfu7sTxi0i7yNJl-hfGanCSlrQOQDeZHOnu1Rv8vFMyc1AwiH47NTVf_GyjjG203FythNTarGYfuB_CnzxKfd5DR9H2C7Yax5sWSpynHDY2MEvpZQsSR_CZ5wGlN0FmKeao9ZTTiQyZuI4u6u4LSNn34kqY_r7dz9pJwwLJapbxR7RsmK7STOkGiydmAkEJQTTDW6casKz8kTM6n3GhsvvW9g9Atne_zsVLksp_At_0Jaw0w8Qyj8JgE">Anthropic and OpenAI Go SDKs: 75 MB Binary Bloat Explained | explainx.ai Blog</a></li>
<li><a href="/go/v1/AbyduVpg8g5sayJrcAHZp2PylJnHxrCBx9stASapgxSBQmSYMYRrWVK58Za7y7VqCpGzw3xGfTqjAftSqQRTM7i-L3RyyD0LcPW_sMZb__0S-BkEzYJZe5pxFJgy5EQJVk7NEvZfwPE4YjyX20CO_Uw_ApJ3uCuZlPQIWFMyz2ddn4PXrhcQ6rMsh5Xdye-Uda54pydTKtf2iX-1Dhgkx03hj8AdJe48051rffP5CO_sNTz13_MB">GoLab | Getting the most out of dead code elimination</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认可这一问题的真实性，并分享了各自的对策：一位 Go 桌面代码代理的开发者表示，他通过定位并移除多个阻碍方法裁剪的因素，把全平台下载体积控制在了 30 MB 左右；另一些人则主张干脆放弃 SDK，改用手写的轻量 HTTP 客户端。一位 OpenAI API 工程师确认了报告（"你说得对"），附上了削减约 20% 体积的提交，并暗示还有包括仅提供 Responses API 端点版本在内的更多修复；也有人提到 OpenAI 的 Python 包在安装体积上的类似抱怨，以及其 .NET SDK 的功能滞后。

**标签**: `#Go`, `#OpenAI`, `#Anthropic`, `#binary-size`, `#SDKs`

---

<a id="item-7"></a>
## [OpenAI 承诺人类主导 AI 研究，排除完全递归自我改进](https://openai.com/index/preserving-human-understanding) ⭐️ 8.0/10

OpenAI 公布了一项计划，旨在让 AI 研究始终处于人类主导之下，并明确表示不会追求完全的递归自我改进。该声明将人类监督定位为推进先进 AI 研究的核心约束。 这一承诺意义重大，因为它来自一家领先的前沿 AI 实验室，并回应了最受关注的安全问题之一：是否应允许 AI 系统自主构建能力更强的后继系统。它可能影响治理规范，以及其他实验室如何界定人类对 AI 研究的监督。 该计划为完全递归自我改进划定了边界，即 AI 系统自主且反复地改进自身或构建自己的后继系统。摘要未说明执行机制、审计方式或时间表，因此实际影响将取决于具体落实。

rss · OpenAI Blog · Dec 14, 12:00

**背景**: 递归自我改进指的是 AI 系统能够改进自身或构建能力更强的后继系统，从而可能在没有人类直接参与的情况下加速进步。领先的 AI 实验室和研究人员一直在争论这种能力距离现实有多近，并警告完全自主的自我改进可能使保障、监控和控制 AI 系统变得更加困难。因此，人类监督机制是先进 AI 治理讨论的核心。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/institute/recursive-self-improvement">Our progress toward recursive self - improvement , and its implications.</a></li>
<li><a href="https://www.newscientist.com/article/2602440-what-is-recursive-self-improvement-and-is-ai-already-doing-it/">What is recursive self - improvement – and is AI ... | New Scientist</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#OpenAI`, `#recursive self-improvement`, `#AI governance`, `#superintelligence`

---

<a id="item-8"></a>
## [shadow-utils 与 AccountsService 配合使用时存在本地提权漏洞](https://lwn.net/Articles/1114185/) ⭐️ 8.0/10

Alejandro Colomar 公开披露了 shadow-utils 在与 AccountsService 这个 D-Bus 服务配合使用时存在的本地权限提升（LPE）漏洞，并发布了 4.20.5、4.19.5、4.18.1、4.17.5、4.16.1、4.15.4、4.14.9 和 4.13.1 等修复版本，覆盖了所有仍在维护的分支。他建议只要系统使用了 AccountsService 就应立即升级，即便没有使用也最好尽快升级。 AccountsService 在大多数面向桌面的 Linux 发行版中默认安装（包括采用 GNOME、GDM、LightDM 等显示管理器的系统），因此受影响的组合极为普遍，一旦被利用，本地攻击者即可获得 root 权限。由于该缺陷已存在数十年，在打补丁之前，几乎所有已部署的 shadow-utils 版本都应被视为存在风险。 Colomar 强调该缺陷的根源已有数十年之久，因此无论版本多新，用户都应默认自己受影响；相关披露的报道指出，利用方式是通过诱使系统以特权身份调用 usermod 等 shadow-utils 工具对账户进行操作。Debian 已针对这一 shadow-utils 选项解析缺陷发布了 DSA-6714-1，该缺陷正是配合 AccountsService 等 root 守护进程实现提权的关键。

rss · LWN.net · Dec 15, 14:56

**背景**: shadow-utils 是 Linux 上标准的账户管理软件包，提供 useradd、usermod、passwd 等工具，以及存储用户记录和密码哈希的 /etc/passwd 与 /etc/shadow 文件。AccountsService 是一个 D-Bus 服务，对外提供用户账户列表及其附加信息，使非特权的桌面组件能够查询和修改账户数据；为完成这些操作，它会以特权身份运行辅助程序并替用户调用 usermod 之类的工具。当 root 守护进程把受用户影响的数据传给仅限 root 使用的工具时，这些工具在参数解析上的任何缺陷都可能演变为本地权限提升。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Passwd">passwd - Wikipedia</a></li>
<li><a href="https://askubuntu.com/questions/445361/what-is-difference-between-etc-shadow-and-etc-passwd">what is difference between /etc/ shadow and /etc/ passwd - Ask Ubuntu</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability`, `#linux`, `#privilege-escalation`, `#shadow-utils`

---

<a id="item-9"></a>
## [亚马逊发布 Ergo：1.1 万亿参数开放权重智能体模型](https://www.infoq.cn/article/1tifluuQ7KWJxlm9WEqs?utm_source=rss&utm_medium=article) ⭐️ 8.0/10

亚马逊正式发布 Ergo，这是一款 1.1 万亿参数的混合专家（MoE）开放权重模型，面向企业级智能体与软件工程任务。据 InfoQ 报道，该模型在编码基准测试中有七项指标优于其他美国开放权重模型，并有四项指标领跑全部开放权重模型。 这是亚马逊首个自研的前沿规模开放权重模型，把万亿参数级别的智能体模型放进了“可下载权重”的范畴，而非只通过 API 提供。这可能改变企业在智能体编码与长时程自动化上的自建与采购决策，并加剧美国厂商在开放权重领域的竞争。 Ergo 采用混合专家架构，在总参数达 1.1 万亿的同时控制单 token 的计算开销，并且是专为长时程任务而非短对话设计的。需要注意的是，“开放权重”仅意味着训练好的参数可以下载，训练代码、训练数据以及再分发权利仍取决于亚马逊的许可条款。

rss · InfoQ 中文站 · Dec 16, 14:00

**背景**: 混合专家（MoE）模型把网络拆成许多专精的子网络，每个 token 只激活其中一部分，因此总参数量远超实际使用的计算量，这也是模型能以可接受成本做到万亿规模的原因。“开放权重”常与开源混为一谈：它指的是公开训练好的权重与偏差供人下载，而训练代码、数据集以及修改和再分发的权限则因许可证而异，未必符合开源促进会的开源定义。所谓“智能体模型”，是指针对目标驱动行为（如规划、调用工具、执行多步任务）调优过的模型，因此软件工程和长时程任务的基准测试比单轮对话分数更能说明问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.infoq.cn/article/1tifluuQ7KWJxlm9WEqs">亚马逊推出 Ergo：一款 1.1 万亿参数开放权重智能体模型 - InfoQ</a></li>
<li><a href="https://news.qq.com/rain/a/20261202A06ERK00">亚马逊发布Ergo：1.1万亿参数开放权重模型，瞄准企业级AI智能体</a></li>
<li><a href="https://zh.wikipedia.org/wiki/开放权重">开放权重 - 维基百科，自由的百科全书</a></li>

</ul>
</details>

**标签**: `#AI`, `#大语言模型`, `#开放权重`, `#亚马逊`, `#智能体模型`

---

<a id="item-10"></a>
## [Rtings 发现电视固件能识别其测试并作弊](https://www.youtube.com/watch?v=1Lka-hNXP74) ⭐️ 7.0/10

Rtings 反编译了 LG、三星、TCL 和海信的固件，在代码中发现了引用“RTINGS”测试项目的字符串，其中一段 LG 程序能识别 Rtings 的抖动（judder）测试并只在测试条件下修正抖动。LG 随后发布了 43.22.38 版固件（12 月 1 日），Rtings 实测确认该更新修复了真实内容播放时的抖动，且抖动功能中已不再引用 RTINGS。 这一发现说明消费电子领域的“跑分作弊”并非假设：同一台电视在实验室和客厅里可以有截然不同的表现，从而动摇数百万消费者赖以做购买决策的评测分数。它同时也向其他厂商施压——据报道 TCL 和海信的倍线增益在测试条件之外就会消失——要求它们对自身固件行为作出解释。 即便在修复之后，43.22.38 版固件中的 SDR 亮度和白平衡功能仍然引用 RTINGS，Rtings 表示将对受影响的电视重新测试抖动并更新评测。此次调查覆盖多个主流品牌，最直白的字符串把“rtings”“judder”“fix”等词组合在一起，表明存在针对特定测试的代码路径，而非孤立的偶发行为。

hackernews · Lobsters · Dec 16, 00:26 · [社区讨论](https://news.ycombinator.com/item?id=50912948)

**背景**: Rtings 是一家消费电子评测机构，公开发布电视的量化实验室跑分，而厂商清楚知道它使用的是哪些测试图案和视频片段。抖动（judder）是指低帧率拍摄的影片内容（如 24 fps）在刷新率为其整数倍的屏幕上播放时出现的画面顿挫；运动插帧可以通过合成中间帧来平滑这种顿挫。这类跑分只有在电视无法察觉自己正被测量时才有效，因此能对评测者的测试素材做模式匹配的固件，实际上把“测试模式”下的表现与日常观看割裂开了。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.notebookcheck.net/Busted-LG-TV-knows-when-it-s-being-tested-only-fixes-stuttery-motion-for-Rtings-test.1479829.0.html">Busted: LG TV knows when it's being tested, only fixes ...</a></li>
<li><a href="https://thecybersecguru.com/analysis/rtings-firmware-investigation-tv-test-detection/">Is Your TV Cheating? The RTINGS Firmware Investigation</a></li>
<li><a href="https://www.gadgetreview.com/smart-tvs-caught-detecting-review-site-benchmarks-and-secretly-adjusting-performance">Smart TVs Caught Detecting Review Site Benchmarks and ...</a></li>

</ul>
</details>

**社区讨论**: 评论者分成两派：一方视其为彻头彻尾的欺诈，另一方则认为问题出在跑分本身——有人指出，指望电视识别出被放大到 4K 的 480p 内容、再缩回 480p 并用另一套算法重新放大，“简直是疯了”。一位硬件业内人士给出反向观点：以 RTINGS 命名的厂商子程序未必就是恶意，因为企业常常为评测者反馈的具体问题单开研发攻坚小组、在独立软件分支上修 bug；也有人只是追问，为什么 LG 电视只有在识别出测试视频时才能达到 25 帧的播放节奏。

**标签**: `#benchmark-gaming`, `#consumer-electronics`, `#hardware-testing`, `#industry-ethics`, `#firmware`

---

<a id="item-11"></a>
## [谷歌发布面向决策场景的 Gemini Decision 2 模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) ⭐️ 7.0/10

谷歌发布 Gemini Decision 2，这是一个专门针对决策类工作负载的 Gemini 变体，通过 Gemini Decisions API 提供，作为一次更快的升级在长上下文、多模态和路由任务上取得明显提升。该发布同时关联 Artificial Analysis Decision Index 基准，该基准从文档决策与信息抽取、工具调用、知识、推理和不变性等维度对模型进行评分。 面向决策的模型是在通用大语言模型之上的一层专用能力，主要服务于分类、信息抽取和路由等高频、可重复的任务，这类场景中可靠性以及每次决策的成本比开放式流畅表达更重要。它在 Hacker News 上获得 439 分、128 条评论的热烈反响，说明从业者正在用接近生产环境的工作负载来评估这类模型，而不只是看榜单上的头条分数。 据相关报道，Gemini Decision 2 返回结构化类型化的答案，并强调长上下文、多模态和路由性能，但其定位是专用决策模型而非前沿通用模型。评论者指出它比部分同类决策模型更贵，其中有人称在一个硬币种类与年份抽取任务上成本约为另一个 Gemini 变体的两倍。

hackernews · ravenical · Dec 15, 22:07 · [社区讨论](https://news.ycombinator.com/item?id=50911482)

**背景**: Artificial Analysis Decision Index 是一套评测决策类模型的基准，涵盖文档决策与信息抽取、工具调用、知识、推理以及不变性（即无关输入变化时答案的一致性）。谷歌的 Decisions API 于 2026 年 11 月推出，面向快速、经过校准的多模态决策，而非开放式文本生成。社区中反复出现的担忧是分布外泛化能力：为冲榜而调的模型，是否真能在从未针对优化的新颖、小众任务上表现良好。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/">Gemini Decision 2: A frontier decision model - The Keyword</a></li>
<li><a href="https://artificialanalysis.ai/methodology/decision-index">Decision Index Benchmarking | Artificial Analysis</a></li>
<li><a href="https://vercel.com/i/what-is-gemini-decision-2">What is Gemini Decision 2? - Vercel</a></li>

</ul>
</details>

**社区讨论**: 评论者对分布外泛化能力持怀疑态度，认为排名靠前的模型可能是“为刷榜而优化”，一旦遇到用户自己设计的任务就会失灵；但也有人对谷歌更有信心，理由是谷歌更注重模型基础能力，且拥有无人能及的网页级训练数据。另一些人给出了具体正面结果——硬币种类与年份抽取约 93% 的准确率，以及拉丁语语法格（夺格细分类别）判定基准——但同时指出其成本更高、价格贵于竞品。

**标签**: `#LLM`, `#Google Gemini`, `#model release`, `#AI benchmarks`, `#reasoning models`

---

<a id="item-12"></a>
## [Open Intelligence Foundation 向美国国会请愿，呼吁保护开放权重模型](https://openintelligence.foundation/protect-open-models/) ⭐️ 7.0/10

Open Intelligence Foundation 发布了一封公开信和公众请愿书，呼吁美国国会保护开源与开放权重 AI 模型免受限制性监管，并将代码视为表达形式、将知识视为不可被查禁之物。该倡议在 Hacker News 上获得 821 分和 277 条评论，成为本周曝光度较高的 AI 政策倡导活动之一。 这份请愿正值监管讨论活跃之际：针对前沿模型权重的规则也可能波及可公开下载的模型，从而影响依赖这些模型开展工作的研究者、初创公司和爱好者。如果国会采纳这一论述，将可能影响未来任何 AI 安全立法对开放发布的处理方式。 该活动明确以公开信和公众请愿的形式呈现，口号为“保护开放模型、保护言论自由、保护美国创新”，Hacker News 上提交的链接指向该页面的存档副本。这属于政治倡导而非技术工作，因此并未提出具体的立法条文或合规方案。

hackernews · blueSky1989 · Dec 16, 00:36 · [社区讨论](https://news.ycombinator.com/item?id=50913048)

**背景**: 开放权重模型会公开训练好的参数供人下载，而严格意义上的开源 AI 还要求提供训练代码以及足以复现模型的数据信息。这一差别很重要，因为针对权重获取的限制性监管可能被同时适用于这两类模型。Open Intelligence Foundation 等团体认为，公开可得的模型对言论自由、竞争和整个生态至关重要；而部分前沿实验室与安全倡导者则认为，对能力很强的模型公开权重会带来难以收回的风险能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openintelligence.foundation/protect-open-models/">Protect Open Models . Protect Free Speech. Protect American...</a></li>
<li><a href="https://www.fullstack.com/blog/open-weight-models-vs-open-source-ai">Open - Weight Models vs . Open - Source AI</a></li>
<li><a href="https://opensourcesai.com/guides/open-weight-vs-open-source-ai/">Open Weight vs Open Source AI | OpenSourcesAI</a></li>

</ul>
</details>

**社区讨论**: 评论者总体上持同情态度但相当务实：有人称当前格局类似（甚至优于）版权机制，独占终将让位于蒸馏并汇入公共领域；也有人指出真正有动力发布开放权重模型的公司屈指可数——Nvidia、Thinking Machines、Baseten、Modal 等，而像 DeepSeek、阿里巴巴这样的前沿创造者并不在美方阵营中。还有人质疑时机（建议等到明年一月份之后再推动），同时讨论串中也夹杂了软性自我推销，例如有人借机推介自己的符号 AI 项目。

**标签**: `#ai-policy`, `#open-weight-models`, `#open-source-ai`, `#regulation`, `#advocacy`

---

<a id="item-13"></a>
## [医院关闭将患者转至更优医院，降低死亡率](https://www.aeaweb.org/articles?id=10.1257/aer.20231366) ⭐️ 7.0/10

一项发表在《美国经济评论》（American Economic Review）上的研究发现，医院关闭会降低患者死亡率，因为被分流出去的患者最终在表现更好的医院接受治疗。这一结果反直觉，因为人们通常认为医院关闭会因减少就医机会而损害患者。 这一发现挑战了“医院关闭必然损害患者”的常见假设，可能影响政策制定者和研究者评估医院关闭、行业整合与医疗质量的方式。它也使农村医疗可及性的政策争论更加尖锐：即使平均死亡率改善，关闭仍可能带来漫长的就医路程。 总体结果掩盖了显著的异质性：关闭一家迫使患者多走数小时的农村医院，与关闭一座拥有多家替代医院的城市中的低绩效医院，情形截然不同。评论者还指出选择效应以及统计口径的疑问：研究统计的是整个服务区域内所有死亡，还是仅统计医院内死亡。

hackernews · brandonb · Dec 16, 00:03 · [社区讨论](https://news.ycombinator.com/item?id=50912733)

**背景**: 医院关闭已成为重要的卫生政策议题，在农村地区尤其如此，因为失去一家医疗机构会增加获得急诊和住院服务的距离。研究者常使用双重差分设计，将失去医院的地区与未失去医院的相似地区进行比较，并常用风险调整死亡率——即根据患者特征调整后的实际死亡与预期死亡之比——作为质量指标。《美国经济评论》是顶尖的同行评审经济学期刊，因此其中出现反直觉结果会引起经济学家和卫生政策研究者的关注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://onlinelibrary.wiley.com/doi/full/10.1111/1475-6773.13988">Changes in economic outcomes before and after rural hospital ...</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC12120529/">Associations between rural hospital closures and acute and ...</a></li>
<li><a href="https://www.ruralhealthinfo.org/topics/healthcare-access">Healthcare Access in Rural ... - Rural Health Information Hub</a></li>

</ul>
</details>

**社区讨论**: Hacker News 评论者总体上感到有趣，但对标题结论提出了保留：他们强调农村关闭导致长途就医与城市关闭且附近有替代医院之间效果差异巨大，并质疑统计的是哪些死亡。他们还讨论了选择效应——例如纽约救护车在途中死亡比例较高的轶事——并提到得克萨斯州独立式急诊室和德国限制低手术量操作的规则等替代模式。

**标签**: `#health-economics`, `#healthcare-policy`, `#hospital-closures`, `#empirical-research`, `#access-to-care`

---

<a id="item-14"></a>
## [ZRuby：Aaron Patterson 用 Zig 编写的实验性 Ruby 实现](https://github.com/tenderlove/zruby) ⭐️ 7.0/10

Ruby 核心贡献者 Aaron Patterson（tenderlove）在 GitHub 上发布了 ZRuby：这是一个实验性的 Ruby 实现，其虚拟机核心用 Zig 编写，解析器采用 C 语言的 Prism，垃圾回收器采用 Rust 的 MMTk，目前已经能够运行 Ruby 4.1/master 的相当大一部分特性。该项目以 Ruby master 为目标，用牺牲部分 CRuby 兼容性的方式换取性能，并计划通过提前编译（AOT）配合推测性 JIT 来面向大型应用。 在 MRI/YARV 仍占主导、只有 JRuby 和 TruffleRuby 真正成熟的替代运行时领域，由 Ruby 最知名的核心贡献者之一用 Zig 编写虚拟机是一个相当有分量的信号。它还把这个话题从“只优化现有运行时”转向“是否可以舍弃最慢的语言特性来换取性能”，可能影响社区对兼容性与速度之间取舍的思考。 技术栈是刻意混搭的：Zig 编写的虚拟机核心、C 语言的解析器（Prism）以及 Rust 的垃圾回收器（MMTk），评论者对此颇感新奇。Patterson 强调这只是一个业余爱好项目，他在 Zig 论坛上发布了路线图，而非正式的生产版本；其设计有意舍弃了部分 CRuby 行为和运行较慢的特性。

hackernews · ksec · Dec 15, 15:31 · [社区讨论](https://news.ycombinator.com/item?id=50906148)

**背景**: Ruby 的默认运行时是 CRuby/MRI，代码运行在 YARV 虚拟机上；替代实现包括运行在 JVM 上的 JRuby、运行在 GraalVM 上的 TruffleRuby 以及小型可嵌入的 mruby，而 CRuby 自身也内置了 YJIT 编译器。Zig 是一门强调简洁、显式内存控制并便于与 C 互操作的系统编程语言，Rust 则是内存安全的系统语言；Prism 是 Ruby 较新的官方解析器，MMTk 是一套可移植的内存管理/垃圾回收工具包，Ruby 社区曾通过 mmtk-ruby 项目进行探索。实际上，任何一个新的 Ruby 实现都必须决定自己要复现多少 CRuby 语义和 C 扩展生态。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/tenderlove/zruby">GitHub - tenderlove/zruby: A Ruby implementation in Zig</a></li>
<li><a href="https://daily.dev/posts/issue-830-tenderlove-builds-a-ruby-in-zig-ruby-weekly-pjczayuul">Issue #830: Tenderlove builds a Ruby in Zig — Ruby Weekly</a></li>
<li><a href="https://rubric.hrih.si/editions/2026-12-09/124/">ZRuby: A Ruby implementation written in Zig | Rubric</a></li>

</ul>
</details>

**社区讨论**: Patterson 亲自在讨论串中回答问题，并指引读者去看他在 Zig 论坛上发布的路线图，同时再次说明这只是业余爱好项目。评论者对“C 解析器 + Rust 垃圾回收器 + Zig 核心”的组合感到新奇，并分享了相关的项目，例如纯 Rust 的 mrubyedge 虚拟机以及面向 WASM 的 Rust Ruby 编译器；其中一位评论者提出了迁移策略：支持 95–99% 的 Ruby 特性、舍弃最慢的部分，再辅以类似 patch-package 的工具和 AI 智能体来迁移代码库。还有人询问是否考虑过 SBCL 那种高度优化的代码生成，并对项目里不常见的 .github/VOUCHERS 文件表示好奇。

**标签**: `#Ruby`, `#Zig`, `#language-implementations`, `#virtual-machines`, `#open-source`

---

<a id="item-15"></a>
## [Dedalus Machines：按用量计费、可休眠并实时扩缩容的虚拟机](https://news.ycombinator.com/item?id=50905886) ⭐️ 7.0/10

一位开发者在 Hacker News 的 Show HN 版块发布了 Dedalus Machines（简称 DM），这是一种新的云算力服务：空闲时像 AWS Lambda 一样按用量计费，使用时则是一台完整的 EC2 式虚拟机——拥有独立内核、root 权限、Docker 和 /dev/kvm。该机器空闲时休眠、毫秒级唤醒并保留全部文件，还支持在不重启的情况下实时调整 CPU、内存和存储，底层依托于计算与存储解耦、以对象存储为后端的持久化文件系统。 它瞄准的是云市场中长期存在的一块空白：Serverless 平台便宜且弹性好，但限制重重；EC2 可控性强，代价则是要为闲置容量付费、启动缓慢。如果这些宣称能够兑现，这种可休眠、可纵向扩缩容的虚拟机对智能体类负载和突发型负载颇具吸引力——在这些场景中，几十秒的启动时间和按小时计的闲置费用都是无法接受的。 其设计将计算与存储解耦，持久化文件系统基于对象存储而非固定的 EBS 卷或实例存储，这正是实现即时唤醒与在线扩容的关键。评论者提出了若干疑问：以对象存储为后端的文件系统在磁盘密集型负载下是否会成为瓶颈；当存在长期运行的后台进程时，系统如何判定机器处于空闲状态；以及纵向扩容时虚拟机是否真的会迁移到更强的主机上。

hackernews · windsor · Dec 15, 15:10

**背景**: 在 AWS 上，Lambda 提供按用量计费和亚秒级弹性，但单次执行时长上限为 15 分钟，并且限制 root 权限、Docker 和持久化磁盘，想要持久化共享存储就得通过 VPC 和挂载点（mount target）去挂载 EFS。EC2 虽然提供完整的一台机器，但规格是固定的：AWS 推荐使用的 Auto Scaling Group 属于横向扩缩容，也就是增加更多实例，而不是把已有的实例长大；而 EBS 卷每六小时才能扩容一次，且在不把数据拷贝到新卷的前提下无法缩小。实例启动耗时同样重要——作者实测从发起 API 调用到机器可用大约需要两分钟，这对大量短生命周期智能体来说并不合适。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://builder.aws.com/content/3LV3SzuvUFw0vRXK1m2pCxCpUZ3/aws-compute-explained-ec2-vs-ecs-vs-eks-vs-fargate-vs-lambda-which-should-you-actually-use">AWS Compute Explained: EC2 vs ECS vs EKS vs Fargate vs Lambda ...</a></li>
<li><a href="https://docs.aws.amazon.com/autoscaling/ec2/userguide/auto-scaling-groups.html">Auto Scaling groups - Amazon EC2 Auto Scaling</a></li>
<li><a href="https://stackoverflow.com/questions/58165969/how-to-mount-the-aws-efs-with-ec2-on-different-availability-zone">amazon web services - How to mount the AWS EFS ... - Stack Overflow</a></li>

</ul>
</details>

**社区讨论**: 评论整体对概念持肯定态度，但对差异化和经济性持怀疑：一位评论者认为其对自己的负载而言价格缺乏竞争力（每月 400 美元对比 Scaleway 独立服务器的每月 20 美元），另一位则指出沙箱/虚拟机领域已经过于拥挤，而分布式文件系统才是真正的差异化点。也有人欣赏这种从“牲畜模式”回归“宠物模式”的思路，并就对象存储文件系统的瓶颈、空闲判定策略以及扩容是否伴随真实迁移等问题提出了追问。

**标签**: `#cloud-computing`, `#serverless`, `#virtualization`, `#infrastructure`, `#developer-tools`

---

<a id="item-16"></a>
## [Harbor 正成为 AI 智能体评测基础设施的事实标准](https://latent.space/p/harbor/) ⭐️ 7.0/10

Latent.Space 发布了对 Manifest 联合创始人 Alex Shaw 的访谈，介绍了由 Terminal-Bench 团队打造的开源 AI 智能体评测框架 Harbor，并完整拆解了一个 Harbor 任务从智能体执行工作的沙箱到判定其是否通过的验证器（verifier）的全流程。文章还提到实践者的强烈需求：今年 2 月的一场 Harbor 线下聚会座无虚席，且 Harbor 在 NeurIPS 上也有亮相。 随着智能体基准测试数量激增，一个统一封装任务、执行任务并验证结果的共享评测层，可以显著减少各家实验室的重复工程投入，并让不同智能体的成绩具备可比性。Terminal-Bench 已被前沿智能体开发者广泛采用，因此 Harbor 的崛起会影响到所有构建或采购智能体系统的团队。 一个 Harbor 任务由两部分组成：智能体在其中操作的沙箱环境，以及给出通过/失败判定的验证器；Terminal-Bench 本身是一个持续演进的基准，其带标签的版本发布在 Harbor Hub 上，当前版本为 Terminal-Bench 4.1。本文抓取到的内容被截断，且未附带评论线程，因此无法完整评估其技术讨论深度与社区反响。

rss · Latent Space · Dec 15, 21:51

**背景**: Terminal-Bench 是一个用于衡量 AI 智能体能否操作真实终端、完成高难度软件工程与系统任务的基准，并且它是持续演进的，而非固定不变。Harbor 是其底层的开源框架，定义了如何规范地描述一个任务的沙箱环境与通过/失败验证器，从而使同一任务可以在不同智能体上运行。在 AI 智能体开发中，评测（evals）是面向输出具有非确定性的系统的测试层，被普遍认为是一个与模型质量同等重要的瓶颈环节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=RCHv_id4yJU">How Harbor Became the Standard for AI Agent Evals... - YouTube</a></li>
<li><a href="https://github.com/harbor-framework/terminal-bench">GitHub - harbor-framework/terminal-bench: Measuring and ...</a></li>
<li><a href="https://www.tbench.ai/">TERMINAL-BENCH</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#evaluation/benchmarks`, `#Terminal-Bench`, `#Harbor`, `#AI infrastructure`

---

<a id="item-17"></a>
## [OpenAI 推出 Skydive：ChatGPT 可实时查看并操控你的 Mac](https://openai.com/index/meet-skydive) ⭐️ 7.0/10

OpenAI 发布了名为 Skydive 的新 ChatGPT 界面，让模型能够实时查看并操作 Mac，用户可以输入文字或语音指令，并在它跨应用执行任务的过程中随时引导它。据 The Verge 报道，OpenAI 宣称该能力完成复杂桌面任务所需的时间仅为“人类所需时间的一小部分”。 这标志着“计算机使用”类智能体从仅面向开发者的 API 走向大众消费级聊天产品，使智能体操控桌面成为 AI 助手之间直接竞争的新战场。它可能改变知识工作者日常的 Mac 工作流程，但也引发了新的疑问：用户究竟愿意把多少自主权交给一个替自己点击和输入的智能体。 OpenAI 的公告仅有两句话，没有提供模型版本、基准测试结果、可用地区、定价或受支持应用列表，因此其性能说法目前仅基于公司自身的表述，而非第三方评测。The Verge 还指出，谷歌 Gemini 的计算机使用功能现已在 Mac 上免费提供，这意味着 Skydive 进入的是一个竞争对手已在打折或捆绑类似功能的市场。

rss · OpenAI Blog · Dec 14, 18:00

**背景**: 所谓“计算机使用”或桌面智能体，是指像人一样操作图形界面的 AI 系统：它通过查看屏幕截图（有时辅以操作系统辅助功能 API）来感知界面，然后发出鼠标点击和键盘输入，而不是调用应用 API。由于它依赖像素和标准输入而非接口集成，同一套方法原则上可以操作几乎任何应用，但相比基于 API 的自动化也更慢、更易出错，且风险更高，因为智能体是在真实用户会话中以“受托执行”的方式操作机器。OpenAI 此前已通过其 API 向开发者提供计算机使用能力，而 Skydive 则把这一理念封装成面向普通用户的 Mac 界面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive | OpenAI</a></li>
<li><a href="https://learn.chatgpt.com/docs/features/skydive">Skydive | ChatGPT Learn</a></li>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1055846/openai-skydive-chatgpt-computer-use">OpenAI claims ChatGPT will use your computer faster... | The Verge</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#computer use`, `#OpenAI`, `#ChatGPT`, `#product announcement`

---

<a id="item-18"></a>
## [Phoronix：Oracle VirtualBox 或已接近开发终点](https://www.phoronix.com/news/Oracle-VirtualBox-Apparent-End) ⭐️ 7.0/10

Phoronix 发表了一篇题为《The Apparent End Of The Road For Oracle VirtualBox》的报道，暗示这一广泛使用的虚拟化平台可能正走向开发终点。不过，目前提供的内容只有标题和一个指向 Lobsters 讨论的链接，没有文章细节，也没有 Oracle 的官方确认。 VirtualBox 是使用最广泛的跨平台托管型 hypervisor 之一，因此任何表明 Oracle 可能缩减开发的迹象，都会影响依赖它运行本地虚拟机的开发者、IT 团队和爱好者。如果开发确实放缓或停止，用户可能需要评估替代虚拟化工具或长期支持方案。 所提供的内容不包含 Phoronix 文章正文，也没有具体日期、版本号或官方声明，因此仅凭该条目无法核实“走到尽头”这一说法的范围和可信度。作为背景，VirtualBox 官网目前称 7.1 版本增加了对 macOS/Arm 的支持，7.2 版本增加了对 Windows/Arm 的支持。

rss · Lobsters · Dec 15, 04:13

**背景**: Oracle VirtualBox 是由 Oracle 公司开发的托管型 hypervisor，支持 x86 和 ARM 虚拟化。它最初由 InnoTek Systemberatung GmbH 创建，2008 年被 Sun Microsystems 收购，2010 年 Oracle 收购 Sun 后归入 Oracle。Phoronix 是一个长期关注 Linux 硬件和开源新闻的网站，而 Lobsters 是一个以计算技术为中心的链接聚合社区，技术讨论常在那里展开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/VirtualBox">VirtualBox - Wikipedia</a></li>
<li><a href="https://www.virtualbox.org/">Oracle VirtualBox</a></li>
<li><a href="https://www.oracle.com/virtualization/virtualbox/">VirtualBox | Virtualization | Oracle</a></li>

</ul>
</details>

**标签**: `#virtualization`, `#Oracle VirtualBox`, `#open source`, `#software lifecycle`, `#Phoronix`

---

<a id="item-19"></a>
## [在解释型语言中实现快速的软件渲染 3D 图形](https://pointersgonewild.com/2026-12-15-fast-software-rendered-3d-graphics-in-an-interpreted-language/) ⭐️ 7.0/10

Maxime Chevalier-Boisvert 在 pointersgonewild 博客上发表了一篇技术深度文章（标注日期为 2026-12-15），讨论如何在解释型语言环境中实现快速的软件渲染 3D 图形。该文定位为一项性能工程研究，而非新库或新版本的发布，其价值在于总结出的具体优化手法，以及分析解释器开销在高强度光栅化负载中究竟出现在哪些环节。 在缺少 GPU 的场景下——无头服务器、嵌入式设备、CI 环境、不支持 WebGL 的浏览器——软件渲染是最后的退路；而这类负载同时包含紧凑的数值内层循环和大量的指针与对象访问，对解释器/JIT 工程师极具参考价值。由于解释型语言被广泛用于原型开发和工具链，证明非原生语言在逐个像素绘制的热循环中依然能保持高速，对那些需要在开发效率与运行时性能之间取舍的团队有直接意义。 文章针对的核心矛盾在于：软件光栅化的性能主要由遍历像素与顶点数据的内层循环决定，而这恰恰是解释器分派开销、装箱数值、边界检查与垃圾回收最容易拖慢的模式。这篇文章属于博客层面的技术叙述，而非经过同行评审的基准测试；同时该新闻条目只提供了标题和一个 Lobste.rs 评论链接，因此本文中无法给出具体的版本号、实测帧率或硬件配置信息。

rss · Lobsters · Dec 15, 14:53

**背景**: 软件渲染是指完全在 CPU 上计算 3D 图像并把结果写入像素缓冲区，而不是把顶点与片元处理交给 GPU。解释型语言不会事先编译成机器码，而是由运行时逐条读取并执行程序指令，因此通常比编译型语言慢；不过即时编译（JIT）会在程序运行过程中把热点代码翻译成本地机器码，从而大幅缩小这一差距，JavaScript 引擎就是典型代表。软件光栅化对解释器来说是一项格外苛刻的考验，因为每个像素都涉及逐元素算术、类型检查和内存读取，要想跑得快，通常必须重新组织数据布局并尽可能压低每次操作的开销。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Just-in-time_compilation">Just - in - time compilation - Wikipedia</a></li>
<li><a href="https://stackoverflow.com/questions/1694402/why-are-interpreted-languages-slow">performance - Why are Interpreted Languages Slow? - Stack Overflow</a></li>
<li><a href="https://designhok.com/3d-rendering-without-a-gpu/">3D Rendering Without a GPU: Feasibility and Performance ...</a></li>

</ul>
</details>

**标签**: `#graphics`, `#software-rendering`, `#interpreters`, `#performance-optimization`, `#compilers`

---