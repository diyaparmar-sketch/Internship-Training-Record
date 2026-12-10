# Day 01

Date: 09-12-2026

## Topics Covered
- Watch videos[Getting Started & The Peter Yang beginner tutorial]
- Claude Code Overview
- The best Practices article

## Tasks Completed
- Videos Completed
- Overview of Claude code
- The Best Practices article

## Learning Outcome
## Overview
- What is Claude Code?

Claude Code is an AI coding assistant made by Anthropic. It works directly inside your terminal (Command Prompt, PowerShell, Git Bash, Mac Terminal, etc.) and helps developers write, understand, edit, and manage code using natural language

- What Can Claude Code Do?

1. Explain Code  
2. Write Code
3. Fix Errors
4. Edit Existing Files
5. Understand Large Projects
## Best Practices article
# Claude Code: Quick Notes 📝

## 🎯 Main Idea
Claude Code works well by default. Add setup **only** for things Claude can't see in your code.

---

## 1️⃣ Two Types of Instructions
- **Claude decides** → prompt, `CLAUDE.md`, skills
- **Always enforced** → hooks, deny rules, managed settings

👉 Rule can't bend? Make it a **hook**, not a CLAUDE.md line.

---

## 2️⃣ Tell Claude What It Can't See
**Test before writing anything down:**
- Can Claude find it in the code? → Skip it

**Worth sharing:**
- Team decisions
- Deploy steps
- Needed env variables

**Good prompt habits:**
- Be specific (name the file, the symptom, what "fixed" means)
- Use `@file`, paste screenshots, pipe logs
- Say **"be ambitious"** for fuller results
- Unsure? Ask Claude to **interview you** → writes `SPEC.md`

---

## 3️⃣ Keep CLAUDE.md Short (under ~200 lines)
**Include:**
- Test / lint / typecheck commands
- Misleading code areas
- Decisions not in the repo
- Things you corrected twice

**Tools:** `/init` (create), `/doctor` (trim)

**Other places:**
- `.claude/rules/` → folder-specific rules
- **Skills** → team procedures
- **MCP / CLI** → connect GitHub, Notion, etc.

---

## 4️⃣ Give Claude a Pass/Fail Check
Without a check, **you** become the tester.

**Levels (light → strong):**
1. Ask in prompt: "run tests until they pass"
2. `/goal`
3. **Stop hook** (blocks finishing until check passes)
4. `/code-review` (fresh reviewer)

✅ Always ask for **evidence** (command + output)
✅ Add **"skip style"** to reviews

---

## 5️⃣ Enforce "Never / Always" Rules
| Tool | Example |
|---|---|
| Hook | Run Prettier after every edit |
| Deny rule | Never read `.env` |
| Sandbox | Limit files and network |
| Managed settings | Org-wide rules |

⚠️ Auto mode can be wrong → put "never" rules in deny rules or hooks.
⚠️ Keep enforced rules **few**.

---

## 6️⃣ Steer the Session
| Command | Use |
|---|---|
| `Esc` | Stop immediately |
| `/rewind` | Undo code and/or chat |
| `/clear` | Restart after 2 failed fixes |
| `/btw` | Side question |
| `/rename` + `--resume` | Continue later |

---

## 7️⃣ Running Unattended
**Ask 5 questions first:**
1. What does "done" look like?
2. Can it self-check?
3. What can it touch?
4. What stops it? (`--max-turns`, `--max-budget-usd`)
5. Who approves the result?

**Tools:**
- `claude -p` → scripts / CI
- `/loop` → repeat on interval
- `/schedule` → cloud tasks
- `claude -w` → separate worktrees
- `/batch` → big changes in parallel
