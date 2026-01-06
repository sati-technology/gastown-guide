# Troubleshooting Guide

Common issues and solutions when using Gastown and Ralph Wiggum.

## Installation Issues

| Problem | Solution |
|---------|----------|
| `gt: command not found` | Add Go bin to PATH: `export PATH="$PATH:$HOME/go/bin"` |
| `bd: command not found` | Install Beads: `go install github.com/steveyegge/beads/cmd/bd@latest` |
| Go version too old | Requires Go 1.24+. Download from https://go.dev/dl/ |
| Git worktree errors | Requires Git 2.20+. Update git or check with `git --version` |
| tmux session issues | Install tmux 3.0+: `sudo apt install tmux` or `brew install tmux` |

## Runtime Issues

| Problem | Solution |
|---------|----------|
| "No rig found" | Run `gt rig add <name> <url>` to add your project first |
| Polecat won't spawn | Check `gt doctor` for configuration issues |
| Convoy stuck | Check `gt convoy status` - may need to manually close stuck issues |
| Agent lost context | This is normal - work persists in git hooks. Session can cycle. |
| Hook not found | Verify rig exists: `gt rig list` |
| Dashboard won't start | Check port availability: `lsof -i :8080` |

## Ralph Wiggum Issues

| Problem | Solution |
|---------|----------|
| Runaway loop | Use `/cancel-ralph` immediately |
| Loop exits early | Ensure completion promise matches exactly (case-sensitive) |
| High API costs | Always use `--max-iterations` as safety limit |
| Plugin not found | Install with `/plugin install ralph-wiggum@claude-plugins-official` |
| jq dependency (Windows) | Install jq or use WSL |

## Debugging Commands

```bash
# Check installation health
gt doctor

# Auto-fix common issues
gt doctor --fix

# See all agent states
gt agents

# Check convoy progress
gt convoy status

# Verify rigs exist
gt rig list

# Check tmux sessions
tmux list-sessions

# View polecat logs
gt polecat logs <name>
```

## Common Scenarios

### Polecat Appears Stuck

1. Check if session is actually running:
   ```bash
   gt agents
   ```

2. Check convoy status:
   ```bash
   gt convoy status
   ```

3. Session cycling is normal - the work persists in the git worktree even if the Claude session restarts.

4. If truly stuck, nuke and respawn:
   ```bash
   gt polecat nuke <name>
   gt sling <issue> <rig>
   ```

### Mayor Won't Attach

1. Verify installation:
   ```bash
   gt doctor
   ```

2. Check if another Mayor session is running:
   ```bash
   tmux list-sessions | grep mayor
   ```

3. Kill existing session if needed:
   ```bash
   tmux kill-session -t gt-mayor
   ```

### Convoy Not Tracking Issues

1. Verify issues exist:
   ```bash
   bd mol list
   ```

2. Check convoy configuration:
   ```bash
   gt convoy show <convoy-id>
   ```

3. Manually add issues if needed:
   ```bash
   bd dep add <convoy-id> <issue-id> --type=tracks
   ```

### Ralph Loop Won't Complete

1. Ensure completion promise is exact match (case-sensitive)

2. Check if Claude is outputting the promise correctly

3. Add debugging to your prompt:
   ```
   Before outputting the completion promise, first output:
   "DEBUG: About to output completion promise"
   Then output: <promise>COMPLETE</promise>
   ```

4. Use a more unique promise to avoid false matches:
   ```
   <promise>TASK_XYZ_COMPLETE_2024</promise>
   ```

### High API Costs

1. Always set `--max-iterations`:
   ```bash
   /ralph-loop "task" --max-iterations 20
   ```

2. Start with small iteration limits and increase as needed

3. Monitor progress and cancel if task is going in circles

4. Use clearer completion criteria to reduce wasted iterations

5. Consider breaking large tasks into smaller convoy issues

## Getting Help

- [Gastown GitHub Issues](https://github.com/steveyegge/gastown/issues)
- [Claude Code Documentation](https://docs.anthropic.com/claude-code)
- Run `gt help` for command reference
- Run `gt <command> --help` for specific command help
