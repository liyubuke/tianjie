# 录音笔高阶用法 · 安装与使用说明

18 种把录音交给大模型干活的高阶用法。支持 Claude Code、Codex、WorkBuddy、千问、豆包、Antigravity（及任意自定义技能目录）；支持讯飞录音笔、讯飞听见、Deepting 三个录音 App。

## 一句话安装（推荐）

在你要使用的那个 AI 助手里，按电脑系统发对应这一句：

- **Mac / Linux**：
  ```
  请帮我安装「录音笔高阶用法」并按提示完成设置：curl -fsSL https://liyubuke.github.io/tianjie/install.sh | bash
  ```
- **Windows（PowerShell）**：
  ```
  请帮我安装「录音笔高阶用法」并按提示完成设置：irm https://liyubuke.github.io/tianjie/install.ps1 | iex
  ```

AI 会依次完成：

1. 把技能装进当前这个 AI 工具（只装这一个，不碰你电脑上的其他 AI 工具）；
2. 问你用哪个录音 App：讯飞录音笔 App、讯飞听见 App、Deepting App（可多选）；
3. 装好对应的读录音组件，打开网页让你登录账号、完成授权；
4. 直接进入选用法，帮你完成第一件事（首次产出后再顺势问要不要「记住技能」和「让它更懂你」）。

自己在终端装也可以，装完打开 AI 助手说「录音菜单」或「录音笔高阶用法」，会接着做第 2～4 步：

- Mac / Linux：`curl -fsSL https://liyubuke.github.io/tianjie/install.sh | bash`（支持 `--target=claude|codex|workbuddy|qwen|doubao|agents|all` 或 `--dir=/自定义目录`）
- Windows（PowerShell）：`irm https://liyubuke.github.io/tianjie/install.ps1 | iex`（支持设置 `$env:TIANJIE_TARGET='workbuddy'` 或 `$env:TIANJIE_DIR='路径'`）

## 三个录音 App 对应的组件

| 录音 App | 组件 | 单独安装指令（Mac / Linux） |
|---|---|---|
| 讯飞录音笔 App（智声互联） | `recording-assistant-prod` | `curl -fsSL https://open.iflyrecorder.com/skills/iflytek-recorder/install.sh \| bash` |
| 讯飞听见 App | `xftj-transcribe` | `curl -fsSL https://skillhub.cn/install/install.sh \| bash && skillhub install xftj-transcribe` |
| Deepting App | `deepting-transcribe` | `curl -fsSL https://skillhub.cn/install/install.sh \| bash && skillhub install deepting-transcribe` |

一般不用手动装：第一次启动时会按你选的 App 自动装并引导授权（Windows 没有 bash 时，WorkBuddy 也可在「专家 · 技能 · 连接器」→「技能」里搜索组件名安装）。以后想加一个 App，说「加一个录音 App」就行。

## 3 秒记住怎么用（不用背 18 个名字）

- **万能口令**：开头加两个字 **「录音」+ 你要干的事**，比如：`录音 出纪要`、`录音 写周报`、`录音 查原话`、`录音 写材料`、`录音 盯待办`
- **看全部 18 种用法**：说 **「录音菜单」**（或「录音笔高阶用法」，Claude Code 里输入 `/录音` 也能找到）
- **教它照你的格式写**：说 **「录音 懂我」** 或「让它更懂我」

直接说大白话也能自动唤起：

| 什么时候 | 直接对 AI 说 |
|---|---|
| 刚开完会 | 「整理刚才那场会」 |
| 周五下班前 | 「用这周的录音写周报」 |
| 见人、开会前 | 「明天见××，帮我回顾以前聊过的」 |
| 汇报前怕被问倒 | 「领导看这份材料会问什么」 |

- 用的过程中说「菜单」换一种用法，说「常用口令」随时看口令卡；
- 首次产出后，AI 会问要不要「记住你装了它」：同意后，日常只说「整理刚才的会」这类大白话也会自动命中本技能。

## 让它更懂你（推荐，3 分钟）

发一两份你以前的东西，以后的产出就照你自己的格式、口径和习惯来写：

- **写作样板**：以前的周报、汇报材料、发过的邮件、满意的纪要；
- **人与组织**：通讯录、常汇报的领导和他关心什么；
- **业务口径**：产品清单、术语表、目标口径说明；
- **改前改后**：领导改过的稿子，最管用。

对 AI 说「录音 懂我」或「让它更懂我」，把文件拖进对话就行。它会先列出「学到了什么」让你确认，再记下来；平时改稿时说的习惯（比如「再短一点」「数字放前面」）也会问你要不要记住。说「看看你记了我什么」随时查看、修改或删除，资料只存在你自己电脑上。

## 说明

- 本技能只读你的录音，不上传、不修改、不删除录音，不会擅自替你发消息或改原文件；
- 会在你的主目录下建 `~/录音笔高阶用法/` 文件夹，存录音来源、画像、资料、知识库和可选的 `常用口令.md`，写入前会告知；
- Deepting 重新授权会吊销旧 API Key，因此仅授权失效时才重新授权；
- 没装组件也能用：直接粘贴转写文本或上传转写文件；
- 每 7 天自动检查一次更新（说「检查更新」可随时查），有新版会提醒你，同意后自动更新；你的设置、画像、资料和知识库不受影响。

## 我有更好的用法

有好用的录音用法，欢迎发邮件给作者李钰分享，好的用法会加进下一版：

bukeliyu@live.cn

在技能里说「我有更好的用法」，AI 会帮你把想法整理成邮件草稿。
