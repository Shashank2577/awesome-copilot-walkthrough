# GitHub Copilot · 2-Hour Workshop · Presenter Script (Deep Edition)

> **Audience:** working software engineers — most have *used* Copilot for completions but never used Agent mode, never written a prompt file, never installed an MCP server.
> **Format:** project the live tutorial site, scroll tab-by-tab, demo in a real VS Code window with the Copilot CLI open in a split terminal alongside.
> **Total:** 120 minutes · 27 tabs + open + Q&A.

---

## How to use this script

Each tab below has the same structure:

- **Why this tab matters** — the one-line hook you can drop if running short.
- **What to say** — verbatim talking points, written in the voice of a senior engineer who has been using Copilot in anger since 2022 and watched it grow from autocomplete to agent. Read these out loud at home once before the session; they're rhythmically tuned to about 100 words per minute.
- **Demo** — exact commands, exact UI clicks, with expected output where it lands. Pre-run them once in your sample repo and screenshot the outputs in case live demo fails.
- **Audience moment** — a hands-up question or quick poll to keep them engaged. Skip these only if you're behind schedule.
- **Anticipated Q&A** — the two questions someone in the room will ask. Memorize the answers; don't read them.
- **Pitfall** — the trap juniors fall into for this concept. Naming it in the room saves them weeks.
- **Transition** — the one-sentence bridge to the next tab, designed to make the structure feel inevitable.

Cumulative timing in the right column. If you're more than 5 minutes behind by tab 12, drop the **audience moment** for tabs 13-27 to recover. If you're more than 10 minutes behind by tab 16, also collapse Spec Kit + Extensions + Spark into a single 5-minute combined section.

---

## Pre-flight checklist (do 30 minutes before)

- [ ] Sample repo cloned locally with at least 50 files, real tests, real CI config. A toy repo will look like a toy. Bonus: open issues in the repo so the cloud-agent demo can land on a real issue.
- [ ] VS Code 1.96+ installed with the **GitHub Copilot** and **GitHub Copilot Chat** extensions, both enabled, both signed in. Status-bar Copilot icon shows green.
- [ ] `gh` CLI 2.65+ installed and `gh auth status` is green. Then `gh extension install github/gh-copilot` so `gh copilot suggest` works on stage.
- [ ] **Copilot CLI** installed: `npm i -g @github/copilot` (the standalone agent CLI). Run `copilot login` once before the session so the OAuth flow doesn't pop up live.
- [ ] `.github/copilot-instructions.md` exists in the sample repo — under 50 lines — and you've reviewed it on screen-zoom.
- [ ] One **prompt file** in `.github/prompts/` (e.g. `new-endpoint.prompt.md`) you can invoke live with `/new-endpoint`.
- [ ] One **custom agent** in `.github/agents/` (e.g. `sre.agent.md` or `frontend.agent.md`) you can switch to in chat.
- [ ] One **MCP server** wired up that you can demo: GitHub MCP is a safe default because it's built-in and no config; if you want to look fancy, add Playwright MCP (`npm i -g @playwright/mcp`).
- [ ] Browser tab open to `https://github.com/copilot/agents` so the cloud-agent demo lands fast.
- [ ] `https://github.com/github/awesome-copilot` open in another tab for the awesome-copilot section.
- [ ] Browser zoom set so the back row can read the editor — usually 150% on a 1080p projector. VS Code: Cmd+Option+= a few times. Terminal: zoom up too.
- [ ] **Premium-request meter** screenshot taken at session start so you can show the delta at the end ("we burned 7 premium requests in two hours; that's ~$0").
- [ ] Network: tutorial site bookmarked + cached. If conference Wi-Fi dies, the site still works. Copilot itself does NOT work offline — flag this if Wi-Fi is iffy.
- [ ] Have screenshots of every demo's expected output as fallback if a live demo hangs.

## Timing map

| # | Tab | Min | Cumulative |
| - | --- | --- | ---------- |
| 0 | Welcome + live install demo | 5 | 0:05 |
| 1 | What it is | 4 | 0:09 |
| 2 | Surfaces (ecosystem) | 5 | 0:14 |
| 3 | Plans | 4 | 0:18 |
| 4 | Models | 5 | 0:23 |
| 5 | Chat modes (Ask/Edit/Agent) | 5 | 0:28 |
| 6 | Agent loop | 4 | 0:32 |
| 7 | Slash commands | 4 | 0:36 |
| 8 | Participants (@) | 4 | 0:40 |
| 9 | Variables (#) | 3 | 0:43 |
| 10 | Custom instructions | 5 | 0:48 |
| 11 | Prompt files | 4 | 0:52 |
| 12 | Custom agents | 4 | 0:56 |
| 13 | Skills | 4 | 1:00 |
| 14 | MCP | 6 | 1:06 |
| 15 | Copilot CLI | 5 | 1:11 |
| 16 | Cloud agent (copilot.com) | 5 | 1:16 |
| 17 | Code review | 4 | 1:20 |
| 18 | Autofix | 3 | 1:23 |
| 19 | Spec Kit | 4 | 1:27 |
| 20 | Extensions | 3 | 1:30 |
| 21 | Spark | 3 | 1:33 |
| 22 | awesome-copilot | 3 | 1:36 |
| 23 | Enterprise | 4 | 1:40 |
| 24 | What's new | 3 | 1:43 |
| 25 | By role | 3 | 1:46 |
| 26 | Case study | 2 | 1:48 |
| 27 | Resources + close | 2 | 1:50 |
| Q | Q&A buffer | 10 | 2:00 |

---

## 0 · Welcome + live install (5 min)

**Why this tab matters:** The first 5 minutes set the frame. Most of this room has used Copilot — for *completions*. We're going to spend two hours on the 80% of Copilot they've never touched: agent mode, custom instructions, prompt files, custom agents, MCP, the CLI, the cloud agent, Spec Kit. By minute 10 they should be uncomfortable that they thought they "knew Copilot."

**What to say:**

> "Good morning. Quick show of hands — who has GitHub Copilot enabled in their editor right now? Keep it up if you've used Agent mode. Keep it up if you've ever opened `.github/copilot-instructions.md` in one of your repos. Keep it up if you've ever installed an MCP server for Copilot.
>
> That last drop is what we're going to fix. For the next two hours we are not going to learn how to write better completions. You already know that. We're going to learn the *other* Copilot — the one that ships in seven editors, runs in the cloud as a coding agent, takes assignments via GitHub issues, reviews your PRs, runs as a CLI you can drive from a Makefile, and exposes the same chat modes — Ask, Edit, Agent — across every surface.
>
> By the end of this session you will know which mode to pick for which task. You will have written a prompt file your team can use. You will know what a custom agent is and why it's different from a custom instruction. You will have installed at least one MCP server. And you will know exactly which knob to turn when Copilot is too slow, too expensive, or just wrong.
>
> Quick install while we talk."

**Demo:**
```bash
# In a fresh terminal, projected so the room can see
gh extension install github/gh-copilot     # the gh-copilot extension
copilot login                              # the agentic CLI (Apr 2026)
copilot --version
```

Open VS Code, point at the bottom-right Copilot icon. Click it.

> "Three things in this menu I want you to notice. One — I can change the model from this menu without leaving the editor. Two — I can switch chat modes from Ask to Edit to Agent right here. Three — there's a usage line: how many premium requests I've used this month. We'll come back to all three."

**Audience moment:** "Hands up if you've installed Copilot before today. Keep them up if you've used Agent mode. Keep them up if you've ever installed an MCP for Copilot. Keep them up if you've ever assigned an issue to `@copilot`." (Usually 90% / 30% / 5% / 1%.) "Great. By the end you'll all be in the fourth bucket."

**Anticipated Q&A:**

- *"Do I need a paid plan to follow along?"* — The Free plan covers 80% of demos: completions, chat (Ask + Edit), basic models. Agent mode and most premium models need Pro ($10/mo). The cloud agent and Spark need Pro+ or Business. Sign up for the 30-day free Pro trial if you want everything.
- *"Is my code sent to GitHub / OpenAI / Anthropic?"* — Yes for the prompt context that Copilot needs to answer. GitHub does not train its models on Business / Enterprise customer code. Pro/Free can opt out in settings. Content exclusions let admins block files (`.env`, secrets) from being sent at all.

**Pitfall:** Don't hide your screen behind the chat panel. Keep the file tree, terminal, and chat panel all visible. Copilot's value is partly in *seeing* the multi-file edits roll in.

**Transition:** "OK — installed, signed in. Tab 1: what is this thing in 2026, really."

---

## 1 · What is GitHub Copilot (4 min)

**Why this tab matters:** Anchors the mental model. Copilot in 2026 is not autocomplete. Three moves: Suggest, Chat, Agent. Everything in the next two hours is one of these three.

**What to say:**

> "GitHub Copilot is no longer 'AI autocomplete.' It is a *family* of coding companions that sits inside every place GitHub developers already work — every major editor, GitHub.com, the GitHub mobile app, and a standalone CLI — plus a cloud-hosted agent you can assign issues to like any other engineer.
>
> Three moves. **Suggest** — the inline ghost-text. The original Copilot. Still the highest-volume surface; you'll fire 100 of these for every chat. **Chat** — the sidebar. Three modes inside chat: Ask reads, Edit writes diffs, Agent runs a loop. **Agent** — autonomous. Reads files, edits multiple files, calls tools, runs your tests, iterates until done.
>
> The single most important framing for this session: Copilot is GitHub's product. It is billed through GitHub. It ties to your GitHub account. It is, by design, the *easiest* AI coding tool to roll out across an enterprise that already uses GitHub. That doesn't make it the most powerful — Claude Code or Codex CLI may beat it on raw agent depth — it makes it the most *deployed*. Roughly $2 billion ARR. More installs than every other coding-AI combined. If your team is on GitHub, Copilot is already half-installed; you just have to turn it on.
>
> The mental model I want you to hold for the next two hours: **one brain, ten doors in.** The model is the brain. The doors are the surfaces — VS Code, Visual Studio, JetBrains, Xcode, Vim, Eclipse, the CLI, GitHub.com, Copilot mobile, the cloud agent. Every primitive we'll learn — slash commands, participants, variables, instructions, prompt files, agents, skills, MCP — works *across* the doors. Learn once, use everywhere."

**Demo:** No new commands. Just point at the running Copilot icon and say:

> "It's reading my repo as I speak. By the time we get to tab 5 it'll have a mental map of every file we care about — I haven't asked it to, it just indexed when I opened the workspace."

**Audience moment:** "How many of you have a `.github/copilot-instructions.md` in a repo you own today? Keep that hand up — we'll come back to it in 45 minutes." (Usually 0-2 hands.)

**Anticipated Q&A:**

- *"How is this different from ChatGPT?"* — ChatGPT runs in a browser. Copilot runs *next to your code*, with awareness of the open file, the workspace, the diff, the terminal output, the GitHub repo. The category difference is *context*, not the model.
- *"Can I trust it to make changes?"* — Default Edit mode shows you a diff and waits for approval. Agent mode runs commands but every tool call is gated. You graduate to lower-friction modes after you've watched it for a week and you trust it for that *kind* of task.

**Pitfall:** New users still treat the chat panel like ChatGPT. They paste a question and ignore that the editor knows what file they have open. Always anchor your prompts in the workspace: open the file first, then ask.

**Transition:** "One brain, ten doors. Tab 2 walks the doors."

---

## 2 · Surfaces / Ecosystem (5 min)

**Why this tab matters:** People assume "Copilot = the VS Code extension." It isn't. The VS Code extension is the *flagship* surface; everything else is a window onto the same backend. Same models. Same chat modes. Same instructions. Same MCP. Different affordances.

**What to say:**

> "Eight editor surfaces, plus four GitHub surfaces. I'll go fast.
>
> **VS Code** is the flagship. Everything ships here first. Inline completions, full chat, Agent mode, inline edits, MCP, the works. 80% of the room is here. It's the right default.
>
> **Visual Studio** — full chat, Agent mode, code review. The .NET / C++ home. Agent mode hit Visual Studio in March 2026. If you're a Microsoft-stack shop, this is your door.
>
> **JetBrains IDEs** — IntelliJ, PyCharm, GoLand, Rider, WebStorm, the lot. Same chat plus Agent mode (GA March 2026 after a long Java/Python wait). For Java first-class teams, this is non-negotiable.
>
> **Xcode** — Apple's own Xcode 16+ ships Copilot natively. Inline completions, chat, MCP. If you're shipping iOS or macOS Swift, this is the only AI agent that's *first-party in Xcode*.
>
> **Vim / Neovim** — `copilot.vim` for completions, `CopilotChat.nvim` for chat, plus a dedicated agent-mode plugin for the vim-pilled.
>
> **Eclipse** — chat, completions, agent-mode preview. Less polish, but it's there. Important for legacy enterprise Java.
>
> **Copilot CLI** — `npm i -g @github/copilot`. Standalone agent in your terminal. We'll dedicate a tab to this — tab 15.
>
> **github.com** — chat in the file tree, on a PR, on an issue, on a workflow run. Ask Copilot to explain a failing CI job without leaving the browser.
>
> **Copilot Mobile** — chat from iOS/Android. Triage issues from a coffee shop. Light usage, but real.
>
> **Cloud agent (copilot.com)** — assign an issue to `@copilot`, the agent opens a draft PR. Tab 16.
>
> **Copilot Code Review** — Copilot is a first-class reviewer on PRs. Tab 17.
>
> Pick the doors that match your work. Most engineers settle on **VS Code + the CLI + cloud agent** as the trio. That's the right starting point."

**Demo:** Tab through three surfaces in 90 seconds. (1) VS Code chat — type `where do we validate webhook signatures?`. (2) Same prompt in VS Code's terminal via `gh copilot suggest`. (3) Same prompt in Copilot CLI with `copilot -p "..."`. Show the answer is consistent. "Same brain. Different rooms."

**Audience moment:** "Show of hands — who works in VS Code as their daily editor? Visual Studio? JetBrains? Xcode? Vim? Cursor (yes, Cursor users get Copilot too — the extensions work)? Other?"

**Anticipated Q&A:**

- *"Can I use Copilot in Cursor or Windsurf?"* — Yes. Cursor and Windsurf are VS Code forks; the GitHub Copilot extensions install and work. Some advanced features (inline edits) may behave slightly differently because the host editor competes for the same surface.
- *"Why is the JetBrains experience always behind?"* — Historical: VS Code is Microsoft's, GitHub is Microsoft's, Copilot is Microsoft's. Cross-product alignment is faster on the home team. JetBrains parity tightened a lot in March 2026.

**Pitfall:** Don't install Copilot in *every* editor on day one. Pick your primary editor + the CLI. The cognitive overhead of remembering keybindings across IDEs is real.

**Transition:** "Same brain — but how do you pay for it? Tab 3."

---

## 3 · Plans (4 min)

**Why this tab matters:** The plan you're on dictates which features and which models you can touch. Half of "I can't get Copilot to work in Agent mode" support tickets are because the user is on Free.

**What to say:**

> "Five plans. Quickfire.
>
> **Free** — $0. 2,000 completions a month. 50 chat requests. GPT-5 mini and Haiku 4.5 only. No agent mode. *Great for evaluation, students, open source maintainers.* Limited but real.
>
> **Pro** — $10/user/month. Unlimited completions. 300 premium requests. Agent mode in VS Code, JetBrains, Visual Studio. Custom instructions, prompt files, MCP. All frontier models. *The default plan for any engineer paying out of pocket.*
>
> **Pro+** — $39/user/month. 5x Pro's premium budget — 1,500 premium requests. GitHub Spark access. Priority access to Opus 4.7 and other top-shelf models. *For power users who hit Pro limits mid-month.*
>
> **Business** — $19/user/month. Pro features plus org policies, content exclusions, IP indemnity, audit log, SSO/SAML, cloud agent org-wide. *Any org of 5+ developers should be here, not Pro.*
>
> **Enterprise** — $39/user/month plus GitHub Enterprise Cloud. Knowledge bases, custom enterprise models, audit log streaming, agentic PR review at scale. *Fortune 500s, regulated industries.*
>
> Two warnings.
>
> One — the **premium request** budget is a multiplier system. Each model has a multiplier: GPT-5.4 is 1×, Opus 4.7 is 7.5×, Opus 4.6 is 10×, Haiku is 0.33×, Gemini Flash is 0.33×, GPT-5.4 mini is **unmetered**. So 'I have 300 premium requests' really means 'I have 300 1×-equivalents, and Opus burns those 7-10x faster.' Tab 4 is the math.
>
> Two — **as of April 20, 2026**, GitHub paused new Pro / Pro+ / Student sign-ups while moving to a token-based plan. Existing users are unaffected. If you're brand-new today and can't sign up, that's why."

**Demo:** Open VS Code → Copilot icon → "Manage Copilot Plan…" → show the plan tier and the premium-request meter. "I'm on Pro. I've used 47 of 300 premium requests this month. We're going to burn maybe 5 more in this session. Free tier: most of you can follow along on Free, but Agent mode and Opus demos will gracefully degrade or be locked."

**Audience moment:** "Anyone here on Pro+ or Business? If you're on Free and want to follow the Agent mode demos — start the 30-day Pro trial right now in github.com/settings/copilot. Takes 30 seconds."

**Anticipated Q&A:**

- *"Where do I see usage by user across my org?"* — Business and Enterprise: GitHub Org settings → Copilot → Usage. Per-user, per-model. Pro: only your own dashboard.
- *"Why does Copilot Free not include Agent mode?"* — Compute economics. Agent mode runs longer per turn and burns more tokens. Free is for completions; Pro starts agent.

**Pitfall:** Engineers spend weeks frustrated that "agent mode doesn't work" without realizing they're on Free. Always check the plan first.

**Transition:** "Plan picked. Now — *which model* are you spending those premium requests on? Tab 4."

---

## 4 · Models (5 min)

**Why this tab matters:** Model choice is the biggest lever you have on quality and cost inside Copilot. The model picker shows up everywhere — IDE, CLI, cloud agent. Knowing which to pick when is a 5-minute decision rule that pays back forever.

**What to say:**

> "Copilot is model-agnostic. You pick. In April 2026 the menu includes:
>
> **From OpenAI:** GPT-5.5 (newest), GPT-5.4 (default daily driver, 1×), GPT-5.4 mini (unmetered — 0×), GPT-5.3-Codex (optimized for code, 1×), GPT-5 mini (cheap reasoning, 0.33×).
>
> **From Anthropic:** Claude Opus 4.7 (7.5× promo through April 30, top-tier reasoning), Opus 4.6 (10×), Opus 4.5 (long-context), Sonnet 4.6 (1×, best agent all-rounder), Sonnet 4.5, Sonnet 4, Haiku 4.5 (0.33×).
>
> **From Google:** Gemini 3.1 Pro (huge context, multimodal), Gemini 3 Flash (0.33×), Gemini 2.5 Pro.
>
> The decision rule, brutal in its simplicity:
>
> - **Default to GPT-5.4 or Sonnet 4.6.** The 1× workhorses. Most tasks; you won't notice the difference 80% of the time.
> - **Drop to Haiku 4.5, Gemini Flash, or GPT-5 mini for drudgery.** Bulk edits, classification, mass renames, commit messages. 0.33× — your premium budget stretches 3x.
> - **Use GPT-5.4 mini when you can.** It's *unmetered*. Zero premium cost. For high-volume agent loops, this is free fuel.
> - **Escalate to Opus 4.7 when you hit a wall.** Hard refactor, security review, architecture. 7.5x cost. You reach for it intentionally, not by default.
> - **Use Gemini 3.1 Pro for multimodal.** Screenshots, design files, large docs. The context window is massive.
> - **Use GPT-5.3-Codex when diff quality matters.** Multi-file edits, refactors. It hallucinates less on code-shaped output.
>
> The most expensive mistake junior users make: leave the picker on Opus 4.6 because they read on Twitter that 'Opus is best.' Opus IS best on hard problems. On easy problems it's just expensive — and it costs 10x while sometimes producing a worse answer because the context wasn't right."

**Demo:**
```
# Inside VS Code chat, click model picker → switch to "Claude Opus 4.7"
> /explain
# Then switch back to GPT-5.4 mini for the next chat.
```

In CLI:
```
$ copilot
> /model claude-sonnet-4.6
⟶ switched. session continues.
```

> "Notice: switching is instant. No reboot. The model swap happens at the next turn."

**Audience moment:** "If you remember one thing from this tab: **GPT-5.4 mini is unmetered**. If you're worried about premium-request burn, set it as your default and only escalate when you hit a real wall."

**Anticipated Q&A:**

- *"Can I mix models in one session?"* — Yes. `/model` switches mid-session in CLI. The IDE picker switches per-turn. Common pattern: plan in Opus, implement in Sonnet, clean up in Haiku.
- *"Why are Opus prices so high in Copilot vs. paying Anthropic directly?"* — Copilot's model multiplier is set by GitHub, partly to align with the inverse-effort cost the model takes. The 7.5x April promo on Opus 4.7 is GitHub eating part of the markup to drive adoption.

**Pitfall:** Believing premium-request math means "request to send a chat." It doesn't. *Each tool call inside an Agent run* counts as a premium request multiplied by the model's multiplier. A long Agent run on Opus can burn 30 requests in one task.

**Transition:** "Now we have a plan and a model. How do you actually *talk* to Copilot? Three modes. Tab 5."

---

## 5 · Chat modes — Ask / Edit / Agent (5 min)

**Why this tab matters:** This is the most important framework in the workshop. Three modes, increasing blast radius. Knowing which to pick is the difference between "Copilot is bossy" and "Copilot is a teammate."

**What to say:**

> "Three modes inside Copilot Chat. Memorize them.
>
> **Ask** — *read-only*. Copilot reads files, answers questions, explains, suggests. It will *never* edit a file in Ask mode. Use Ask for: 'where is rate limiting applied?', 'explain this stack trace', 'summarize the auth module', 'what test pattern do we use here?'. The right starting mode in any unfamiliar codebase.
>
> **Edit** — *surgical*. You select a file or a range. Copilot proposes a diff. You see it. You apply it (or reject it). Single-file or selected-files only. Use Edit for: rename a function across a file, add JSDoc, refactor a class, fix a bug in one place. Multi-file Edit exists too — you can attach 2-3 files and Copilot edits across them.
>
> **Agent** — *autonomous*. Copilot reads, plans, edits multiple files, runs commands, calls MCP tools, runs your tests, iterates until done. Use Agent for: implement a feature, migrate a library, fix a failing test suite, scaffold a new service. Agent mode is what separates 2026 Copilot from 2023 Copilot.
>
> The rule of thumb: **Ask → Edit → Agent in increasing blast radius.** Match the mode to the change you actually want.
>
> A bad day with Copilot looks like: dropped straight into Agent mode for a task that needed Ask first. Now Copilot has rewritten three files based on a misunderstanding, you didn't read the diffs, and you're untangling.
>
> A good day looks like: Ask the codebase a few questions in Ask mode, switch to Edit mode for a known surgical change, then *only* switch to Agent for a clearly-scoped feature with a test you can use as a stop signal."

**Demo:** Live, in VS Code:

1. **Ask** — open the chat, click the mode dropdown → Ask. Type: `@workspace where do we generate JWTs and where do we validate them?` Watch the answer. "No edits. No risk. I learned the codebase."
2. **Edit** — switch mode → Edit. Open `src/auth/jwt.ts`. Type: `add input validation: reject tokens that are not strings, and add a JSDoc that documents the algorithm`. Watch the diff appear. Apply it.
3. **Agent** — switch mode → Agent. Type: `add a /healthz route that returns 200 OK with {status, version}. Add a test. Run the test suite. Don't open a PR — just stage the changes.` Walk away (literally, take 3 steps). When you come back, it's done.

**Audience moment:** "Pick a real task you have on your backlog this week. Stand up if it's Ask. Stay seated if it's Edit. Raise both hands if it's Agent." (Spread will be telling — most people pick Agent for everything, which is wrong.)

**Anticipated Q&A:**

- *"What about inline completions — where do they fit?"* — Inline completions are a fourth, *passive* mode. They're always on. Tab key accepts. They're unrelated to the chat-mode dropdown. Inline completions are still Copilot's highest-volume surface.
- *"Can I switch mid-conversation?"* — Yes. Switch the mode dropdown and the next turn obeys. Useful pattern: plan in Ask, then flip to Agent and say 'OK, do what we just discussed.'

**Pitfall:** People go straight to Agent because it sounds the most powerful. The fewer turns you let an Agent run unsupervised, the higher the trust. Build trust in Edit before you graduate.

**Transition:** "Agent mode runs a *loop*. Tab 6 opens the loop."

---

## 6 · Agent loop (4 min)

**Why this tab matters:** Once you internalize the six steps, every tab from here on out maps to a step. Slash commands, participants, variables, instructions — all of them are levers on this loop.

**What to say:**

> "When you're in Agent mode, every turn runs this loop:
>
> Step 1 — **Read.** Copilot scans the workspace, picks relevant files, opens a terminal, gathers context.
>
> Step 2 — **Plan.** It writes a short internal plan — sometimes visible in the chat as a numbered list — to give itself structure before edits.
>
> Step 3 — **Edit.** Multi-file edits. You see diffs in the sidebar; you can hover, accept, reject.
>
> Step 4 — **Run.** It calls tools. Tests, builds, MCP servers, git commands, terminal commands. Each tool call is logged in the chat thread.
>
> Step 5 — **Observe.** It reads the tool output — including failures.
>
> Step 6 — **Iterate.** It either fixes (re-edits, re-runs), asks you a question, or stops.
>
> The loop runs until: (a) the goal is met, (b) tests pass, (c) it asks you a clarifying question, or (d) a budget — time, tokens, turns — stops it.
>
> Why the loop matters for *you*: every customization layer in Copilot — instructions, prompt files, agents, skills, MCP — is a way to influence one of these six steps. Want better Read? Better instructions. Want better Edit? Better prompt files. Want better Run? More MCP tools. The loop is the API."

**Demo:** Show the Agent run from tab 5 — replay the chat thread with the steps annotated. Pause on the tool calls. "Three tool calls — `read_file`, `edit_file`, `run_in_terminal`. Each one is something you can hook later in this session."

**Audience moment:** "Tell me which step you'd want to *constrain* if you don't trust Copilot to run arbitrary commands." (Answer: Step 4 — restrict tools.)

**Anticipated Q&A:**

- *"How long does the loop run?"* — Until done or until a stop condition. There's a 'turn budget' default; you can interrupt anytime with the stop button or Esc in some surfaces.
- *"Can I see the plan?"* — In VS Code Agent, the plan often shows in the chat as a checklist. Cloud agent shows the plan as part of the PR description.

**Pitfall:** Letting Agent run for 20 minutes without checking in. Long unsupervised runs burn budget and accumulate small misunderstandings. Check in every 3-5 turns.

**Transition:** "OK, six steps. Now the keyboard interface — slash commands. Tab 7."

---

## 7 · Slash commands (4 min)

**Why this tab matters:** Slash commands are the keyboard interface for Copilot Chat. Twenty exist. You'll use six daily. The rest are bookmarks.

**What to say:**

> "Type `/` in any Copilot Chat. The menu appears. Twenty commands. The six you'll use daily:
>
> **/explain** — explain selected code or a file in plain English. The most-used command across the company.
>
> **/fix** — propose a fix for a compiler error, failing test, or highlighted bug. Pair it with #problem to scope.
>
> **/tests** — generate unit tests for the current file or selection. The killer demo for new users.
>
> **/doc** — generate docstrings, JSDoc, XML docs.
>
> **/new** — scaffold a new project or file from a description. Skip in your day-to-day; useful when starting from scratch.
>
> **/workspace** — ask a question that spans the whole workspace. RAG over the repo. The 'where is X' command.
>
> Beyond those six: **/optimize** (performance refactor), **/simplify** (reduce complexity), **/review** (review the current diff), **/clear** (reset chat), **/save** (export chat to markdown), **/help** (list everything).
>
> CLI-specific: **/model** (switch model), **/cwd** (show working dir), **/add-dir** (add a second dir), **/mcp** (list MCP servers), **/session save**, **/session load**, **/feedback**.
>
> Spec Kit adds its own: **/specify**, **/plan**, **/tasks**, **/speckit.implement**, **/speckit.analyze** — tab 19.
>
> And **anything you put in `.github/prompts/foo.prompt.md` becomes `/foo`** — tab 11."

**Demo:**
```
# In VS Code Chat:
> /tests
# Watch test scaffolding for the current file appear.

# Then in chat:
> /explain
# Watch the explanation roll in.

# CLI:
$ copilot
> /mcp
⟶ Lists enabled MCP servers and their tools.
```

**Audience moment:** "Of those six daily commands, which one have you never used?" Take 2 answers. "Try them this afternoon."

**Anticipated Q&A:**

- *"Can I make my own slash commands?"* — Yes. Drop a file in `.github/prompts/foo.prompt.md`. It becomes `/foo`. Tab 11.
- *"Are slash commands different in CLI vs IDE?"* — Mostly the same; CLI has session/cwd/model commands the IDE doesn't expose, IDE has /save and /newNotebook the CLI doesn't.

**Pitfall:** Treating slash commands as the only way to invoke. They're shortcuts. Plain English works equally well; the slash version just gives Copilot a stronger prior on what you mean.

**Transition:** "Slash commands shape the *how*. Participants shape the *who*. Tab 8."

---

## 8 · Participants — `@workspace`, `@github`, `@terminal` (4 min)

**Why this tab matters:** Participants are domain experts. `@workspace` knows your repo. `@terminal` knows your shell. `@github` knows your issues and PRs. Knowing which to ping is how you get the right answer fast.

**What to say:**

> "An `@`-participant is a specialist Copilot can call. The built-ins:
>
> **@workspace** — the entire open repo. RAG-enhanced. Use it for: 'where is X?', 'how does Y work?', 'what tests cover Z?'. The single most-used participant.
>
> **@vscode** — VS Code itself. Knows editor commands, settings, keybindings. Use it for: 'how do I split the terminal?', 'enable strict TypeScript'.
>
> **@terminal** — your shell. Explains terminal output, proposes commands, fixes the last error. 'Why did the last command fail?'
>
> **@github** — GitHub itself. Issues, PRs, Actions, releases. 'List the last 5 PRs touching /api', 'why did this Actions run fail?'.
>
> Then **extension participants** — installed via Copilot Extensions in github.com/settings:
>
> **@azure** — Azure resources, deploy commands, ARM queries.
>
> **@docker** — Dockerfiles, compose, image help.
>
> **@perplexity** — live web-grounded answers.
>
> **@sentry** — recent exceptions tied to current code.
>
> **@stripe** — payment integration patterns.
>
> **@mongodb** — query building, schema suggestions.
>
> The mental model: participant = specialist. If your question needs *workspace context*, use `@workspace`. If it needs *web search*, use `@perplexity`. If it needs *production error data*, use `@sentry`. Same chat, different expert."

**Demo:**
```
> @workspace where do we validate webhook signatures?
# Copilot RAG-searches the repo, returns specific files + line ranges.

> @terminal why did the last command fail?
# Reads the terminal scrollback, explains the error, proposes a fix.

> @github list the last 5 PRs touching /api ranked by review staleness
# Hits the GitHub API, returns a table.
```

**Audience moment:** "If you only learned ONE participant for the rest of your life, which would you pick?" (Most: @workspace. Right answer for most.)

**Anticipated Q&A:**

- *"Can I use multiple participants in one prompt?"* — Yes — `@workspace @github explain how this PR's diff relates to the issue it fixes`. Each participant adds its specialist context.
- *"Where do I install third-party participants?"* — github.com → Settings → Copilot → Extensions. Some are publisher-installed at the org level on Business/Enterprise.

**Pitfall:** Forgetting `@workspace` and asking 'where is X?' to bare Copilot. Without `@workspace`, Copilot is just guessing — bare Copilot doesn't index your full repo by default for chat.

**Transition:** "Participants choose the expert. *Variables* attach the context. Tab 9."

---

## 9 · Variables — `#file`, `#selection`, `#changes` (3 min)

**Why this tab matters:** A `#`-variable attaches a *specific* piece of context to your prompt. Once you internalize them, you stop pasting code into the chat — you reference it.

**What to say:**

> "Twelve variables. The high-leverage ones:
>
> **#file** — reference a specific file by name. `#file:server/auth.ts add CSRF protection`. Faster than scrolling to it.
>
> **#selection** — the currently highlighted code. `Explain #selection in plain English`.
>
> **#editor** — what's in the active editor tab. `Make #editor strict null-safe`.
>
> **#changes** — the uncommitted / staged git diff. `Write a conventional commit message for #changes`. Game-changer for commit hygiene.
>
> **#codebase** — reason over the whole repo. `Where is rate limiting applied? #codebase`.
>
> **#terminalLastCommand** — the last terminal command. `Why did #terminalLastCommand fail?`.
>
> **#problem** — current problem from the Problems panel. `Fix #problem`.
>
> **#fetch** — fetch a URL and include it as context. `Summarise #fetch:https://docs.example.com/spec.pdf`. Game-changer for spec-driven work.
>
> **#image** — attach a screenshot from the clipboard. `Match this Figma #image in Tailwind`.
>
> **#symbol** — a specific symbol. `How is #symbol:renderInvoice called?`.
>
> Stop pasting code into the chat. Reference it."

**Demo:**
```
# Highlight a function in the editor.
> Refactor #selection to use async/await and add JSDoc.

# Then:
> Write a conventional commit message for #changes
```

**Audience moment:** Skip if running short.

**Anticipated Q&A:**

- *"What's the difference between `@workspace` and `#codebase`?"* — `@workspace` is a participant — RAG-augmented expert. `#codebase` is a variable — flag that says 'pull broader context.' Use them together for the strongest signal.
- *"Can I combine variables and participants?"* — Yes. `@workspace #file:src/auth.ts add rate limiting consistent with the rest of the codebase`.

**Pitfall:** Pasting 200 lines into the chat. Use `#file` or `#selection` instead — Copilot tokenizes references more efficiently and the chat history stays scrollable.

**Transition:** "We've covered the chat-time levers. Now the *committed-into-the-repo* layers. Tab 10 is custom instructions."

---

## 10 · Custom instructions — `.github/copilot-instructions.md` (5 min)

**Why this tab matters:** This is Copilot's `CLAUDE.md`. The single highest-leverage thing a team lead can commit to a repo. One file, every Copilot interaction in that repo respects it.

**What to say:**

> "Drop a markdown file at `.github/copilot-instructions.md` in your repo. Every chat — Ask, Edit, Agent — and every inline completion in that repo will read it as context. Copilot effectively prepends it to every prompt.
>
> What goes in it? The repo's *conventions*. Not a tutorial. Not architecture. Conventions:
>
> - Stack: language, framework, package manager, test runner.
> - Style: linter rules, naming conventions, file layout.
> - Do/don't: 'never use raw SQL', 'always validate input with zod', 'logging via logger.info, not console.log'.
> - Anchor pointers: links to deeper docs, ADRs, design docs.
>
> Keep it under 50 lines. A 500-line file is just noise — the model will find a way to ignore it. The shorter and more specific, the better Copilot follows it.
>
> Two more layers, less commonly used but powerful:
>
> **Per-area instructions** — `.github/instructions/*.instructions.md` with front-matter that scopes by glob:
>
> ```markdown
> ---
> applyTo: 'src/backend/**/*.ts'
> ---
> Backend services use Fastify, not Express. Always use the structured logger.
> ```
>
> Now those rules apply *only* when Copilot touches files in `src/backend/`.
>
> **Per-user settings** — `github.copilot.chat.codeGeneration.instructions[]` in VS Code settings.json. Personal style, not committed to the repo. Use this for things like 'I prefer arrow functions over function declarations.'
>
> Hierarchy: repo-root > per-area > user settings. The closest one wins on conflict.
>
> The single highest-leverage thing a team lead can do this week is write `.github/copilot-instructions.md` and commit it. Suddenly every engineer's Copilot follows your team's conventions automatically. That's not a feature — that's culture, encoded."

**Demo — write one live:**
```bash
mkdir -p .github
cat > .github/copilot-instructions.md <<'EOF'
# Repo conventions for Copilot

This is a TypeScript backend with React frontend.

## Stack
- Backend: Node 20, Fastify, Postgres via Drizzle ORM
- Frontend: React 19, Tailwind, vite
- Tests: vitest (backend), playwright (e2e)
- Lint: eslint --fix . && prettier --write .

## Style
- TypeScript strict; no `any` without an inline justification comment.
- Async/await, never raw .then().
- Errors: throw `AppError` (src/errors.ts). Never swallow.
- Logging: `logger.info({ event, ... })`. No `console.log` in committed code.
- Database: every query through `src/db/`. No inline SQL.
- HTTP: handlers in `src/handlers/`. Responses via `respond.ok` / `respond.err`.
- Tests: colocated `*.test.ts`. Use `describe`/`it`. No global mocks.

## Don't
- Modify `src/generated/*` by hand (regenerate from openapi.yaml).
- Add new dependencies without justifying in the PR description.
- Touch `migrations/` outside a migration PR.

## Where to look
- Architecture: docs/architecture.md
- API: docs/api.md (OpenAPI; source of truth)
- ADRs: docs/adr/
EOF

git add .github/copilot-instructions.md
git commit -m "copilot: shared conventions for the team"
```

Now in chat:
```
> add a new endpoint POST /webhooks/stripe that records the event id and returns 200
```

> "Watch — Copilot writes the handler in `src/handlers/`, uses `respond.ok`, throws `AppError` on failure, logs via `logger.info`. I never told it any of that this turn. The instructions file is doing the work."

**Audience moment:** "How many of your repos have a `.github/copilot-instructions.md` today? Zero is the most common answer. By next Friday — is anyone willing to commit to writing one?"

**Anticipated Q&A:**

- *"What's the difference between `.github/copilot-instructions.md` and `AGENTS.md`?"* — `AGENTS.md` is an emerging cross-tool spec (Cursor, Codex, others read it). `copilot-instructions.md` is GitHub-specific. Many teams ship both with shared content. Copilot 2026 *also* reads `AGENTS.md` if `copilot-instructions.md` is missing.
- *"Are personal user instructions sent to the model?"* — Yes — same path as the repo file. Don't put secrets in there.

**Pitfall:** People write 300-line instructions files because they want to be thorough. Copilot effectively ignores them. Cut hard. 50 lines beats 300. Specific beats general.

**Transition:** "Instructions apply to *every* prompt. Sometimes you want a *reusable* prompt. Tab 11."

---

## 11 · Prompt files — `.github/prompts/*.prompt.md` (4 min)

**Why this tab matters:** A prompt file is a reusable, slash-invocable prompt your whole team gets. The 30-line markdown that captures tribal knowledge.

**What to say:**

> "Drop a file at `.github/prompts/<name>.prompt.md` in your repo. Suddenly `/<name>` is a slash command — for everyone on the team — that runs that prompt.
>
> The frontmatter:
>
> ```markdown
> ---
> mode: agent       # ask | edit | agent
> tools: ['github-mcp', 'playwright']    # which tools the prompt can use
> description: Scaffold a new REST endpoint with tests and OpenAPI entry
> ---
> ```
>
> Then the body is just markdown — instructions to Copilot in plain English. You can use `${input:variableName}` for prompt-time arguments, and `${file:path}`, `${selection}`, `${workspaceFolder}` to inject context.
>
> Why this matters: any 30-line markdown file becomes a *team* command. New engineers `git pull` and immediately have your team's `/new-endpoint`, `/triage-pr`, `/release-notes`, `/incident-runbook`. That's not a feature — that's tribal knowledge, in version control.
>
> Three prompt files I'd write before next Friday:
>
> 1. `/new-endpoint` — scaffolds a handler + test + OpenAPI entry consistent with your repo style.
> 2. `/release-notes` — turns `git log v1.2.0..HEAD` into a CHANGELOG section.
> 3. `/triage` — given an issue body, classify into bug / feature / chore and propose labels."

**Demo — write one live:**
```bash
mkdir -p .github/prompts
cat > .github/prompts/new-endpoint.prompt.md <<'EOF'
---
mode: agent
description: Scaffold a new REST endpoint with handler, test, and OpenAPI entry
---

You are scaffolding a new REST endpoint named ${input:endpointName} with method ${input:method:POST}.

Follow the repo conventions in .github/copilot-instructions.md.

Steps:
1. Create the handler in `src/handlers/${input:endpointName}.ts`.
   - Validate input with zod.
   - Throw AppError on bad input.
   - Use respond.ok / respond.err for responses.
   - Log via logger.info on success.
2. Create the test in `src/handlers/${input:endpointName}.test.ts`.
   - Happy path + 3 edge cases.
3. Add the OpenAPI entry in `docs/api.yaml` under the new method.
4. Run the test suite. If anything fails, fix it.
5. Stage the changes; do not commit.
EOF
```

Now in chat:
```
> /new-endpoint
# Copilot prompts: endpointName? method?
> webhooks-stripe POST
```

Watch the agent run end-to-end.

**Audience moment:** "Name a task you do at least twice a month that's the same shape every time. Shout it out." Take 2-3, write a prompt file for one of them on screen.

**Anticipated Q&A:**

- *"Can prompt files take complex input?"* — Yes. `${input:varName:default}` syntax. Multiple variables. The prompt file itself can branch on inputs.
- *"Where do per-user prompt files live?"* — `~/.copilot/prompts/*.prompt.md` (CLI). VS Code: chat → settings → "User-level prompt files." Repo files always win.

**Pitfall:** Writing a 200-line prompt file that's actually a *skill* or an *agent*. Prompt file = single-shot reusable prompt. If it's longer than 30 lines, consider a custom agent (tab 12) or a skill (tab 13).

**Transition:** "A prompt file does *one task*. A custom agent is a *named persona*. Tab 12."

---

## 12 · Custom agents — `.github/agents/*.agent.md` (4 min)

**Why this tab matters:** A custom agent is a named persona. Different from instructions (always on) and prompt files (one-shot). An agent is a *role* you switch into for a thread.

**What to say:**

> "Drop a file at `.github/agents/<name>.agent.md`. Now `<name>` is a chat persona you can switch into.
>
> Why this is different from instructions:
>
> - **Instructions** apply to *every* prompt in the repo, automatically. Conventions.
> - **Prompt files** are one-shot reusable prompts. Tasks.
> - **Custom agents** are *roles*. You explicitly switch in. They have their own personality, tools, and constraints, scoped to a thread.
>
> Examples that pay off:
>
> ```
> sre.agent.md       — asks about SLOs, error budgets, blast radius before shipping.
> security.agent.md  — threat-models every diff, refuses to output secrets, links CWEs.
> pm.agent.md        — translates requirements into INVEST stories with Given/When/Then.
> frontend.agent.md  — React + Tailwind idioms, accessibility by default.
> dotnet.agent.md    — C# / .NET 8 conventions, Clean Architecture + DDD.
> dbre.agent.md      — every schema change is a numbered migration, reversible.
> ```
>
> The pattern: switch agent at the start of a thread. The thread keeps that persona until you switch.
>
> An agent can also lock down which tools it can call. A `security.agent.md` can be configured to *not* run Bash. A `dbre.agent.md` can be configured to only edit `migrations/`. This is the security primitive — same chat, different blast radius.
>
> The frontmatter:
>
> ```markdown
> ---
> name: sre
> description: Reliability-first persona — asks about SLOs and rollback plans first.
> tools: ['github-mcp']     # restrict tools
> model: claude-sonnet-4.6  # pin a model
> ---
> ```"

**Demo — switch into one:**
```bash
mkdir -p .github/agents
cat > .github/agents/sre.agent.md <<'EOF'
---
name: sre
description: SRE persona. Reliability-first. Asks about SLOs and rollback before any change.
---
You are an SRE.

Before proposing any change to a service, ask:
1. What is the SLI / SLO this touches?
2. What is the rollback plan?
3. What is the blast radius if this fails?
4. Is there a feature flag or canary?

Output a "reliability checklist" at the end of every response with the four items above.
EOF
```

In VS Code Chat: switch persona → `sre`. Then:
```
> we need to change the rate limit on /api/login from 100/min to 500/min
```

Watch the SRE persona ask the four questions before proposing the diff.

**Audience moment:** "Which persona would you write *first* for your team? sre, security, pm, frontend, dotnet — pick the one that's most underrepresented in your code reviews."

**Anticipated Q&A:**

- *"How do agents and instructions interact?"* — Both apply. Instructions are foundational; the agent layers personality / process on top.
- *"Are agents portable to other tools?"* — `.github/agents/` is Copilot-specific. Some are also reading `AGENTS.md` style files. Cross-tool standardization is in motion but not yet complete.

**Pitfall:** Writing an agent that's actually an instructions file. If your `agent.md` doesn't change *behavior* (asks different questions, demands different deliverables) — it's just instructions in disguise. An agent should *act* differently.

**Transition:** "Three layers down — instructions, prompts, agents. The fourth is *skills*. Tab 13."

---

## 13 · Skills (4 min)

**Why this tab matters:** Skills are auto-invoked behaviors. The difference between a recipe Copilot follows when asked, and a habit Copilot picks up when the situation calls for it.

**What to say:**

> "A skill in Copilot is a packaged, multi-file behavior bundle. Path: `.github/skills/<name>/SKILL.md` plus optional scripts and resources.
>
> The frontmatter:
>
> ```markdown
> ---
> name: a11y-audit
> description: Use when reviewing or building UI to check accessibility.
> ---
> ```
>
> Copilot reads the description and *auto-invokes* the skill when a matching situation comes up. You don't have to remember to call it. The agent picks it up.
>
> Difference from prompts and agents:
>
> - **Prompt files** are recipes you call by name (`/foo`).
> - **Custom agents** are personas you switch into.
> - **Skills** are habits the agent picks up automatically based on situation.
>
> Useful skills the awesome-copilot community has shipped:
>
> - `spec-writer` — turns a single-sentence ask into a full spec in repo style.
> - `release-notes` — given a tag range, drafts CHANGELOG.
> - `migrations` — scaffolds forward + down SQL migrations with safety checks.
> - `a11y-audit` — runs axe-core CLI over a page and proposes fixes.
> - `perf-profile` — runs lighthouse / clinic.js, proposes top 3 wins.
> - `oncall-triage` — given a PagerDuty incident, pulls logs and suggests next runbook step.
>
> Skills can ship *scripts* in their folder. The agent runs them. So `a11y-audit/SKILL.md` can ship a `run.sh` that pipelines axe-core. The skill is more than markdown — it's a callable, multi-file mini-tool."

**Demo:** Show a skill folder structure:
```
.github/skills/release-notes/
├── SKILL.md
├── format.md       (the team's CHANGELOG format)
└── examples/
    └── v1.2.0.md   (a past release-notes section)
```

The SKILL.md:
```markdown
---
name: release-notes
description: Use when generating CHANGELOG entries from a tag range.
---
1. Read examples/v1.2.0.md to learn our format.
2. Run `git log --oneline ${input:fromTag}..${input:toTag}`.
3. Group commits by type (feat, fix, chore).
4. Write a CHANGELOG entry that matches format.md.
5. Append to CHANGELOG.md (don't overwrite).
```

Then in chat:
```
> draft release notes from v2.0.0 to HEAD
```

Watch the skill auto-invoke.

**Audience moment:** Skip if running short.

**Anticipated Q&A:**

- *"How does Copilot decide to invoke a skill?"* — Description-matching against the current prompt. Be specific in descriptions. "Use when investigating a bug" matches; "use sometimes" doesn't.
- *"Can multiple skills compose?"* — Yes. Multiple skills can invoke per turn if their descriptions all match.

**Pitfall:** Vague descriptions. The skill is dead weight if Copilot can't pattern-match the description against a real situation. Be specific.

**Transition:** "Skills, agents, prompts, instructions — all are about Copilot's *behavior*. Now external systems. Tab 14."

---

## 14 · MCP — Model Context Protocol (6 min — go deep)

**Why this tab matters:** MCP is how Copilot talks to the world. It's the most leveraged primitive in the workshop. Once you understand MCP, every external system in your company becomes a tool Copilot can use.

**What to say:**

> "MCP — Model Context Protocol — is an open standard for how language models talk to external systems. A server exposes tools. The model calls them. Originally Anthropic's proposal; now adopted by Copilot, Cursor, Codex, ChatGPT desktop, and more. Same protocol everywhere.
>
> Why this matters: every system in your company you've ever wanted Copilot to know about — Linear, Jira, Notion, your internal API, your database, your monitoring stack — can become a tool. You don't fine-tune. You don't pre-train. You plug in an MCP server.
>
> Copilot ships MCP support uniformly across IDEs, the CLI, and the cloud agent (since February 2026). One config story.
>
> Eight MCPs every team should evaluate:
>
> **GitHub MCP** — built-in. No config. Issues, PRs, code search, files, Actions, releases. The default tool every Copilot session has.
>
> **Playwright MCP** — browser automation. Default in cloud agent. Navigation, click, assertions, screenshots. Killer for visual regression and E2E.
>
> **Sentry MCP** — query recent errors, assign issues, resolve. Production data into the prompt.
>
> **Notion MCP** — read/write pages, query databases. For spec + roadmap lookups.
>
> **Linear MCP** — issues, create, comment, move states. Standup automation.
>
> **Figma MCP** — fetch frames as structured JSON. Design-to-code.
>
> **Postgres MCP** — safe read-only queries against a dev database. 'How many users signed up last week?'
>
> **Perplexity MCP** — web-grounded answers with sources.
>
> Pick the one that matches your work. Install. Live with it for a week. Don't install eight on day one."

**Demo — install one live:**
```bash
# Playwright MCP — works in IDE + CLI + cloud
npm i -g @playwright/mcp

# Register with Copilot in .vscode/mcp.json or .copilot/mcp.json:
cat > .vscode/mcp.json <<'EOF'
{
  "servers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp"]
    }
  }
}
EOF
```

Restart Copilot Chat (or `/mcp` reload in CLI). Then:
```
> @workspace open https://staging.example.com/checkout, click "Buy now",
  fill the form with test data, submit, and screenshot the result page.
```

Watch the agent drive a real browser through Playwright MCP.

**Audience moment:** "Name one tool in your stack — internal or external — that you wish Copilot could see. Shout it out." Take 2-3, group them: 'has an MCP', 'someone needs to write one', 'already in github.com extension marketplace.'

**Anticipated Q&A:**

- *"Are MCPs safe?"* — They run with your credentials. Treat them like SSH keys. Audit before installing. Production setups should pin versions and code-review server source. Business / Enterprise plans have org-level MCP allow-lists.
- *"Can I write an MCP for our internal API?"* — Yes. The MCP spec is small (JSON-RPC over stdio or HTTP). Half a day for a working prototype. Worth it for any internal system queried 10+ times a week.

**Pitfall:** MCP sprawl. Ten installed, two used, all loaded on every session boot. Audit and prune.

**Transition:** "MCPs make Copilot omnivorous. Now let's leave the IDE entirely. Tab 15: Copilot CLI."

---

## 15 · Copilot CLI (5 min)

**Why this tab matters:** The CLI is the *headless* Copilot. Every editor surface is interactive; the CLI runs in scripts, in CI, on a server. Once you have it, you stop thinking of Copilot as 'the IDE thing.'

**What to say:**

> "Two CLIs to know.
>
> **`gh copilot`** — the GitHub CLI extension. Older. Light. `gh copilot suggest "find files larger than 1GB"` — gets you a shell command. `gh copilot explain "tar -czf foo.tgz ./bar"` — explains what a command does. Simple, useful, basically a one-prompt experience.
>
> **`copilot`** — the *standalone Copilot CLI*. Newer (2025). The full agent in your terminal. Interactive REPL. Slash commands. MCP. Sessions. The CLI version of the IDE Agent mode.
>
> Install both:
>
> ```bash
> gh extension install github/gh-copilot      # the gh extension
> npm i -g @github/copilot                    # the standalone agent CLI
> copilot login
> copilot --version
> ```
>
> Then `copilot` in any directory drops you into an agent REPL scoped to that directory. `/cwd` to confirm. `/add-dir ../other-repo` to give it a second directory. `/model claude-sonnet-4.6` to swap. `/mcp` to see what tools are loaded. `/session save my-task` to persist. `/session load my-task` to resume.
>
> Why CLI matters:
>
> 1. **Headless agent in CI.** `copilot -p '/release-notes from v1.0.0 to v2.0.0' > CHANGELOG-fragment.md`.
> 2. **Multi-repo work.** `/add-dir` makes the agent operate across repos at once.
> 3. **Pipeable.** `git diff | copilot -p 'review this diff and rate severity 1-10 with reasoning'`.
> 4. **Server-friendly.** SSH into a box; run the agent; no IDE needed."

**Demo:**
```bash
# One-shot mode
gh copilot suggest "find all Python files larger than 1MB modified this month"
# Returns: find . -name "*.py" -size +1M -mtime -30

gh copilot explain "find . -type f -mtime -7 -exec sha256sum {} \;"
# Returns: explanation of the command.

# Standalone agent
copilot
> /cwd
> /add-dir ../sister-repo
> /mcp
> @workspace what test pattern do we use?
> /session save explore-tests
> /clear
> /session load explore-tests
```

> "Notice — same chat modes, same slash commands, same MCP servers as the IDE. One brain. Different door."

**Audience moment:** "Anyone here SSH into a server and wish Copilot was there? It's there. `npm i -g @github/copilot && copilot login` — works."

**Anticipated Q&A:**

- *"Is there a `--print` / `-p` mode?"* — Yes. `copilot -p "<prompt>"` runs once, prints, exits. Great for shell scripts.
- *"Does the CLI have its own permissions?"* — Yes. It's gated by your GitHub auth. MCP servers it loads run with your local credentials.

**Pitfall:** Treating the CLI as 'just gh copilot suggest'. The standalone `copilot` agent is a different beast. Install both.

**Transition:** "CLI is the local headless agent. Cloud agent is the *remote* headless agent. Tab 16."

---

## 16 · Cloud agent — copilot.com (5 min)

**Why this tab matters:** This is Copilot's most futuristic surface. Assign an issue to `@copilot`, walk away, come back to a draft PR. Hosted by GitHub, runs in the cloud, no local install needed.

**What to say:**

> "Three ways to invoke the cloud agent:
>
> 1. **Tag `@copilot` on a GitHub issue.** Copilot opens a draft PR within minutes. It reads your repo, your issue body, your linked discussions, and starts work. You watch the PR commits roll in.
>
> 2. **copilot.com agents page.** Visit github.com/copilot/agents (or copilot.com). Type a task — 'fix the failing tests on main' — choose a repo, hit go. Same engine.
>
> 3. **Spawn from chat.** In any IDE chat: 'hand this off to the cloud agent.' Your local context — diff, files, instructions — gets serialized into an issue. The cloud agent picks it up.
>
> What the cloud agent runs:
>
> - **Custom Linux container.** Boots, clones the repo, sets up the dev env (your dotfiles + setup script).
> - **The same chat modes and tools as the IDE.** Plus default Playwright MCP, GitHub MCP.
> - **Full MCP support since Feb 2026.** Same `mcp.json` your IDE uses.
> - **Branch-and-PR-as-output.** It works on its own branch, commits, opens a draft PR, asks for review.
>
> Why this is huge:
>
> - **Async work.** Triage 5 issues at lunch; 5 PRs in your queue by 3 PM.
> - **Issue → PR pipeline.** Backlogged 'easy' issues drain themselves.
> - **Multi-issue parallelism.** Fire 3 cloud agents at once. They don't fight.
> - **No local resource spend.** Big edits run on GitHub's hardware.
>
> Limits:
>
> - Premium-request budget — cloud agent runs are *expensive*; they cost real requests on your plan.
> - Container ephemerality — the agent doesn't have persistent memory across runs unless you give it via instructions / Spec Kit.
> - Read-only MCPs only by default (write needs allow-list)."

**Demo:**

1. Open github.com → an existing issue in the sample repo. Click "Assign" → `@copilot`.
2. In a new tab open `https://github.com/<org>/<repo>/pull/new` and watch a draft PR appear within ~60-90 seconds (use a screenshot fallback if Wi-Fi is slow).
3. Open the PR; show the agent's plan in the description, the commits, the test runs.
4. Comment on the PR with feedback: "the test for empty input is missing." Watch the agent push another commit.

**Audience moment:** "Open one of your repos in github.com right now. Find an issue you've been avoiding. Assign `@copilot` to it tonight. Watch what happens by morning."

**Anticipated Q&A:**

- *"What does the cloud agent run inside?"* — A GitHub-managed Linux VM with your dotfiles and an optional setup script in `.devcontainer/devcontainer.json` or `.copilot/setup.sh`.
- *"Can I run it on private repos with secrets?"* — Yes. Repository secrets and Codespaces secrets are available. Org policies on Business+ control which repos can use the agent.

**Pitfall:** Assigning a vague issue to the cloud agent. Garbage in, garbage out — same as a human contractor. Issues with crisp acceptance criteria + a failing test get clean PRs back.

**Transition:** "OK — Copilot writes code. Tab 17: Copilot *reviews* code."

---

## 17 · Code review (4 min)

**Why this tab matters:** Copilot is now a first-class reviewer on every PR. It comments. It suggests changes. It links to context. It's the second-most-deployed Copilot surface after completions, and it ships fixes back to the cloud agent.

**What to say:**

> "Copilot Code Review — turn it on per-repo or per-org. Then every PR gets reviewed by Copilot the moment it opens.
>
> What it does:
>
> - Reads the diff *plus* the surrounding context — not just the diff.
> - Posts inline comments on specific lines.
> - Runs against a configurable rubric (default rubric or your custom one).
> - Suggests changes via GitHub's native suggestion UI.
> - Links to relevant files / functions / tests in the comment thread.
>
> Since March 2026 it's *agentic*: it gathers full-project context before commenting (not just the diff), and if you like a suggestion you can hand it directly to `@copilot` — the cloud agent picks it up and pushes a commit that applies the fix.
>
> The configurable rubric lives in `.github/copilot-review.yml` or per-repo in the GitHub UI. Custom rubrics enforce: 'every PR must update CHANGELOG', 'no new dependencies without justification', 'all new files need tests', 'API changes need docs'.
>
> Honest take: Copilot review is *good* at:
>
> - Catching obvious bugs the diff introduces.
> - Style consistency with the rest of the repo.
> - Missing tests for new code paths.
> - Outdated comments / docs near edited code.
>
> *Less good* at:
>
> - Architectural concerns (PR-scope only).
> - Security review (use Autofix instead — tab 18).
> - Performance (diff-scope, not load-test scope)."

**Demo:** Open an existing PR in the sample repo. If review isn't enabled, enable it in repo settings → Copilot. Re-request review from `@copilot`. Walk through one of the comments live.

**Audience moment:** "Has anyone here had Copilot review a PR? What did it catch that the human reviewer missed?" Take one example.

**Anticipated Q&A:**

- *"Does it block merges?"* — Configurable. By default it's an advisory reviewer. You can require its approval for merge in branch protection.
- *"How is this different from an `@<person>` review?"* — Copilot reviews instantly, every time, with consistent rubric application. It doesn't replace human reviewers — it surfaces low-effort issues so humans can focus on hard ones.

**Pitfall:** Treating Copilot review as a substitute for senior review. It catches the obvious; humans catch the architectural. Use both.

**Transition:** "Code review catches issues at PR time. Autofix catches issues at *scan* time. Tab 18."

---

## 18 · Autofix (3 min)

**Why this tab matters:** Code Scanning Autofix is the security-fix surface. CodeQL finds a vulnerability; Copilot writes the patch; you click 'commit fix.' Multi-language, automatic.

**What to say:**

> "GitHub Advanced Security includes Code Scanning. Code Scanning runs CodeQL (or third-party SAST). When it finds an alert, **Copilot Autofix** kicks in: it reads the alert, the surrounding code, the function call graph, and proposes a patch.
>
> The patch comes as:
>
> 1. A diff in the alert UI.
> 2. A 'commit fix' button — one click, one commit, alert closes.
> 3. Optionally, a draft PR via the cloud agent for larger fixes.
>
> Coverage as of October 2025:
>
> - JavaScript / TypeScript
> - Python
> - Java / Kotlin
> - C# / C++
> - Go
> - Ruby
> - Swift
>
> ~90% of GitHub's *public* code by language coverage. Custom rules supported.
>
> Why this is huge for security teams: vulnerabilities have a fix-time problem. CodeQL finds 100 alerts; humans triage 5. Autofix triages all 100 with proposed patches. Even if half are wrong, the other half are one-click fixes.
>
> Configure in repo settings → Code security and analysis → Code Scanning → Autofix."

**Demo:** Open the Security tab in the sample repo (assuming alerts exist). Pick an alert. Show the Autofix-proposed diff. If feasible, click 'commit fix'. Show the alert close.

**Audience moment:** Skip if running short.

**Anticipated Q&A:**

- *"Does Autofix introduce *new* bugs?"* — Sometimes. Treat its diffs the same as any AI-generated code: review before merging. The CI suite is your safety net.
- *"Can I run it on a private repo without GHAS?"* — Limited. Code Scanning is a paid feature on Advanced Security tier. Autofix is included where Code Scanning is enabled.

**Pitfall:** Auto-merging Autofix patches without review. The patches can be wrong; CI must run.

**Transition:** "Bugs and security — caught. Now the workflow that produces *fewer* bugs in the first place. Tab 19: Spec Kit."

---

## 19 · Spec Kit (4 min)

**Why this tab matters:** Spec Kit is GitHub's spec-driven workflow toolkit. The five-step flow — `/specify`, `/plan`, `/tasks`, `/speckit.implement`, `/speckit.analyze` — is the senior pattern, made repeatable.

**What to say:**

> "Spec Kit — released v1.0 in October 2025, agent-agnostic, ships as a separate CLI you install once. Five slash commands. The senior workflow, encoded:
>
> **`/specify`** — WHAT and WHY. You describe the feature in user terms. Spec Kit writes `docs/001-feature/spec.md` with user stories, acceptance criteria, open questions.
>
> **`/plan`** — HOW. Provide tech constraints (framework, DB, auth). Output: `plan.md` with architecture, data model, API surface, risk log.
>
> **`/tasks`** — BREAKDOWN. Split the plan into numbered tasks with dependencies. Output: `tasks.md` with checkable items, each with acceptance.
>
> **`/speckit.implement`** — BUILD. Execute tasks in order. Agent writes code, runs tests, commits per task. Output: PR with commits mapped to tasks.
>
> **`/speckit.analyze`** — AUDIT. Re-read the spec, plan, and current code. Surface drift and TODOs. Output: `analysis.md` highlighting gaps.
>
> Plus **`/speckit.constitution`** — project-wide principles Spec Kit carries into every task. ('No raw SQL', 'A11y required', 'No `any`'.)
>
> Junior pattern: 'build me a feature.'
> Senior pattern: `/specify` → `/plan` → `/tasks` → `/speckit.implement` task 1 → review → task 2.
>
> Same Copilot. 3x cleaner diffs. 1/4 the rework. The structure forces honesty about scope and acceptance.
>
> Install:
>
> ```bash
> npm i -g @github/spec-kit
> speckit init
> ```"

**Demo:**
```bash
speckit init
```
In Copilot chat:
```
> /specify
# Spec Kit prompts: feature in user terms?
> Add a /healthz endpoint so ops can wire k8s readiness probes.

# Read docs/001-healthz/spec.md
> /plan
# Spec Kit prompts: tech constraints?
> Node 20, fastify, return JSON {status, version, uptime}.

> /tasks
# Read docs/001-healthz/tasks.md

> /speckit.implement task 1
```

**Audience moment:** "Skip your gut reaction that 'this feels slow.' On a real feature it pays back by week three. Anyone willing to use Spec Kit on their next backlog item this week?"

**Anticipated Q&A:**

- *"Is Spec Kit Copilot-only?"* — No. Agent-agnostic. Works with Copilot, Claude Code, Codex CLI, and others. The `.specify/` folder is the source of truth.
- *"Can I skip steps?"* — Skip `/specify` if the spec exists already. Don't skip `/plan`. The plan step is where the wins compound.

**Pitfall:** Treating `/plan` as optional. Without a written plan, `/speckit.implement` runs blind and the rework is brutal.

**Transition:** "Spec Kit is the structured *workflow* layer. Tab 20: extensions are the structured *integration* layer."

---

## 20 · Copilot Extensions (3 min)

**Why this tab matters:** Extensions are third-party Copilot capabilities you install from the GitHub Marketplace. Bring `@docker`, `@stripe`, `@perplexity`, `@sentry` into Copilot Chat across every surface.

**What to say:**

> "A Copilot Extension is a packaged participant + tool set. Install from github.com/marketplace?type=apps&copilot_app=true. After install, you get an `@<extension>` participant in Chat — same UX as `@workspace` or `@github`.
>
> Examples worth knowing:
>
> - **@docker** — Dockerfile authoring, Compose help.
> - **@perplexity** — live web search with sources.
> - **@stripe** — pricing/checkout patterns.
> - **@mongodb** — query building, schema, Atlas ops.
> - **@octopus** — Octopus Deploy commands.
> - **@launchdarkly** — feature flag management.
> - **@datadog** — metrics, traces, logs.
> - **@pangea** — security policy checks.
>
> Two flavors:
>
> 1. **Skill-set extensions** — pre-built participants. Install, use.
> 2. **Agent extensions** — install your own; build on the Copilot Extensions SDK. The SDK lets you ship a participant your team only sees.
>
> Org governance: Business+ admins control which extensions are installable across the org. Shadow IT contained.
>
> Don't install all eight on day one. Pick one — the one for the system you query 10+ times a week."

**Demo:** github.com/marketplace → search 'copilot' → show the list. Open one (e.g. Perplexity). Show the install flow. In Chat: `@perplexity what changed in React 19.2?`.

**Audience moment:** Skip.

**Anticipated Q&A:**

- *"Can I write my own extension?"* — Yes. Copilot Extensions SDK in JS. Half a day for a working internal extension.
- *"Are extensions different from MCP servers?"* — Overlap. Extensions are the GitHub-marketplace, OAuth-flowed packaging. MCPs are the open-protocol layer. Many extensions ship MCP servers under the hood. From a user's POV: extensions = installable from github.com; MCPs = configured in `mcp.json`.

**Pitfall:** Conflating extensions with MCPs. They overlap but aren't identical. For internal use, MCP is simpler. For team / org distribution, an extension is better packaged.

**Transition:** "Tab 21: GitHub Spark — Copilot's most surprising new surface."

---

## 21 · GitHub Spark (3 min)

**Why this tab matters:** Spark is the AI app builder. Browser-based. Production-ready. From a single prompt, you get a deployable React/TS app. Pro+ feature; preview-quality but already real.

**What to say:**

> "GitHub Spark — `https://github.com/spark` (preview, Pro+ only) — is an AI app builder. Type a prompt. Spark generates a full-stack app: React + TypeScript frontend, optionally Next.js or full-stack with Azure Container Apps deploy. Browser-based — no local setup.
>
> Patterns:
>
> 1. Type a prompt: 'a recipe-saving app with tags and ratings'.
> 2. Spark scaffolds frontend + (optional) backend.
> 3. You see the live preview in the browser.
> 4. Iterate via chat: 'add a search bar', 'add Google auth'.
> 5. Deploy in one click — Azure Container Apps with a public URL.
>
> Use cases:
>
> - **Internal tools.** 'Quick UI for the on-call team to acknowledge alerts.'
> - **Prototypes for design review.** Faster than Figma + Vercel.
> - **Hackathon projects.** Production-quality scaffolding in 5 minutes.
> - **Onboarding demos.** Hand a candidate a Spark prompt; see how they extend.
>
> Honest critique: Spark is *not* for greenfield production-system work. The generated stack is opinionated (React/TS/Tailwind/Azure). It's amazing for the next 80% of internal-tool work; it'll feel constraining if you wanted to ship in Rust + Postgres + custom infra.
>
> Available on Pro+ ($39/mo) and Business+. Not on Pro or Free."

**Demo:** Open spark.github.com. Type one prompt. Show the generated app. Skip if Wi-Fi is iffy — screenshot fallback.

**Audience moment:** "Anyone here on Pro+? Open Spark this week. Build something tiny. Report back at the next workshop."

**Anticipated Q&A:**

- *"Can I run a Spark app locally?"* — Yes. Spark exposes a 'download' button that gives you the Git repo for the app. Run it locally, deploy where you like.
- *"What stack does Spark use?"* — React + TypeScript + Tailwind on the frontend. For full-stack: optionally Next.js or a Node API hosted on Azure Container Apps.

**Pitfall:** Treating Spark as a replacement for serious app development. It's a *prototype-and-internal-tool* surface, not a 10-year-codebase tool.

**Transition:** "Tab 22 — where the community ships everything we've covered."

---

## 22 · awesome-copilot (3 min)

**Why this tab matters:** Bookmark this tab. `github.com/github/awesome-copilot` is the curated community hub for instructions, prompts, agents, skills, MCPs, and chat modes. It's where you go to *not write things from scratch*.

**What to say:**

> "**github.com/github/awesome-copilot** — the community hub. GitHub-curated. Six categories:
>
> - **Custom instructions** — `.github/copilot-instructions.md` examples by stack (React, Django, .NET, Spring, etc.).
> - **Prompt files** — `/release-notes`, `/triage`, `/refactor-to-hooks`, `/migrate-classes-to-functional`, hundreds more.
> - **Custom agents** — `sre.agent.md`, `security.agent.md`, etc.
> - **Skills** — `a11y-audit`, `release-notes`, `migrations`.
> - **MCP servers** — community MCPs not on the official list.
> - **Chat modes** — packaged combinations.
>
> Search by tag (frontend, backend, security, devops, qa). Star the patterns. Copy into your repo.
>
> Update the site has full-text search and filters. Filter by language, framework, role.
>
> Use it as your starting point for any team-shared file. The first `copilot-instructions.md` you write should not be from scratch; it should be one from awesome-copilot, adapted to your repo."

**Demo:** Live walk of awesome-copilot. Pick one prompt file. Copy. Paste into the sample repo. Watch it work.

**Audience moment:** "Bookmark it. Star the repo. The next time you say 'I should write an instructions file', go here first."

**Anticipated Q&A:**

- *"Can I contribute?"* — Yes. PR-based. Standard awesome-list rules; quality over quantity.
- *"Are the entries vetted?"* — GitHub-curated, but community-submitted. Read the source before installing — same security mindset as any third-party content.

**Pitfall:** Forgetting it exists. Most teams write `copilot-instructions.md` from a blank page when a 90%-good template existed.

**Transition:** "Now the enterprise concerns. Tab 23."

---

## 23 · Enterprise (4 min)

**Why this tab matters:** This is the tab the room's CTO cares about. Governance, audit, content exclusion, IP indemnity, SSO, knowledge bases. Without this, Copilot doesn't pass procurement.

**What to say:**

> "Five concerns Enterprise solves.
>
> **One — content exclusion.** Repo-level or org-level. Block specified files (`.env*`, `secrets/`, custom paths) from being sent to the model. Ever. Both completions and chat respect it.
>
> **Two — IP indemnity.** GitHub's IP commitment: if a Copilot suggestion triggers a third-party copyright claim, GitHub indemnifies. Business+ tier.
>
> **Three — audit log.** Every Copilot interaction logged. Streamable to your SIEM (Splunk, Datadog, S3). Per-user, per-model, per-repo. Compliance teams love this.
>
> **Four — SSO / SAML / SCIM.** Tied to your IdP. User provisioning. Group-based access.
>
> **Five — knowledge bases.** Enterprise-only. Index your private docs (Notion, Confluence, internal wikis). Copilot Chat grounds answers in your *own* docs. The 'why does this team always do X?' answers come from your wiki, not the model's training data.
>
> Plus enterprise-only models — fine-tuned on your codebase if you have GHEC + opt-in.
>
> Pricing reality: Business is $19/user/mo. Enterprise is $39/user/mo + GHEC ($21/user/mo) — so the *real* enterprise per-seat cost is $60/mo. If you're at 1000 seats: $720K/year. The ROI math: 1 hour saved per developer per month covers it.
>
> The procurement playbook:
>
> 1. Pilot Business with one squad.
> 2. Measure productivity (PR throughput, issue resolution, cycle time).
> 3. Roll out to all squads.
> 4. Upgrade to Enterprise when knowledge bases or audit streaming become required."

**Demo:** github.com/<org>/settings/copilot — show the org-level controls if you have admin access on a sample org. Otherwise screenshot.

**Audience moment:** "Anyone here at a Fortune 500? Compliance constraints?" Take one. Map the constraint to the Enterprise feature that solves it.

**Anticipated Q&A:**

- *"HIPAA / SOC 2 / GDPR?"* — Business+ tiers offer SOC 2 Type 2. HIPAA via BAA on Enterprise. GDPR-compliant via EU data residency option. Always check with your compliance team.
- *"Does Copilot train on our code?"* — Business+ and Enterprise: never. Pro/Free: opt-out available in settings; default is also no training on customer code as of late 2024.

**Pitfall:** Enterprises blocking Copilot at the network layer because 'AI sends our code somewhere.' Content exclusion + Business tier covers most concerns. Educate procurement.

**Transition:** "Tab 24 — what shipped in the last 90 days that changes your stack."

---

## 24 · What's new (3 min)

**Why this tab matters:** Copilot ships fast. The feature you decided wasn't useful three months ago is probably good now.

**What to say:**

> "The big changes since January 2026:
>
> - **Apr 23, 2026 — GPT-5.5 in Copilot.** OpenAI's new frontier, same-day. 400K context, better multi-step reasoning.
> - **Apr 20 — Plans paused / Pro+ split.** New Pro/Pro+/Student sign-ups paused while moving to token-based billing. Existing users unaffected.
> - **Apr 20 — Live usage in IDE + CLI.** Premium-request counter in the status bar and CLI header. Stop guessing.
> - **Apr — Opus 4.7 promo.** 7.5x multiplier through April 30. Half-off the normal Opus rate for the highest-quality model.
> - **Apr — Copilot CLI: named sessions, faster rendering.** ~75% faster timeline + text rendering. Cleaner OAuth.
> - **Mar — Agent mode GA on JetBrains + Visual Studio.** No more VS Code-only.
> - **Mar — Agentic code review.** Full-project context. Hands fixes to cloud agent.
> - **Feb — Semantic code search.** Describe behavior, not filenames. 'Login bug' finds auth code.
> - **Feb — MCP on every surface.** IDE, CLI, cloud agent — one config story.
> - **Jan — Copilot CLI: agents, context, new installers.** `--allow-all-tools`, `/cwd`, `/add-dir`, standalone installers beyond npm.
> - **Jan — Spark full-stack templates.** React + TS full-stack with Azure deploy from one prompt.
> - **Dec 2025 — `.agent.md` personas.** Custom agents shipped.
> - **Dec — Coding agent on tagged issues.** `@copilot` on an issue → draft PR.
> - **Oct 2025 — awesome-copilot launches.** Community hub.
> - **Oct — Spec Kit v1.0.** Spec-driven workflow becomes stable.
> - **Oct — Autofix multi-language.** ~90% public-code coverage.
>
> Pick one this week. Try it. Don't try all sixteen."

**Demo:** Quick scroll of the timeline tab.

**Audience moment:** "Which one is most relevant to your role? Skim; flag one."

**Anticipated Q&A:** None expected.

**Pitfall:** None.

**Transition:** "Tab 25 — by role."

---

## 25 · By role (3 min)

**Why this tab matters:** Same tool, eight jobs. Helps people see themselves in the workflow.

**What to say:**

> "Eight roles. Same Copilot. Different power moves.
>
> **Frontend.** Agent mode in VS Code with `@workspace`. `frontend.agent.md` for React/Tailwind. Figma MCP for design-to-code. Playwright MCP to validate visually. Power: Figma frame → working component with tests.
>
> **Backend.** Copilot CLI for long refactors. Postgres MCP for safe read-only DB queries. Spec Kit for feature design. Autofix on PRs. Power: spec → endpoint → PR without leaving the terminal.
>
> **DevOps / SRE.** `@terminal` for CI / kubectl. `@github` to inspect Actions logs. Octopus extension. `sre.agent.md` with SLO guardrails. Power: failing CI → explained, patched, redeployed in one thread.
>
> **Security.** Autofix for CodeQL results. `security.agent.md` persona. Pangea extension. Agent PR review for diffs. Power: threat-model PRs at merge time, not weekly review.
>
> **Data / ML.** `/newNotebook` for scratch analysis. Gemini 3.1 Pro for multimodal data. MongoDB + Pinecone extensions. Jupyter agent mode. Power: parquet snapshot to dashboard in one session.
>
> **Engineering manager.** `@github` for PR throughput snapshots. Spec Kit reviews before kickoff. Mobile app for triage. Weekly awesome-copilot curation. Power: design intent shipped consistently across five squads.
>
> **PM.** `pm.agent.md` persona on spec drafts. Spec Kit `/specify`. Perplexity for competitive scans. github.com chat. Power: PRD with acceptance criteria matched to real code.
>
> **Designer / DX.** Figma MCP. Spark to prototype apps. Mermaid extension. Custom prompt files for component docs. Power: working prototype in the PR, not a Figma link."

**Demo:** Show one item from each role. Keep it fast.

**Audience moment:** "Which role are you? Watch the next tab — case study — for the playbook closest to your role."

**Anticipated Q&A:**

- *"My team is engineering and QA — same person."* — Pick patterns from each list that match the work, not the title.

**Pitfall:** Adopting all 12 patterns in your role at once. Pick three.

**Transition:** "Tab 26 — one rollout playbook."

---

## 26 · Case study (2 min)

**Why this tab matters:** Concrete > abstract. One realistic rollout makes the principles stick.

**What to say:**

> "Three guardrails every team eventually ships.
>
> One — **content exclusion + secret hygiene.** `.gitignore` plus `content_exclusion.yml` plus a CI step that scans diffs for secrets. Hour 1 of rollout.
>
> Two — **shared `.github/copilot-instructions.md`.** One canonical file. Versioned. Reviewed in PRs like any other code. Onboarding ritual: 'this is how Copilot works on this repo.' Day 1 of rollout.
>
> Three — **org-wide premium-request budget.** Set a monthly cap per user. Set up Slack alerts at 80%. Roll forward unspent budget if your plan supports it. Month 1 of rollout.
>
> Three small wins, in that order, in your first 30 days. That's the rollout playbook."

**Demo:** None — narrative tab.

**Audience moment:** "Which of those three would your team push back on?" Quick discussion.

**Anticipated Q&A:** None expected.

**Pitfall:** None.

**Transition:** "Tab 27. Resources, then close."

---

## 27 · Resources + close (2 min)

**Why this tab matters:** Bookmark links. Walk-out path forward.

**What to say:**

> "On the resources tab: official docs, this site (which you can come back to), the GitHub repo (which is where this site is hosted), the awesome-copilot hub, the GitHub Copilot Trust Center, the GitHub Discussions for Copilot.
>
> Final line — and this is the only thing I want you to remember from this session:
>
> *You now have a teammate who works in your editor, your terminal, and your cloud — and lives where your code already lives. The work between today and being productive is — one `.github/copilot-instructions.md`, one prompt file, one MCP, one custom agent. Do that this week.*
>
> Thank you. Questions?"

**Demo:** None.

**Audience moment:** None.

**Anticipated Q&A:** All of Q&A below.

---

## Q&A (10 min)

Pre-prepared answers for the 10 most likely questions:

**1. "How does Copilot compare to Claude Code, Codex CLI, or Cursor?"**

Different shapes. Copilot is editor-native + GitHub-integrated, the most-deployed by an order of magnitude, easiest to roll out in enterprise, broadest editor footprint. Claude Code is a CLI-native agent — better for terminal-heavy refactors, MCP-rich workflows, and engineers who live in a terminal. Codex CLI is OpenAI's parallel — newer, simpler, fast. Cursor is a VS Code fork — owns the IDE, opinionated, polished single-tool experience. Many teams run two: Copilot (because it's already there) plus Claude Code or Codex (for terminal-heavy work). Cursor competes with VS Code itself.

**2. "Is my code sent to OpenAI / Anthropic / Google?"**

Yes — for the prompt context. The model providers process the prompt. GitHub does not train on Business / Enterprise customer code (contractual). Pro/Free can opt out of training in settings. Content exclusion blocks specific files from being sent at all (Business+).

**3. "Can it run offline?"**

No. Copilot needs network access to the model providers. There is no local-only Copilot.

**4. "Does Copilot edit my git history?"**

Only when you let it. In Agent mode it can run `git` commands; you see each one and can deny. The cloud agent commits to its own branch. Default is propose, you approve.

**5. "How do I roll this out across a team?"**

Three steps. (1) Shared `.github/copilot-instructions.md`. (2) Two or three prompt files in `.github/prompts/`. (3) Org settings: content exclusion + audit log + premium-request cap. See tab 26.

**6. "What about secrets — API keys, .env files?"**

Add `.env*` to gitignore (already standard). Add a content-exclusion entry on Business+. Use `gh secret` for CI secrets. Never put API keys inline; use environment variables.

**7. "Can I use Copilot in regulated environments (HIPAA / SOC 2 / GDPR)?"**

Business: SOC 2 Type 2. Enterprise + BAA: HIPAA. GDPR-compliant via EU data residency. Always check with compliance.

**8. "What's the learning curve?"**

Hour 1 — install and use completions. Day 1 — try Edit and Agent mode on one task. Week 1 — write a `.github/copilot-instructions.md`. Week 2 — write a prompt file. Week 3 — install an MCP. Week 4 — try Spec Kit. Most engineers are productive on Day 1, fluent by Week 3.

**9. "How does it handle very large repos?"**

`@workspace` does RAG — semantic search to pull only relevant files. `#codebase` widens the net. The cloud agent has higher context budgets. For monorepos with millions of LOC, scope to the relevant directory with `/cwd` and `/add-dir`.

**10. "What if Copilot makes a destructive change?"**

In Agent mode, every tool call is gated — you see commands before they run. Custom agent personas can lock down which tools can run. The cloud agent runs in an ephemeral container, on its own branch — your main is safe. Git is your friend; revert if needed. The combination of these has caught every "oh no" moment I've seen.

---

## Post-session

Send to attendees:

- Live tutorial URL
- HANDOUT.md
- COMMANDS_CHEATSHEET.md
- A 1-week follow-up email with: "Did you write `.github/copilot-instructions.md`? Did you write a prompt file? Did you install an MCP? Did you assign one issue to `@copilot`?"

The follow-up is what converts attendance into adoption. Without it, retention drops 70%.
