# ragna-ai

Personal agent & agent skills for my developer & other personal workflows. Each skill is individually installable via the [skills.sh](https://skills.sh) CLI.

This repository also contains **[research-agent](./research-agent/)**, the [Vercel Eve](https://eve.dev) project for **Ragna AI**. Deploy and configure it from the `research-agent/` directory; see [research-agent/README.md](./research-agent/README.md).

## Skills

### `/self-code-review`

Reviews the current branch's diff against its base branch — the open PR's base branch when the branch has one, otherwise the repo's default branch. Flags functionality regressions, unnecessary React hooks, duplicated helpers/components, and stale leftover code. Use before opening a PR or when asked to "review my changes".

```bash
npx skills add jpbullalayao/ragna-ai --skill self-code-review
```

### `/check-for-regressions`

Analyzes the current branch's diff against its base branch — the open PR's base branch when the branch has one, otherwise the repository's GitHub default branch — and reports potential feature or logical regressions with evidence and suggested fixes. Read-only and static-only: inspects code and cross-file impacts without applying changes or running project checks. Use before merging or when asked to "check for regressions" or "did this break anything".

```bash
npx skills add jpbullalayao/ragna-ai --skill check-for-regressions
```

### `/submit-code-review`

Posts the code review findings already present in the current conversation as GitHub PR comments via the `gh` CLI. Inline comments are preferred (attached to the specific file and line); falls back to regular PR conversation comments. Run a code review first, then `/submit-code-review`.

```bash
npx skills add jpbullalayao/ragna-ai --skill submit-code-review
```



### `/address-pr-comments [<branch>|<PR#>]`

Fetches the review comments on the current branch's PR (or a given branch/PR number), assesses which are valid, concisely reports each problem and its anticipated fix, then implements the necessary fixes and pushes them to the PR. Invalid or out-of-scope comments are reported with reasoning but left untouched. Requires the `gh` CLI.

```bash
npx skills add jpbullalayao/ragna-ai --skill address-pr-comments
```



### `/submit-pull-request`

Creates a GitHub PR from the current branch using a fixed template (Ticket, Problem, Solution, Before, After, Test plan). Use when you want to "open a PR", "create a pull request", or "push this up as a PR".

```bash
npx skills add jpbullalayao/ragna-ai --skill submit-pull-request
```



### `/update-pr-context [<branch>|<PR#>]`

Reviews every commit and the full diff of the current branch's PR (or a given branch/PR number), compares them against the PR's existing title and description, and rewrites only the content that has gone stale — outdated behavior claims, missing or reverted changes, and test plan steps that no longer apply. Accurate text is left untouched. Requires the `gh` CLI.

```bash
npx skills add jpbullalayao/ragna-ai --skill update-pr-context
```



### `/code-cleanup [<branch>]`

Analyzes the current branch's diff against its base branch — a specified branch via `/code-cleanup <branch>`, else the open PR's base branch, else the repo's default branch — and auto-applies cleanup fixes across three areas: code brevity & quality, regression risks, and CI/build health. For large diffs, invokes `/simplify` first; for React files, invokes `/react-doctor` before applying fixes. Each finding is classified as `[AUTO]` (applied immediately), `[ARCH]` (architectural improvement — shown as before/after, then applied), or `[MANUAL]` (surfaced for human review, not touched). Runs type checks and build verification after each pass.

```bash
npx skills add jpbullalayao/ragna-ai --skill code-cleanup
```



### `/create-ticket`

Creates a ticket in your preferred issue tracker (defaults to Linear) with a consistent two-section format designed to be clear to both humans and AI agents. The **Context** section explains how the current system works; the **Requirements** section lists actionable acceptance criteria. Explores the codebase to ground the Context in real implementation details. Use when you want to "create a ticket", "file an issue", "write up a ticket", or "open a Linear issue".

```bash
npx skills add jpbullalayao/ragna-ai --skill create-ticket
```



### `/write-docs`

Writes concise, token-efficient markdown documentation about a user-specified query, function, module, or project. Docs are readable by both humans and agents, auto-placed by project architecture, and the query can override defaults (verbosity, output path, format). Use when you want to "document this", "write docs for", or "write documentation about".

```bash
npx skills add jpbullalayao/ragna-ai --skill write-docs
```



### `/html-walkthrough <topic>`

Studies a topic from your project — code, logic, docs, or other provided material — and publishes a Claude Artifact (a self-contained HTML page) that walks you through it. The walkthrough is concise and visual-first (flow charts, step lists, tables, callouts), grounded in the actual source, and written so someone unfamiliar with the codebase can deeply understand the topic. Use when you want to "walk me through", "teach me about", or "explain X as a visual walkthrough".

```bash
npx skills add jpbullalayao/ragna-ai --skill html-walkthrough
```



### `/code-review-walkthrough [<PR#>|<branch>]`

Runs Claude's native `/code-review` on the current branch (or a given PR/branch), then invokes `/html-walkthrough` to publish a visual walkthrough of the change framed as a Before and After: the problem the pull request set out to solve, how the flow worked before, how it works after, what changed and why, and the review findings. Use when you want to "review and walk me through this PR" or "code review with a walkthrough".

```bash
npx skills add jpbullalayao/ragna-ai --skill code-review-walkthrough
```



### `/post-merge-cleanup`

Syncs the default branch and deletes the merged working branch after a PR merge. Checks out main, pulls latest, deletes the local branch (with confirmation for force-delete on squash/rebase merges), deletes the remote branch if still present (with confirmation), and prunes stale remote-tracking refs. Use after merging a PR when you want to "clean up my branch", "pull main and delete this branch", or "post-merge cleanup".

```bash
npx skills add jpbullalayao/ragna-ai --skill post-merge-cleanup
```



### `/pull-latest-default-branch`

Fast-forwards the local default branch (main, master, etc.) to match the remote without switching away from your current branch. Uses `git pull --ff-only` when already on the default branch, or `git fetch origin DEFAULT:DEFAULT` for an in-place update from a feature branch. Prunes stale remote-tracking refs afterward. Use when you want to "pull latest main", "update local main", "sync default branch", or keep your local default branch current while staying on your working branch.

```bash
npx skills add jpbullalayao/ragna-ai --skill pull-latest-default-branch
```



### `/checkout-branch <branch>`

Checks out a git branch on the local checkout, handling every edge case automatically: branches held by another worktree, remote-only branches, and uncommitted local changes. Attempts the checkout immediately and remediates only on failure — releasing worktrees, auto-stashing and restoring changes, or fetching once when the branch isn't known locally — so the common case is a single local git command. Use when you want to "check out", "switch to", or "move to" a branch.

```bash
npx skills add jpbullalayao/ragna-ai --skill checkout-branch
```



### `/update-with-main [<branch>]`

Merges the latest remote default branch (main, master, etc.) into a branch — the given one, or the current branch — with a merge commit, then pushes it. Fetches first, merges in the branch's own remote commits before the default branch so the push isn't rejected, and works in whichever worktree already holds the branch. Uncommitted changes don't block the merge unless Git would overwrite them. Merge conflicts go to the harness's conflict-resolution skill when one is available; otherwise the agent resolves them directly. Never rebases, force-pushes, stashes your changes, or aborts a merge without asking. Use when you want to "update my branch with main" or "merge main into <branch>".

```bash
npx skills add jpbullalayao/ragna-ai --skill update-with-main
```



### `/npm-increment [<version>]`

Analyzes changes since the last package version, recommends a semver bump (patch/minor/major), and runs `npm version` after user confirmation. Supports explicit target versions (e.g. `/npm-increment 2.0.0`) and re-prompts when you decline the recommendation (different bump, custom version, or cancel). Use when you want to "bump the version", "increment package version", or "release a new version".

```bash
npx skills add jpbullalayao/ragna-ai --skill npm-increment
```



### `/staff-engineer-plan <query>`

Operates alongside Plan Mode in any agent to turn a free-form query into a production-grade implementation plan — one a staff+ engineer would both author and approve in review. Adopts senior engineering philosophy (architecture, elegance, simplification, performance), adversarially stress-tests any approach you proposed and pivots to a clearly better one when warranted (while staying flexible if you insist). Before designing anything, it runs [`/map-it-out`](#map-it-out-query) to map how the relevant project or feature works today, producing a grounded current-state diagram (Mermaid/ASCII) with the change points highlighted, and adds a diagram of the proposed solution only when it is genuinely hard to follow in prose. Always plans first (enters Plan Mode where available, else writes a plan file), and produces a plan any other agent or human can execute. Use when you want to "plan this like a staff engineer" or "review my approach and plan it properly".

```bash
npx skills add jpbullalayao/ragna-ai --skill staff-engineer-plan
```



### `/root-cause <query>`

Addresses a specific task or bug by tracing to and fixing the true underlying cause rather than applying a surface band-aid. Follows the causal chain upstream from the symptom site to the cause site, then reasons with itself — via an explicit band-aid vs root test — to confirm the chosen fix resolves the whole class of problem before implementing. When the real root is genuinely out of scope, it applies a clearly labeled mitigation and flags the follow-up instead of patching silently. Use when you want to "fix", "address", "solve", or "get to the bottom of" a specific task or bug.

```bash
npx skills add jpbullalayao/ragna-ai --skill root-cause
```



### `/map-it-out <query>`

Maps out, end to end, how a piece of functionality works today: entry points, execution flow, data flow, state reads and writes, side effects, branches (flags, config, permissions), and failure paths. It finds every path that reaches the functionality, finds the code that actually runs when the next call is hidden (behind dependency injection, middleware, events, or dynamic dispatch), then re-checks the draft map against the code. Each claim is labeled Verified (with `file:line`), Inferred, or Unknown. Queries can name a focus (a change being considered, a bug, a decision point), which gets extra depth. The map is for the agent's own understanding: it isn't shown to you, and the agent only confirms when it's done and names any open questions that matter. Use when you or an agent need to understand a feature deeply and accurately before changing, debugging, or explaining it.

```bash
npx skills add jpbullalayao/ragna-ai --skill map-it-out
```



### `/recall <query>`

Recalls prior agent-session context about a topic so follow-up work can continue in the current session without hunting for the original chat. Searches local transcripts across Cursor, Claude Code, Codex, and Gemini, ranks the most relevant sessions, and synthesizes an inline context briefing with summary, key decisions, files touched, current state, and next steps. Use when you want to "recall" a topic, ask "what did we do about", or "continue where we left off".

```bash
npx skills add jpbullalayao/ragna-ai --skill recall
```



### `/blank <request>`

Handles a request from a fresh conversational slate without using prior turns, session summaries, remembered preferences, or other chat sessions. It still follows system instructions and may inspect current files or external sources required by the standalone request. Use when you want an answer that is not framed by earlier conversation context.

```bash
npx skills add jpbullalayao/ragna-ai --skill blank
```



### `/no-code <query>`

Answers your query with an explanation only — no files are created, edited, or deleted, and no code changes are applied. Illustrative code snippets in the answer are fine; if the answer would naturally involve a fix or implementation, it describes the approach instead of implementing it. The query can come before or after the marker (e.g. "explain how X works /no-code"). Use when you want an assessment or explanation without the agent touching the codebase.

```bash
npx skills add jpbullalayao/ragna-ai --skill no-code
```



### `/update-skills`

Updates globally installed agent skills from the ragna-ai repo. Runs `npx skills add jpbullalayao/ragna-ai` from the home directory to refresh all skills at once. Use when you want to "update skills", "refresh skills", "sync skills", or pull the latest skill definitions.

```bash
npx skills add jpbullalayao/ragna-ai --skill update-skills
```



### `/optimize-skill [<skill-name>]`

Reviews a single skill's `SKILL.md` for redundancies, contradictions, ambiguity, and fluff, then applies behavior-preserving rewrites for concise, clear instructions. Targets the skill named in the arg (or a path); with no arg, the `SKILL.md` in the current directory. Outlines the improvements before applying, and leaves genuinely unresolvable conflicts flagged for you. Use when you want to "optimize this skill", "improve this skill", or "tighten this skill".

```bash
npx skills add jpbullalayao/ragna-ai --skill optimize-skill
```



### `/trim-comments [<path>|<branch>]`

Relentlessly removes or rewrites low-value comments: comments that merely restate the name of the variable/method/prop they annotate, and iteration remnants that reference removed or superseded functionality ("previously…", "no longer…"). Defaults to the current branch's diff against its base branch; pass a path to scope it to specific files or directories. Lists findings before applying edits. Use when you want to "trim comments", "remove redundant comments", or "delete stale comments".

```bash
npx skills add jpbullalayao/ragna-ai --skill trim-comments
```



### `/ragna-react`

House style for React code, applied automatically whenever React components, hooks, or `.tsx`/`.jsx` files are written, edited, or reviewed. Arrow-function components, props typed with a named `<ComponentName>Props` interface, boolean props prefixed with `is`/`has`/`should` (e.g. `isVisible`, not `visible`), `useEffect` banned unless it genuinely syncs with something outside React, and minimal `useMemo`/`useCallback`/`useRef`.

```bash
npx skills add jpbullalayao/ragna-ai --skill ragna-react
```



## Install all at once

```bash
npx skills add jpbullalayao/ragna-ai
```



## Requirements

- `gh` CLI authenticated to GitHub (`gh auth login`):
  - Required for `/submit-code-review`, `/submit-pull-request`, `/address-pr-comments`, and `/update-pr-context` (post PR comments / open PRs / fetch reviews and push fixes / edit PR titles and bodies)
  - Optional for `/self-code-review` and `/code-cleanup` (detect the open PR's base branch — degrade gracefully to the repo's default branch if unavailable)
- Claude Code with MCP Linear server connected:
  - Required for `/create-ticket` (used to create issues)
  - Optional for `/self-code-review` (fetches ticket context — degrades gracefully if unavailable)

