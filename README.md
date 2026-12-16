<p align="center"><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="#setup">Setup</a></p>

![OneHumanLab — the only human in the lab holds a PI mug while four robots wait for the go-ahead.](assets/one-human-lab.png)

<h1 align="center">From PhD to PI, in one skill.</h1>

<p align="center"><b>1 PI · 4 AI labmates · 3 decisions · 6 steps</b></p>

**OneHumanLab** gives you an AI research team for machine learning experiments. **You brainstorm with Gemini. GPT checks the math, challenges the design and writes the code.** No more copying context between chat windows.

## Why OneHumanLab?

![Three takes on the same idea. Gemini says “This is groundbreaking!” GPT finds 17 caveats. Together they come back with a test.](assets/lab-meeting.png)

After five minutes with Gemini, I’d be rehearsing my best paper acceptance speech. Halfway through GPT’s reply, I’d be wondering if I’d graduate.

I liked how Gemini could turn a rambling conversation into a sharp research question. Sometimes it liked my idea a little too much. GPT could spot the missing assumption in a proof, but I’d have to dig through a page of caveats to find the one that mattered.

**So I put them in the same lab.**

You talk to Gemini in Antigravity. It shares the original plots, code and research notes with three GPT specialists through Codex CLI. They review the reasoning, design the controls and implement the experiment.

Gemini checks their work and reports back in plain language. Which objections could change the conclusion? What’s worth testing next? You also get GPT’s original review so you can see where they disagree.

> **Gemini keeps the ideas flowing. GPT keeps the research grounded. You make the calls.**

## Your first lab meeting

After [setup](#setup), try this prompt in the Antigravity App. You can run the meeting without a GPU.

> /one-human-lab I predict tomorrow’s electricity demand at 6 p.m. today. My backtest got better when I added tomorrow’s temperature. What could explain the gain? Start with a review only. Don’t edit project files or launch training.

Here’s the kind of answer you want back from Gemini.

> **PI, I’d keep the idea, but hold off on the claim.** GPT flagged a possible leak. A forecast issued at noon and a reading taken tomorrow can share the same timestamp in your table. Only one was available at 6 p.m. today. Let’s check which one the model saw before spending GPU time.

If you asked for a review only, the meeting ends here. Here’s what could happen if you decide to go ahead.

## From hypothesis to GPU

### Could the model see the future?

![Steps 1–3. The reviewer checks what was known by 6 p.m. The planner compares forecasts against a baseline. The engineer tests that late updates stay out.](assets/forecast-review.png)

**Your first call · Choose the question.** The [reviewer](codex-profiles/reviewer.config.toml) checks when each forecast was issued and which hour it describes. You ask, “Does the forecast we actually had at 6 p.m. help predict tomorrow’s demand?”

**Your second call · Approve the comparison.** The [planner](codex-profiles/planner.config.toml) keeps the model and data split fixed. One run gets no weather data. The other gets only forecasts available by 6 p.m. Use tomorrow’s observed temperatures only for a separate diagnostic. Once you approve the plan, the team freezes it in `PROTOCOL.md`.

The [engineer](codex-profiles/coder.config.toml) writes a test. Set the temperature in every forecast issued after 6 p.m. to 999°C. If even one input for the 6 p.m. prediction changes, the test fails.

### Who gets to press the button?

![Steps 4–6. The tech lead reruns the checks, the PI authorizes training, then asks “Did we win?” The job has only just started.](assets/forecast-launch.png)

Gemini checks the timestamp logic independently, reruns the tests on CUDA and measures peak memory and time per step. If a late forecast slips through, Gemini sends the failing example back to the engineer.

**Your third call · Authorize the run.** You review the checks and the compute estimate. Once you give the go-ahead, the tech lead checks for a free GPU, repeats preflight on the remote host and launches the job.

> **“Did we win?”**<br>
> “We just started! I’ve verified the process and the GPU. We’re still waiting for the first validation result.”

<details>
<summary>See all six steps, approval points and permissions</summary>

The reviewer and planner have read-only profiles. The engineer can write to the workspace. Antigravity handles independent checks and remote operations.

| Step | What happens | Your decision |
| --- | --- | --- |
| 1 · Review | The reviewer explores alternatives, then checks the shortlist for leakage, unfair baselines and unsupported claims. | **① Choose the hypothesis.** |
| 2 · Design | The planner proposes controls, hyperparameters, evaluation criteria and a compute estimate. | **② Approve the protocol** before the team freezes it. |
| 3 · Implement | The engineer reads the original review and frozen protocol, writes the experiment and tests, and runs CPU checks. | |
| 4 · Verify | Antigravity audits the code independently, runs the tests on CUDA and measures loss, peak memory and seconds per step over 10–20 steps. | |
| 5 · Launch | After approval, Antigravity checks GPU availability, repeats preflight on the remote host and starts a resumable job. | **③ Authorize this run.** Revisit the decision for a rerun or a major change. |
| 6 · Report | Antigravity checks the live PID, physical GPU, PCI bus ID, memory use and first validation loss. The launch report marks unavailable metrics as pending. | |

The approvals are instructions for the agents. Your host and CLI permissions govern what the tools can actually do. Keep credentials and sensitive data out of prompts and review what you share with each model.

</details>

## Setup

Start with the [Antigravity App](https://antigravity.google/docs/skills/) and a signed-in [Codex CLI](https://developers.openai.com/codex/cli/). This kit uses PowerShell for local commands. Run `codex --version` and check that `codex exec --help` describes `--profile` loading `<name>.config.toml`.

To use the pairing shown here, select Gemini in Antigravity and configure a GPT model you have access to in Codex. The skills leave model selection to you.

1. **Install both skills.** Copy the [`one-human-lab`](skills/one-human-lab/SKILL.md) and [`codex-worker`](skills/codex-worker/SKILL.md) folders from `skills/` into `.agents/skills/` in your **research project**. To enable them across projects, use `~/.gemini/config/skills/` instead.
2. **Install the three [Codex profiles](https://developers.openai.com/codex/config-advanced/).** Copy the files inside [`codex-profiles/`](codex-profiles/) directly into `$CODEX_HOME` (default `~/.codex/`). They inherit your configured model. Check that it supports `medium` and `high` reasoning effort, or adjust the files to match.
3. **Open your research project** in Antigravity and start a new chat. Paste the example above or type `/one-human-lab` followed by your own question. In English, the team calls you **PI**. In Chinese, you’re **老板**.

<details>
<summary>PowerShell shortcut for a global install</summary>

Run this from the OneHumanLab repository root. It skips existing files. If you see a warning, compare the files before using the role, especially its `sandbox_mode`.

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

For idea review and protocol design, you can stop here. The GPU stages assume a local PyTorch/CUDA environment and a remote Linux host you can access over SSH/SCP. Specify your SSH alias, remote directory and compute budget before deployment.

### What lands in your research project

```text
study/<task_id>/
├── PROTOCOL.md          # Approved design and acceptance criteria
└── README.md            # Run notes and verified launch details
experiments/<task_id>/
├── preflight_test.py    # Checks derived from this protocol
└── …                    # Experiment code
```

These are the default paths in the [research workflow](skills/one-human-lab/SKILL.md). Adapt them to your repository before the first implementation. The [worker guide](skills/codex-worker/SKILL.md) covers delegation, image inputs and resuming a specific Codex session.
