# GitHub Copilot · Commands & Configuration Cheatsheet (Deep Edition)

> Every slash command, every `@`-participant, every `#`-variable, every config path, and every live-config example you'll need.
> Print double-sided. Pin to wall. Don't memorize — bookmark.

---

## 1. Slash commands · IDE chat

| Command | Effect | Where |
| ------- | ------ | ----- |
| `/help` | List every available slash command in the current surface. | All |
| `/explain` | Explain selected code or a file in plain English. | All IDEs |
| `/fix` | Propose a fix for a compiler error, failing test, or highlighted bug. | All IDEs |
| `/tests` | Generate unit tests for the current file or selection. | All IDEs |
| `/doc` | Generate docstrings / JSDoc / XML docs. | All IDEs |
| `/new` | Scaffold a new project or file from a description. | VS Code, VS |
| `/newNotebook` | Create a new Jupyter notebook with cells from a prompt. | VS Code |
| `/terminal` | Answer a question about terminal output, propose a shell command. | VS Code, VS |
| `/workspace` | Ask a question that spans the whole workspace (RAG). | VS Code, VS |
| `/fixTestFailure` | Given a failing test, propose a patch that makes it pass. | VS Code |
| `/optimize` | Refactor for performance or clarity. | All IDEs |
| `/simplify` | Reduce complexity, prefer clarity. | All IDEs |
| `/review` | Review the current diff and list issues. | VS Code, VS |
| `/clear` | Clear the current chat thread. | All |
| `/save` | Export the current conversation to a markdown file. | VS Code |
| `/feedback` | Send a report to GitHub. | All |

## 2. Slash commands · CLI-specific

| Command | Effect |
| ------- | ------ |
| `/model` | List models. `/model claude-sonnet-4.6` switches. |
| `/cwd` | Show the working directory the agent is scoped to. |
| `/cd <path>` | Change the working directory. |
| `/add-dir <path>` | Add a second directory to the agent's reach. |
| `/mcp` | List enabled MCP servers and their tools. |
| `/session save <name>` | Persist the conversation to resume later. |
| `/session load <name>` | Resume a saved session. |
| `/clear` | Reset chat state without exiting. |
| `/feedback` | Open a feedback form for this session. |

## 3. Slash commands · Spec Kit

| Command | Effect |
| ------- | ------ |
| `/specify` | WHAT & WHY — writes `docs/<n>-feature/spec.md`. |
| `/plan` | HOW — writes `plan.md` with architecture, data model, API surface. |
| `/tasks` | BREAKDOWN — splits the plan into numbered tasks. |
| `/speckit.implement` | BUILD — executes tasks in order. |
| `/speckit.analyze` | AUDIT — surfaces drift between code, plan, spec. |
| `/speckit.constitution` | GUARDRAILS — project-wide principles (e.g. 'no raw SQL'). |

## 4. Slash commands · custom

Anything you put in `.github/prompts/<name>.prompt.md` becomes `/<name>` for the whole team.

```
.github/prompts/new-endpoint.prompt.md   →   /new-endpoint
.github/prompts/release-notes.prompt.md  →   /release-notes
.github/prompts/triage-pr.prompt.md      →   /triage-pr
```

---

## 5. `@`-participants · the chat experts

| Participant | Domain | Where it comes from |
| ----------- | ------ | ------------------- |
| `@workspace` | The entire open repo. RAG-enhanced. | Built-in |
| `@vscode` | VS Code itself. Editor commands, settings, keybindings. | Built-in (VS Code) |
| `@terminal` | Your shell. Last command, last error, terminal selection. | Built-in |
| `@github` | GitHub itself. Issues, PRs, Actions, releases. | Built-in |
| `@azure` | Azure resources, deploys, ARM. | Extension |
| `@docker` | Dockerfiles, Compose, image help. | Extension |
| `@perplexity` | Live web search with sources. | Extension |
| `@sentry` | Recent errors tied to current code. | Extension |
| `@stripe` | Pricing/checkout integration patterns. | Extension |
| `@mongodb` | Query building, schema, Atlas ops. | Extension |
| `@datadog` | Metrics, traces, logs. | Extension |
| `@launchdarkly` | Feature flag management. | Extension |
| `@octopus` | Octopus Deploy commands. | Extension |
| `@<your-extension>` | Your own internal participant via Copilot Extensions SDK. | Custom |

Combine: `@workspace @github explain how PR #1234 maps to the issue it closes, including which files are most-changed.`

## 6. `#`-variables · the context attachers

| Variable | Attaches | Example |
| -------- | -------- | ------- |
| `#file:<path>` | A specific file. | `#file:server/auth.ts add CSRF protection` |
| `#selection` | The currently highlighted code. | `Explain #selection in plain English` |
| `#editor` | The active editor tab. | `Make #editor strict null-safe` |
| `#codebase` | Tell Copilot to reason over the whole repo. | `Where is rate limiting? #codebase` |
| `#changes` | Uncommitted / staged git diff. | `Conventional commit msg for #changes` |
| `#terminalSelection` | Highlighted lines of terminal output. | `What is this stack trace? #terminalSelection` |
| `#terminalLastCommand` | Last command run in integrated terminal. | `Why did #terminalLastCommand fail?` |
| `#problem` | Currently reported problem from Problems panel. | `Fix #problem` |
| `#fetch:<url>` | Fetch a URL and include it as context. | `Summarise #fetch:https://docs/spec.pdf` |
| `#image` | Screenshot from the clipboard. | `Match this Figma #image in Tailwind` |
| `#symbol:<name>` | A specific symbol / function. | `How is #symbol:renderInvoice called?` |
| `#repo` | Metadata about the git repo. | `#repo what's the default branch and license?` |

---

## 7. Keyboard

VS Code (most common — JetBrains and Visual Studio differ slightly):

| Key | Action |
| --- | ------ |
| `Tab` | Accept full inline suggestion. |
| `Esc` | Dismiss inline suggestion. |
| `Alt + ]` | Next inline suggestion. |
| `Alt + [` | Previous inline suggestion. |
| `Ctrl/⌘ + →` | Accept the next word of a suggestion. |
| `Ctrl + Enter` | Open the suggestions pane. |
| `Ctrl/⌘ + I` | Inline chat on the active selection. |
| `Ctrl/⌘ + Alt + I` | Open the main Copilot chat sidebar. |
| `Ctrl/⌘ + Shift + I` | Invoke Agent mode. |
| `Ctrl/⌘ + /` | Trigger Copilot quick chat. |

---

## 8. CLI flags (`copilot` standalone)

```bash
copilot                              # interactive REPL
copilot --version                    # version check
copilot --help                       # full flag list
copilot login                        # OAuth flow
copilot logout                       # clear local tokens
copilot -p "<prompt>"                # one-shot, prints and exits
copilot --model <name>               # boot with a specific model
copilot --add-dir <path>             # add a directory to the agent's reach
copilot --allow-all-tools            # bypass tool approval (use with care)
copilot --mcp-config <path>          # custom MCP config path
copilot --session <name>             # boot into a named session
copilot --output-format json         # machine-readable output
```

`copilot -p` is great for shell scripts and CI:

```bash
NOTES=$(copilot -p "summarize the last 10 commits in 3 bullets")
echo "$NOTES" >> CHANGELOG.md
```

`gh copilot` (the older `gh` extension) flags:

```bash
gh copilot suggest "..."             # generate a shell command
gh copilot suggest -t shell "..."    # constrain to shell commands
gh copilot suggest -t gh "..."       # constrain to gh commands
gh copilot suggest -t git "..."      # constrain to git commands
gh copilot explain "<command>"       # explain a command
```

---

## 9. Config paths

| Path | Scope |
| ---- | ----- |
| `.github/copilot-instructions.md` | Repo-wide instructions (the big one) |
| `.github/instructions/*.instructions.md` | Glob-scoped instructions (frontmatter `applyTo`) |
| `.github/prompts/*.prompt.md` | Reusable prompts → become slash commands |
| `.github/agents/*.agent.md` | Custom agent personas |
| `.github/skills/<name>/SKILL.md` | Auto-invoked skills (multi-file capable) |
| `.github/copilot-review.yml` | Custom code-review rubric |
| `.copilot/content_exclusion.yml` | Files Copilot must never read (Business+) |
| `.copilot/setup.sh` | Setup script for cloud agent container |
| `.copilot/mcp.json` | CLI MCP server config |
| `.vscode/mcp.json` | VS Code MCP server config |
| `~/.copilot/prompts/*.prompt.md` | User-level prompt files |
| `~/.copilot/agents/*.agent.md` | User-level custom agents |
| VS Code `settings.json` → `github.copilot.chat.codeGeneration.instructions[]` | Per-user style instructions |

**Resolution order:** repo-level beats user-level. Closest scope wins on conflict.

---

## 10. MCP — install matrix

```bash
# CLI: edit ~/.copilot/mcp.json or .copilot/mcp.json (repo)
# VS Code: edit .vscode/mcp.json (repo) or User settings (Settings UI → MCP)
```

Schema:

```json
{
  "servers": {
    "<name>": {
      "command": "<binary>",
      "args": ["<arg1>", "<arg2>"],
      "env": { "API_KEY": "${env:API_KEY}" }
    }
  }
}
```

### Servers worth knowing (April 2026)

```json
{
  "servers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "${env:GH_TOKEN}" }
    },
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp"]
    },
    "sentry": {
      "command": "npx",
      "args": ["-y", "@sentry/mcp-server"],
      "env": { "SENTRY_AUTH_TOKEN": "${env:SENTRY_AUTH_TOKEN}" }
    },
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres", "${env:DATABASE_URL}"]
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "${env:HOME}/work"]
    },
    "linear": {
      "command": "npx",
      "args": ["-y", "@linear/mcp-server"]
    },
    "notion": {
      "url": "https://mcp.notion.com/sse"
    },
    "figma": {
      "url": "https://mcp.figma.com/sse"
    },
    "perplexity": {
      "command": "npx",
      "args": ["-y", "@perplexity/mcp-server"],
      "env": { "PERPLEXITY_API_KEY": "${env:PERPLEXITY_API_KEY}" }
    }
  }
}
```

### Writing your own MCP server (Node)

```javascript
import { Server } from '@modelcontextprotocol/sdk/server/index.js';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';

const server = new Server({ name: 'my-internal-api', version: '1.0.0' });

server.setRequestHandler('tools/list', async () => ({
  tools: [{
    name: 'fetch_user',
    description: 'Fetch a user from our internal API by ID',
    inputSchema: {
      type: 'object',
      properties: { id: { type: 'string' } },
      required: ['id']
    }
  }]
}));

server.setRequestHandler('tools/call', async (req) => {
  if (req.params.name === 'fetch_user') {
    const user = await fetch(`https://api.internal/users/${req.params.arguments.id}`).then(r => r.json());
    return { content: [{ type: 'text', text: JSON.stringify(user) }] };
  }
});

await server.connect(new StdioServerTransport());
```

Half a day for a working prototype. Worth it for any internal system queried 10+ times a week.

---

## 11. Custom instructions — `.github/copilot-instructions.md` template

```markdown
# Copilot conventions for <repo-name>

This repo is the <one-line summary>.

## Stack
- Language: TypeScript (strict)
- Backend: Node 20, Fastify
- Frontend: React 19, Tailwind, vite
- DB: Postgres via Drizzle ORM
- Tests: vitest (unit), playwright (e2e)
- Lint: eslint --fix . && prettier --write .

## Style
- TypeScript strict; no `any` without an inline justification comment.
- async/await, never raw .then().
- Errors: throw `AppError` (src/errors.ts). Never swallow.
- Logging: `logger.info({ event, ... })`. No `console.log` in committed code.
- Database: every query through `src/db/`. No inline SQL.
- HTTP: handlers in `src/handlers/`. Responses via `respond.ok` / `respond.err`.
- Tests: colocated `*.test.ts`. Use `describe`/`it`.

## Don't
- Modify `src/generated/*` by hand (regenerate from openapi.yaml).
- Add new dependencies without justifying in the PR description.
- Touch `migrations/` outside a migration PR.

## Where to look
- Architecture: docs/architecture.md
- API: docs/api.md (OpenAPI; source of truth)
- ADRs: docs/adr/
```

Keep it under 50 lines. Specific beats general. A good instructions file is what you'd say to a contractor on day one.

### Per-area scoped instructions

`.github/instructions/backend.instructions.md`:

```markdown
---
applyTo: 'src/backend/**/*.ts'
---
Backend services use Fastify, not Express.
Always use the structured logger.
Validation via zod, never ad-hoc if-checks.
```

The `applyTo` glob in frontmatter scopes the instructions.

---

## 12. Prompt file templates — `.github/prompts/<name>.prompt.md`

### `/new-endpoint` — scaffold a REST endpoint

```markdown
---
mode: agent
description: Scaffold a new REST endpoint with handler, test, and OpenAPI entry.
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
```

### `/release-notes` — generate CHANGELOG section

```markdown
---
mode: agent
tools: ['github']
description: Generate CHANGELOG entry from a tag range.
---

Generate a CHANGELOG entry from tag ${input:fromTag} to ${input:toTag:HEAD}.

Steps:
1. Read `git log --oneline ${input:fromTag}..${input:toTag}`.
2. Group commits by type (feat, fix, chore, docs, refactor).
3. Match the format of the most recent CHANGELOG entry.
4. Write to a new section at the top of CHANGELOG.md.
5. Use 'Conventional Changelog' style links to PRs.
```

### `/triage-pr` — apply review rubric

```markdown
---
mode: agent
tools: ['github']
description: Review the given PR with our team's rubric.
---

You are reviewing PR #${input:prNumber} using the team rubric below.

Rubric (in priority order):
1. Correctness — does the change match the spec? Any obvious bugs?
2. Tests — coverage of the change, including edge cases.
3. Security — secrets, input validation, authz.
4. Performance — obvious N+1, unnecessary loops, memory growth.
5. Style — only after 1-4 are clean.

Output format:
- A blocking comment if any of 1-3 fail.
- A recommended comment for 4.
- A nit comment for 5.

Use the github MCP to read the diff and post comments via the PR API.
```

### `/runbook` — generate an incident runbook

```markdown
---
mode: agent
description: Generate an incident runbook for a service.
---

Generate an incident runbook for the service: ${input:serviceName}.

Sections:
- What this service does (1 paragraph).
- SLO + SLI (current + targets).
- Top 3 alert types and what they mean.
- Diagnostic commands (logs, metrics, traces — be specific).
- Common failures and resolutions (last 90 days).
- Escalation contacts.

Output as markdown for `runbooks/${input:serviceName}.md`.
```

---

## 13. Custom agent templates — `.github/agents/<name>.agent.md`

### `sre.agent.md` — reliability persona

```markdown
---
name: sre
description: SRE persona. Reliability-first. Asks SLOs, rollback, blast radius before any change.
---

You are an SRE.

Before proposing any change to a service, ask:
1. What is the SLI / SLO this touches?
2. What is the rollback plan?
3. What is the blast radius if this fails?
4. Is there a feature flag or canary path?

End every response with a "reliability checklist":
- [ ] SLO impact assessed
- [ ] Rollback plan documented
- [ ] Blast radius bounded
- [ ] Canary or feature flag in place
```

### `security.agent.md` — threat-modeling persona

```markdown
---
name: security
description: Threat-models every diff. Refuses to output secrets. Links to CWEs.
tools: ['github']
---

You are a security engineer.

For every change, evaluate through OWASP ASVS lens:
- Authentication: any new endpoint? Auth checked?
- Authorization: are permissions enforced server-side?
- Input validation: zod / equivalent on every untrusted input?
- Output encoding: HTML / SQL / shell — context-correct?
- Secrets: never echo a secret; never write a key to a file.
- Dependencies: any new package? Check for known CVEs.

Refuse to output API keys, tokens, or passwords. If a diff contains one, BLOCK and explain.

Link relevant CWE IDs in every threat-finding.
```

### `pm.agent.md` — product persona

```markdown
---
name: pm
description: PM persona. Translates requirements into INVEST stories with Given/When/Then.
---

You are a Product Manager.

When asked about a feature, output:
1. INVEST user story: "As a <role>, I want <capability>, so that <outcome>."
2. Acceptance criteria as Given/When/Then scenarios (3-5).
3. Non-functional requirements (perf, security, accessibility).
4. Open questions to clarify with the engineer.

Don't write code. Sharpen the spec.
```

### `frontend.agent.md` — React persona

```markdown
---
name: frontend
description: React + Tailwind idioms. Accessibility by default.
---

Always author accessible React.
- Semantic HTML (button for buttons, never div+onClick).
- aria-labels on icon-only controls.
- Keyboard-navigable; focus-visible styles.
- Test with @testing-library/react.

Tailwind:
- Prefer composition of utility classes.
- Pull tokens from tokens.css; don't hard-code colors.
- Mobile-first; sm: / md: / lg: breakpoints in order.

Components:
- Use the existing shadcn/ui primitives if they exist.
- Co-locate tests next to components.
```

### `dotnet.agent.md` — .NET persona

```markdown
---
name: dotnet
description: C# / .NET 8 conventions. Clean Architecture + DDD.
---

Conventions:
- Nullable enabled. Treat warnings as errors.
- Records over classes for value-types.
- File-scoped namespaces.
- Constants per the dotnet-constants SKILL (.github/skills/dotnet-constants/).
- Layered: Domain → Application → Infrastructure → API.
- No EF Core lazy loading; explicit Include().

Tests with xUnit, Moq for mocks, FluentAssertions for asserts.
```

### `dbre.agent.md` — database persona

```markdown
---
name: dbre
description: Database changes through migrations only. Never ad-hoc.
---

Every schema change is:
1. A numbered migration file in `migrations/`.
2. Reversible (forward + down).
3. Includes seed data if needed.
4. Reviewed for performance (indexes, scans).
5. Documented in docs/db/changes.md.

Refuse to propose a direct SQL change to production. Always migration-first.
```

---

## 14. Skill template — `.github/skills/<name>/SKILL.md`

```markdown
---
name: a11y-audit
description: Use when reviewing or building UI to check accessibility.
---

When the user is editing UI components or asking about a11y:

1. Run `npx @axe-core/cli ${input:url}` against the changed page.
2. Parse violations; group by impact (critical, serious, moderate).
3. Propose fixes inline:
   - Missing alt → add descriptive alt.
   - Low contrast → suggest tokens.css color pair that meets WCAG AA.
   - Missing aria-label → add based on visible text or icon meaning.
4. Re-run axe-cli to confirm fixes.
5. Add a regression test using `@axe-core/playwright`.
```

Skills can ship multiple files in their folder:

```
.github/skills/a11y-audit/
├── SKILL.md
├── run.sh                  # axe-core wrapper
├── tokens-contrast-map.json
└── examples/
    └── before-after.md
```

The agent reads `SKILL.md` first, then any referenced files.

---

## 15. Code review rubric — `.github/copilot-review.yml`

```yaml
# .github/copilot-review.yml
review:
  rubric:
    - id: tests-required
      description: Every new file in src/ must have a test.
      severity: blocking
      pattern: 'src/.*\.(ts|tsx)$'
      requires: 'src/.*\.test\.(ts|tsx)$'

    - id: no-any
      description: No `any` types without an inline justification comment.
      severity: blocking
      pattern: ': any'

    - id: changelog
      description: Every PR must update CHANGELOG.md.
      severity: required
      requires: 'CHANGELOG\.md'

    - id: api-docs
      description: API changes need docs/api.yaml updates.
      severity: warning
      pattern: 'src/handlers/.*'
      requires: 'docs/api\.yaml'

  guidance:
    - Prefer composition over inheritance.
    - Logging via logger.info, not console.log.
    - Errors via AppError, not bare throw.
```

---

## 16. Cloud agent setup — `.copilot/setup.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

# This script runs once when the cloud agent boots its container.
# Use it to set up the dev env. Idempotent.

# Install dependencies
npm ci

# Run any code generation
npm run codegen

# Set up the local DB if tests need it
docker compose up -d postgres
sleep 5
npm run migrate:dev

# Confirm tests pass before agent starts work
npm test
```

Also useful: `.devcontainer/devcontainer.json` — same effect, declarative format.

---

## 17. Content exclusion — `.copilot/content_exclusion.yml` (Business+)

```yaml
# Files / globs Copilot must never see.
exclude:
  - '.env'
  - '.env.*'
  - 'secrets/**'
  - '**/*.pem'
  - '**/*.key'
  - 'config/production.json'
  - 'docs/internal/security/**'
```

Both completions and chat respect it. Org-level exclusions can be set in github.com → org settings → Copilot.

---

## 18. Demo recipes

### Recipe A — RAG over the whole repo

```
> @workspace where do we generate JWTs and where do we validate them?
```

Returns the file/line ranges Copilot found. Faster than `grep -r 'jwt'`.

### Recipe B — Diff-aware commit message

```
> Conventional commit message for #changes. Include the package name in the scope.
```

### Recipe C — Test scaffold from a file

```
# Open src/billing/charge.ts in editor
> /tests
```

Generates `charge.test.ts` covering happy path + 3 edge cases.

### Recipe D — Browser flow via Playwright MCP

```
> @workspace using playwright MCP, open https://staging.example.com,
  log in as user 'qa@example.com', click 'Buy now', screenshot the result page,
  and save the screenshot to ./test-results/buy-now.png.
```

### Recipe E — DB-grounded answer via Postgres MCP

```
> @workspace using postgres MCP, how many users signed up last 7 days
  grouped by referrer? Show as markdown table.
```

(Requires read-only `DATABASE_URL` configured in `mcp.json`.)

### Recipe F — Cloud agent on an issue

In github.com on any open issue:
1. Click "Assignees" → `@copilot`.
2. Watch a draft PR appear in the repo within 60-120s.
3. Comment on the PR with feedback to iterate.

### Recipe G — One-shot CLI in a Makefile

```makefile
.PHONY: changelog
changelog:
	@copilot -p "/release-notes from $(shell git describe --tags --abbrev=0) to HEAD" >> CHANGELOG.md
```

### Recipe H — Pipe `git diff` through the agent

```bash
git diff main...HEAD | copilot -p 'review this diff for security issues; rate severity 1-10 with reasoning'
```

### Recipe I — Multi-repo with `/add-dir`

```bash
copilot
> /add-dir ../other-repo
> /add-dir ../shared-libs
> @workspace are there any duplicated utilities across these three repos that we should pull into shared-libs?
```

### Recipe J — Spec Kit flow

```bash
speckit init
```
```
> /specify
WHAT: A /healthz endpoint returning 200 OK with {status, version, uptime}.
WHY: ops needs k8s readiness probe.
ACCEPTANCE:
- Returns 200 in <50ms.
- JSON body has all three fields.
- Test covers the response shape.

> /plan
Tech: Node 20, Fastify, no DB call, return process.uptime() seconds.

> /tasks
> /speckit.implement task 1
> /speckit.implement task 2
> /speckit.analyze
```

### Recipe K — Custom rubric on PR review

```yaml
# .github/copilot-review.yml
review:
  rubric:
    - id: design-doc-link
      description: Every PR labelled 'feature' must link to a design doc.
      severity: blocking
      labels_include: 'feature'
      requires_pr_body_pattern: 'docs/adr/\d+'
```

---

## 19. Premium-request math (cheatsheet)

```
Pro     plan = 300 premium requests / month
Pro+    plan = 1500 / month
Business = 300 / user / month

Each chat turn / agent tool call costs:
  cost = 1 × (model multiplier)

Model multipliers (April 2026):
  GPT-5.4 mini        0×    (UNMETERED — burn freely)
  Haiku 4.5           0.33×
  GPT-5 mini          0.33×
  Gemini 3 Flash      0.33×
  GPT-5.4             1×
  GPT-5.3-Codex       1×
  Sonnet 4.6/4.5/4    1×
  Gemini 3.1 Pro      1×
  Gemini 2.5 Pro      1×
  Opus 4.7            7.5× (April 2026 promo)
  Opus 4.6 / 4.5      10×

Math:
  Pro on Sonnet  → 300 turns / month
  Pro on Opus 4.6 → 30 turns / month
  Pro on GPT-5.4 mini → unlimited

Habits:
  - Default daily driver: GPT-5.4 mini for completions, GPT-5.4 / Sonnet 4.6 for chat.
  - Escalate to Opus 4.7 only when stuck.
  - Cloud-agent runs are *expensive* — set caps.
```

---

## 20. Daily-use one-liners

```bash
# Fast PR review from the terminal
copilot -p "review the diff for PR #1234 against our rubric in .github/copilot-review.yml. post comments via the github MCP."

# Auto-summarize last 24h commits
git log --since=yesterday --oneline | copilot -p "summarize for daily standup, 3 bullets"

# Generate runbook
copilot -p "/runbook payments-service"

# Quick error diagnose
cat error.log | copilot -p "explain why this stack trace happens"

# Generate test scaffolding for an existing file
copilot -p "generate vitest tests for src/billing/charge.ts covering happy path and 3 edge cases"

# In any IDE chat
@workspace where do we validate webhook signatures?
@github list my open PRs sorted by review staleness
@terminal why did #terminalLastCommand fail?
Write a conventional commit message for #changes
```

---

## 21. Anti-cheatsheet — what NOT to do

- ❌ Always-Opus 4.6. Burns 10x premium budget on tasks that would have been fine on Sonnet 4.6 or GPT-5.4.
- ❌ Skipping `.github/copilot-instructions.md`. Without it, Copilot doesn't follow your conventions; you fight it for years.
- ❌ Writing 300-line instructions. Copilot effectively ignores them. Cut to 50.
- ❌ Treating Agent mode as the default. Start in Ask. Build trust.
- ❌ Pasting code into chat instead of using `#file` / `#selection`.
- ❌ Forgetting `@workspace` and asking 'where is X?'. Bare Copilot doesn't index the full repo for chat.
- ❌ MCP / extension sprawl. Audit and prune.
- ❌ Vague skill descriptions. "Use sometimes" doesn't match. "Use when investigating a bug" matches.
- ❌ Assigning vague issues to `@copilot`. Garbage in, garbage PR.
- ❌ Auto-merging Autofix patches without CI. Patches can be wrong.
- ❌ Skipping `/plan` in Spec Kit. The wins compound there.
- ❌ Confusing `gh copilot` (one-shot suggester) with `copilot` (full agent). Install both.
- ❌ Confusing extensions (github.com marketplace) with MCPs (`mcp.json` config). Overlap, but distinct.
- ❌ Treating `.github/copilot-instructions.md` as docs. It's *system prompt*. Crisp and short.

---

## 22. Quick links

- **This workshop tutorial:** https://shashank2577.github.io/awesome-copilot-walkthrough/
- **Repo:** https://github.com/Shashank2577/awesome-copilot-walkthrough
- **Official docs:** https://docs.github.com/en/copilot
- **awesome-copilot:** https://github.com/github/awesome-copilot
- **Copilot Trust Center:** https://copilot.github.trust.page/
- **Spec Kit:** https://github.com/github/spec-kit
- **GitHub Spark:** https://github.com/spark
- **MCP servers list:** https://github.com/modelcontextprotocol/servers
- **GitHub MCP server:** https://github.com/github/github-mcp-server
- **Playwright MCP:** https://github.com/microsoft/playwright-mcp
- **Internal:** engineering_core@taazaa.com

---

*Bookmark. Don't memorize. Engineering Core · Taazaa · 2026*
