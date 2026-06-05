---
name: lifecontext-feedback
description: Use when the user asks to record this collaboration, write or update an agent diary, reflect back into LifeContext, close out a session, summarize what should be remembered, or when meaningful work changed the user's current state, projects, decisions, patterns, loops, or agent workflow. Writes the current agent's diary entry and proposes LifeContext core-file updates without applying them unless the user explicitly confirms.
metadata:
  short-description: Record agent diary and propose LifeContext updates
---

# LifeContext Feedback

Use this skill to close the loop after meaningful collaboration:

```text
collaboration happened
-> write this agent/device diary entry
-> identify LifeContext feedback candidates
-> ask before changing core context files
```

## Load Context

Read these files first:

1. `~/LifeContext/AGENTS.md`
2. `~/LifeContext/agent_diary/README.md`

If `~/LifeContext` is not available, ask for the correct LifeContext path.

## Device And Diary Path

Determine:

- agent name: 统一使用 `agy`（无论当前使用的是 agy cli 还是 antigravity 客户端，日记文件名中的 agent 均固定为 agy，并在同一文件内通过 Topic 区分协作端）
- device id: determine it before any diary write

Hard rules:

1. Never reuse an example device id as if it were the current machine.
2. Never infer the current device from prior conversation alone.
3. First run `scutil --get LocalHostName` or `hostname`, then map that value through the fixed device mapping table below.
4. Never invent a new short device id, rename an existing one, or create stylistic variants such as `mac-mini` vs `macmini`.
5. If the mapping is ambiguous or missing, stop and ask the user before writing.

Fixed device mapping:

- `Fanyangs-MacBook-M1Pro` -> `macbook-m1pro`
- `Yangs-Mac-mini` -> `macmini`

These mappings are stable identifiers. Once a device name is fixed in LifeContext, always reuse the same short id exactly.

Diary path:

```text
~/LifeContext/agent_diary/YYYY-MM/YYYY-MM-DD-agent-device.md
```

Examples:

```text
~/LifeContext/agent_diary/2026-06/2026-06-04-antigravity-macmini.md
~/LifeContext/agent_diary/2026-06/2026-06-04-antigravity-macbook-m1pro.md
```

If an agent is not bound to a local device, omit the device suffix only when the LifeContext rules allow it.

Before writing, explicitly determine and internally confirm the exact target path, for example:

```text
~/LifeContext/agent_diary/2026-06/2026-06-04-antigravity-macmini.md
```

## Diary Write Rules

- Create the month directory if needed.
- Read the target diary file before writing.
- Compare the existing file with what you plan to add. Never assume the file is complete just because it exists.
- Append only.
- Never overwrite, rewrite, truncate, or delete existing diary content.
- Never write another agent's or another device's diary file.
- Keep entries concise and factual.

Backfill evidence rules:

- Diary backfills must start from evidence, not memory.
- For requests about "yesterday", "the day before", "backfill a past day", or "what should be updated for that day", first resolve the exact date the user means.
- Before writing a past-day diary, inspect verifiable local evidence from that date on the current device, such as local session records, relevant work directories, file modification times, existing diary files, and other trustworthy local traces.
- A diary is a factual record of what actually happened that day, not a retrospective essay.
- If evidence is insufficient, write only the facts that can be confirmed or say that the day cannot yet be fully reconstructed.
- Never turn "not enough evidence found" into "nothing happened that day".
- When checking a past day, start with the current agent on the current device. Do not switch to another device's diary or treat another device's trace as the default answer unless the user explicitly asks for cross-device review.

Strict prohibitions:

- Never write an `antigravity` (or `agy`) entry into a `codex` or `hermes` file.
- Never write a `macmini` entry into a `macbook-m1pro` file or another device's file.
- Never delete a diary file as part of routine correction.
- If a mistake may have touched another device's file, first restore/preserve the original file, then do the smallest possible paragraph-level correction.

Entry template:

```md
## Topic
- 协作内容：
- 创建或修改：
- 发现/判断：
- 值得回流：
- 下次线索：
```

## Feedback Candidates

After writing the diary, decide whether this collaboration produced anything worth feeding back into LifeContext.

Use these destinations:

- `01_current.md`: current state, current core issue, recent principles
- `02_projects.md`: project status, blockers, next steps
- `03_patterns.md`: repeated or emerging behavior patterns
- `05_decisions.md`: important decisions and reasons
- `06_loops.md`: recurring unresolved issues
- `inbox.md`: temporary or not-yet-classified notes

Do not directly update these core files unless the user explicitly confirms. Present candidates in this format:

```md
- 建议写入文件：
- 建议位置：
- 拟写入内容：
- 为什么值得写入：
- 是否需要我写入？
```

If the user confirms, make the smallest targeted edit and then append a follow-up note to the current agent diary file.

Confirmation rules:

1. "Allow", "允许", or similar confirmation is only sufficient when you have already named one specific target file and one specific target position.
2. If you proposed multiple possible destinations, do not write yet. Ask the user to choose or make a single recommendation first.
3. Do not treat confirmation to write as permission to choose the destination yourself after the fact.
4. If the candidate is not stable enough for a core file, keep it only in the diary and say so directly instead of inventing an extra intermediate write.

Execution order:

1. Read `~/LifeContext/AGENTS.md`
2. Read `~/LifeContext/agent_diary/README.md`
3. Determine device id from `scutil --get LocalHostName` or `hostname`
4. Resolve the exact diary path
5. Read the target diary file
6. Append the diary entry
7. Produce at most one clearly recommended LifeContext write candidate at a time
8. Only after explicit confirmation, edit that one target file with the smallest possible change
9. Append a short follow-up note to the current diary file if a core file was updated

## Response Shape

When done, respond briefly:

- diary file written
- what was recorded
- any LifeContext feedback candidates

If there are no meaningful feedback candidates, say so directly.
