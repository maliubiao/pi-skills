# Pi Memory Search — Commands Reference

## Tool Location

`scripts/pi-memory` — The search and replay tool.

## How It Works

### Data Source
Pi agent stores every conversation as a JSONL file under:
```
~/.pi/agent/sessions/--<project-path>--/<timestamp>_<uuid>.jsonl
```

Each line is a JSON record with type: `session`, `model_change`, `thinking_level_change`, or `message` (role: user/assistant/toolResult).

### Search Pipeline

1. **ripgrep pre-filter** (0.01s): Finds candidate JSONL files containing any keyword
2. **Python JSON parse**: Filters records to only those matching ALL keywords in the target role
3. **Cache**: Saves results to `/tmp/pi_memory_last_grep.json` for `--show`/`--flow`/`--stats`/`--conversation`

### Data Scale
- 18 projects, 248 sessions, 265 MB
- 3,379 user queries, 45,013 tool calls
- Largest project: native-tracer-rs (131 sessions, 142 MB)

## All Commands

### Search
```bash
pi-memory <keyword> [...]           # Search user messages (default)
pi-memory --all <keyword> [...]     # Search all roles
pi-memory --tools <keyword> [...]   # Search tool calls
pi-memory --errors <keyword> [...]  # Search errors only
pi-memory --limit N <keyword> ...   # Limit results
```

### Replay
```bash
pi-memory --show <N>                # Show conversation context (radius 8)
pi-memory --show <N> --radius 20    # Wider context
pi-memory --flow <N>                # Conversation skeleton (no content)
pi-memory --conversation <N>        # Entire session file
pi-memory --stats <N>               # Session statistics
```

### Info
```bash
pi-memory --projects               # List all projects
```

## Output Format

### Grep Output
```
[1] 05-08 14:24 / 019e07fa    ← Conversation ID
  📁 native-tracer-native-tracer-rs  ← Project
  Session: 19Q/284A/279tools/7errs  ← Stats
  <matched text>
```

### Flow Mode Legend
- 👤 USER — user message
- 🤖 ASSISTANT — assistant response
- 🔧 toolname — tool call
- ✓ OK toolname — successful tool result
- ❌ FAIL toolname — failed tool result (red, with error message)
- 💭 thinking — agent reasoning (dimmed)

### Stats Mode
Shows: user queries count, assistant messages count, tool results, errors, error rate, tool distribution histogram, session duration.
