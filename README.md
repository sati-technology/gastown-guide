# Gastown Agent Orchestration Guide

A comprehensive guide for Claude Code agents to use Gastown as an expert orchestrator, with optional Ralph Wiggum integration for autonomous loops.

## What is Gastown?

**Gastown** is a multi-agent orchestration system by Steve Yegge that coordinates multiple Claude Code agents working simultaneously. Its key innovation is **persistent work state stored in git-backed hooks**, allowing agents to maintain context across restarts.

### Core Problems Solved

- Agents lose context on restart
- Manual coordination becomes chaotic with 4-10+ agents
- Work state disappears from agent memory
- No reliable handoff mechanism between workers

## Installation

### Prerequisites

- **Go 1.24+**
- **Git 2.20+** (worktree support)
- **Beads CLI** (issue tracking)
- **tmux 3.0+** (for daemon mode)
- **Claude Code CLI**

### Install Commands

```bash
# Install Gastown and Beads
go install github.com/steveyegge/gastown/cmd/gt@latest
go install github.com/steveyegge/beads/cmd/bd@latest

# Add to PATH
export PATH="$PATH:$HOME/go/bin"

# Create workspace
gt install ~/gt --git
cd ~/gt

# Verify installation
gt doctor
```

## Architecture Components

| Component | Description |
|-----------|-------------|
| **Mayor** | Primary AI coordinator with full workspace context. Start here. |
| **Town** | Workspace directory (e.g., `~/gt/`) containing all projects and agents |
| **Rigs** | Project containers wrapping git repositories |
| **Hooks** | Git worktree-based persistent storage (survives crashes) |
| **Convoys** | Work tracking units bundling multiple issues |
| **Polecats** | Ephemeral worker agents that spawn, complete tasks, and disappear |
| **Crew** | Persistent workers with dedicated clones |
| **Beads** | Git-backed issue tracking system |

### Role Taxonomy

**Infrastructure Roles** (manage the system):
- **Mayor**: Global coordinator
- **Deacon**: Background supervisor daemon
- **Witness**: Per-rig lifecycle manager
- **Refinery**: Merge queue processor

**Worker Roles** (perform project work):
- **Polecat**: Ephemeral worker with own worktree
- **Crew**: Persistent worker with dedicated clone
- **Dog**: Deacon helper for infrastructure tasks

## Key Commands Reference

### Workspace Management

```bash
gt install <path>              # Create new town
gt rig add <name> <git-url>    # Add a project rig
gt rig list                    # List all rigs
gt crew add <name> --rig <rig> # Add crew member
```

### Agent Operations

```bash
gt agents                      # List all agents
gt mayor attach                # Attach to Mayor (start here!)
gt sling <issue> <rig>         # Spawn polecat for issue
gt done                        # Signal work completion
gt polecat nuke <name>         # Clean up polecat
```

### Convoy Management

```bash
gt convoy create "<name>" <issues...>  # Create convoy
gt convoy list                         # List active convoys
gt convoy list --all                   # Include closed
gt convoy status [convoy-id]           # Check status
gt convoy show <id>                    # Show details
```

### Configuration

```bash
gt config agent set <key> <value>   # Configure agent settings
gt config default-agent <name>      # Set default agent
gt dashboard --port 8080            # Launch web dashboard
```

### Beads (Issue Tracking)

```bash
bd formula list                # List available formulas
bd cook <formula>              # Execute a formula
bd mol pour                    # Create new molecule (issue)
```

## Recommended Workflow: MEOW

**M**ayor-**E**nhanced **O**rchestration **W**orkflow is the recommended pattern:

### Step-by-Step

1. **Start with the Mayor**: `gt mayor attach`
2. **Describe your goal** - Tell the Mayor what you want to build
3. **Mayor analyzes** - Breaks work into tasks automatically
4. **Creates convoy** - Bundles related issues
5. **Spawns agents** - Polecats for each task
6. **Distributes work** - Via hooks
7. **Tracks progress** - Through convoy status
8. **Summarizes results** - When complete

### Example Session

```bash
cd ~/gt
gt mayor attach

# In the Mayor session, describe your task:
# "Build a REST API with authentication, CRUD operations,
#  and comprehensive tests. Use the express-api rig."

# Mayor will:
# - Create issues for each component
# - Bundle them into a convoy
# - Spawn polecats for parallel work
# - Monitor and coordinate
```

## Polecat Lifecycle

Polecats are ephemeral workers with a specific lifecycle:

### Three Layers

1. **Session Layer (Ephemeral)**: Claude session cycles frequently - this is normal
2. **Sandbox Layer (Persistent)**: Git worktree persists from spawn to nuke
3. **Slot Layer (Persistent)**: Named allocation determines paths and tmux sessions

### Lifecycle Flow

```
gt sling → allocates slot → creates sandbox → starts Claude session
    ↓
Work proceeds (sessions may cycle, sandbox persists)
    ↓
gt done → signals completion
    ↓
Witness runs gt polecat nuke → cleanup
```

### Critical Rules

- **No idle state**: Polecats don't wait between tasks
- **Work assigned = polecat spawned**
- **Work done = polecat nuked**
- Session cycling does NOT mean work loss

## The Propulsion Principle

> "If you find something on your hook, YOU RUN IT"

Agents execute assigned work immediately without waiting for confirmation. Work is stored in git hooks that persist across restarts.

## Integrating Ralph Wiggum for Automation

### What is Ralph Wiggum?

Ralph Wiggum is a Claude Code plugin that creates **autonomous iteration loops**. It intercepts normal termination and re-injects the prompt, allowing continuous work until completion.

### Installation

```bash
# In Claude Code
/plugin install ralph-wiggum@claude-plugins-official
```

### Core Commands

```bash
# Start a Ralph loop
/ralph-loop "<prompt>" --max-iterations <n> --completion-promise "<text>"

# Cancel active loop
/cancel-ralph
```

### Combining Gastown + Ralph Wiggum

For maximum automation, use Ralph within Gastown polecats:

```bash
# 1. Spawn a polecat for complex work
gt sling feature-xyz myrig

# 2. In the polecat session, use Ralph for iterative work
/ralph-loop "Implement the authentication system. Requirements:
- JWT token generation and validation
- User registration and login endpoints
- Password hashing with bcrypt
- Tests with >80% coverage
- Output <promise>AUTH_COMPLETE</promise> when done." \
--completion-promise "AUTH_COMPLETE" \
--max-iterations 50
```

### Best Practices for Ralph Prompts

**1. Clear Completion Criteria**

```
Build feature X.

When complete:
- All tests passing (>80% coverage)
- No lint errors
- README updated
- Output: <promise>COMPLETE</promise>
```

**2. Incremental Goals**

```
Phase 1: Data models (tests)
Phase 2: API endpoints (tests)
Phase 3: Integration (tests)

Output <promise>COMPLETE</promise> when all phases done.
```

**3. Self-Correction Pattern**

```
Implement feature X using TDD:
1. Write failing tests
2. Implement feature
3. Run tests
4. If any fail, debug and fix
5. Refactor if needed
6. Repeat until all green
7. Output: <promise>COMPLETE</promise>
```

**4. Always Use Safety Limits**

```bash
/ralph-loop "task" --max-iterations 20  # Prevent runaway loops
```

## Monitoring and Dashboard

```bash
# Launch web dashboard
gt dashboard --port 8080

# Features:
# - Real-time agent status
# - Convoy progress tracking
# - Hook state visualization
# - Configuration management
```

## Quick Reference Cheat Sheet

| Task | Command |
|------|---------|
| Start Mayor | `gt mayor attach` |
| List agents | `gt agents` |
| Spawn worker | `gt sling <issue> <rig>` |
| Check convoy | `gt convoy status` |
| View dashboard | `gt dashboard --port 8080` |
| Start Ralph loop | `/ralph-loop "<prompt>" --max-iterations N` |
| Cancel Ralph | `/cancel-ralph` |
| Verify setup | `gt doctor` |

## Additional Resources

- [Troubleshooting Guide](TROUBLESHOOTING.md)
- [Workflow Examples](examples/)
- [Gastown GitHub Repository](https://github.com/steveyegge/gastown)
- [Ralph Wiggum Plugin](https://github.com/anthropics/claude-code/blob/main/plugins/ralph-wiggum/README.md)
- [Ralph Technique Origin](https://ghuntley.com/ralph/)

## License

MIT License
