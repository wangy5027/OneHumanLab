<p align="center"><a href="README.md">English</a> · <strong>简体中文</strong> · <a href="#安装">安装</a></p>

![OneHumanLab 一人课题组。扎着丸子头的女研究员端着 PI 咖啡杯，四位机器人同事等她按下开跑按钮。](assets/zh-CN/one-human-lab.png)

<h1 align="center">全组就我一个人类，还是老板</h1>

<p align="center"><b>1 位 PI · 4 位 AI 同事 · 3 次拍板 · 6 个步骤</b></p>

**OneHumanLab（一人课题组）** 是一套做机器学习实验的科研协作 Skill。**你只跟 Gemini 开组会，GPT 在幕后挑刺、验算、写代码。** 不用再把实验背景和聊天记录从一个窗口搬到另一个窗口。

## 为什么要做 OneHumanLab？

![同一个想法，Gemini 热烈庆祝，GPT 列出 17 条顾虑。进了同一个课题组，它俩一起把想法拿去做了实验。](assets/zh-CN/lab-meeting.png)

跟 Gemini 聊了五分钟，我连顶会最佳论文的获奖感言都想好了。把同一个想法发给 GPT，回复读到一半，我开始担心自己能不能毕业。

我很喜欢和 Gemini 发散。哪怕我说得东一句西一句，它也能把思路理清楚，帮我找到一个值得研究的问题。可它有时太顺着我了。GPT 倒是能一眼看出推导里漏了哪个假设，只是我常常得读完一整页“严格来说”，才能找到真正要紧的那一句。

**于是，我把它俩拉进了同一个课题组。**

你在 Antigravity 里跟 Gemini 聊。它把原始曲线、代码和研究笔记交给 Codex CLI 里的三个 GPT 角色，分头审推导、设计对照、写实验代码。

Gemini 再独立核验，用大白话讲清楚哪些问题会动摇结论，下一步值得试什么。你也会拿到 GPT 的审稿原文。两边意见不一致时，你能直接看到分歧在哪儿。

> **让 Gemini 保持想象力，让 GPT 保持清醒，让你保留决策权。**

## 第一次开组会

[装好后](#安装)，在 Antigravity App 里试试这句话。聊到这一步，用不上 GPU。

> /one-human-lab 我每天傍晚六点预测第二天的用电量。加上明天的气温以后，回测效果变好了。你觉得提升可能来自哪里？先帮我审一下这个想法，别改项目文件，也别启动训练。

一份有用的组会汇报，大概长这样。

> **老板，这个方向值得试，结论先别急着下。** GPT 提醒我，这里可能有数据泄漏。中午发布的明日天气预报和明天才测出来的实际气温，在表里可能对应同一个时间戳。可到了今天傍晚六点，你手里只有前者。咱们先查清楚模型用的是哪一个，再决定要不要上卡。

如果你只想审一下想法，组会就开到这里。假设你决定继续，接下来的实验可以这样做。

## 从想法到上卡

### 模型是不是偷看了明天？

![第 1–3 步。审稿人核对六点时能拿到哪些数据，规划师设计有无预报的对照，工程师把晚到的预报拦在输入之外。](assets/zh-CN/forecast-review.png)

**第一次拍板 · 定方向。** [审稿人](codex-profiles/reviewer.config.toml)核对预报的发布时间和它对应的时段。你把研究问题定为“只用今天傍晚六点前能拿到的预报，还能把明天的用电量预测得更准吗？”

**第二次拍板 · 定方案。** [规划师](codex-profiles/planner.config.toml)把模型和数据划分固定下来，一组不用天气，另一组只用截至六点已拿到的预报。明天的实测气温单独跑一组，只用来排查问题。你点头后，团队把方案写进 `PROTOCOL.md`，后续就按这份协议执行。

[工程师](codex-profiles/coder.config.toml)写了个测试，故意把六点之后发布的预报全改成离谱的数值，比如把明天的气温改成 999°C。六点那次预测的输入，哪怕只变了一个数，测试也得报错。

### 谁来按下开跑按钮？

![第 4–6 步。技术负责人独立复测，老板批准训练，刚按下按钮就抱着奖杯问“赢了吗？”](assets/zh-CN/forecast-launch.png)

Gemini 独立核对时间戳的处理逻辑，在本地 CUDA 环境复测，再量一下峰值显存和每步耗时。要是晚到的预报混了进来，就把出错的样例交回工程师修。

**第三次拍板 · 批准开跑。** 你看过预检结果和算力预算，确认这次训练可以启动。技术负责人再去找空闲的 GPU，在远程机器上重新跑一遍预检，通过后启动任务。

> **“赢了吗？”**<br>
> “老板，刚开跑！进程和显卡都核对过了，第一轮验证还没出结果呢。”

<details>
<summary>展开查看六步流程、三次确认和各角色权限</summary>

审稿人和规划师只有只读权限，工程师可以在工作区写代码。Antigravity 负责独立核验和远程操作。

| 步骤 | 课题组做什么 | 什么时候由你拍板 |
| --- | --- | --- |
| 1 · 选题与审查 | 审稿人先广泛找方向，再对候选假设逐个挑刺，检查数据泄漏、基线公平性和结论边界。 | **① 选定研究假设。** |
| 2 · 设计实验 | 规划师列出对照组、超参数、评估标准和算力预算。 | **② 确认方案。** 通过后才冻结实验协议。 |
| 3 · 实现与自检 | 工程师直接读审稿原文和冻结的协议，在独立目录写代码、补测试、跑 CPU 自检。 | |
| 4 · 独立核验 | 技术负责人对照协议审代码，用本地 CUDA 跑测试，再用真实数据短跑 10–20 步，查 loss、峰值显存和每步耗时。 | |
| 5 · 远程开跑 | 获批后检查远程 GPU 占用，在目标机器再跑一次预检，启动支持断点续训的任务。 | **③ 批准本次训练。** 重跑或大改方向时重新确认。 |
| 6 · 汇报进度 | 核对进程 PID、物理卡号、PCI 总线 ID、显存占用和首次验证 loss，写入启动回执。还没出的指标标为“待验证”。 | |

这三次确认写在给 AI 的工作指令里。工具实际能做什么，仍取决于宿主环境和 CLI 权限。给各角色传材料前，请检查文件内容，避免把密钥和敏感数据带进提示词。

</details>

## 安装

先准备好 [Antigravity App](https://antigravity.google/docs/skills/) 和已登录的 [Codex CLI](https://developers.openai.com/codex/cli/)。本套件的本地命令使用 PowerShell。运行 `codex --version`，再用 `codex exec --help` 确认 `--profile` 支持加载 `<name>.config.toml`。

想复现上面的搭配，在 Antigravity 里选用 Gemini，在 Codex 里配置你有权限使用的 GPT 模型即可。Skill 本身没有写死模型。

1. **装两个 Skill。** 将 `skills/` 下的 [`one-human-lab`](skills/one-human-lab/SKILL.md) 和 [`codex-worker`](skills/codex-worker/SKILL.md) 两个文件夹复制到**你的科研项目**根目录下的 `.agents/skills/`。如果希望所有项目都能用，放到 `~/.gemini/config/skills/` 即可。
2. **装三份 [Codex 角色配置](https://developers.openai.com/codex/config-advanced/)。** 把 [`codex-profiles/`](codex-profiles/) 里的三个文件直接复制到 `$CODEX_HOME`，默认是 `~/.codex/`。各角色沿用你已配置的模型。检查模型是否支持 `medium` 和 `high` 两档推理强度，按需调整配置。
3. **在 Antigravity 里打开科研项目**，新开对话，粘贴上面的组会示例，或输入 `/one-human-lab` 加上自己的问题。中文对话里，听到第一声“**老板**”就知道课题组上班了。英文里会称呼你为 **PI**。

<details>
<summary>用 PowerShell 快速全局安装</summary>

在 OneHumanLab 仓库根目录运行以下命令。脚本会跳过已有的同名文件。如果看到警告，请比较新旧配置，尤其要核对各角色的 `sandbox_mode`。

```powershell
$skills = Join-Path $HOME '.gemini/config/skills'
$profiles = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }

function Copy-LabFile([string]$source, [string]$target) {
    if (Test-Path -LiteralPath $target) {
        Write-Warning "Already exists, compare manually: $target"
        return
    }
    $null = New-Item -ItemType Directory -Force -Path (Split-Path -Parent $target)
    Copy-Item -LiteralPath $source -Destination $target -ErrorAction Stop
}

foreach ($name in 'one-human-lab', 'codex-worker') {
    Copy-LabFile "./skills/$name/SKILL.md" (Join-Path $skills "$name/SKILL.md")
}
foreach ($role in 'reviewer', 'planner', 'coder') {
    Copy-LabFile "./codex-profiles/$role.config.toml" (Join-Path $profiles "$role.config.toml")
}
```

</details>

讨论选题、设计实验，准备到这里就够了。要走完 GPU 环节，还需要本地 PyTorch/CUDA 环境，以及能通过 SSH/SCP 访问的远程 Linux 服务器。部署前告诉技术负责人用哪台机器、哪个远程目录，以及这次能用多少算力。

### 科研项目里会多出哪些文件？

```text
study/<task_id>/
├── PROTOCOL.md          # 你批准的实验方案和验收标准
└── README.md            # 实验记录和核验过的启动信息
experiments/<task_id>/
├── preflight_test.py    # 按这次实验协议编写的预检
└── …                    # 实验代码
```

以上是[主 Skill](skills/one-human-lab/SKILL.md) 约定的默认目录，首次写代码前可以改成项目已有的目录结构。要了解如何给 Codex 分工、传原始曲线图或继续某个会话，可以看[配套 Skill](skills/codex-worker/SKILL.md)。
