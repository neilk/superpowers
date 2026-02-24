# Superfriends Design

## What We're Building

A collaborative review step ("superfriends") that sits between brainstorming and implementation. After a design is approved, Claude optionally shares it with teammates via a Slack post and a comment on an existing Linear issue. Teammates can read, react, and comment asynchronously. When the user returns to their session, Claude fetches the thread and incorporates any feedback — optionally triggering another brainstorming round — before proceeding to the implementation plan.

## Why

The current superpowers workflow is optimized for solo development. The superfriends step prevents the AI from generating thousands of lines of code based on assumptions that a quick team check would have caught. It surfaces the design at the right moment: high-level enough to be readable by non-implementers, early enough to change course cheaply.

## Approach

### Workflow Integration

The brainstorming skill's closing handoff gets one new optional step:

> After writing and committing the design doc, ask: "Would you like to share this design with your team before continuing? I can post it to Linear and Slack for feedback (superfriends)."

If yes → invoke `superfriends`. If no → invoke `writing-plans` as before. Always optional, always user-initiated.

Brainstorming is also updated to ask for (or accept) a Linear issue URL/ID at the start, using it as initial context alongside files and recent commits.

### The Superfriends Skill

**Phase 1 — Share**
1. Read the design doc from `docs/plans/`
2. Post the full design (what/why/approach — no implementation tasks) as a comment on the existing Linear issue
3. Compose and post a Slack message to the configured channel: 2-3 sentence human-readable summary of what's being built and why, rough approach, link to the Linear issue, "feedback welcome" prompt
4. Display both links to the user; explain they can return anytime — with or without feedback

**Phase 2 — Resume**
When the user returns and says anything:
1. Fetch the Slack thread via MCP (replies and reactions)
2. Fetch the Linear issue comments via MCP
3. Summarize what was said, or note that there was no response
4. Ask: "Would you like to revisit the design based on this feedback, or continue to the implementation plan?"
5. Revisit → re-enter brainstorming with feedback as additional context
6. Continue → invoke `writing-plans`

### Content Formatting

**Linear comment:** Full design doc rendered as markdown. What we're building, why, the approach. No file paths, implementation steps, or code snippets.

**Slack message:** Short prose summary Claude composes from the design doc. No markdown walls. Readable in the Slack preview. Link to the Linear issue for full context.

### Configuration

- **Linear issue:** Provided by the user at the start of brainstorming. Used for context and as the posting target.
- **Slack channel:** Asked at superfriends invocation time if not already known for the session; no config file required.
- **MCP prerequisites:** The skill checks that both Linear and Slack MCP servers are available. If either is missing, it explains what needs to be configured and declines gracefully.

## What This Is Not

- Superfriends does not create a new Linear issue — it posts to the existing one
- It does not block the workflow if there's no feedback
- It does not automate approval — the user decides whether to act on feedback
- It does not expose implementation details (file paths, tasks, code) to reviewers
