---
name: fork
description: Generates a comprehensive session context summary and copies it to clipboard via pbcopy. Use when the user says "/fork" or asks to fork/export the current session. Displays the context AND copies it for pasting into a new session.
license: MIT
compatibility: macOS (requires pbcopy)
metadata:
  author: Tim Schwarz
  version: "1.0"
---

# Fork Session Context

Generates a full session handoff document and copies it to the macOS clipboard using `pbcopy`, so it can be pasted into a new Copilot session to continue work.

## When to Use

- User types `/fork` or says "fork this session"
- User wants to export session context for a new chat
- User wants to hand off work to another session

## Execution Steps

1. **Read session metadata**: Use bash to find and read the current session's `workspace.yaml` from `~/.copilot/session-state/`. Match using the session ID from the system prompt's `<session_context>`.

2. **Read checkpoint history**: Read `checkpoints/index.md` and the latest checkpoint file from the session folder to get accumulated context.

3. **Compose the fork document** with these sections:

```markdown
## Session Fork — [session summary]
**Session ID**: `[uuid]`  
**Date**: [date]  
**CWD**: [working directory]

### What Was Done
[Bullet list of accomplishments from checkpoints + current conversation]

### Key Files
[Full paths with brief descriptions of all files created/modified]

### Technical Decisions & Context
[Important technical details, API behaviors, gotchas, credential locations (NOT values)]

### Environment
[Active MCPs, VPN state, auth status, important config locations]

### Pending / Unfinished Work
[Anything not yet completed that the new session should pick up]
```

4. **Copy to clipboard**: Pipe the full document to `pbcopy` using bash:
```bash
printf '%s' '<fork document>' | pbcopy
```

5. **Display to user**: Also show the full document in the response.

## Critical Rules

- Always use `pbcopy` to copy to clipboard
- Always display the output to the user too  
- Include FULL file paths, not just filenames
- Include credential locations (Keychain account names, env var names) but NEVER actual secret values
- Include enough detail that a brand new session can pick up exactly where this one left off
- Read actual session files — don't just summarize from memory
