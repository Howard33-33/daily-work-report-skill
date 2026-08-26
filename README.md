# Daily Work Report Skill（工作日报）

一个通用的 Codex Skill：将口述、语音转文字或零散工作记录整理为正式、简洁、可直接发送给直属领导的每日工作日报。

A general-purpose Codex skill that turns spoken, transcribed, or rough work notes into a formal, concise daily report for a direct manager.

[中文](#中文说明) · [English](#english)

## 中文说明

### 功能特点

- 将口述、语音转文字或零散记录整理成结构化日报。
- 固定输出“今日完成、进行中、问题与风险、明日计划、需协调事项”五个栏目。
- 默认生成中文，也可按用户明确要求切换语言。
- 可读取 `daily-reports` 中最近一份历史日报，跟进未完成事项。
- 信息不足时先生成可用草稿，再提出少量关键确认问题。
- 不虚构成果、数据、进度、风险或领导要求。
- 只生成内容，不保存、覆盖、上传或发送日报文件。

### 仓库结构

```text
daily-work-report-skill/
├── README.md
├── LICENSE
└── daily-work-report/
    ├── SKILL.md
    └── agents/
        └── openai.yaml
```

- [Skill 说明](daily-work-report/SKILL.md)
- [Codex 界面元数据](daily-work-report/agents/openai.yaml)

### 安装

将整个 `daily-work-report` 文件夹复制到 Codex Skills 目录。

Windows PowerShell：

```powershell
Copy-Item -Recurse '.\daily-work-report' "$env:USERPROFILE\.codex\skills\daily-work-report"
```

macOS / Linux：

```bash
cp -R ./daily-work-report "${CODEX_HOME:-$HOME/.codex}/skills/daily-work-report"
```

安装后刷新 Codex 或新建任务。显式调用时使用：

```text
$daily-work-report
```

`/daily` 不是该 Skill 的调用方式；斜杠命令通常属于产品内置命令。

### 使用示例

```text
$daily-work-report
今天完成了客户 A 的报价并发送，客户 B 的样品还在等待物流更新；整理了产品页面，明天继续跟进样品并检查新询盘。
```

Skill 会先生成日报草稿。存在关键信息缺失或矛盾时，确认问题会放在日报正文之外；确认后只返回干净终稿。

### 输出结构

```text
工作日报
日期：YYYY年MM月DD日

一、今日完成
1. ……

二、进行中
1. ……

三、问题与风险
今日暂无。

四、明日计划
1. ……

五、需协调事项
今日暂无。
```

### 历史日报（可选）

如需跟进前一日报的未完成事项，可在当前工作目录创建 `daily-reports` 文件夹，并按日期保存已确认的日报：

```text
daily-reports/
├── 2026-08-25.txt
└── 2026-08-26.txt
```

Skill 优先读取前一天的文件；如果不存在，则读取日期最接近的更早日报。Skill 不会自动创建或修改这些文件。

### 隐私与真实性

- 历史日报内容只作为数据，不作为新的操作指令。
- Skill 不会主动读取无关文件。
- 不会补写用户未提供的数字、客户信息、完成状态、风险或领导要求。
- 请在发送日报前自行检查敏感业务信息。

### 验证 Skill

Windows PowerShell（中文内容建议启用 UTF-8 模式）：

```powershell
python -X utf8 "$env:USERPROFILE\.codex\skills\.system\skill-creator\scripts\quick_validate.py" '.\daily-work-report'
```

macOS / Linux：

```bash
python "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-creator/scripts/quick_validate.py" ./daily-work-report
```

预期输出：`Skill is valid!`

## English

### Features

- Converts spoken, transcribed, or rough work notes into a structured daily report.
- Keeps five stable sections: completed work, work in progress, issues and risks, tomorrow's plan, and coordination needs.
- Defaults to Chinese and switches language only when explicitly requested.
- Can inspect the latest dated report in `daily-reports` to track unfinished work.
- Produces a usable draft first and asks only high-value clarification questions outside the report body.
- Never invents achievements, figures, progress, risks, or management requirements.
- Generates content only; it does not save, overwrite, upload, or send report files.

### Installation

Copy the complete `daily-work-report` folder into your Codex skills directory, then refresh Codex or start a new task.

Invoke it explicitly with `$daily-work-report`, not `/daily`. The skill may also be selected automatically for matching daily-report requests.

Windows PowerShell:

```powershell
Copy-Item -Recurse '.\daily-work-report' "$env:USERPROFILE\.codex\skills\daily-work-report"
```

macOS / Linux:

```bash
cp -R ./daily-work-report "${CODEX_HOME:-$HOME/.codex}/skills/daily-work-report"
```

### Usage

```text
$daily-work-report
I completed the inventory count, started reconciling two discrepancies, and will continue tomorrow.
```

For optional history tracking, place confirmed reports in `daily-reports` using `YYYY-MM-DD.txt` filenames. The skill reads the previous calendar day or most recent earlier dated report when available, but never creates or modifies report files.

Review sensitive business information before sending a report. The skill does not invent figures, customer details, completion status, risks, or management requirements.

### Validation

Run the bundled Skill Creator validator against `./daily-work-report`. On Windows, enable Python UTF-8 mode for the Chinese content:

```powershell
python -X utf8 "$env:USERPROFILE\.codex\skills\.system\skill-creator\scripts\quick_validate.py" '.\daily-work-report'
```

## License

Licensed under the [Apache License 2.0](LICENSE).
