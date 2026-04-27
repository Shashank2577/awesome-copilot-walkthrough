# awesome-copilot-walkthrough

A 2-hour, hands-on field guide to **GitHub Copilot** — the most-deployed AI pair programmer (~$2B ARR), now an agentic coding companion across every editor that matters.

> **Live site:** https://shashank2577.github.io/awesome-copilot-walkthrough/

This repo hosts a single-page interactive tutorial (`index.html`) that walks through every surface of GitHub Copilot: the editor integrations (VS Code, Visual Studio, JetBrains, Xcode, Vim/Neovim, Eclipse), the Copilot CLI, copilot.com cloud, plans and premium-request math, the model picker (GPT, Claude, Gemini), the three chat modes (Ask / Edit / Agent), slash commands, chat participants, context variables, custom instructions, prompt files, custom agents, skills, MCP, the cloud coding agent, agentic code review, Autofix, Spec Kit, Copilot Extensions, GitHub Spark, the awesome-copilot community hub, and Enterprise governance. It is designed to be projected during a live workshop while a presenter narrates and demos against a real install.

## What's inside

| File | Purpose |
| ---- | ------- |
| `index.html` | The full interactive tutorial (27 tabs). Open in any modern browser. |
| `docs/SESSION_SCRIPT.md` | Minute-by-minute presenter script for a 2-hour workshop. |
| `docs/HANDOUT.md` | Attendee handout — install steps, mental models, mode-picker, week-by-week first month. |
| `docs/COMMANDS_CHEATSHEET.md` | Slash commands, @-participants, #-variables, instructions/prompts/agents templates, MCP servers, demo recipes, anti-cheatsheet. |
| `.nojekyll` | Tells GitHub Pages to serve the file as-is (no Jekyll build). |

## How to run the workshop

1. **Before the session** — share the live URL with attendees. Ask them to (a) install the Copilot extension in their editor of choice (`ext install GitHub.copilot` for VS Code, JetBrains plugin, etc.), (b) sign in to GitHub, and (c) confirm they can see the Copilot icon in their status bar. Free tier is enough for 80% of the demos; Pro ($10/mo) unlocks agent mode and all premium models.
2. **During the session** — project `index.html` and follow `docs/SESSION_SCRIPT.md`. Each tab in the top nav corresponds to one section of the script.
3. **After the session** — distribute `docs/HANDOUT.md` and `docs/COMMANDS_CHEATSHEET.md`.

## The 27 tabs at a glance

What · Surfaces · Plans · Models · Chat modes · Agent loop · Slash commands · Participants · Variables · Instructions · Prompt files · Custom agents · Skills · MCP · Copilot CLI · Cloud agent · Code review · Autofix · Spec Kit · Extensions · Spark · awesome-copilot · Enterprise · What's new · By role · Case study · Resources

## Local preview

```bash
git clone https://github.com/Shashank2577/awesome-copilot-walkthrough.git
cd awesome-copilot-walkthrough
python3 -m http.server 8080
# open http://localhost:8080
```

## Sister repos

This is the GitHub Copilot companion to:

- [`awesome-claude-code-walkthrough`](https://github.com/Shashank2577/awesome-claude-code-walkthrough) — Claude Code (CLI-native agent).
- [`awesome-cursor-walkthrough`](https://github.com/Shashank2577/awesome-cursor-walkthrough) — Cursor (AI-native editor).
- [`awesome-codex-walkthrough`](https://github.com/Shashank2577/awesome-codex-walkthrough) — OpenAI Codex CLI.

Same shape, different tool. Most engineers run two or three of these together — Copilot in the editor for inline + agent flow, Claude Code or Codex in a terminal split for heavy refactors, Cursor for full-IDE replacement.

## Honest positioning

GitHub Copilot is the most-deployed AI coding tool in the world. It's tightly integrated with GitHub (issues, PRs, Actions, Code Scanning), it has the broadest editor footprint (VS Code, Visual Studio, all JetBrains IDEs, Xcode, Vim/Neovim, Eclipse), and it's billed through GitHub — which makes it the path of least resistance inside enterprise. Agent mode shipped *later* than Claude Code and Codex, but as of April 2026 it is feature-competitive in flagship surfaces (VS Code, JetBrains, Visual Studio) and is the only agent that ships natively in Xcode.

If you're already on GitHub, Copilot is the cheapest tool to roll out and the easiest to govern. If you also want a CLI-native agent for terminal-heavy work, run Claude Code or Codex alongside.

## Credits

Made with ♥ by Engineering Core · engineering_core@taazaa.com
