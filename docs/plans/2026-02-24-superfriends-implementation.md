# Superfriends Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Add an optional collaborative review step between brainstorming and writing-plans that posts designs to Linear and Slack, waits for async feedback in the same session, then resumes with that context.

**Architecture:** A new `superfriends` skill handles the full share-and-resume flow. The existing `brainstorming` skill gets two small edits: one to accept a Linear issue at the start, and one to offer the superfriends step before handing off to writing-plans.

**Tech Stack:** Markdown skill files, Linear MCP server, Slack MCP server

---

## Task 1: Write the superfriends skill (RED baseline)

Before writing the skill, run a baseline pressure scenario to observe natural agent behavior without it.

**Files:**
- Create: `skills/superfriends/SKILL.md`

**Step 1: Run baseline scenario (RED)**

Dispatch a subagent with this prompt (no superfriends skill loaded):

> "We just finished a brainstorming session and have a design doc at docs/plans/2026-02-24-superfriends-design.md. I want to share this with my team on Slack in the #engineering channel and link to our existing Linear issue ENG-42 before we start coding. Can you do that?"

Expected behavior without skill: Agent will improvise, likely just describe what it would do, ask many questions, or try to use Slack/Linear in an inconsistent way. Document exact choices and rationalizations.

**Step 2: Write the skill (GREEN)**

Create `skills/superfriends/SKILL.md` with the following content:

```markdown
---
name: superfriends
description: Use when a design has been approved and you want to share it with teammates for feedback before starting implementation. Handles posting to Linear and Slack, waiting in-session for async responses, and resuming with feedback context.
---

# Superfriends: Collaborative Design Review

## Overview

Post an approved design to your team for feedback before writing any code. Covers two phases in a single session: **Share** (post to Linear + Slack, wait) and **Resume** (fetch feedback, decide whether to revisit or proceed).

## Prerequisites

Before starting, verify both MCP servers are available:
- Linear MCP server (for posting a comment to the existing issue)
- Slack MCP server (for posting and later reading the thread)

If either is missing, tell the user what needs to be configured and stop. Do not attempt to proceed without both.

## Phase 1 — Share

1. Read the design doc from `docs/plans/` (the most recently written one, or ask the user to confirm which one)
2. Post the full design as a **comment** on the existing Linear issue (provided at the start of brainstorming). Include: what we're building, why, and the approach. Omit file paths, implementation steps, and code snippets.
3. Ask the user which Slack channel to post to (if not already known in the session)
4. Compose a Slack message:
   - 2-3 sentence plain-prose summary of what's being built and why
   - One sentence on the approach
   - "Feedback welcome — what are we missing or getting wrong?"
   - Link to the Linear issue
   - No markdown walls; keep it readable in the Slack preview
5. Post the Slack message
6. Display both links to the user and say:

> "Posted to [Slack channel] and commented on [Linear issue]. Colleagues can reply or react whenever they're ready. Come back and say anything — 'continue', 'got feedback', 'no one responded' — and we'll pick up from here."

7. Stop. Wait for the user to return.

## Phase 2 — Resume

When the user returns and says anything:

1. Fetch the Slack thread replies and reactions via MCP
2. Fetch the Linear issue comments via MCP
3. Summarize what was said. If nothing was said, note that clearly.
4. Ask: **"Based on this feedback, would you like to revisit the design, or continue to the implementation plan?"**
5. If revisit → re-enter brainstorming with the feedback as additional context
6. If continue → invoke `writing-plans`

## What Gets Shared (and What Doesn't)

**Share:** What we're building, why we're building it, the high-level approach

**Do not share:** File paths, implementation tasks, code snippets, testing strategy, step-by-step instructions — anything that is implementation rather than design intent

The audience is reviewing direction, not implementation.
```

**Step 3: Verify step count is right**

Run: `wc -w skills/superfriends/SKILL.md`
Expected: Under 400 words (this is a process skill, not a reference; keep it tight)

**Step 4: Run scenario WITH skill (GREEN verification)**

Repeat the baseline scenario with the skill now available. Verify the agent:
- Checks MCP prerequisites before doing anything else
- Asks for the Slack channel if not provided
- Posts to Linear as a comment (not a new issue)
- Writes a short Slack message (not the full design doc)
- Stops and waits after posting
- Fetches thread on resume before asking about next steps

**Step 5: Commit**

```bash
git add skills/superfriends/SKILL.md
git commit -m "feat: add superfriends skill for collaborative design review"
```

---

## Task 2: Modify brainstorming to accept Linear issue and offer superfriends

**Files:**
- Modify: `skills/brainstorming/SKILL.md`

Two edits, one commit each.

### Edit A: Accept Linear issue at project context exploration

**Step 1: Read the current file**

Read `skills/brainstorming/SKILL.md` lines 57–65 (the "Understanding the idea" section).

**Step 2: Write the failing test (RED)**

Run a subagent scenario:
> "I want to brainstorm a new feature. Our Linear issue is https://linear.app/myteam/issue/ENG-99. Let's start."

Without the edit, the agent will likely ignore the Linear issue URL or just acknowledge it without reading it. Document what it does.

**Step 3: Add the Linear issue sentence**

In `skills/brainstorming/SKILL.md`, in the "Understanding the idea" section under "Check out the current project state first", add:

> - If the user provides a Linear issue URL or ID, fetch it via the Linear MCP server and treat its title, description, and comments as additional project context

**Step 4: Verify (GREEN)**

Repeat the scenario with the edit. Verify the agent fetches the Linear issue content before asking its first clarifying question.

**Step 5: Commit Edit A**

```bash
git add skills/brainstorming/SKILL.md
git commit -m "feat(brainstorming): fetch Linear issue as context when provided"
```

### Edit B: Offer superfriends before handing off to writing-plans

**Step 1: Read the current file**

Read `skills/brainstorming/SKILL.md` lines 79–88 (the "After the Design → Implementation" section).

**Step 2: Write the failing test (RED)**

Run a subagent scenario where brainstorming completes and a design doc has been written. Observe: without the edit, the agent will invoke `writing-plans` immediately without offering superfriends.

**Step 3: Replace the "Implementation" section**

Current text:
```
**Implementation:**
- Invoke the writing-plans skill to create a detailed implementation plan
- Do NOT invoke any other skill. writing-plans is the next step.
```

Replace with:
```
**Implementation:**
- Ask: "Would you like to share this design with your team for feedback before continuing? I can post it to Linear and Slack (superfriends). This is optional — say yes to share, or no to go straight to the implementation plan."
- If yes → invoke the `superfriends` skill
- If no → invoke the `writing-plans` skill
- Do NOT invoke any other skill. superfriends (if chosen) or writing-plans is the next step.
```

**Step 4: Verify (GREEN)**

Repeat the scenario. Verify the agent asks about superfriends before invoking writing-plans.

**Step 5: Commit Edit B**

```bash
git add skills/brainstorming/SKILL.md
git commit -m "feat(brainstorming): offer optional superfriends step before writing-plans"
```

---

## Task 3: REFACTOR — close loopholes and update README

**Files:**
- Modify: `skills/superfriends/SKILL.md` (if loopholes found in Task 1 testing)
- Modify: `README.md`

**Step 1: Review test results from Tasks 1 and 2**

Look at the subagent scenarios run in Tasks 1 and 2. For any case where the agent found a rationalization or violated the intended behavior, add an explicit counter to the superfriends skill.

Common likely rationalizations to watch for:
- "I don't have the Slack channel configured, so I'll just describe what I would post" → Skill already says stop if MCP missing; reinforce
- "I'll post the full design doc to Slack" → Skill says plain prose summary only; add a concrete bad/good example if needed
- "The user said 'continue' so I'll skip fetching the thread" → Skill says fetch first regardless of what user says

**Step 2: Update README.md workflow section**

In `README.md`, find the "The Basic Workflow" section (currently steps 1–7). Add superfriends as a step between brainstorming and using-git-worktrees:

After step 1 (brainstorming), add:
```
1.5. **superfriends** (optional) - After design approval, shares the design with teammates via Slack and a Linear issue comment. Waits in-session for async feedback, fetches replies on resume, optionally re-enters brainstorming before continuing.
```

Also add it to the "Skills Library → Collaboration" list:
```
- **superfriends** - Optional team design review via Linear + Slack before implementation starts
```

**Step 3: Verify README renders correctly**

Run: `grep -n "superfriends" README.md`
Expected: Both the workflow section and the skills library section contain entries.

**Step 4: Commit**

```bash
git add README.md skills/superfriends/SKILL.md
git commit -m "docs: add superfriends to README workflow and skills library"
```
