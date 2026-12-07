---
name: feature-pipeline
description: Run 5-stage feature workflow with interactive stage-by-stage human approval gates, requirement grilling (clarifying questions), ticket tracking, feature branching off main, realistic data/DB mocking, local service spawning with actual API or Test Controller integration testing (local test branch only, never pushed to remote), Notion testing doc creation & PR linking, PR title conventions, model tiering, handoff.md state, and Matt Pocock skills.
---

# Feature Pipeline (Interactive Stage-by-Stage)

> **CRITICAL AGENT DIRECTIVES**:
> 1. **NOT a One-Shot Pass**: Execute ONE stage at a time. After completing each stage, update state artifacts, present a summary, and **PAUSE for explicit human approval** before proceeding to the next stage.
> 2. **Branching**: ALL work MUST be done on a **separate feature branch** created from the **latest `main` branch** (`git fetch origin && git checkout -b feature/[PROJECT-123]-description origin/main`). Never work directly on `main`.
> 3. **Local Testing Changes Hygiene**: Any temporary dev testing changes (such as test controllers, test-only endpoints, or local debug harnesses) **MUST NOT be pushed to remote** or included in the pull request. If needed, keep them on a separate local-only testing branch (e.g. `test/[PROJECT-123]-local`) and clean/strip them from the feature branch before pushing.
> 4. **PR Title Convention**: PR titles MUST strictly follow the format: `[PROJECT-123] A nice PR title` (where `PROJECT-123` is the ticket key).

---

## Directory & State Preconditions
Ensure `.scratch/` exists in the working directory to hold state:
- `.scratch/brief.md`
- `.scratch/plan.md`
- `.scratch/handoff.md`
- `.scratch/gate-report.md`
- `.scratch/review-report.md`

**`.scratch/` is never committed or pushed.** It is this skill's own working state, not a repo convention — do not add it to the repo's `.gitignore` (that pollutes the repo for everyone and every other tool/skill). Instead, keep it out of git by excluding it when staging (e.g. `git add <specific files>` rather than `git add -A`/`.`), and confirm with `git status` before every commit that no `.scratch/` paths are staged.

---

## Stage 1: Requirement Briefing, Ticket Setup & Clarification (Flash / Haiku / Fast Subagent)
- **Ticket Check & Setup**:
  - Ask the user for the ticket ID (e.g., Jira ticket key `PROJECT-123` / `FINX-xxxx`) or offer to create/link a Jira ticket via Atlassian MCP if needed.
  - If no ticket key exists, ask the user to confirm/create one so it can be referenced in git branches, commits, and PR titles.
- **Git Branching**:
  - Verify working directory status.
  - Fetch latest `main` and switch to a separate feature branch: `git fetch origin && git checkout -b feature/[PROJECT-123]-short-description origin/main`.
- **Requirement Grilling & Clarifying Questions**:
  - Scour prompt, threads, docs, PRDs, and codebase files.
  - If requirements have ambiguities, unstated edge cases, or open tradeoffs, invoke **`/grill-with-docs`** (or **`/grilling`**) to interview the user.
  - Ask targeted, round-by-round clarifying questions until all fuzzy assumptions are settled. Save domain terms to `GLOSSARY.md`.
  - Use `/research` for background code reading legwork.
- **Output Artifact**: Condense settled requirements and ticket ID into `.scratch/brief.md`.
- **HUMAN GATE 1**: Present `.scratch/brief.md` summary (including Ticket ID and feature branch name) to the user. Ask: *"Does this brief accurately capture the requirements? Ready to move to Stage 2 (Planning)?"* **[PAUSE FOR USER APPROVAL]**

---

## Stage 2: Architecture & Planning (Opus Subagent)
- **Execution**: Launch an Opus subagent consuming **only** `.scratch/brief.md`.
- **Skill Usage & Clarifying Questions**:
  - Invoke **`/domain-modeling`** to sharpen domain language and record hard decisions in Architecture Decision Records (ADRs).
  - Invoke **`/codebase-design`** to define clean module seams, interfaces, and adapter points.
  - **Clarification Check**: If technical trade-offs arise during planning that impact user experience or system behavior, ask clarifying questions before finalizing the spec.
- **Output Artifact**: Write `.scratch/plan.md` containing explicit task breakdown, ADR pointers, realistic DB test data strategy, test endpoint/controller strategy, and TDD acceptance criteria.
- **HUMAN GATE 2**: Present `.scratch/plan.md` to the user. Ask: *"Do you approve this plan and task graph? Ready to proceed to Stage 3 (Implementation)?"* **[PAUSE FOR USER APPROVAL]**

---

## Stage 3: Implementation Loop (Sonnet Subagent)
- **Execution**: Execute tasks from `.scratch/plan.md` modularly on the feature branch.
- **Skill Usage & Test Data Mocking Rules**:
  - Drive code changes using **/tdd** (one red-green-refactor slice at a time).
  - Apply **/comment-rule** on every code edit/write in this stage to decide when comments are (and aren't) warranted.
  - **Realistic DB / Data Mocking**: When writing tests involving DB records or external services, create mocks, seeds, or test fixtures that mirror **real-world production scenarios** as closely as possible (full payload structures, realistic entity relationships, edge-case values, and realistic error responses—avoid minimal/toy "foo/bar" stubs).
  - Detour through **/prototype** if an experimental state/UI exploration is required to answer a design question.
- **Output Artifact**: Update code and `.scratch/handoff.md` with completed slices and key decisions.
- **HUMAN GATE 3**: Present `.scratch/handoff.md` summary. Ask: *"Implementation slice finished. Ready to run Stage 4 (Gate & Tests)?"* **[PAUSE FOR USER APPROVAL]**

---

## Stage 4: Gate, Failure Summarization, Service Spawning & Real API/Controller Testing (Flash + Escalation)
- **Execution**:
  - Flash subagent runs automated unit/integration tests and linter, writing concise reports to `.scratch/gate-report.md`.
- **Realistic Scenario DB Verification**:
  - Ensure mock data used in test execution covers realistic scenarios (valid IDs, valid foreign key links, status transitions, realistic payload boundaries).
- **Local Service Spawning & End-to-End API/Test Controller Execution**:
  - **Ask the user**: *"Do you want to perform automatic local integration/E2E testing by spawning the service locally?"*
  - **If YES**:
    1. Spawn/launch the service locally (using **`/run`** or debug profile with necessary env vars).
    2. **Actual API Execution**: Execute real HTTP/gRPC requests against the service's actual public/internal endpoints.
    3. **Test Controller Fallback (Local Test Branch Only)**: If an actual exposed API endpoint does not exist for the business logic being tested, create a test controller on a **local testing branch** (e.g. `test/[PROJECT-123]-local`) to trigger the business logic via a real request lifecycle.
    4. **Local Testing Changes Isolation**: Ensure that any temporary test controllers or dev-testing harnesses are **NEVER committed to the main feature branch or pushed to remote**. They must remain exclusively on the local test branch.
    5. Verify DB mutations, response payloads, and logs to ensure the end-to-end flow emulates a true production scenario.
- **Notion Testing Documentation Check**:
  - **Ask the user**: *"Would you like me to create a Notion doc with the testing details & evidence and link it in the PR description?"*
  - If YES: Use Notion tools (`mcp__notion__*`) to publish a page detailing test cases, realistic mock scenarios, API/Test Controller responses, and execution logs, saving the page URL to `.scratch/gate-report.md`.
- **Skill Usage**: If tests fail resistantly, invoke **/diagnosing-bugs** to build a minimal failing feedback loop.
- **Escalation Rule**: If Flash fails 2x on the same issue, escalate the fix pass directly to Sonnet.
- **Output Artifact**: `.scratch/gate-report.md`.
- **HUMAN GATE 4**: Present test/lint results (and local service test / Notion doc links if created). Ask: *"All tests/lint gates passed. Ready to launch Stage 5 (Opus Review & PR)?"* **[PAUSE FOR USER APPROVAL]**

---

## Stage 5: Review & PR (Fresh Opus Subagent)
- **Execution**: Launch a fresh Opus subagent in an unanchored context receiving `.scratch/plan.md` and `git diff`.
- **Pre-Push Cleanliness Check**:
  - Verify that no temporary test controllers, dev-testing harnesses, or debug code exist in the feature branch diff. Ensure they are isolated on the local test branch or discarded.
  - Verify no `.scratch/` paths were ever staged, committed, or pushed (`git log --all --oneline -- .scratch/` should be empty on this branch). Do not rely on `.gitignore` for this — see Directory & State Preconditions above.
- **Skill Usage**:
  - Run **/code-review** (two-axis review: Standards + Spec). Verify that test data and mocks reflect realistic production-like scenarios, that dev-testing artifacts have been stripped from the PR diff, and that comments in the diff comply with **/comment-rule**.
  - If approved, invoke **/pr** to generate the pull request description with before/after evidence.
- **Notion Doc Linking**:
  - If a Notion testing document was created in Stage 4, include its link explicitly in the PR body under a dedicated **Testing Evidence & Notion Doc** section.
- **PR Title Enforcement**:
  - Ensure the PR Title strictly adheres to: **`[PROJECT-123] A nice PR title`** (e.g. `[FINX-7965] Fix NetSuite subsidiary resolution`).
  - Target the PR from the feature branch to `main`.
- **Output Artifact**: Write `.scratch/review-report.md` and prepare PR description.
- **FINAL HUMAN GATE**: Present review verdict and PR body for final user sign-off.
