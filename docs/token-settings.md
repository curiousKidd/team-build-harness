# Token & Context Settings (optional)

Agent teams multiply token use by team size. Two Claude Code environment variables can reduce it. Neither is required, and neither is applied by this plugin; they are user settings.

```json
// ~/.claude/settings.json (user level) or .claude/settings.json (project level)
{
  "env": {
    "MAX_THINKING_TOKENS": "10000",
    "CLAUDE_AUTOCOMPACT_PCT_OVERRIDE": "50"
  }
}
```

| Variable | Effect | Trade-off |
|----------|--------|-----------|
| `MAX_THINKING_TOKENS` | Caps hidden thinking per request | Lower caps can shorten reasoning on hard design/review tasks. Raise it for `opus` architect/QA roles if quality drops. |
| `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` | Compacts context earlier (at 50% of the window) | Long team runs lose detail sooner. Rely on `_workspace/` files, not conversation memory, for anything that must survive. |

## Source and confidence

These values are the defaults recommended by the [ECC](https://github.com/affaan-m/ECC) project, which also claims large cost reductions. Those savings figures are the author's own estimates; we have not measured them for harness teams. Compare `run-log.md` entries and your own usage before and after changing the values, and revert if results get worse.

Model choice is separate: harness sets `model` per agent (see SKILL.md Phase 3 "모델 설정"), so do not set a global `"model"` here.
