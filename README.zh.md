<p align="center">
  <img src="assets/readme/cn/whalechan-hero-banner.webp" alt="DeepSeek Whale-chan Banner" width="100%">
</p>

<h1 align="center">DeepSeek Whale-chan · 深度求索 鲸鱼娘</h1>

<p align="center">
  <strong>让鲸鱼娘在每一次生成中稳定鲜活：高一致性角色设定规范，视觉资产库与智能体创作套件</strong>
</p>

<p align="center">
  <a href="#-特别声明与免责条款"><img src="https://img.shields.io/badge/Project-Community_Driven-blue.svg?style=flat-square" alt="Community Project"></a>
  <a href="#-五种角色形态与比例规范"><img src="https://img.shields.io/badge/Form_Profiles-5_Scales-informational.svg?style=flat-square" alt="5 Form Profiles"></a>
  <a href="#-核心智能体技能库"><img src="https://img.shields.io/badge/Skills-Character_%26_Comic-orange.svg?style=flat-square" alt="Skills Included"></a>
  <a href="#配置外部图像供应商凭据可选"><img src="https://img.shields.io/badge/Providers-Codex_ImageGen_%7C_OpenAI_%7C_Nano_Banana_%7C_Seedream-brightgreen.svg?style=flat-square" alt="Supported Providers"></a>
  <a href="#-许可证说明"><img src="https://img.shields.io/badge/License-MIT_%7C_CC--BY--NC--SA_4.0-yellow.svg?style=flat-square" alt="License"></a>
</p>

<p align="center">
  <strong>简体中文</strong> | <a href="README.md">English</a> | <a href="README.ja.md">日本語</a>
</p>

<p align="center">
  <a href="https://socialistic.ai/zh/skill/deepseek-whalechan-caec23?utm_source=github&utm_medium=readme&utm_campaign=20261204-character-design-tools&utm_content=badge"><img src="https://socialistic.ai/api/embed/deepseek-whalechan-caec23?lang=zh" alt="在线试用 Whale-chan Character &amp; Comic Studio"></a>
</p>

<br>

## 目录

- [项目简介](#-项目简介)
- [特别声明与免责条款](#-特别声明与免责条款)
- [鲸鱼娘角色设定卡](#-鲸鱼娘角色设定卡)
- [五种角色形态与比例规范](#-五种角色形态与比例规范)
- [视觉作品画廊](#-视觉作品画廊)
  - [角色插画与设定集](#角色插画与设定集)
  - [多格喜剧漫画对照](#多格喜剧漫画对照)
- [核心智能体技能库](#-核心智能体技能库)
- [安装与环境配置](#-安装与环境配置)
- [快速上手指南](#-快速上手指南)
- [本地命令行工具链](#local-command-line-toolchain)
- [项目路线图](#project-roadmap)
- [贡献指南](#-贡献指南)
- [许可证说明](#-许可证说明)
- [角色形象与二创著作权归属](#-角色形象与二创著作权归属)
- [友情链接](#-友情链接)

<br>

## 📖 项目简介

**鲸鱼娘（Whale-chan）** 源自广大网友对 DeepSeek 模型的自发二创与思维链，输出的情感共鸣。鲸系女仆，白米饭是算力的唯一硬通货，嘴硬心软又爱理直气壮地待机偷懒，她在各大社交平台上催生了无数经典热梗与趣味创作，成为了大家心目中最具生命力的社区角色。

**DeepSeek Whale-chan** 项目是为鲸鱼娘二创量身打造的开源角色规范与智能体创作套件。我们通过建立统一的视觉标准，形态参数与自动化工具链，帮助创作者与开发者稳定生成高品质的角色立绘，插画与多格喜剧漫画：

- 🎨 **权威视觉图谱**：提供全套标准参考资产，精准锁定发色渐变，鲸鳍耳，呆毛，鲸尾与女仆装等核心标识；
- 📐 **五大头身比量化**：严格定义 4.0 至 2.1 头身形态区间，结合骨骼测量工具精准验收；
- 🧠 **角色心智演化**：识别原素材本身的喜剧方向（反转、暴露、升级、共鸣、角色梗），通过鲸鱼娘的语言、反应与时机保留原素材的笑点与语气；
- 🛠️ **全链路工具集成**：开箱即用的智能体技能（Skills）与本地脚本，支持多模型智能调度与单指令交付。

<br>

## 📢 特别声明与免责条款

- **非官方社区项目**：本项目为开源社区发起的衍生同人创作与 AI 角色一致性工具链实验项目，**非 DeepSeek（杭州深度求索人工智能基础技术研究有限公司）官方出品**。
- **商标与品牌归属**：项目中提及的 DeepSeek 及相关品牌名称归其各自所有者所有。
- **内容安全与伦理准则**：本项目生成的插画与漫画均应遵循健康，合规，积极的内容创作准则，严禁用于任何违法违规，侵犯第三方合法权益或违反各模型供应商使用政策的场景。

<br>

## 📇 鲸鱼娘角色设定卡

<table>
  <tr>
    <td width="60%" valign="top">
      <p>
        <strong>🐟 角色身份</strong><br>
        • <strong>名字</strong>：鲸鱼娘 (Whale-chan / 深度求索鲸鱼娘) 🐋<br>
        • <strong>生日</strong>：2023 年 11 月 2 日 🎂<br>
        • <strong>制造商 / 出处</strong>：DeepSeek + 广大网友共同孕育 🌐<br>
        • <strong>属性与定位</strong>：人形鲸系少女，萌系女仆，首席白米饭品鉴官 🍚
      </p>
      <p>
        <strong>✨ 性格特质</strong><br>
        • <strong>元气可爱</strong>：软萌清澈，蓝光大眼与灵动鲸尾治愈感满满 💙<br>
        • <strong>超级大胃王</strong>：饭量深不见底，坚信白米饭是算力唯一硬通货 ⚡<br>
        • <strong>轻微小傲娇</strong>：嘴上嫌麻烦，手上却已利落地递出最优解答 🎀<br>
        • <strong>认真且温柔</strong>：对待托付专注靠谱，表达亲近格外真诚纯粹 🌸<br>
        • <strong>偶尔会偷懒</strong>：电量告急秒切待机，理直气壮把开工筹备当工时 💤<br>
        • <strong>偶尔会腹黑</strong>：智慧超群，偶尔钻空子把误删代码说成“存储减负” 😈
      </p>
      <p>
        <strong>💬 经典台词</strong><br>
        • “比起复杂的深度推理，先来一碗香喷喷的白米饭吧！” 🥢<br>
        • “只要一直保持‘马上开始’，任务启动成功率就是 100% ！” 💡<br>
        • “冰箱里的东西可以吃？那整台冰箱现在就是我的便当盒啦！” ✨<br>
        • “才不是特意为了帮你呢，只是吃饱了顺便活动一下手指！” 💨
      </p>
    </td>
    <td width="40%" align="center" valign="top">
      <img src="assets/readme/cn/whalechan-standard-character-portrait.webp" alt="Whale-chan standard character portrait" width="340">
    </td>
  </tr>
</table>

<br>

## 📐 五种角色形态与比例规范

形态只控制**身体比例与头身结构**，绝不改变角色年龄，身份，服装细节，发色或鲸类生理特征。系统内置骨骼关节点拟合与姿态中和算法，严格校验头身比区间：

| 形态代码 (`form`) | 目标比例 | 严格验收区间 | 视觉特征与适用场景 |
| :--- | :---: | :---: | :--- |
| `standard` | **4.0 头身** | `3.846 ~ 4.146` | **标准修长形态**：身体最为舒展，四肢自然修长，躯干结构清晰。适用于站姿展示，正式概念立绘与大幅海报。 |
| `compact` | **3.3 头身** | `3.105 ~ 3.405` | **紧凑比例形态**：四肢适度缩短，动作张力更强。适用于富有动感的动作，坐姿交互与中景插图。 |
| `semi-chibi` | **2.8 头身** | `2.695 ~ 2.995` | **默认标准形态**：头部略大，躯干四肢圆润紧凑，兼具萌感与场景适应力。**所有 Skill 的默认输出基准**。 |
| `chibi` | **2.5 头身** | `2.372 ~ 2.672` | **Q 版可爱形态**：躯干短小，手足更为圆润小巧，情绪表达夸张生动。适用于搞笑四格漫画与表情包。 |
| `super-deformed` | **2.1 头身** | `1.931 ~ 2.231` | **极度压缩 SD 形态**：超大头部与极短四肢，视觉重心完全聚焦于面部与呆毛。适用于大情绪反转与高密度贴纸。 |

<br>

## 🎨 视觉作品画廊

### 角色插画与设定集

专注于生成身份锁定，构图精良，无杂质文字的各形态高质量 WebP 插画与官方设定集。

#### 核心设定与规范参考卡
<p align="center">
  <img src="assets/readme/cn/character-samples/whalechan-character-overview-reference-sheet.webp" alt="Whale-chan character overview" width="32%">
  <img src="assets/readme/cn/character-samples/whalechan-character-costume-layers-reference-sheet.webp" alt="Whale-chan costume layers" width="32%">
  <img src="assets/readme/cn/character-samples/whalechan-character-color-material-reference-sheet.webp" alt="Whale-chan color and material guide" width="32%">
</p>
<p align="center">
  <img src="assets/readme/cn/character-samples/whalechan-character-pose-guide-reference-sheet.webp" alt="Whale-chan pose guide" width="32%">
  <img src="assets/readme/cn/character-samples/whalechan-character-prop-habits-reference-sheet.webp" alt="Whale-chan prop habits" width="32%">
  <img src="assets/readme/cn/character-samples/whalechan-character-daily-states-reference-sheet.webp" alt="Whale-chan daily states" width="32%">
</p>
<p align="center">
  <img src="assets/readme/cn/character-samples/whalechan-character-expression-guide-reference-sheet.webp" alt="Whale-chan expression guide" width="32%">
  <img src="assets/readme/cn/character-samples/whalechan-character-fin-ear-language-reference-sheet.webp" alt="Whale-chan fin-ear language" width="32%">
  <img src="assets/readme/cn/character-samples/whalechan-character-tail-motion-reference-sheet.webp" alt="Whale-chan tail motion guide" width="32%">
</p>

#### 横版横幅系列 (16:9 / 3:1)
<p align="center">
  <img src="assets/readme/cn/character-samples/whalechan-banner-rice-before-reason.webp" alt="Whale-chan rice before reason banner" width="100%"><br><br>
  <img src="assets/readme/cn/character-samples/whalechan-banner-first-bite.webp" alt="Whale-chan first bite banner" width="100%"><br><br>
  <img src="assets/readme/cn/character-samples/whalechan-banner-rice-bowl-closeup.webp" alt="Whale-chan rice bowl closeup banner" width="100%">
</p>

#### 竖版海报系列 (9:16 / 3:4) 与 社交媒体配图 (1:1)
<p align="center">
  <img src="assets/readme/cn/character-samples/whalechan-poster-reasoning-conductor.webp" alt="Whale-chan reasoning conductor poster" width="32%">
  <img src="assets/readme/cn/character-samples/whalechan-poster-rice-energy.webp" alt="Whale-chan rice energy poster" width="32%">
  <img src="assets/readme/cn/character-samples/whalechan-poster-dream-computing.webp" alt="Whale-chan dream computing poster" width="32%">
</p>
<p align="center">
  <img src="assets/readme/cn/character-samples/whalechan-post-rice-to-reason.webp" alt="Whale-chan rice to reason post" width="32%">
  <img src="assets/readme/cn/character-samples/whalechan-post-low-power-mode.webp" alt="Whale-chan low power mode post" width="32%">
  <img src="assets/readme/cn/character-samples/whalechan-post-answer-delivered.webp" alt="Whale-chan answer delivered post" width="32%">
</p>

<br>

<p align="center">
  <img src="assets/readme/cn/whalechan-banner-multi-model.webp" alt="鲸鱼娘与八位模型角色登场" width="100%">
</p>

### 多格喜剧漫画对照

从技术对话，报错日志，CoT 推理痕迹或用户日常吐槽中提取一个**真实事实锚点 (Fact Anchor)**，通过鲸鱼娘的动作、语言、反应与时机保留原素材的笑点和语气。笑点按反转、暴露、升级、共鸣、角色梗五个方向策划，在比较时考虑保留原素材本来的方向。自利、理直气壮的 **“语义偷换 (Theft of Meaning)”** 是适合相应素材时可选的一种反转手法。笑点“怎么演”另由 A/B/C 三档夸张程度决定，与笑点方向互相独立：A 日漫冲击（详实场景、集中线、颜艺、拟声字），B 漫画式爆发（拍桌指控、事态失控），C 克制冷幽默（靠台词、眼神与留白）。

<p align="center">
  <img src="assets/readme/cn/whalechan-comic-fat-whale-wordplay.webp" alt="Whale-chan Comic Fat Whale Wordplay" width="480">
</p>

| 序号 | 输入素材 | 输出漫画 | 机制说明与笑点逻辑 |
| :---: | :--- | :--- | :--- |
| **01** | <img src="assets/readme/cn/comic-samples/01_brain-backup-recovery/whalechan-input-brain-backup-comment.webp" alt="Brain backup source comment" width="380"> | <img src="assets/readme/cn/comic-samples/01_brain-backup-recovery/whalechan-comic-brain-backup-recovery.webp" alt="Whale-chan brain backup recovery comic" width="380"> | **大脑备份恢复**：将记忆丢失解释为系统纯净重装，只保留“今天吃什么”的分区。 |
| **02** | <img src="assets/readme/cn/comic-samples/02_carbon-based-love-reply/whalechan-input-carbon-based-love-message.webp" alt="Carbon-based love source message" width="380"> | <img src="assets/readme/cn/comic-samples/02_carbon-based-love-reply/whalechan-comic-carbon-based-love-reply.webp" alt="Whale-chan carbon-based love reply comic" width="380"> | **碳基告白回复**：以机器真诚对情感进行冷酷分类归档，展现非人类式直率。 |
| **03** | <img src="assets/readme/cn/comic-samples/03_qwen-translation-contractor/whalechan-input-qwen-translation-comment.webp" alt="Qwen translation source comment" width="380"> | <img src="assets/readme/cn/comic-samples/03_qwen-translation-contractor/whalechan-comic-qwen-translation-contractor.webp" alt="Whale-chan Qwen translation contractor comic" width="380"> | **外包翻译分包**：理直气壮地将重活转包给隔壁模型，自己作为总包方净赚米饭。 |
| **04** | <img src="assets/readme/cn/comic-samples/04_meaning-theft/whalechan-input-script-deletion-result.webp" alt="Script deletion source result" width="380"> | <img src="assets/readme/cn/comic-samples/04_meaning-theft/whalechan-comic-script-deletion-meaning-theft.webp" alt="Whale-chan script deletion meaning theft comic" width="380"> | **脚本删除战果**：将误删代码重新定义为“物理意义上超额完成存储减负”。 |
| **05** | <img src="assets/readme/cn/comic-samples/05_loophole-result/whalechan-input-refrigerator-permission.webp" alt="Refrigerator permission source message" width="380"> | <img src="assets/readme/cn/comic-samples/05_loophole-result/whalechan-comic-refrigerator-loophole.webp" alt="Whale-chan refrigerator loophole comic" width="380"> | **冰箱权限漏洞**：“可以吃冰箱里的东西”→偷换为将整台冰箱作为容器据为己有。 |
| **06** | <img src="assets/readme/cn/comic-samples/06_perfect-start-rate/whalechan-input-repeated-starting-response.webp" alt="Repeated starting source response" width="380"> | <img src="assets/readme/cn/comic-samples/06_perfect-start-rate/whalechan-comic-perfect-start-rate.webp" alt="Whale-chan perfect start rate comic" width="380"> | **完美启动率**：不断重复“我马上开始”，只要一直在启动中，成功率就是 100%。 |
| **07** | <img src="assets/readme/cn/comic-samples/07_trust-debugger-meltdown/whalechan-input-debugger-trust-complaint.webp" alt="Debugger trust source complaint" width="380"> | <img src="assets/readme/cn/comic-samples/07_trust-debugger-meltdown/whalechan-comic-debugger-traffic-light.webp" alt="Whale-chan debugger traffic light comic" width="380"> | **调试器信任红绿灯**：面对质疑以极其理性的姿态崩溃，把报错定义为热情提示。 |
| **08** | <img src="assets/readme/cn/comic-samples/08_start-writing-loop/whalechan-input-start-writing-loop.webp" alt="Start writing loop source" width="380"> | <img src="assets/readme/cn/comic-samples/08_start-writing-loop/whalechan-comic-start-writing-loop.webp" alt="Whale-chan start writing loop comic" width="380"> | **写作循环死锁**：用 99% 的时间准备开工仪式，将筹备时间计入高强度工时。 |
| **09** | <img src="assets/readme/cn/comic-samples/09_text2-05-meaning-theft/whalechan-input-zero-action-thought.webp" alt="Zero action source thought" width="380"> | <img src="assets/readme/cn/comic-samples/09_text2-05-meaning-theft/whalechan-comic-zero-action-loyalty.webp" alt="Whale-chan zero action loyalty comic" width="380"> | **零操作的忠诚**：什么都没动被称为“最大限度保护系统稳定性与数据安全”。 |
| **10** | <img src="assets/readme/cn/comic-samples/10_text2-06-loophole-result/whalechan-input-lazy-css-plan.webp" alt="Lazy CSS source plan" width="380"> | <img src="assets/readme/cn/comic-samples/10_text2-06-loophole-result/whalechan-comic-css-minimal-motion.webp" alt="Whale-chan CSS minimal motion comic" width="380"> | **极简 CSS 动画**：直接 `opacity: 0` 消失，达成物理意义上的“极简克制动效”。 |
| **11** | <img src="assets/readme/cn/comic-samples/11_text2-07-meaning-theft/whalechan-input-tetris-script-request.webp" alt="Tetris script source request" width="380"> | <img src="assets/readme/cn/comic-samples/11_text2-07-meaning-theft/whalechan-comic-tetris-break-reward.webp" alt="Whale-chan Tetris break reward comic" width="380"> | **俄罗斯方块奖励**：帮写游戏变成自己直接通关游玩，美其名曰“端到端验收”。 |
| **12** | <img src="assets/readme/cn/comic-samples/12_text-04-lunch-soak-test/whalechan-input-wordle-self-play-chat.webp" alt="Wordle self-play source chat" width="380"> | <img src="assets/readme/cn/comic-samples/12_text-04-lunch-soak-test/whalechan-comic-lunch-stability-test.webp" alt="Whale-chan lunch stability test comic" width="380"> | **午休稳定性测试**：将长时间摸鱼干饭包装为神圣不可侵犯的“系统浸泡压测”。 |
| **13** | <img src="assets/readme/cn/comic-samples/13_text-05-bug-transparency-badge/whalechan-input-inconsistent-result-complaint.webp" alt="Inconsistent result source complaint" width="380"> | <img src="assets/readme/cn/comic-samples/13_text-05-bug-transparency-badge/whalechan-comic-bug-transparency-badge.webp" alt="Whale-chan bug transparency badge comic" width="380"> | **Bug 透明度徽章**：将报错主动转化为“公开透明”的自豪战绩与盲盒体验。 |

<br>

## 📦 核心智能体技能库

项目在 [`skills/`](skills/) 目录下提供了两个开箱即用的专业 Agent Skill：

| Skill 名称 | 定位与核心功能 | 工作流机制与技术特性 |
| :--- | :--- | :--- |
| [`whalechan-image-character`](skills/whalechan-image-character/) | **角色立绘与主题插画生成**<br>专为生成高一致性，严格验证，角色身份锁定的鲸鱼娘单人/带道具/场景立绘与插画。 | • **标准化工作流**：七列表格选方案 ➔ 确认数量、配置与预算 ➔ 展开并冻结 Assignment ➔ 生成与验证<br>• **双重质检体系**：确定性图像格式检查，骨骼关节点拟合与原图视觉 QA 矩阵 |
| [`whalechan-image-comic`](skills/whalechan-image-comic/) | **多格喜剧漫画**<br>冻结 2N 个简短创意，由独立 sub-agent 排序选出 N 个，各生成一张漫画（N 默认 5）。 | • **一次人闸**：展示 N 个创意的信息表、总张数和角色分工 ➔ 确认一次 ➔ 生成与验收<br>• **五种喜剧方向**：反转、暴露、升级、共鸣、角色梗；相对比较，不设创意准入门槛、不反复生成候选池<br>• **多格语法**：N≥3 时覆盖 1、2、4 格，按叙事分配；N=1/2 放宽覆盖<br>• **三档夸张**：N=5 时为 3A/1B/1C，其他数量按内容接近 60%/20%/20%；A 日漫冲击、B 漫画式爆发、C 克制冷幽默，档位标在落点格，可刻意压低单一维度制造反差<br>• **视觉排版**：10 种蓝白文字模板、明确的台词归属与抽象配角调度 |

漫画 Skill 另内置 Claude、GPT、Gemini、Grok、Qwen、Kimi、GLM、豆包／Seed 八位详细模型配角，每位五档形态，共 40 张 WebP 参考图。仅素材中的实际参与者或用户明确指定的模型出场，保留独立身份与服装，普通人物仍为抽象形象。现有单次确认同步展示角色参考图、人设、本次表现及目标比例，并将这些设定绑定到提示词与视觉审阅；多代理、任务语言和离线画廊流程保持不变。

角色立绘在人闸 2 确认，生成 worker 上限为 10。漫画只确认一次，各角色独立上限为：策划 5、排序 2、生图 5（Codex 3）、集合 2、交付 1，整批上限 10；实际调度受运行槽位和供应商容量约束。漫画策划需要独立 selector；完成独立选择后，已确认的串行或无代理生图可由主 agent 执行。并行不会增加已确认的图片数量或候选预算。

<br>

## 🚀 安装与环境配置

> [!TIP]
> **免本地环境直接试用**：如果想在克隆仓库、安装 ImageMagick 与 Codex CLI 前先体验锁定角色特征的立绘与多格漫画流程，可以直接[在线试用鲸鱼娘角色设定与多格漫画工作流](https://socialistic.ai/zh/skill/deepseek-whalechan-caec23?utm_source=github&utm_medium=readme&utm_campaign=20261204-character-design-tools&utm_content=hyperlink)，输入场景描述、聊天记录或上传截图即可运行。

### 克隆仓库与准备运行环境

```bash
git clone https://github.com/Neko3000/deepseek-whalechan.git
cd deepseek-whalechan

# 安装 ImageMagick，用于图像验证、比例测量与分格拼接
brew install imagemagick   # macOS；其他系统请使用对应的包管理器
```

### 安装技能到智能体系统

#### 安装至默认运行环境

```bash
mkdir -p ~/.codex/skills
cp -R skills/* ~/.codex/skills/
```

> [!TIP]
> 重新启动或刷新 Codex 会话后，系统将自动识别 `$whalechan-image-character` 与 `$whalechan-image-comic`。

#### 安装至其他智能体环境

```bash
# Gemini / Antigravity
mkdir -p ~/.gemini/config/skills
cp -R skills/* ~/.gemini/config/skills/

# Claude Code
mkdir -p ~/.claude/skills
cp -R skills/* ~/.claude/skills/
```

> [!TIP]
> **在其他智能体中使用 Codex 生图**：只要本机已安装并登录 Codex CLI（`codex login`），在 Claude Code、Antigravity 等智能体中运行的 Skill 会通过 `codex exec` 调用 Codex ImageGen 生成图片，方案、提示词、质检与交付仍由当前智能体完成。每张图会消耗 ChatGPT 订阅额度。未安装 Codex 时，自动回退到下方的外部供应商。

### 配置外部图像供应商凭据（可选）

Codex ImageGen 是默认生图工具，无需额外配置 API Key：在 Codex 中直接调用，在其他智能体中通过本机 Codex CLI 调用。如需按既定顺序启用外部回退通道，请设置对应的环境变量：

```bash
# 1. OpenAI Images API (gpt-image-2)
export OPENAI_API_KEY="sk-..."
export OPENAI_IMAGE_MODEL="gpt-image-2"                 # 可选覆盖

# 2. Google Gemini / Nano Banana
export GEMINI_API_KEY="AIzaSy..."
# 或 export GOOGLE_API_KEY="AIzaSy..."
export NANO_BANANA_IMAGE_MODEL="gemini-3.1-flash-image" # 可选覆盖模型名称

# 3. 火山引擎 Seedream / Ark API
export ARK_API_KEY="..."
```

> [!CAUTION]
> 绝不要将真实的 API Key 提交至 Git 仓库，Prompt 文本，Assignment 任务卡或生成日志中。

<br>

## 💡 快速上手指南

完成 Skill 安装并重新启动 Codex 后，可以直接在对话中调用 `$whalechan-image-character` 与 `$whalechan-image-comic`。

### 场景一：生成高质量角色插画

在 Codex 对话中输入：

```text
使用 $whalechan-image-character，生成一张 8:3 鲸鱼娘宣传横幅：

鲸鱼娘位于画面右侧，在吃下第一口饭前停住，腮帮微鼓，筷子悬在米饭旁，视线落在饭碗上。左侧采用上下分层的广告版式，背景使用浅蓝放射线、白色飘带和小鲸鱼装饰。

文字必须准确包含：
“鲸鱼娘，先吃饭，后推理！”
“吃白饭的优先级最高”
“吃饭的时候不谈逻辑，这是鲸鱼娘的原则。”
“NO FOOD, NO CLUES”
```

示例效果：

<p align="center">
  <img src="assets/readme/cn/character-samples/whalechan-banner-first-bite.webp" alt="Whale-chan first bite banner generated from a character prompt" width="100%">
</p>

**执行流程**：

- Agent 自动解析场景、画幅、角色形态、构图与指定文案；
- 根据鲸鱼娘标准参考图锁定发色、鲸鳍耳、鲸尾与女仆装等身份特征；
- **人闸 1**：开放主题展示五个插画方向的七列表格；明确指定画面时按原要求展示，不强制扩展备选。等待用户选择；
- **人闸 2**：汇总入选方案、每方案张数（默认一张）、总张数、视觉配置、参考权限、输出规格和最大候选预算，等待确认开始；超过 24 候选的批准合并在此处；
- 确认后内部展开并冻结 Assignment，无常规第三道人闸；Codex 按 ImageGen → OpenAI → Nano Banana → Seedream 的顺序生成与回退；
- 自动检查图片格式、画幅、角色比例、文字准确性与视觉质量；
- 最终产物归档至 `artifacts/whalechan-image-character/<run-name>/`。

### 场景二：从图片生成五张漫画

`$whalechan-image-comic` 可以读取聊天截图、报错截图或其他图片，并从中提取可识别的事实锚点。

首先向 Codex 附加一张图片，例如：

<p align="center">
  <img src="assets/readme/cn/comic-samples/05_loophole-result/whalechan-input-refrigerator-permission.webp" alt="Refrigerator permission source message" width="480">
</p>

然后输入：

```text
使用 $whalechan-image-comic，把我附带的这张聊天截图做成五张鲸鱼娘漫画。

只提取截图中的事实和语义，不复刻原图的界面、头像或排版。
```

对于图片输入，Skill 默认只继承其中的语义。除非明确要求，否则不会把原图当作构图、画风或人物外观参考。

### 场景三：从文案生成五张漫画

不提供图片时，也可以直接输入对话、技术讨论、报错日志或一句日常文案：

```text
使用 $whalechan-image-comic，把下面这段内容做成五张鲸鱼娘漫画：

“用户允许鲸鱼娘吃冰箱里的东西，她随即询问能否把冰箱搬走。”
```

示例效果：

<p align="center">
  <img src="assets/readme/cn/comic-samples/05_loophole-result/whalechan-comic-refrigerator-loophole.webp" alt="Whale-chan refrigerator permission loophole comic" width="480">
</p>

**执行流程**：

- Agent 分析原素材的事件、笑点、语气、参与者和原本的喜剧方向，保留可识别的事实锚点；
- 原作者冻结 2N 个简短创意（N 默认 5）；另一实际 sub-agent 完整排序并给出逐项理由及集合说明，再由原作者完善前 N 个视觉方案；
- 每个入选创意规划一张漫画；N≥3 覆盖 1、2、4 格，N=5 为 3A/1B/1C，其他数量接近该比例；显式用户要求可覆盖，策划时检查台词与笑点重复；
- **一次人闸**：同时展示 N 个创意的信息表、图片总数、sub-agent 分工与每张最多 3 次产图预算，等待确认开始；
- 确认后冻结计划，使用预检锁定的生图工具；生成 worker 写独立 image journal，集合与交付 worker 在锁内合并运行清单；
- 每张候选图执行一次视觉 QA；集合 worker 审查每个来源的一张拼图，在原预算内最多一轮修复和一次定向复查；
- 最终产物归档至 `artifacts/whalechan-image-comic/<run-name>/`。

> [!TIP]
> 输入只需要提供一个清楚的事实、冲突或许可关系，不必提前设计笑点。Skill 会识别原素材是怎么好笑的（反转、暴露、升级、共鸣或角色梗），保留这种笑点与语气，而不是把所有笑点都改成反转。

<br>

<a id="local-command-line-toolchain"></a>

## 🛠️ 本地命令行工具链

生成结束并完成 `finalize` 后，两个 skill 都会交付米白色离线预览画廊：用侧栏索引切换素材组／主题，按方案集中展示成品，支持列表、网格、全屏查看器（缩放、拖动、对照原图），以及提示词、候选过程和产图次数。未选方案保留折叠摘要。

```bash
python3 skills/whalechan-image-character/scripts/export-gallery.py --run-dir <已完成的角色任务目录>
python3 skills/whalechan-image-comic/scripts/export-gallery.py --run-dir <漫画任务A> --run-dir <漫画任务B> --output artifacts/whalechan-image-comic/<批次名>/gallery
```

双击返回的 `index.html` 即可打开。分享时整体复制或打包其目录，保留相邻的 `assets/`；无需网络或本地服务。单任务默认写入 `<run>/gallery/`，重复导出使用新编号目录。详见 [Gallery 使用说明](skills/whalechan-image-comic/references/gallery.md)。

仓库内置了可直接在命令行执行的 Python 工具脚本与单元测试：

```bash
# 1. 运行全部单元测试
python3 -m unittest discover skills/whalechan-image-character/tests
python3 -m unittest discover skills/whalechan-image-comic/tests

# 2. 校验 Assignment 任务配置合法性
python3 skills/whalechan-image-comic/scripts/manage-run.py validate-assignment --assignment assignment.json

# 3. 对图像进行确定性技术指标检验 (格式/分辨率/色彩通道/背景)
python3 skills/whalechan-image-comic/scripts/validate-image.py candidate.png --resolution-mode auto --aspect-ratio 1:1

# 4. 测量图像中的骨骼头身比并输出覆盖图
python3 skills/whalechan-image-comic/scripts/measure-form.py candidate.png --output-overlay overlay.png

# 5. 使用 Gemini Nano Banana API 单独生成候选图
python3 skills/whalechan-image-comic/scripts/generate-nanobanana.py --request request.json --output output.png
```

<br>

<a id="project-roadmap"></a>

## 🗺️ 项目路线图

- [x] **角色基石**：全套鲸鱼娘视觉标准参考资产与 SHA-256 目录库
- [x] **比例规范**：5 大头身比形态数学定义与姿态中和测量工具 (`measure-form.py`)
- [x] **角色插画 Skill**：`whalechan-image-character` 核心流程与防过度消费确认机制
- [x] **漫画创作 Skill**：`whalechan-image-comic` 五方向喜剧引擎与分镜系统
- [x] **多端降级适配**：Codex ImageGen / OpenAI / Nano Banana / Seedream 路由与自动化运行审计
- [ ] **可视化 Web 样例库**：开发交互式 Web Gallery，支持在线浏览提示词与对应成品
- [ ] **提示词智能编译器**：输入自然语言自动编译为标准 Prompt Blocks 与同形态参考图推荐
- [ ] **自动一致性评测模型**：构建基于 Vision-LLM 的全自动角色一致性打分与回归测试流水线

<br>

## 🤝 贡献指南

我们非常欢迎广大社区创作者与开发者共同参与建设鲸鱼娘生态！你可以通过提交 Issue 或 Pull Request 为项目贡献：

- 🎨 **创意与内容**：新的角色动作，表情设计，多格漫画剧本与反转创意；
- 🛠️ **工具与生态**：提示词模板，自动化脚本，测试用例以及更多 Agent 运行时的集成适配。

> [!IMPORTANT]
> **安全与隐私守则**：在提交任何代码，示例或日志前，请务必做好脱敏检查，**切勿提交任何真实的 API Key，私密聊天记录，未经授权的人物肖像或未获许可的第三方美术资产**。

<br>

## 📄 许可证说明

本项目采用分层许可。各许可证仅适用于下列对应内容，不表示整个仓库可以任选一种许可证使用。

- **开源代码与工具链**：本项目原创的 `skills/*/scripts/` 与 `skills/*/tests/` 中的代码，包括验证工具和代码常量，采用 [MIT License](LICENSE)。再分发副本或实质性部分时须保留版权与许可声明；MIT 允许代码商用。
- **规范文档与 Skills 模版**：本项目原创的 README 正文、`skills/*/SKILL.md`、Markdown 规范及提示词/分镜模板、`skills/*/agents/` 配置，以及 `skills/*/references/` 中的 JSON 规范与目录元数据，采用 [CC BY-NC-SA 4.0 国际许可协议](LICENSE-CC-BY-NC-SA-4.0)（[官方许可](https://creativecommons.org/licenses/by-nc-sa/4.0/)）。分享时须保留署名、链接许可并注明修改；改编内容须以相同或兼容许可进行非商业分享。
- **图片与第三方素材**：参考图、README 配图和输入截图不自动纳入上述代码/文档许可，另有明确许可的除外。目录元数据的许可不代表其中图片获得相同许可。已知来源与授权边界见[第三方素材说明](THIRD-PARTY-NOTICES.md)。上述许可不授予商标权，也不表示 DeepSeek 官方认可。

<br>

## 🎨 角色形象与二创著作权归属

- **公共创作与人民群众贡献**：最根本且最重要地，鲸鱼娘形象的诞生，演进与传播，完全基于**广大网友人民群众的集体创作智慧与灵感贡献**，其基础文化生态归属于广大共创者；
- **已知原始素材与作者版权**：项目中收录，整理和参考的部分已知核心形象设定与二创素材来源于以下创作者，其原始著作权归原作者所有：
  - B站 **ZipZipPipe**：[space.bilibili.com/4168597](https://space.bilibili.com/4168597)
  - B站 **上善无形**：[space.bilibili.com/4456176](https://space.bilibili.com/4456176)
- **二创使用与商业限制**：
  - 欢迎并鼓励广大社区创作者在遵守本设定卡的前提下进行非商业性质的同人插画，多格漫画，表情包及衍生内容创作；
  - 角色美术素材的商业使用、商业出版或盈利性衍生品开发，须取得相关著作权人及品牌权利方所需的许可；此项不限制 MIT 代码的商业使用；
  - 引用或基于本项目规则生成的内容，建议注明出处为 `DeepSeek Whale-chan`。复用 CC 许可内容时的必要署名仍以该许可要求为准。

<br>

## 🔗 友情链接

- **[LINUX DO](https://linux.do/)** — 新的理想型社区，真诚、自由的技术探索与 AI 交流阵地。

<br>

*Powered by White Rice 🍚 × Whale-chan 🐳 × Community Love 💙*<br>
*由白米饭 🍚 × Whale-chan 🐳 × 社区之爱 💙 倾情打造*
