# RTK - Rust Token Killer

**Usage**: Token-optimized CLI proxy (60-90% savings on dev operations)

## Meta Commands (always use rtk directly)

```bash
rtk gain              # Show token savings analytics
rtk gain --history    # Show command usage history with savings
rtk discover          # Analyze Claude Code history for missed opportunities
rtk proxy <cmd>       # Execute raw command without filtering (for debugging)
```

If `rtk gain` fails, check `which rtk` and `rtk --version`: a different `rtk` (Rust Type Kit) may be on PATH.

## Hook-Based Usage

All other commands are automatically rewritten by the Claude Code hook.
Example: `git status` → `rtk git status` (transparent, 0 tokens overhead)

⚠️ **Filtering is lossy**: rewrites can drop a command's only confirmation line, and may buffer output until exit (an empty log mid-run is not a hang). Verify a state-changing command with a follow-up state/JSON query, or run it via `rtk proxy` when the raw output IS the verification.
