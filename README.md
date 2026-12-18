# ai-plugins

A collection of AI agent skills and slash commands for day-to-day software development. These plugins supercharge your AI coding assistant with structured workflows for feature development, code review, PR comment resolution, and Jira integration.

Built on the open [Agent Skills](https://agentskills.io) standard — works with **Claude Code**, **Cursor**, and any editor that supports the standard.

## Table of Contents

- [Installation](#installation)
  - [Claude Code](#claude-code)
  - [Cursor](#cursor)
- [Updating](#updating)
  - [Claude Code](#claude-code-1)
  - [Cursor](#cursor-1)
- [Available Skills](#available-skills)
  - [code-review](#code-review)
  - [commit](#commit)
  - [develop-feature](#develop-feature)
  - [explain-pr](#explain-pr)
  - [generate-tests](#generate-tests)
  - [jira-cli](#jira-cli)
  - [kubernetes-pre-push](#kubernetes-pre-push)
  - [learn-from-comments](#learn-from-comments)
  - [pr-comment-resolver](#pr-comment-resolver)
  - [retrospective](#retrospective)
  - [review](#review)
  - [review-engine](#review-engine)
  - [write-a-skill](#write-a-skill)
- [Project Structure](#project-structure)
- [MCP Servers](#mcp-servers)
  - [GitHub MCP Server](#github-mcp-server)
  - [CodeGraph MCP Server](#codegraph-mcp-server)
- [Contributing](#contributing)
- [License](#license)

## Installation

### Claude Code

#### Option A — Plugin Marketplace (recommended)

Run these slash commands inside a Claude Code session:

1. Add the marketplace:

```text
/plugin marketplace add SchSeba/ai-plugins
```

1. Install the plugin:

```text
/plugin install ai-plugins@ai-plugins
```

> The install syntax is `<plugin-name>@<marketplace-name>`. Both are `ai-plugins` in this case — the plugin name comes from `plugin.json` and the marketplace name from the GitHub repo name.

Claude Code will prompt you to choose an installation scope:

| Scope | Effect | When to use |
|-------|--------|-------------|
| **User** | Available in all your projects | You want these skills everywhere (recommended) |
| **Project** | Shared with collaborators via `.claude/plugins.json` | Team-wide adoption for a specific project |
| **Local** | Per-user, per-repo (not committed) | Personal testing in a single repo |

Once installed, the skills are namespaced under the plugin name. For example:

```text
/ai-plugins:develop-feature Add JWT authentication
/ai-plugins:code-review review-pr https://github.com/owner/repo/pull/42
```

#### Option B — Skills Directory

Clone the repo into your Claude skills directory for auto-loading without the marketplace:

```bash
git clone https://github.com/SchSeba/ai-plugins.git ~/.claude/skills/ai-plugins
```

Skills loaded this way are available directly (without namespacing):

```text
/develop-feature Add JWT authentication
```

#### Option C — Plugin Directory (development/testing only)

For local development or testing changes to the plugin:

```bash
git clone https://github.com/SchSeba/ai-plugins.git
claude --plugin-dir ./ai-plugins
```

### Cursor

#### Option A — Remote Rule from GitHub (recommended)

1. Open **Cursor Settings** → **Rules**
2. Click **Add Rule** → select **Remote Rule (GitHub)**
3. Enter the repository URL: `https://github.com/SchSeba/ai-plugins`

Cursor will pull the skills and commands automatically.

#### Option B — Copy skills to your project

```bash
git clone https://github.com/SchSeba/ai-plugins.git

# Project-level (available in this project only):
cp -r ai-plugins/skills/* .cursor/skills/
cp -r ai-plugins/commands/* .cursor/commands/

# User-level (available across all projects):
cp -r ai-plugins/skills/* ~/.cursor/skills/
cp -r ai-plugins/commands/* ~/.cursor/commands/
```

## Updating

After the plugin is installed, here's how to pull the latest skill updates for each installation method.

### Claude Code

#### Option A — Plugin Marketplace

Run this slash command inside a Claude Code session:

```text
/plugin update ai-plugins@ai-plugins
```

#### Option B — Skills Directory

Pull the latest changes from the repository:

```bash
cd ~/.claude/skills/ai-plugins && git pull
```

#### Option C — Plugin Directory

Pull the latest changes in the cloned directory:

```bash
cd ./ai-plugins && git pull
```

### Cursor

#### Option A — Remote Rule from GitHub

No action needed — Cursor automatically re-fetches the latest skills from GitHub on each session.

#### Option B — Copy skills to your project

Pull the latest changes and re-copy the files:

```bash
cd ai-plugins && git pull

# Project-level:
cp -r skills/* .cursor/skills/
cp -r commands/* .cursor/commands/

# Or user-level:
cp -r skills/* ~/.cursor/skills/
cp -r commands/* ~/.cursor/commands/
```

> **Note:** Updates take effect immediately on the next Claude Code or Cursor session — no restart required.

## Available Skills

| Skill | Description | Command |
|-------|-------------|---------|
| [code-review](#code-review) | Multi-perspective code review for PRs and local changes | `/code-review` |
| [commit](#commit) | Conventional commit with diff analysis and split detection | `/commit` |
| [develop-feature](#develop-feature) | Plan → Code → Review → Validate workflow with multi-subagent investigation and user approval | `/develop-feature` |
| [explain-pr](#explain-pr) | Explain a pull request in plain language for reviewers and teammates | `/explain` |
| [generate-tests](#generate-tests) | Generate comprehensive test suites for specified code, discovering project testing conventions automatically | `/generate-tests` |
| [jira-cli](#jira-cli) | Query Jira tasks and epics | `/jira-cli` |
| [kubernetes-pre-push](#kubernetes-pre-push) | Structured pre-push verification checklist for Kubernetes contributions | `/kubernetes-pre-push` |
| [learn-from-comments](#learn-from-comments) | Learn project guidance from completed Local Review threads | [`/learn-from-comments`](commands/learn-from-comments.md), [`/publish-review-learnings`](commands/publish-review-learnings.md) |
| [pr-comment-resolver](#pr-comment-resolver) | Resolve PR review comments one-by-one with user approval | `/pr-comment-resolver` |
| [retrospective](#retrospective) | Learn durable standards from merged PR feedback | `/retrospective` |
| [review](#review) | Structured four-perspective PR review (Developer, QE, Security, DevOps) — routes through `code-review review-pr` | `/review` |
| [review-engine](#review-engine) | Reusable review engine (shared by other skills) | `/review-engine` |
| [write-a-skill](#write-a-skill) | Create new agent skills with proper structure, conventions, and registration | `/write-a-skill` |

---

### code-review

Multi-perspective code review that spawns parallel specialist reviewers (security, performance, language-specific, testing, etc.) and aggregates their findings into a single verdict.

Local and PR reviews include private, CodeRabbit-style draft comments. Ask for `comments only` to show just the drafts. Publishing, applying fixes, and pushing each require an explicit request for that action.

Supports two modes:

| Command | Description |
|---------|-------------|
| `review-pr <pr-url>` | Review a GitHub pull request |
| `review-change [project-path]` | Review uncommitted or staged local changes |

**Usage:**

```text
/code-review review-pr https://github.com/owner/repo/pull/42
```

```text
/code-review review-change
```

```text
/code-review review-change ./services/auth
```

---

### commit

Create well-formatted git commits using conventional commit format. Reads project guidelines first, runs pre-commit checks, analyzes the staged diff, detects multiple logical changes and suggests splitting, and builds an imperative-mood commit message under 72 characters.

**Usage:**

```text
/commit
```

```text
/commit add user authentication endpoint
```

```text
/commit --no-verify
```

---

### develop-feature

A four-phase development workflow: **Plan → Code → Review → Validate** with multi-subagent investigation, mandatory user approval, and automated iteration until the review passes.

The planning phase spawns parallel specialist sub-agents to investigate the codebase, then presents a structured plan for user approval. After approval, the agent implements the agreed behavior, chooses tests that distinguish likely failures, reviews its work with the shared multi-perspective engine, and validates the final revision. It discovers commands from the target checkout, checks producer/consumer contracts and state transitions, and preserves existing behavior across rebases. If the review finds issues, it loops back to coding — up to 3 iterations.

```text
+----------+     +----------+     +----------+     +----------+
|   PLAN   | --> |   CODE   | --> |  REVIEW  | --> | VALIDATE |
+----------+     +----------+     +----------+     +----------+
     |                ^                |
     |                |    changes     |
  user must           |   requested    |
  approve             +----------------+
```

**Usage:**

```text
/develop-feature Add user authentication with JWT tokens
```

```text
/develop-feature Fix the race condition in the connection pool cleanup
```

```text
/develop-feature Refactor the payment service to use the strategy pattern
```

---

### explain-pr

Explain a pull request in plain language — summarise purpose, key changes, technical details, impact, and what to test. Ideal for onboarding reviewers, catching up on a PR you haven't seen, or sharing context with teammates who aren't deep in the code.

Gathers PR metadata and diff, then produces a structured explanation with five sections: Overview, Key Changes, Technical Details, Impact, and Testing. Scales output to match the PR's complexity — a trivial fix gets a short summary, a large refactor gets full detail.

**Usage:**

```text
/explain
```

```text
/explain Focus on the API changes
```

```text
/explain Explain for a frontend engineer who doesn't know the backend
```

The explanation is displayed in the conversation only — it is **not** posted to GitHub unless you explicitly ask.

---

### generate-tests

Generate comprehensive test suites for a specified file, component, or module. The command automatically discovers the project's testing framework and conventions — it examines existing test files, dependency manifests, and project documentation to match the established patterns rather than assuming any particular tool or library.

The workflow analyzes the target code to identify all testable functions, methods, and behaviors, then generates unit tests, integration tests, and edge-case tests following the Arrange-Act-Assert pattern. Tests are verified by running the project's own test command.

**Usage:**

```text
/generate-tests src/services/auth.ts
```

```text
/generate-tests pkg/config/
```

```text
/generate-tests ./internal/handlers/payment.go
```

---

### jira-cli

Query your Jira tasks and epics using the [jira-cli](https://github.com/ankitpokhrel/jira-cli) tool.

**Prerequisites:**

- `jira` CLI installed and configured (`jira init` already run)
- `JIRA_API_TOKEN` exported in the shell

**Usage:**

```text
/jira-cli get_my_tasks
```

```text
/jira-cli get_my_tasks MYPROJ 10
```

```text
/jira-cli get_my_epics openshift-4.22
```

```text
/jira-cli get_my_epics openshift-4.22 OCPBUGS 50
```

| Subcommand | Arguments | Description |
|------------|-----------|-------------|
| `get_my_tasks` | `[PROJECT] [LIMIT]` | List open tasks assigned to you, ordered by last updated |
| `get_my_epics` | `[VERSION] [PROJECT] [LIMIT]` | List your epics, optionally filtered by fix-version |

---

### kubernetes-pre-push

A structured pre-push verification workflow for Kubernetes repository contributions. Analyzes the changed files in your working tree, determines which verification steps apply (lint, codegen, OpenAPI, API descriptions, integration tests, client-go API diff), and executes them in the correct dependency order — regenerating code before verifying, running focused tests before broad integration suites.

Uses the Kubernetes project knowledge in [`projects/kubernetes/`](projects/kubernetes/) for a conditional discovery inventory of verification/generation scripts, coding conventions, and review patterns. Confirm exact commands and prerequisites in the target checkout.

**Usage:**

```text
/kubernetes-pre-push
```

```text
/kubernetes-pre-push ./pkg/apis/resource/... ./pkg/scheduler/framework/plugins/dynamicresources/...
```

**Workflow:**

1. Discovers the Kubernetes repo root and base branch
2. Analyzes changed files and classifies them (API types, generated code, staging modules, etc.)
3. Runs always-required checks: boilerplate, gofmt, lint, codegen verification, OpenAPI verification
4. Regenerates code if verifiers fail or API types changed (codegen, OpenAPI snapshots, API compatibility data)
5. Runs conditional checks based on what changed: API descriptions, feature gates, API compatibility, client-go API diff, integration tests
6. Presents a pass/fail summary with a clear push verdict

---

### learn-from-comments

Uses completed Local Review threads and the final reviewed changes to derive reusable project guidance. Run it from the reviewed worktree, or pass that worktree explicitly. Your agent needs the Local Review MCP server with the `list_review_history` tool.

```text
/learn-from-comments
/publish-review-learnings
```

The first command reports the lessons. The second clones ai-plugins into a temporary directory and opens a PR when the review supports a new, verified change to project guidance. Both commands apply the [retrospective](#retrospective) workflow. Run them before clearing the Local Review history.

[Skill](skills/learn-from-comments/SKILL.md)

---

### pr-comment-resolver

Interactively resolves PR review comments one at a time. Where project policy requires human responses, including Kubernetes, provide internal analysis and leave replies unset; the drafting and publication workflow below applies only where assisted responses are permitted. The agent paginates inline and general PR comments through all available pages before assessing requests; if complete history cannot be retrieved, it reports the missing pages or endpoint and asks for context before proposing a fix. Before filtering older discussion, it checks relevant comments—including resolved or outdated comments where available—retains their status and rationale, and reassesses each current request against the present code. It records a reasoned valid, invalid, or needs-context disposition and expected behavior before proposing a fix; missing or ambiguous evidence is surfaced for context rather than assumed. For API-field renames, it traces dependent functions, helpers, callers, tests, fixtures, and documentation, records coordinated updates and reasons for intentional old-name references, then audits affected references after implementation. After an approved change, it runs applicable project checks and a focused behavior check against that expectation before claiming resolution. For each comment, the agent records the original target and handling status while leaving the reply unset. Only after a relevant change is fully applied, present in the final PR head-to-base change set, and supported by validation and focused behavior evidence does it draft a concise, factual explanation of that change. Before any rebase, it keeps corrections reviewable and uncommitted, shows the complete candidate diff and maps every correction to an existing PR commit by SHA and subject, then waits for separate explicit approval. It never creates fixup commits, including temporary autosquash fixups; ambiguous placement requires clarification. Decline/skip preserves edits and history, silence means wait, and any changed placement map invalidates approval. After approved integration into the mapped commits, evidence and affected validation are refreshed. If no checked resolution exists, it tells you that there is no applied resolution to report and leaves the reply unpublished and unset. Eligible replies remain unpublished until the full review and knowledge persistence are complete, you confirm the latest reviewed PR head was pushed, and you approve each exact reply individually. The [acceptance scenarios](skills/pr-comment-resolver/reply-workflow-scenarios.md) include a repeatable local documentation check: `python3 skills/pr-comment-resolver/check_reply_workflow.py`.

**Usage:**

```text
/pr-comment-resolver https://github.com/owner/repo/pull/42
```

```text
/pr-comment-resolver my-project https://github.com/owner/repo/pull/42
```

The read-only [discussion collector and evidence contract](skills/pr-comment-resolver/discussion-evidence.md) cover independent thread and nested-comment pagination, general comments and submitted review bodies. Artifacts retain totals, cursors, source links, timestamps, head/base revisions and explicit gaps. Refresh snapshots before recommendations; contributor claims, outdated lines and old passing checks never prove resolution. Follow later reviewer clarifications and verify the published PR head before claiming a resolution. A requested personal audit remains the contributor's responsibility. Offline behavioral regressions and the existing acceptance checker run through `npm run test:resolver`. Kubernetes guidance follows canonical contribution, ownership, API review and Prow sources; its current contributor policy calls for direct human reviewer responses, so keep resolver analysis internal there.

Before compatibility handling, the resolver compares the PR with an identified authoritative main/master or documented production baseline and records revision/file evidence. Proven production contracts retain warranted protection; PR-only additions removed before publication need no compatibility shim, legacy-name preservation, or protobuf-number reservation solely for compatibility. Missing baseline evidence requires context. Before any rebase, it shows the complete candidate changes, current head and base, target revision and operation, plus the SHA/subject mapping from each correction to an existing PR commit. Corrections stay uncommitted while approval is pending; no fixup commits are created. It asks for clarification when placement is ambiguous. Decline/skip preserves edits and history; silence means wait. Any change to the candidate, revisions, operation or placement map invalidates approval. Code-change approval, latest-push confirmation and reply approval remain separate gates.

**Workflow:**

1. Fetches every available page of inline review comments and general PR comments; if pagination is incomplete, reports the missing endpoint or pages and asks for context before assessing requests
2. Before filtering resolved, outdated, or superseded comments, checks earlier inline and general discussion about the same or nearby code area; retains relevant comment identities, statuses, quotes, and rationale
3. Reassesses each current request against the prior rationale and present code, recording a reasoned **valid**, **invalid**, or **needs context** disposition; valid requests include expected behavior and regression cases, while missing context is requested before a fix is proposed
4. Filters and summarizes actionable requests while preserving relevant older discussion as context
5. Records each request's original identity, history assessment, expected behavior, and handling status; leaves its reply unset
6. Waits for your approval (`yes` / `no` / `skip`) before applying a change for a valid request
7. Runs applicable project validation and a focused behavior check against the expected behavior; corrections integrated into approved existing commits remain eligible with a clean worktree, and evidence is rechecked if relevant content or validation changes
8. Reports **No applied resolution to report** for invalid, context-blocked, declined, skipped, incomplete, reverted, unchecked, or behaviorally unproven changes, without drafting a status reply
9. Shows eligible exact replies and recorded evidence in the final summary; after review and knowledge persistence, asks for latest-push confirmation and presents each eligible reply one at a time for separate approval before publishing

---

### retrospective

Reviews the accepted changes and discussion of a merged PR to identify
evidence-backed project standards and workflow improvements. Manual runs open
a PR for validated guidance changes. ByteBot submits proposals through its
controller, which validates and publishes them. A retrospective can finish
without changes.

```text
/retrospective https://github.com/owner/repo/pull/42
```

[Skill](skills/retrospective/SKILL.md) · [Command](commands/retrospective.md)

### review

Structured four-perspective PR review. Runs the [code-review](#code-review) `review-pr` pipeline (diff analysis, parallel reviewer spawning, CI checks, finding aggregation) and groups the draft comments into four engineering perspectives.

**Usage:**

```text
/review https://github.com/owner/repo/pull/42
```

**Report structure:**

| Section | Focus |
|---------|-------|
| Developer Review | Code quality, maintainability, performance, scalability, coding standards |
| Quality Engineer Review | Test coverage, edge cases, potential bugs, regression risk |
| Security Engineer Review | Vulnerabilities, data handling, OWASP compliance |
| DevOps Review | CI/CD integration, infrastructure changes, monitoring needs |

---

### review-engine

The shared review engine used by `code-review` and `develop-feature`. It assigns independent reviews of relevant risks, then verifies and combines the findings against the reviewed revision. Findings distinguish reproducible regressions from hypotheses, existing behavior and agreed follow-ups. State ownership, lifecycle transitions, test expectations and evidence limits guide the verdict.

You typically don't call this directly — it's invoked automatically by the other skills. Use it directly when you want the raw review engine on an arbitrary diff.

**Usage:**

```text
/review-engine
```

```text
/review-engine Review the changes in the last 3 commits
```

---

### write-a-skill

Step-by-step workflow for creating a new skill in this repository. Guides you through requirements gathering, directory creation, writing the skill body with proper information hierarchy, crafting the description, creating the command file, registering in README.md, and running the review checklist.

Integrates best practices from [mattpocock's writing-great-skills](https://github.com/mattpocock/skills/blob/main/skills/productivity/writing-great-skills/SKILL.md) — including completion criteria, leading words, progressive disclosure, and failure mode awareness.

**Usage:**

```text
/write-a-skill Create a skill for database migration management
```

```text
/write-a-skill
```

Includes a [`GLOSSARY.md`](skills/write-a-skill/GLOSSARY.md) with domain vocabulary for skill authoring (predictability, leading words, information hierarchy, failure modes, etc.).

## Project Structure

```text
ai-plugins/
├── .github/
│   └── workflows/
│       └── markdown-lint.yml # Markdown lint check for pull requests and pushes
├── .gitignore                # Local dependency exclusions
├── .markdownlint.jsonc       # Markdown lint rules
├── AGENTS.md                 # Repository conventions and rules for AI agents
├── README.md                 # This file
├── package.json              # Markdown validation command and tooling
├── package-lock.json         # Locked Markdown lint dependencies
├── scripts/
│   └── lint-markdown.mjs     # Lints Git-tracked Markdown files
├── projects/                 # Per-project learned knowledge (auto-generated)
│   ├── <project-name>/       #   Directory per project (matches repo name)
│   │   ├── CODING.md         #     Coding best practices for this project
│   │   ├── VALIDATION.md     #     Build/test/lint commands for this project
│   │   ├── VALIDATION.yaml   #     Optional ByteBot deterministic validation recipe
│   │   └── REVIEWING.md      #     Review patterns and insights for this project
│   └── kubernetes/           #   Kubernetes project knowledge
│       ├── CODING.md         #     K8s coding conventions, API patterns, codegen
│       ├── VALIDATION.md     #     All hack/verify-* and hack/update-* scripts
│       ├── REVIEWING.md      #     K8s review standards and common findings
│       └── SHARED_CAPACITY_REVIEW.md # Pinned evidence from PR #140084
├── .claude-plugin/           # Claude Code plugin manifest
│   ├── marketplace.json
│   └── plugin.json
├── .cursor-plugin/           # Cursor plugin manifest
│   └── plugin.json
├── .mcp.json                 # MCP server configuration (GitHub, CodeGraph)
├── commands/                 # Slash command definitions
│   ├── code-review.md
│   ├── commit.md
│   ├── develop-feature.md
│   ├── explain.md
│   ├── generate-tests.md
│   ├── jira-cli.md
│   ├── kubernetes-pre-push.md
│   ├── learn-from-comments.md
│   ├── pr-comment-resolver.md
│   ├── publish-review-learnings.md
│   ├── retrospective.md
│   ├── review.md
│   ├── review-engine.md
│   └── write-a-skill.md
└── skills/                   # Skill implementations
    ├── code-review/
    │   ├── SKILL.md
    │   ├── review-change.md
    │   └── review-pr.md
    ├── develop-feature/
    │   └── SKILL.md
    ├── explain-pr/
    │   └── SKILL.md
    ├── jira-cli/
    │   ├── SKILL.md
    │   └── scripts/
    ├── kubernetes-pre-push/
    │   └── SKILL.md
    ├── learn-from-comments/
    │   └── SKILL.md
    ├── pr-comment-resolver/
    │   ├── SKILL.md
    │   ├── check_reply_workflow.py
    │   ├── discussion.py
    │   ├── discussion-evidence.md
    │   ├── discussion-cases.json
    │   ├── test_discussion.py
    │   └── reply-workflow-scenarios.md
    ├── retrospective/
    │   └── SKILL.md
    ├── review-engine/
    │   ├── SKILL.md
    │   ├── draft-comment-format.md
    │   └── review-perspectives.md
    └── write-a-skill/
        ├── SKILL.md
        └── GLOSSARY.md
```

**How it works:**

- **Skills** (`skills/<name>/SKILL.md`) contain the detailed agent instructions — the workflow steps, criteria, and guidelines that teach the AI how to perform a task.
- **Commands** (`commands/<name>.md`) are the user-facing slash commands that route to the appropriate skill.
- **Plugin manifests** (`.claude-plugin/` and `.cursor-plugin/`) register the skills, commands, and MCP servers with the respective editors.
- **Project knowledge** (`projects/<project-name>/`) directories contain learned knowledge about specific projects (see below).

## Project Knowledge

Skills in this plugin automatically learn and persist knowledge about the projects they work with. This creates a **self-improving feedback loop** — every coding session, PR review, or comment resolution builds up project-specific knowledge that makes future sessions faster and more accurate.

### How it works

When a skill finishes working on a project, it writes what it learned into a `projects/<project-name>/` directory in this plugin repository. The directory name matches the project's repository name (e.g., `projects/sriov-network-operator/`, `projects/bytebot/`).

Each project directory contains up to four files:

| File | Purpose |
|------|---------|
| `CODING.md` | Coding best practices: conventions, architecture patterns, common pitfalls, reviewer preferences |
| `VALIDATION.md` | Build and test commands: exact `make` targets (or equivalent), correct order, required flags and build tags |
| `VALIDATION.yaml` | Optional machine-readable ByteBot recipe with bounded prepare/compile/test steps; ByteBot supplies the repository ID |
| `REVIEWING.md` | Review patterns: what reviewers look for, common findings, coding standards enforced during review |

### Persistence and discovery

Knowledge is persisted and discovered from two sources:

1. **The target project's `.ai-rules/` directory** (`.ai-rules/CODING.md`, etc.) — Skills **write** learned knowledge here. It lives alongside the project code, so any tool or agent working on the same project benefits automatically. Since `.ai-rules/` is inside the project repo itself, no project-name subdirectory is needed.

2. **This plugin repo** (`projects/<project-name>/CODING.md`, etc.) — Skills also **write** knowledge here. This shared layer makes knowledge available across ALL skills in the plugin. For example, validation commands discovered by `develop-feature` are also available to `pr-comment-resolver` and `code-review`.

### Example

After working on the `sriov-network-operator` project, the plugin might generate:

```text
ai-plugins/
└── projects/
    └── sriov-network-operator/
        ├── CODING.md          # "Use structured zerolog logging, not fmt.Println"
        ├── VALIDATION.md      # "make fmt → make lint → make test-pkg CLUSTER_TYPE=kubernetes"
        └── REVIEWING.md       # "Reviewers check for proper RBAC annotations on new controllers"
```

Skills automatically check these files before starting work, so they don't need to rediscover project conventions from scratch each time.

## MCP Servers

The repository includes pre-configured MCP servers in `.mcp.json` for GitHub and CodeGraph integration.

### GitHub MCP Server

The [GitHub MCP server](https://github.com/github/github-mcp-server) gives skills access to GitHub APIs for fetching PR data, review comments, and more.

**Setup:**

1. Export your GitHub token:

   ```bash
   export GITHUB_PERSONAL_ACCESS_TOKEN=ghp_your_token_here
   ```

2. The config uses `podman` by default. If you use Docker, update `.mcp.json`:

   ```json
   {
     "github": {
       "command": "docker",
       "args": ["run", "-i", "--rm", "-e", "GITHUB_PERSONAL_ACCESS_TOKEN", "ghcr.io/github/github-mcp-server"],
       "env": {
         "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_PERSONAL_ACCESS_TOKEN}"
       }
     }
   }
   ```

### CodeGraph MCP Server

[CodeGraph](https://github.com/colbymchenry/codegraph) provides semantic code intelligence — it builds a graph of your codebase's symbols, call paths, and relationships, enabling AI agents to explore code structure in a single tool call instead of slow grep/find/read loops.

**Prerequisites:**

Install CodeGraph from its repository:

```bash
# Install via Go
go install github.com/colbymchenry/codegraph@latest

# Or clone and build from source
git clone https://github.com/colbymchenry/codegraph.git
cd codegraph
go install .
```

Ensure the `codegraph` binary is available on your `PATH`.

**Setup:**

The `.mcp.json` already includes the CodeGraph server configuration:

```json
{
  "codegraph": {
    "command": "codegraph",
    "args": ["serve", "--mcp"]
  }
}
```

**First-time use in a project:**

Before using CodeGraph in a project, you need to initialize the code graph:

```bash
cd /path/to/your/project
codegraph init
```

This creates a `.codegraph/` directory with the indexed code graph. All code-related skills in this plugin will automatically detect and use CodeGraph when available, and will run `codegraph init` if the `.codegraph/` directory is missing.

## Contributing

### Markdown validation

Markdown validation requires Node.js 22 or newer and npm. From the repository root, install the locked dependencies and run the lint check:

```bash
npm ci
npm run lint:md
```

The check covers Git-tracked Markdown files throughout the repository. Stage new Markdown files before running it so Git includes them. The command reports violations without changing files.

Skills are plain Markdown files — no executable code required. To add a new skill:

1. Read and follow the [`write-a-skill`](skills/write-a-skill/SKILL.md) skill for the complete workflow
2. Create `skills/<your-skill>/SKILL.md` with YAML frontmatter (`name`, `description`) and the skill workflow in Markdown
3. Create a matching `commands/<your-skill>.md` that routes to your skill
4. **Add the new skill and command to this README** — both the Skills table and the dedicated section, in alphabetical order
5. Follow the existing patterns — see any skill directory for reference

## License

[MIT](https://opensource.org/licenses/MIT)
