# Day 02

Date: 10-12-2026

## Topics Covered
- Module :- Claude Code In Action
- Exercise 2 :- Question & Answer

## Tasks Completed
- Question Answer 
- Module

## Learning Outcome
- Steering Claude Code = plan first, then correct course as it works.

## Plan mode
Claude researches and writes a plan without editing files. Read it carefully and ask for changes before it starts. Fixing a plan is much faster than cleaning up a bad run.

## Compact
Summarizes the chat to free up space. Always add instructions (/compact keep X, drop Y) so the summary keeps what matters.

## Rewind
Went down the wrong path? Double-tap Esc on an empty prompt to go back to a checkpoint. Options:

- Restore code and conversation: roll back both

- Restore conversation: chat only

- Restore code: files only

- Summarize from here: compress everything after the checkpoint

- Summarize up to here: compress everything before it

## Autonomous modes

- /goal <done condition>: Claude keeps working until a checker confirms it's done. The condition must be visible in the output, like "all tests pass." Cancel with /goal clear.
- Loop: runs a prompt on an interval, good for polling CI or deploys. Press Esc to stop a self-paced loop. A fixed-interval loop runs until you cancel it or 7 days pass.

## Worktrees
The steering metaphor so far assumes one steering wheel in one car. But when you're running multiple agents on the same codebase, you don't want two steering wheels in one car. That's unsafe. Two Claude sessions fighting over the same files leads to conflicts.

That's where worktrees come in. Instead of sessions stepping on each other, each one gets its own independent file tree. Start a session in a new worktree by giving the worktree a name:

Running several Claude sessions on one codebase causes file conflicts. claude --worktree feature-auth gives each session its own file copy. A .worktreeinclude file lists git-ignored files (like .env) to copy into each one.

## CLAUDE.md 
Writing a good CLAUDE.md = keep it lean, specific, and only for soft rules.

1. Is CLAUDE.md the right tool?

- Guidance and conventions go in CLAUDE.md. Claude follows them most of the time.

- Hard rules (like "never push to main") go in a PreToolUse hook, which can actually block the action. CLAUDE.md is just a request.

2. Four locations (all load together and stack)

CLAUDE.md isn't just one file sitting in your project. There are four places it can live, and Claude loads all of them together at launch. Nothing gets dropped, and they stack.

- Managed policy: org-wide, set by your platform team. It's skipped if CLAUDE.md loading is off (e.g. --bare), so enforce hard org rules with a deny rule or hook in managed settings.

- User: ~/.claude/CLAUDE.md, your preferences across all projects.

- Project: CLAUDE.md in the repo, shared with the team.

- Local: CLAUDE.local.md, just you, just this repo. Add it to .gitignore.

3. Imports

Split a long file with @path/to/file.md. This keeps things organized, but everything still loads at launch, so it doesn't save context.

4. Phrasing rules so they stick

- Be specific and checkable. Not "follow best practices," but "put new API routes in src/api/handlers, one per file."

- Name the replacement. When you tell Claude not to do something, say what to do instead. Otherwise you've left the door open. Not "don't use default exports," but "use named exports, not default exports."

- Write plainly. Shouting ("IMPORTANT", "YOU MUST") mostly makes Claude over-apply the rule. If a rule can't bend, use a hook. If it's getting lost, shorten the file.

## Verification Skill 
Build a verification skill first, so Claude's work gets checked automatically.

- What is skill ?
A skill is a folder of instructions that teaches Claude how to do a specific task, so you don't have to explain it every time.

## The problem
Checking Claude's work depends on you remembering to ask. Skip it once and bad code slips through.

## The fix
When Claude finishes a refactor, the skill's description matches and it fires on its own. It:

- Runs the test suite
- Reads the diff
- Checks that no test was weakened just to pass
- Reports pass or fail, with evidence

That third check matters. Green tests aren't enough, because a test can be quietly loosened so it always passes. "Done" means the gates were actually run and the results stated.

## A skill folder can hold more than SKILL.md

- reference.md: detailed material that Claude reads only when needed.
- Scripts (like check.sh): Claude runs them instead of loading them into context.

Keep SKILL.md lean and put the heavy material in side files.

## Which tool owns which rule

- CLAUDE.md: conventions that always apply (naming, file locations).
- Skill: procedures and reference tied to a type of task.
- Hook: rules Claude must not skip, since it's code that runs, not an instruction.

## Permission modes = how much Claude can do before asking you.

- The six modes

1. Manual: reads run freely, everything else asks first.
2. Accept edits: reads, file edits, and common file-system commands run without asking. Good when you review the code afterward.
3. Plan: researches and proposes changes without editing anything.
4. Auto: Claude runs on its own, with a separate classifier model reviewing most actions before they run.
5. Don't ask: anything that would prompt is auto-denied. Made for unattended runs.
6. Bypass permissions: skips prompts, apart from a few actions no mode approves on its own. It's the same as the dangerously-skip-permissions flag, so use it only inside an isolated container or VM.

## Switching modes

- Press Shift+Tab to cycle through manual, accept edits, plan, and auto.
- The status bar shows your current mode.
- Per the notes you pasted, an interactive session starts in auto.
- Permission rules in your settings still allow or block specific tools, even in manual.

## How auto mode works
The classifier checks intent. It blocks things like:

- Production deploys and migrations
- Force pushing, or piping downloaded code into a shell
- Sending sensitive data to external endpoints
- Irreversibly deleting files that existed before the session

It allows everyday work like local edits, installing dependencies from your lock file, read-only requests, and pushing to branches of your repo. The exception is a branch named as a deploy target, like production, which the classifier judges on its own terms.

## - What it can't do
It checks intent, not correctness. Broken code isn't dangerous, so it passes through. Pair auto mode with a stop hook that runs your tests:

- Auto watches what Claude is trying to do.
- The stop hook confirms the code works afterward.

## Don't ask (unattended runs)
Use it for CI pipelines, scheduled jobs, and overnight batches, so the run doesn't hang waiting for approval nobody is there to give. It isn't in the Shift+Tab cycle, so start it with:

claude --permission-mode dontAsk

## hooks 
- A hook is an automatic checkpoint that runs your script at a set moment, every time.

Think of a security guard at a door. Before anyone walks in (a tool runs), the guard checks them. If something's wrong, they stop it.

- Three parts:

1. Event: when it runs (e.g. right before a tool call).
2. Matcher: which tools it applies to (e.g. Bash and Monitor, the ones that run shell commands).
3. Command: what it does (e.g. a script that looks for secrets).

## What happens:

- Claude is about to run a shell command.
- The hook fires and sends your script the details.
- Your script checks the command and answers with an exit code (for example, 2 means block).
- Claude Code acts on that answer.

## Why it matters: CLAUDE.md only asks Claude to follow a rule. A hook is code, so it runs every time.

1. Pick the event (it decides what a hook can do) : 
Only a hook that runs before an action can stop it. The common ones:

- PreToolUse: before a tool call. Stop or change it.
- PostToolUse: after a tool call. Format or lint.
- Stop: when Claude tries to finish. Keep it working until a check passes.
- SessionStart: when a session starts. Set up the environment or add context.

2. Block with an exit code

- Exit 2: blocks the action.
- Exit 1: does not block. Claude still runs it.
- 0: success.

What exit 2 does depends on the event. On PreToolUse the call doesn't run. On Stop, Claude keeps working. On PostToolUse nothing stops, because the tool already ran.

Gotcha: for a Stop hook that runs tests, use JSON instead of exit 2. Print {"decision": "block", "reason": "..."} and exit 0, with nothing else on standard output. Otherwise Claude may be allowed to stop even when tests fail.

3. Finer control with JSON (PreToolUse) : 
Print JSON and exit 0. The permissionDecision field can be:

- allow: let it through
- deny: stop it, with a reason Claude can read
- ask: hand the decision to you

You can also rewrite a call with updatedInput. It replaces the whole input, so include the fields you aren't changing.

4. Example: the secrets guardrail

A script checks each command for sk_live_... keys and swaps them for REDACTED. It uses ask, so you approve each rewrite.

- Test it: ask Claude to run echo sk_live_test123 and check that the prompt shows REDACTED.
- A broken hook usually doesn't block. If the path is wrong or jq is missing, the key stays in the command.
- Windows outside WSL: the script can't start, and the matcher skips PowerShell.

5. Restore context after compacting

Use SessionStart with the compact matcher. Its printed text goes into Claude's context (PostCompact's doesn't). Example: git status --short to list uncommitted changes.

## Scheduled tasks and headless 
- Four ways to automate Claude Code, from easiest to most control. Start with the first and move down only when you need to.

1. Cloud scheduled tasks (the default)

A saved bundle of prompt + repo + connectors that runs on Anthropic's cloud. You don't need a server or a machine left on overnight.

- Triggers: a cron schedule (e.g. 9am daily), an HTTP POST to its API endpoint, or a GitHub event (e.g. a new PR).
- Good for: morning dependency audits, PR triage, daily Sentry scans.
- Create it: on the web at claude.ai/code/routines, or in the terminal with /schedule daily dependency audit at 9am.

Limits: 
- It's a research preview, so things may change.
- It runs at most hourly.
- Runs start from a fresh clone of your default branch and push to a claude/ branch. Use GitHub branch protection to control where it can push.

2. Headless mode (-p)

Runs Claude Code as a one-shot command with no UI, so it pipes like any shell tool. Use it when the job needs your environment or your own scripts.

- git diff | claude -p "summarize the changes in this diff"
- Structured output: add --output-format json and --json-schema to get clean data, then pull it out with jq '.structured_output'.
- Multi-step jobs: save the JSON, then continue later with --resume <session_id>, e.g. plan first, carry out second.

3. --bare (consistent CI runs)

Skips auto-loading of hooks, skills, plugins, MCP servers, and CLAUDE.md, so runs depend less on each machine's setup. It starts faster, but it doesn't use your subscription login, so set ANTHROPIC_API_KEY.

4. Agent SDK

A TypeScript or Python library that embeds Claude Code inside your own app. It has the same engine as the CLI. You call query with a prompt and options (allowed tools, system prompt, permission mode) and handle the messages it streams back.

## Code Review vs GitHub Action

## Code Review

- Needs a Team or Enterprise plan. An Owner of your Claude organization sets it up once.
- Runs on Anthropic's infrastructure, so there's nothing to host.
- Setup: turn it on in the org's Code Review settings, install the Claude GitHub app, pick repos, and confirm if a dialog appears.
- Timing: every push (default, costs most), once on PR open, or only on @claude review.
- Review agents check the diff against your whole codebase. Each issue is an inline comment with severity, explanation, and suggested fix.
- It only comments. It doesn't approve, block, or push fixes. Your GitHub branch rules decide what merges.
- Locally, /code-review checks your diff before you push, and --fix applies the findings.

## GitHub Action (anthropics/claude-code-action@v1)

- Needs a repo admin and a way to sign in, such as an API key.
- Setup: run /install-github-app. It installs the app and saves your API key as a repo secret.
- No prompt: waits for @claude in PR or issue comments.
- With a prompt: runs as soon as the event fires, including on a schedule.
- If setup already added a claude.yml, merge that one. Don't add a second.

## Limit what a run can do (via claude_args)

- --max-turns: caps the loop. Going over the cap fails the run, so leave room.
- --allowedTools: tools allowed without asking. Start read-only.
- --permission-mode dontAsk: denies everything else. Use it once your tool list is complete, because the default is auto mode, where a safety review can let unlisted tools through.
