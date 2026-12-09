---
title: "Always-On Agents Need Boring Infrastructure"
date: 2026-11-25
tags: ["AI", "Agents", "Infrastructure", "thoughts"]
summary: >
    Anthropic's guide to building always-on agents lays out five core
    infrastructure primitives. Here's how QMCP and AgentHost already cover most
    of them—and why none of it is AI magic.
---

> [!TIP]
> TL;DR: Anthropic's ["Building always-on agents"](https://claude.com/resources/articles/building-always-on-agents)
> defines the following key capabilities of background agents:
> an event inbox, timers, memory, permissions, and an outbox.
>
> None of those are magic! These pieces can be built with existing software
> patterns, and examples are available in some of my previous projects --
> [QMCP](https://github.com/muncus/qmcp) and
> [AgentHost](https://github.com/GoogleDevRelExplorations/agenthost).
> Memory is the exception, as that's usually an "agent-framework" level concern.

<!--more-->

Anthropic recently published an engineering guide on
[Building always-on agents](https://claude.com/resources/articles/building-always-on-agents).
They call out 5 specific capabilities that always-on agents need. Importantly,
these are all pretty familiar concepts in software infrastructure:

1. **Event inbox**
2. **Timers**
3. **Memory**
4. **Permissions**
5. **Outbox**

Reading through the list, I realized I've been building many of these pieces in
my own agent explorations through
[QMCP](https://github.com/muncus/qmcp) (my MCP-powered task queue and A2UI
kanban board) and
[AgentHost](https://github.com/GoogleDevRelExplorations/agenthost) (my
experimental Go framework for remote-first, authenticated agents).

Here is how those pieces map onto Anthropic's five primitives—and where the
boundaries sit.

{{< mermaid >}}
flowchart LR
    T[Timers / Scheduled & Cron] -->|Due items| I[QMCP Inbox]
    U[Human / Webhooks] -->|New tasks| I
    I -->|Poll or SSE| A[Agent Run]
    A <-->|Context & State| M[Agent Framework Memory]
    A -->|3LO Credential Injection| AH[AgentHost Auth Proxy]
    A -->|Stuck / Approval needed| NA[QMCP Needs Attention]
    NA -->|Human reply| I
    A -->|Completed work| O[QMCP Outbox]
{{< /mermaid >}}

## 1. Event Inbox -> QMCP `Inbox`

Anthropic describes the event inbox as a durable queue—a database table, a
handler that writes events to it, and a background worker that pulls from it
sequentially so concurrent triggers don't race or get lost.

I built [QMCP]({{< ref "qmcp-agent-controls" >}}) to serve this same need.
QMCP exposes a durable `Inbox` queue (backed by either an atomic JSONL file or
Google Cloud Firestore) over MCP or a JSON API, with live Server-Sent Events
(`/api/events`) and an [A2UI](http://a2ui.org) kanban board (and MCP App!).

Each item tracks its `status` (`open`, `in_progress`, `blocked`, `done`,
`cancelled`), `owner`, `assignee`, `position`, and a comment thread. (yes, this
is a micro-scale issue tracker).

Any agent with a schedule can poll the queue for available work, update the item
to self-assign and set the status to `in_progress`, and get to work.
If the agent crashes mid-run, the item remains claimed in the queue so agents
won't fight over it.

## 2. Timers -> QMCP `Scheduled` & Recurring Tasks

Anthropic splits timers into two categories:

Follow-ups
: Deadlines an agent sets for itself so it can check back later.

Schedules
: Recurring tasks that run on a known cadence.

These weren't initially on my radar for QMCP, but they were an easy addition.

- **Follow-ups:** Items can be created with a `deliver_at` timestamp (an offset
    like `in 1h`), placing them in the `Scheduled` queue so they stay out of
    `Inbox` until they are actually due.
- **Schedules:** Recurring tasks use cron expressions or durations like
    `@hourly`, `@daily`, `@weekly`, or `@every <duration>`.

Both types of timed tasks create Inbox tasks when they fire, so there's still
only one source of work -- the inbox.

## 3. Memory -> off-the-shelf component

In Anthropic's model, memory is a durable store of user instructions, user
notes, past messages, and task progress that gets loaded into the context window
at the start of a run (and optionally compacted or curated across sessions).

In practice, memory is tightly coupled to the agent framework and harness—whether
that's ADK's session and memory services, Claude Code's auto-memory, or
workspace files managed by the agent itself.

That said, Anthropic notes a useful rule of thumb: *memory should only hold what
the agent can't look up again; if something already lives in an issue tracker,
save a pointer instead.*

My approach here has been to use off-the-shelf memory components or ask the
agent to update local files. I've lately been leaning toward giving agents
ownership of Open Knowlege Format (OKF) bundles that they can write to, as the
OKF format is readable by both agents and humans. For bundle hygeine, I rely on
[okfctl](https://github.com/cwest/okfctl) to keep the bundle in working order.

## 4. Permissions -> AgentHost Auth + QMCP `Needs Attention`

Anthropic uses "permissions" for a few different capabilities: a
credential-injecting proxy, deferred actions waiting for human approval, and
automated risk classifiers (Claude's "auto mode").

Between AgentHost and QMCP, we cover the credential boundary and the
human-in-the-loop escalation path:

- **Credential-injecting proxy (`AgentHost`):** In
  [AgentHost](https://github.com/GoogleDevRelExplorations/agenthost), users
  authenticate via OpenID Connect (using a Backend-for-Frontend session pattern)
  and grant scoped access via 3-legged OAuth (3LO). Crucially, access tokens are
  never handed to the LLM. Instead, tools receive an HTTP client from
  `auth.NewClient` / `DelegatedAuthProvider` that injects the delegated
  credentials into outgoing requests—the exact proxy pattern Anthropic
  recommends.
- **Deferred approvals (`QMCP`):** When an agent gets stuck or needs a human
  decision before taking a risky action, it doesn't block the entire system or
  burn tokens waiting. It adds a comment explaining what it needs and moves the
  card to `Needs Attention`. A human can review it on the A2UI kanban board (or
  the embedded MCP App), leave a reply, and move it back to `Inbox`—while the
  agent is free to pick up other work in the meantime.

Automatic classifiers aren't something I've found myself needing, since I
usually take a pretty "hands-on" approach to working with agents. Auto modes are
available in claude and antigravity, so there's no need for me to reinvent this.

## 5. Outbox -> QMCP `Outbox`

Always-on agents should run mostly in the background, but need a way to indicate
"done" -- hence, the outbox.

QMCP models this directly with the `Outbox` queue (and `Archive` once reviewed).
When an agent finishes a task, it updates the item, and moves it to `Outbox`.
The human checks `Outbox` when they're ready, and can review the summary (or the
PR), and move on.

## Wrapping Up: It's Just Infrastructure

Looking at these capabilities, something sticks out to me: **none of these
capabilities are "AI magic".**

An event inbox is a task queue. Timers are cron jobs and delayed deliveries. A
credential store is an OAuth-injecting HTTP proxy. Deferred approvals and a
quiet outbox are just a ticketing system state machine.

Agents can be effective workers, but they are an awkward fit to the way humans
work together. Agents updating our regular issue trackers creates noise and
often triggers emails to other humans -- before anything has been reviewed!

To address this noise, we don't need a new mental model of work --
we need a system with different behavioral patterns, to preserve our most
limited resource - human attention.

What parts of your agent stack are still missing from this loop?
