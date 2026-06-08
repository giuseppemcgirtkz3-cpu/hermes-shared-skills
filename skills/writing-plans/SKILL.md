---
name: writing-plans
description: "Write implementation plans: bite-sized tasks, paths, code."
version: 1.2.0
author: Hermes Agent (adapted from obra/superpowers + execplan-skill PLANS.md methodology)
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [planning, design, implementation, workflow, documentation, execplan]
    related_skills: [subagent-driven-development, test-driven-development, requesting-code-review, superpowers]
---

# Writing Implementation Plans

## Overview

Write comprehensive implementation plans following ExecPlan methodology (adapted from execplan-skill's PLANS.md). A plan is a **living document** that guides implementation from design to delivery. It must be fully self-contained — a novice with zero project context can implement it end-to-end.

**Core principle:** A good plan makes implementation obvious. If someone has to guess, the plan is incomplete.

## When to Use

**Always use before:**
- Implementing multi-step features
- Breaking down complex requirements
- Delegating to subagents via subagent-driven-development
- Any task where the implementer (Agent or human) lacks full context

**Don't skip when:**
- Feature seems simple (assumptions cause bugs)
- You plan to implement it yourself (future you needs guidance)
- Working alone (documentation matters)

## Bite-Sized Task Granularity

**Each task = 2-5 minutes of focused work.**

Every step is one action:
- "Write the failing test" — step
- "Run it to make sure it fails" — step
- "Implement the minimal code to make the test pass" — step
- "Run the tests and make sure they pass" — step
- "Commit" — step

**Too big:**
```markdown
### Task 1: Build authentication system
[50 lines of code across 5 files]
```

**Right size:**
```markdown
### Task 1: Create User model with email field
[10 lines, 1 file]

### Task 2: Add password hash field to User
[8 lines, 1 file]

### Task 3: Create password hashing utility
[15 lines, 1 file]
```

## Plan Document Structure

### Header (Required)

Every plan MUST start with:

```markdown
# [Feature Name] Implementation Plan

> **For Hermes:** Use subagent-driven-development skill to implement this plan task-by-task.

**Goal:** [One sentence describing what this builds]

**Architecture:** [2-3 sentences about approach]

**Tech Stack:** [Key technologies/libraries]

**Status:** [Living — update as you go]
```

### ExecPlan Living Document Sections (REQUIRED)

In addition to tasks, every plan MUST contain these four mandatory sections. They are **living documents** — updated continuously as work proceeds, not just written once.

#### Decision Log

Record every design decision made during implementation:

```markdown
## Decision Log

| # | Decision | Rationale | When |
|---|----------|-----------|------|
| 1 | Used X instead of Y | Y had unresolved issue #123 | (timestamp) |
| 2 | Added retry logic | External API returns 429 under load | (timestamp) |
```

Every non-trivial choice must have a rationale. If the plan changes course mid-implementation, update the decision log and reflect the implications in Progress.

#### Surprises & Discoveries

Document unexpected behaviors, bugs, optimizations, or insights discovered during implementation:

```markdown
## Surprises & Discoveries

- **Discovery:** Library X's encode() method accepts bytes but not bytearray
  **Evidence:** `python3 -c "import x; x.encode(bytearray([1,2]))"` raised TypeError
- **Bug found:** Existing parse() crashes on empty input (not our bug, but we fixed it)
```

Provide concise evidence (test output is ideal). This section prevents the same surprise from hitting twice.

#### Progress

Maintain a checkbox list with timestamps summarizing granular progress:

```markdown
## Progress

- [x] (2026-05-29 14:00 CST) Plan written
- [x] (2026-05-29 14:15 CST) Task 1: User model created, tests passing
- [ ] Task 2: Authentication endpoint (in progress: POST /login done, GET /verify remaining)
- [ ] Task 3: Error handling middleware
```

Every stopping point must be documented here. Split partially completed tasks into "done" and "remaining" lines.

#### Outcomes & Retrospective

At milestone completion or plan completion, write a retrospective:

```markdown
## Outcomes & Retrospective

**Achieved:** [Summary of what was built]
**Verified by:** [Command/output that proves it works]
**Remaining:** [Known gaps, known bugs, deferred items]
**Lessons learned:** [What to do differently next time]
```

### Self-Containment Rules (NON-NEGOTIABLE)

1. **Every plan must be fully self-contained.** A novice with only this plan and the current code tree can implement it end-to-end.
2. **Define every term of art** in plain language. Don't say "middleware" without explaining what it means in this project.
3. **Do not point to external blogs or docs.** If knowledge is required, embed it in the plan in your own words.
4. **Acceptance must be phrased as behavior a human can verify** (e.g. "after starting the server, navigating to /health returns HTTP 200 with body OK") — not internal attributes ("added a HealthCheck struct").
5. **Be idempotent.** Steps can be run multiple times without damage. If a step can fail halfway, include retry or rollback instructions.

### Task Structure

Each task follows this format:

````markdown
### Task N: [Descriptive Name]

**Objective:** What this task accomplishes (one sentence)

**Files:**
- Create: `exact/path/to/new_file.py`
- Modify: `exact/path/to/existing.py:45-67` (line numbers if known)
- Test: `tests/path/to/test_file.py`

**Step 1: Write failing test**

```python
def test_specific_behavior():
    result = function(input)
    assert result == expected
```

**Step 2: Run test to verify failure**

Run: `pytest tests/path/test.py::test_specific_behavior -v`
Expected: FAIL — "function not defined"

**Step 3: Write minimal implementation**

```python
def function(input):
    return expected
```

**Step 4: Run test to verify pass**

Run: `pytest tests/path/test.py::test_specific_behavior -v`
Expected: PASS

**Step 5: Commit**

```bash
git add tests/path/test.py src/path/file.py
git commit -m "feat: add specific feature"
```
````

## Writing Process

### Step 1: Understand Requirements

Read and understand:
- Feature requirements
- Design documents or user description
- Acceptance criteria
- Constraints

### Step 2: Explore the Codebase

Use Hermes tools to understand the project:

```python
# Understand project structure
search_files("*.py", target="files", path="src/")

# Look at similar features
search_files("similar_pattern", path="src/", file_glob="*.py")

# Check existing tests
search_files("*.py", target="files", path="tests/")

# Read key files
read_file("src/app.py")
```

### Step 3: Design Approach

Decide:
- Architecture pattern
- File organization
- Dependencies needed
- Testing strategy

### Step 4: Write Tasks

Create tasks in order:
1. Setup/infrastructure
2. Core functionality (TDD for each)
3. Edge cases
4. Integration
5. Cleanup/documentation

### Step 5: Add Complete Details

For each task, include:
- **Exact file paths** (not "the config file" but `src/config/settings.py`)
- **Complete code examples** (not "add validation" but the actual code)
- **Exact commands** with expected output
- **Verification steps** that prove the task works

### Step 6: Review the Plan

Check:
- [ ] Tasks are sequential and logical
- [ ] Each task is bite-sized (2-5 min)
- [ ] File paths are exact
- [ ] Code examples are complete (copy-pasteable)
- [ ] Commands are exact with expected output
- [ ] No missing context
- [ ] DRY, YAGNI, TDD principles applied
- [ ] ExecPlan sections present: Decision Log, Surprises & Discoveries, Progress, Outcomes & Retrospective
- [ ] Self-contained (no external docs assumed)
- [ ] Observable acceptance criteria (not "added struct X" but "run Y, see Z")
- [ ] Idempotent (steps safe to rerun without damage)

### Step 7: Save the Plan

```bash
mkdir -p docs/plans
# Save plan to docs/plans/YYYY-MM-DD-feature-name.md
git add docs/plans/
git commit -m "docs: add implementation plan for [feature]"
```

## Principles

### DRY (Don't Repeat Yourself)

**Bad:** Copy-paste validation in 3 places
**Good:** Extract validation function, use everywhere

### YAGNI (You Aren't Gonna Need It)

**Bad:** Add "flexibility" for future requirements
**Good:** Implement only what's needed now

```python
# Bad — YAGNI violation
class User:
    def __init__(self, name, email):
        self.name = name
        self.email = email
        self.preferences = {}  # Not needed yet!
        self.metadata = {}     # Not needed yet!

# Good — YAGNI
class User:
    def __init__(self, name, email):
        self.name = name
        self.email = email
```

### TDD (Test-Driven Development)

Every task that produces code should include the full TDD cycle:
1. Write failing test
2. Run to verify failure
3. Write minimal code
4. Run to verify pass

See `test-driven-development` skill for details.

### Frequent Commits

Commit after every task:
```bash
git add [files]
git commit -m "type: description"
```

## Common Mistakes

### Vague Tasks

**Bad:** "Add authentication"
**Good:** "Create User model with email and password_hash fields"

### Incomplete Code

**Bad:** "Step 1: Add validation function"
**Good:** "Step 1: Add validation function" followed by the complete function code

### Missing Verification

**Bad:** "Step 3: Test it works"
**Good:** "Step 3: Run `pytest tests/test_auth.py -v`, expected: 3 passed"

### Missing File Paths

**Bad:** "Create the model file"
**Good:** "Create: `src/models/user.py`"

## Execution Handoff

After saving the plan, offer the execution approach:

**"Plan complete and saved. This plan is a living document — I'll keep its Decision Log, Progress, and Surprises sections updated as I implement. Ready to execute using subagent-driven-development — I'll dispatch a fresh subagent per task with two-stage review (spec compliance then code quality). Shall I proceed?"**

When executing, use the `subagent-driven-development` skill:
- Fresh `delegate_task` per task with full context
- Spec compliance review after each task
- Code quality review after spec passes
- Proceed only when both reviews approve
- Update Decision Log + Surprises + Progress after each milestone

## Remember

```
Bite-sized tasks (2-5 min each)
Exact file paths
Complete code (copy-pasteable)
Exact commands with expected output
Verification steps
DRY, YAGNI, TDD
Frequent commits

Self-contained (novice can run it)
Decision Log (every choice needs a rationale)
Surprises & Discoveries (capture unexpected findings)
Progress tracking (timestamped checkboxes)
Outcomes & Retrospective (learn from each plan)
Observable acceptance (not "added struct" but "run X, see Y")
Idempotent steps (safe to rerun without damage)
```

**A good plan makes implementation obvious.**
