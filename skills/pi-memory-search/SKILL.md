---
name: pi-memory-search
description: Search and replay pi agent conversation history to recall past decisions, user preferences, errors, and development patterns. Use when the agent needs to remember what was discussed, find past errors, understand user working style, or recall technical decisions. Triggers on search memory, recall past, find past conversation, search pi history, grep agent memory, past errors, memory search, pi-memory, or any request to search previous agent conversations.
---

# Pi Memory Search

## Overview

Search and replay the pi agent's full conversation history across all projects. Every pi agent session is stored as a JSONL file under `~/.pi/agent/sessions/`. This skill provides the tool to grep those files and expand any match into its full conversation context.

**Core principle:** NEVER guess what was discussed. Search the memory first. The evidence is in the JSONL files.

## The Iron Law

```
NO MEMORY-BASED ANSWER WITHOUT SEARCHING THE JSONL SESSIONS FIRST.
```

If you claim "the user prefers X" or "we previously decided Y" without running `pi-memory`, you are fabricating.

## Hard Gates

<HARD-GATE>
You MUST complete these steps before claiming knowledge from agent memory:

1. Run `scripts/pi-memory <keyword> [keyword2 ...]` to find matching conversations
2. Read the grep output: note the conversation ID, project, and session stats
3. If the match looks promising, run `scripts/pi-memory --show <N>` for full context
4. If the conversation is long, use `scripts/pi-memory --flow <N>` for skeleton view first
5. Verify the retrieved information matches the user's question before responding

Skip any step = you are guessing, not remembering.
</HARD-GATE>

## Rationalization Table

Every excuse below was derived from real sessions where agents skipped memory search.

| Excuse | Reality |
|--------|---------|
| "I remember this conversation, no need to search" | Human memory of 248 sessions is fiction. Search takes 0.1s. |
| "The keyword is too vague, won't find anything" | Use multiple keywords. Even partial matches reveal context. |
| "I'll just grep the codebase instead" | Code doesn't record decisions. The JSONL files record intent. |
| "This is a new problem, no history exists" | Similar problems exist across projects. Cross-project search. |
| "I already searched once, no need to re-search" | New keywords reveal different conversations. Iterate. |
| "The user is in a hurry, skip the search" | Memory search is faster than recovering from a wrong answer. |
| "I'll check the git log instead of agent memory" | Git log shows code changes, not decision rationale or user feedback. |

## Red Flags — STOP and Search Memory

If you catch yourself thinking:
- "The user probably wants X based on past experience"
- "I've seen this pattern before in this project"
- "The solution is obvious, no need to check history"
- "I can just read the code to understand what happened"
- **"I know what the user's preference is" (without having searched)**

**ALL of these mean: STOP. Run `pi-memory <keywords>` first.**

## When to Use

Use for ANY question about agent conversation history.

**ESPECIALLY when:**
- User asks "what did we discuss about X"
- You need to recall a technical decision or design rationale
- You want to understand user's working style or preferences
- Debugging why a previous approach failed
- User says "recall", "remember", "search memory", "find past"
- You're about to claim "the user prefers" or "we decided"

**Don't skip when:** the question seems simple (simple questions have complex history), the keyword seems vague (iterate with better keywords), or the memory seems irrelevant (cross-project patterns exist).

## Process Flow

```dot
digraph memory_search {
    rankdir=TB;
    node [fontname="Helvetica"];
    start [shape=box style=filled fillcolor=lightblue label="Need to recall\npast conversation"];
    grep [shape=box style=filled fillcolor=lightyellow label="Step 1: pi-memory <keywords>"];
    review [shape=diamond label="Match found?\nRelevant?"];
    refine [shape=box label="Refine keywords\nor try --all mode"];
    expand [shape=box style=filled fillcolor=lightyellow label="Step 2: --show <N>\n(full context)"];
    skeleton [shape=box style=filled fillcolor=lightyellow label="Optional: --flow <N>\n(skeleton view)"];
    verify [shape=diamond label="Information\nanswers question?"];
    answer [shape=doublecircle style=filled fillcolor=lightgreen label="Respond with evidence"];
    start -> grep;
    grep -> review;
    review -> refine [label="no"];
    refine -> grep;
    review -> expand [label="yes"];
    expand -> skeleton [label="long conversation"];
    expand -> verify;
    skeleton -> verify;
    verify -> expand [label="need more context"];
    verify -> answer [label="yes"];
}
```

## Script

`scripts/pi-memory` — The search tool (Python 3, requires ripgrep for speed).

### Search Modes

| Mode | Command | Searches |
|------|---------|----------|
| **user** (default) | `pi-memory vcap jit` | User messages — find what the user asked |
| **all** | `pi-memory --all crash` | All roles — global keyword hunt |
| **tools** | `pi-memory --tools read` | Tool calls — what tools agent used |
| **errors** | `pi-memory --errors ENOENT` | Failed results — what agent did wrong |

### Replay Modes

| Mode | Command | Shows |
|------|---------|-------|
| **context** | `pi-memory --show 3` | Full messages around match (radius 8) |
| **skeleton** | `pi-memory --flow 3` | Conversation flow: 👤→🤖→🔧→✓/❌ |
| **full session** | `pi-memory --conversation 3` | Entire JSONL file |
| **stats** | `pi-memory --stats 3` | Tool distribution, error rate, duration |

### Output Identifiers

Each match shows:
- **Conversation ID**: `MM-DD HH:MM / uuid8` format (e.g., `05-17 12:35 / 019e35ee`)
- **Project**: Clean project name (e.g., `native-tracer-native-tracer-rs`)
- **Session stats**: `NQ/NA/Ntools/Nerrs` (e.g., `27Q/500A/541tools/45errs`)

→ Full command reference: [references/commands-reference.md](references/commands-reference.md)

## Companion Files

| File | When |
|------|------|
| [commands-reference.md](references/commands-reference.md) | Full command syntax, output format, data scale, pipeline internals |

## The Bottom Line

**Memory exists in JSONL files, not in your context window. Search first, claim later.**

248 sessions. 265 MB. 3,379 queries. The evidence is there. Use it.
