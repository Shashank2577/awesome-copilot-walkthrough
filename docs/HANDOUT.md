# GitHub Copilot · Attendee Handout (Deep Edition)

> Self-paced reference. Read once after the workshop. Bookmark for the first month.

---

## 1. What GitHub Copilot is — and isn't

**Is:** GitHub's family of AI coding companions. Inline completions, chat (Ask / Edit / Agent), a CLI agent, a cloud-hosted coding agent, PR review, security autofix, and a spec-driven workflow toolkit. All billed through GitHub. All tied to your GitHub account.

**Is not:** a single CLI (that's Claude Code or Codex). Not an IDE replacement (that's Cursor). Not a chatbot (that's ChatGPT or claude.ai). Not autocomplete-only — that's how it started in 2021; it's grown far past that.

**The category framing for 2026:** Copilot is the most-deployed AI coding tool in the world (~$2B ARR). It's not necessarily the best at any single thing — Claude Code may have deeper agent loops, Cursor may have a slicker IDE, Codex may be faster — but Copilot ships in *every editor*, ties to *every GitHub repo*, and is the path of least resistance inside enterprises that already use GitHub.

**Three moves to remember:** Suggest → Chat → Agent.

**One mental model:** *one brain, ten doors.* Same model, same instructions, same MCP — different surfaces (VS Code, Visual Studio, JetBrains, Xcode, Vim, Eclipse, CLI, github.com, mobile, cloud agent). Learn the primitives once, use them across all ten doors.

---

## 2. Install and first run

```bash
# Editor extension (VS Code shown — others are similar)
code --install-extension GitHub.copilot
code --install-extension GitHub.copilot-chat

# CLI extension for gh (one-shot prompts)
gh extension install github/gh-copilot

# Standalone agent CLI (full agent in your terminal)
npm i -g @github/copilot
copilot login
copilot --version
```

You'll be prompted for GitHub account login (browser OAuth). Free tier covers completions and basic chat; Pro ($10/mo) unlocks Agent mode and all premium models. Start the 30-day Pro trial if you want to follow Agent demos.

**Required:** A GitHub account. VS Code 1.96+, Visual Studio 2022+, IntelliJ 2024.1+, or Xcode 16+ for the IDE. Node 20+ for the CLI.

**Test it:**
```
> @workspace what does this repo do? read .github/copilot-instructions.md if it exists, otherwise summarize from the top-level files.
```

If you got a coherent answer, you're set.

---

## 3. The 6 chat moves you'll actually use

Out of dozens of slash commands, six earn their slot in your muscle memory.

| Command / Move | When to reach for it | Example |
| -------------- | -------------------- | ------- |
| `/explain` | Understand unfamiliar code | Highlight selection, `/explain` |
| `/tests` | Generate unit tests | Open file, `/tests` |
| `/fix` | Fix a compile error or failing test | `/fix #problem` |
| `/doc` | Add docstrings | Highlight, `/doc` |
| `@workspace ...` | Repo-wide question | `@workspace where is rate limiting?` |
| `#changes` | Diff-aware action | `commit message for #changes` |

Beyond the six: `/optimize`, `/simplify`, `/review`, `/clear`, `/save`, `/new`, `/newNotebook`, `/terminal`, `/help`, `/feedback`. CLI-specific: `/model`, `/cwd`, `/add-dir`, `/mcp`, `/session save`, `/session load`. Spec Kit: `/specify`, `/plan`, `/tasks`, `/speckit.implement`, `/speckit.analyze`, `/speckit.constitution`. And **anything in `.github/prompts/foo.prompt.md` becomes `/foo`**.

---

## 4. Models — pick the right one

Copilot is model-agnostic. The picker (status bar in VS Code, `/model` in CLI) shows everything available on your plan.

| Model | House | Multiplier | Use for |
| ----- | ----- | ---------- | ------- |
| GPT-5.4 | OpenAI | 1× | Default daily driver |
| GPT-5.4 mini | OpenAI | **0× (unmetered)** | High-volume completions, batch edits |
| GPT-5.3-Codex | OpenAI | 1× | Multi-file edits, refactors |
| GPT-5 mini | OpenAI | 0.33× | Cheap reasoning, planning |
| Claude Sonnet 4.6 | Anthropic | 1× | Best agent all-rounder |
| Claude Sonnet 4.5 / 4 | Anthropic | 1× | Reliable agent, slightly cheaper |
| Claude Opus 4.7 | Anthropic | 7.5× (promo) | Top reasoning, complex refactors |
| Claude Opus 4.6 | Anthropic | 10× | Architecture, security review |
| Claude Haiku 4.5 | Anthropic | 0.33× | Edits, classification |
| Gemini 3.1 Pro | Google | 1× | Multimodal, huge context |
| Gemini 3 Flash | Google | 0.33× | Quick image+text |

> **Decision rule:** Default GPT-5.4 (or Sonnet 4.6). Drop to GPT-5.4 mini (unmetered) for volume. Escalate to Opus 4.7 only when you hit a wall. Don't sit on Opus all day.

**Premium-request math:** Each plan has a budget (Pro = 300/mo, Pro+ = 1500/mo, Business = 300/user/mo). Each model has a multiplier. Each turn (chat send, Agent tool call, etc.) costs `1 × multiplier`. GPT-5.4 mini is unmetered — burns 0 from your budget.

---

## 5. The three chat modes — increasing blast radius

```
Ask      →   Edit       →    Agent
read-only    surgical diff    autonomous loop
explore      single-file      multi-file + tools
```

| Mode | Edits files? | Runs commands? | Use for |
| ---- | ------------ | -------------- | ------- |
| **Ask** | No | No | Exploration, "where is...?", explain |
| **Edit** | Yes (you approve diff) | No | Targeted refactors, single-file changes |
| **Agent** | Yes | Yes | Features, migrations, fixing test suites |

**The rule:** Ask first in unfamiliar code. Edit when the change is surgical. Agent only when scope is clear and you have a stop signal (passing test, clean diff, etc.).

A bad day with Copilot: dropped straight into Agent for a fuzzy task → garbage edits across files.
A good day: Ask to learn the codebase → Edit for the surgical fix → Agent for the clean follow-up implementation.

---

## 6. The agent loop — the API of Copilot

```
01 Read     ← scans files, opens terminal, gathers context
02 Plan     ← writes a short plan (sometimes visible)
03 Edit     ← multi-file diffs (you can approve/reject)
04 Run      ← calls tools (tests, MCP, terminal, git)
05 Observe  ← reads tool output (including failures)
06 Iterate  ← fixes, asks, or stops
```

**Every layer you'll customize maps to a step.** Custom instructions = better Read. Prompt files = better Plan. Custom agents = scoped Edit/Run. MCP = more tools available in Run.

---

## 7. Setup ritual for a new repo (do this once, ~30 minutes)

### Step 1 — `.github/copilot-instructions.md` at repo root

Keep it under 50 lines. Cover:

- **Stack:** language, framework, package manager, test runner.
- **Style:** lint rules, naming, file layout.
- **Do/don't:** crisp rules ('never use raw SQL', 'always validate with zod').
- **Pointers:** link to deeper docs (don't paste them).

Bad: 300 lines of architecture diagrams in markdown. Good: 40 lines of "this is the dev loop, here's the test command, here are the gotchas." A template lives in `COMMANDS_CHEATSHEET.md` section 13.

### Step 2 — One prompt file in `.github/prompts/`

Pick a task you do at least twice a month. Examples that pay off:

- `/new-endpoint` — scaffold handler + test + OpenAPI entry, repo-conventional.
- `/release-notes` — turn `git log` into a CHANGELOG section in your team's format.
- `/triage` — given an issue body, classify and propose labels.

Frontmatter:
```markdown
---
mode: agent           # ask | edit | agent
description: One-line description
---
```

### Step 3 — Install one MCP server

Pick **one** of: GitHub MCP (free, built-in, no config), Playwright MCP (browser), Sentry MCP (errors), Postgres MCP (read-only DB), Notion MCP (docs), Linear MCP (issues), Figma MCP (design). Config goes in `.vscode/mcp.json` (VS Code) or `.copilot/mcp.json` (CLI). Don't install five.

### Step 4 — One custom agent in `.github/agents/`

Pick the persona your team needs most: `sre.agent.md`, `security.agent.md`, `pm.agent.md`, `frontend.agent.md`, `dotnet.agent.md`. Switch into it at the start of relevant threads.

### Step 5 — Commit `.github/` to the repo

```bash
git add .github/copilot-instructions.md .github/prompts/ .github/agents/ .vscode/mcp.json
git commit -m "copilot: shared agent setup for the team"
```

New engineers `git pull` and immediately have your team's Copilot setup.

---

## 8. The hierarchy: instructions / prompts / agents / skills

| Layer | Trigger | Lives in | Example |
| ----- | ------- | -------- | ------- |
| **Custom instructions** | *Auto* on every prompt | `.github/copilot-instructions.md`, `.github/instructions/*.instructions.md` | Repo conventions |
| **Prompt files** | *Manual* via `/<name>` | `.github/prompts/*.prompt.md` | Reusable tasks |
| **Custom agents** | *Manual* via persona switch | `.github/agents/*.agent.md` | SRE, security, PM personas |
| **Skills** | *Auto* when situation matches description | `.github/skills/<name>/SKILL.md` | Habits Copilot picks up |

The mental model: **instructions** are the air the agent breathes. **Prompt files** are recipes you call. **Custom agents** are roles you switch into. **Skills** are reflexes that fire automatically.

---

## 9. Participants and variables

**Participants** = `@`. Choose the *expert*.

- `@workspace` — the open repo (RAG)
- `@vscode` — editor commands, settings
- `@terminal` — shell context, last command, last error
- `@github` — issues, PRs, Actions, releases
- `@azure` / `@docker` / `@perplexity` / `@sentry` / `@stripe` / `@mongodb` — extensions

**Variables** = `#`. Attach the *context*.

- `#file:path/to/foo.ts` — specific file
- `#selection` — highlighted code
- `#editor` — active editor tab
- `#changes` — uncommitted/staged diff
- `#codebase` — whole repo
- `#terminalLastCommand` / `#terminalSelection` — terminal context
- `#problem` — Problems panel entry
- `#fetch:<url>` — fetch a URL as context
- `#image` — clipboard screenshot
- `#symbol:funcName` — specific symbol

Combine: `@workspace #file:src/auth.ts #file:src/middleware/auth.ts unify the two auth helpers under a shared interface`.

---

## 10. MCP — when each one matters

| MCP | Why | How to install |
| --- | --- | -------------- |
| **GitHub MCP** | Built-in. Issues, PRs, code search. | No install — already there |
| **Playwright MCP** | Browser automation, E2E debugging | `npm i -g @playwright/mcp` then add to `mcp.json` |
| **Sentry MCP** | Recent errors tied to current code | Auth via Sentry; add to `mcp.json` |
| **Notion MCP** | Spec/roadmap reads | Notion-hosted remote; URL in `mcp.json` |
| **Linear MCP** | Issues/standups | Linear-hosted remote |
| **Figma MCP** | Design-to-code | Figma-hosted remote |
| **Postgres MCP** | Safe read-only DB queries | `npm i` then `mcp.json` with `DATABASE_URL` |
| **Perplexity MCP** | Web-grounded answers with sources | Community; add to `mcp.json` |

**Security:** MCPs run with your credentials. Treat them like SSH keys. Audit before installing. Pin versions in production. On Business+, admins set org-level allow-lists.

**Writing your own:** MCP spec is small (JSON-RPC over stdio or HTTP). Half a day for a working internal-API server. Worth it for any system queried 10+ times a week.

---

## 11. The CLI surface — `gh copilot` vs `copilot`

Two different CLIs. Both useful. Don't confuse them.

| CLI | Command | What it is |
| --- | ------- | ---------- |
| **gh-copilot extension** | `gh copilot suggest "..."` / `gh copilot explain "..."` | One-shot. Get a shell command from a description, or explain a command. |
| **Standalone Copilot CLI** | `copilot` | Full agent REPL. Slash commands. MCP. Sessions. Cross-repo via `/add-dir`. |

```bash
# Install both
gh extension install github/gh-copilot
npm i -g @github/copilot

# Use them
gh copilot suggest "find files larger than 1GB"
gh copilot explain "tar -czf foo.tgz ./bar"
copilot
> /cwd
> /add-dir ../sister-repo
> /mcp
```

The standalone CLI is the headless agent. Pipe-friendly:
```bash
git diff | copilot -p 'review this diff and rate severity 1-10 with reasoning'
```

---

## 12. The cloud agent — Copilot.com

Three ways to invoke:

1. **Tag `@copilot` on a GitHub issue.** Draft PR within minutes.
2. **github.com/copilot/agents** — type a task, pick a repo, fire.
3. **From IDE chat** — "hand this off to the cloud agent."

What it runs in: a GitHub-managed Linux VM, your dotfiles + optional `.devcontainer` or `.copilot/setup.sh`, your `.github/copilot-instructions.md`, your `mcp.json` (read-only by default), your `.github/prompts/`, your `.github/agents/`. Same primitives as the IDE.

Output: a draft PR on its own branch, with a plan in the description, commits per task, and test runs in the PR checks.

**Cost:** runs are *expensive* in premium requests. Set caps. Monitor usage.

**Best for:** crisp issues with acceptance criteria + a failing test as a stop signal. Garbage in → garbage PR.

---

## 13. Code review and Autofix

**Copilot Code Review** — turn on per-repo or per-org. Every PR auto-reviewed. Comments inline, suggestions, full-project context (March 2026+ agentic), hand fixes to `@copilot` for one-click commit. Configurable rubric in `.github/copilot-review.yml`.

**Copilot Autofix** — included with GitHub Advanced Security's Code Scanning. CodeQL finds an alert; Copilot proposes a patch; you click "commit fix." ~90% of public-code coverage by language. Multi-language: JS/TS, Python, Java/Kotlin, C#, C++, Go, Ruby, Swift.

Honest take: review is good at obvious bugs, style, missing tests. Less good at architecture or perf. Autofix is good at the long tail of low-severity alerts that nobody had time to triage. Both still need human review on the diff.

---

## 14. Spec Kit (senior workflow)

```bash
npm i -g @github/spec-kit
speckit init
```

Then in any agent surface (Copilot Chat, Copilot CLI, even Claude Code or Codex CLI — Spec Kit is agent-agnostic):

```
/specify     →  WHAT & WHY (writes spec.md)
/plan        →  HOW (writes plan.md)
/tasks       →  BREAKDOWN (writes tasks.md)
/speckit.implement   →  BUILD (commits per task)
/speckit.analyze     →  AUDIT (re-reads, surfaces drift)
/speckit.constitution →  GUARDRAILS (project-wide principles)
```

Junior: "build me a feature."
Senior: `/specify` → `/plan` → `/tasks` → implement task 1 → review → task 2.

3x cleaner diffs. 1/4 the rework.

The mini-spec template:

```
> /specify
WHAT: A /healthz endpoint that returns 200 OK with {status, version, uptime}.
WHY: ops needs to wire it into the k8s readiness probe.
ACCEPTANCE:
- Returns 200 in <50ms.
- JSON body has all three fields.
- Test covers the response shape.
```

Then `/plan`. Then `/tasks`. Then implement.

---

## 15. The first month (in order)

**Week 1 — install and write `.github/copilot-instructions.md`.**
Install Copilot. Write a 30-line instructions file in one repo. Use Copilot for at least one real task per day. Try Ask, Edit, and Agent modes once each.

**Week 2 — first prompt file.**
Drop a `.github/prompts/foo.prompt.md` for a task you do twice a week. Commit. Watch a teammate pick it up via `/foo`.

**Week 3 — first MCP.**
Install one MCP — GitHub is free, Playwright is the most demo-able. Use it on three real tasks. Decide if it earns its keep.

**Week 4 — first cloud agent run.**
Find an issue you've been avoiding. Assign `@copilot`. Watch the PR roll in. Iterate via PR comments.

After month 1: custom agents, Spec Kit, code review, Autofix.

---

## 16. Troubleshooting

| Symptom | Likely cause | Fix |
| ------- | ------------ | --- |
| Agent mode is missing from the picker | On Free tier | Upgrade to Pro |
| "I'm out of premium requests" | Always-Opus or heavy Agent runs | Switch to GPT-5.4 mini (unmetered); reduce Agent loops |
| Copilot doesn't follow our team conventions | No `copilot-instructions.md` | Write one; commit to repo |
| `@workspace` returns generic answers | Repo isn't indexed yet | Open the file once, wait 30s, retry |
| Copilot completes wrong APIs (hallucinated) | Stale model knowledge | Add a Perplexity MCP for live docs, or `#fetch:<docs-url>` in the prompt |
| MCP server not loading | Wrong `mcp.json` path / syntax | Verify `.vscode/mcp.json` exists; restart Copilot Chat |
| Cloud agent fails on setup | Missing dev-env script | Add `.copilot/setup.sh` or `.devcontainer/devcontainer.json` |
| "My code is going to the model — concern" | Need content exclusion | Business+: set repo-level / org-level exclusions |
| Slash command from a teammate doesn't show up | Prompt file not pulled | `git pull`; restart Chat |
| Live usage isn't visible | Pre-Apr-2026 IDE | Update VS Code / extensions |

---

## 17. Compliance and security cheatsheet

- **Code sent to model providers:** Yes, prompt context. GitHub does not train on Business / Enterprise customer code (contractual). Pro/Free can opt out in settings.
- **Content exclusion:** Business+ — `.copilot/content_exclusion.yml` blocks specific files from ever being sent.
- **HIPAA:** Available via BAA on Enterprise.
- **SOC 2:** Type 2 on Business+.
- **GDPR:** EU data residency option on Enterprise.
- **Audit log:** Per-user, per-model, per-repo. Streamable to SIEM (Splunk, Datadog, S3).
- **IP indemnity:** GitHub indemnifies third-party copyright claims on suggestions for Business+.
- **Secret hygiene:** Add `.env*` and `secrets/` to gitignore + content exclusion. Never commit API keys.
- **MCP security:** MCPs run as you. Audit source. Pin versions. Org-level allow-lists on Business+.

---

## 18. Resources

- **This workshop tutorial:** https://shashank2577.github.io/awesome-copilot-walkthrough/
- **Workshop GitHub repo:** https://github.com/Shashank2577/awesome-copilot-walkthrough
- **Official Copilot docs:** https://docs.github.com/en/copilot
- **awesome-copilot:** https://github.com/github/awesome-copilot
- **Copilot Trust Center:** https://copilot.github.trust.page/
- **MCP servers list:** https://github.com/modelcontextprotocol/servers
- **Spec Kit:** https://github.com/github/spec-kit
- **GitHub Spark:** https://github.com/spark
- **Internal:** engineering_core@taazaa.com

---

## 19. Quick-reference card (cut this page out)

```
INSTALL          gh extension install github/gh-copilot
                 npm i -g @github/copilot && copilot login

THE 6 MOVES:     /explain · /tests · /fix · /doc · @workspace · #changes

CHAT MODES:      Ask (read-only) → Edit (diff) → Agent (autonomous)
                 default to Ask in unfamiliar code

LOOP:            Read → Plan → Edit → Run → Observe → Iterate

MODEL RULE:      GPT-5.4 default → GPT-5.4 mini volume (unmetered) →
                 Opus 4.7 walls only

KILLER FILES:    .github/copilot-instructions.md       (every prompt)
                 .github/prompts/foo.prompt.md         (slash command)
                 .github/agents/sre.agent.md           (persona)
                 .github/skills/foo/SKILL.md           (auto-invoked)
                 .vscode/mcp.json                      (tool servers)

WHEN MCP:        external system used 10+ times/week
WHEN AGENT:      clear scope + a test as stop signal
WHEN CLOUD:      issue with crisp acceptance criteria
WHEN SPEC KIT:   feature touches 3+ files OR cross modules

FIRST MONTH:     instructions → prompt file → MCP → cloud agent run
```

---

*Engineering Core · Taazaa · 2026*
