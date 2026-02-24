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
