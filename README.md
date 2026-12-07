# feature-pipeline

A [Claude Code](https://claude.com/claude-code) skill that runs a 5-stage,
human-gated feature workflow: **ticket → clarify → plan → implement/test → PR**.

Unlike a one-shot "build this feature" prompt, this skill pauses for explicit
human approval after every stage, keeps its working state in `.scratch/`
(never committed), and enforces hygiene around branching, local-only test
scaffolding, and PR title conventions.

## What this adds on top of Matt Pocock's skills

This skill is an orchestrator, not a replacement, for the individual
[Matt Pocock skills](https://github.com/mattpocock) it calls out to —
those skills are maintained and licensed separately by Matt Pocock; this
repo doesn't vendor or redistribute them, it only invokes them by name
(`/grilling`, `/domain-modeling`, `/codebase-design`, `/tdd`, `/prototype`,
`/diagnosing-bugs`, `/code-review`, `/pr`). Those skills each do one thing
well in isolation; `feature-pipeline` is the glue that sequences them into a
single, resumable, ticket-to-PR workflow and adds the process scaffolding
none of them own individually:

- **Interactive stage gates** — explicit human approval required between each
  of the 5 stages, instead of a one-shot run-to-completion pass.
- **Ticket & branch lifecycle** — looks up or creates the Jira/tracker ticket,
  cuts the feature branch off latest `main`, and threads the ticket key
  through branch name, commits, and PR title automatically.
- **Persistent handoff state** — `.scratch/brief.md`, `plan.md`,
  `handoff.md`, `gate-report.md`, `review-report.md` let you pause after any
  gate and resume later without re-deriving context.
- **Model tiering** — routes each stage to the right model (fast/cheap for
  briefing and gating, Opus for planning and review, Sonnet for
  implementation) instead of running every stage at the same cost.
- **Real local integration testing** — optionally spawns the service locally
  and exercises it with actual API calls (or a local-only test controller
  when no endpoint exists yet), rather than stopping at unit tests/mocks.
- **Local-test-branch hygiene** — guarantees throwaway test controllers/debug
  harnesses never leak into the feature branch or PR diff.
- **Notion testing evidence** — optionally publishes a Notion doc with test
  cases, mock data, and execution logs, and links it from the PR body.
- **PR title enforcement** — enforces the `[PROJECT-123] Title` convention
  end to end.

In short: the Matt Pocock skills are the tools; `feature-pipeline` is the
checklist and state machine that decides when to reach for each one, gates
progress on human sign-off, and ties the result back to a ticket and a PR.

## What it does

| Stage | Purpose | Human gate |
|---|---|---|
| 1. Requirement Briefing | Confirms/creates a ticket, creates a feature branch off `main`, grills the user on ambiguous requirements, writes `.scratch/brief.md` | Approve the brief |
| 2. Architecture & Planning | Sharpens domain language, defines module seams, writes `.scratch/plan.md` with a task breakdown and TDD acceptance criteria | Approve the plan |
| 3. Implementation Loop | Implements tasks via red-green-refactor, writes realistic (non-toy) test fixtures, updates `.scratch/handoff.md` | Approve the implementation slice |
| 4. Gate & Testing | Runs lint/tests, optionally spins up the service locally for real API/controller integration testing, optionally publishes a Notion testing doc | Approve the test results |
| 5. Review & PR | Runs a two-axis code review, strips any local-only test scaffolding from the diff, opens a PR with an enforced title format (`[PROJECT-123] Title`) | Final sign-off |

All intermediate state lives in `.scratch/` in the working directory and is
never staged or pushed — it's working memory for the skill, not a repo
convention.

## Requirements

- [Claude Code](https://claude.com/claude-code) CLI.
- A git repository with a `main` branch and a remote (`origin`) to branch off of and push to.
- The following companion skills available in your skills directory (used by
  name inside the workflow — the pipeline will skip a step gracefully if one
  isn't installed, but behaves best with all of them present):
  - `/grilling` or `/grill-with-docs` — requirement clarification interviews
  - `/research` — background code/doc reading
  - `/domain-modeling` — glossary & ADRs
  - `/codebase-design` — module seam / interface design
  - `/tdd` — red-green-refactor implementation loop
  - `/comment-rule` — comment hygiene on diffs
  - `/prototype` — ad hoc design/UI exploration
  - `/run` — local service spawning for integration testing
  - `/diagnosing-bugs` — stuck-test diagnosis loop
  - `/code-review` — Standards + Spec review
  - `/pr` — PR description generation
- Optional, only used if you opt in when asked:
  - An Atlassian/Jira MCP server, for ticket lookup/creation.
  - A Notion MCP server, for publishing a testing-evidence doc linked from the PR.

## Install

Copy the skill into your personal or project skills directory:

```bash
# Personal (available in every project)
mkdir -p ~/.claude/skills
cp -r skills/feature-pipeline ~/.claude/skills/feature-pipeline

# OR project-local (available only in this repo)
mkdir -p .claude/skills
cp -r skills/feature-pipeline .claude/skills/feature-pipeline
```

Restart Claude Code (or start a new session) so it picks up the new skill.
Verify it's loaded by typing `/feature-pipeline` — it should appear in the
skill autocomplete list.

## Usage

From within a git repo that has a `main` branch, describe the feature you
want built and invoke the skill:

```
/feature-pipeline Add rate limiting to the webhook ingestion endpoint
```

The skill will walk you through all 5 stages, pausing for your approval at
each gate. You can stop at any gate and resume later — state is preserved in
`.scratch/`.

## Notes

- The skill enforces that any throwaway test controllers or debug harnesses
  created for local integration testing stay on a separate local-only branch
  (e.g. `test/[PROJECT-123]-local`) and never reach the feature branch or PR.
- PR titles are enforced to the format `[PROJECT-123] A nice PR title`.
- `.scratch/` is excluded from commits by selective staging, not
  `.gitignore` — so it won't pollute your repo's ignore rules for other
  tools.

