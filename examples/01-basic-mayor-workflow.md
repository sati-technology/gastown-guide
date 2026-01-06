# Example 1: Basic Mayor Workflow

The simplest way to use Gastown - let the Mayor orchestrate everything.

## Setup

```bash
# Ensure Gastown is installed
gt doctor

# Add your project as a rig
gt rig add myproject https://github.com/you/your-repo.git

# Attach to the Mayor
gt mayor attach
```

## In the Mayor Session

Simply describe what you want to build in natural language:

```
I need to add user authentication to the myproject rig.

Requirements:
- JWT-based authentication
- Login and registration endpoints
- Password hashing with bcrypt
- Protected route middleware
- Basic tests for auth flows

Please create a convoy and spawn appropriate polecats to complete this work.
```

## What Happens

The Mayor will:

1. **Analyze the request** - Break down into discrete tasks
2. **Create issues** in Beads:
   - `auth-models` - User model and password hashing
   - `auth-endpoints` - Login/register API endpoints
   - `auth-middleware` - JWT validation middleware
   - `auth-tests` - Test suite for auth flows
3. **Create a convoy** to track all issues together
4. **Spawn polecats** for parallel work where possible
5. **Coordinate dependencies** - e.g., models before endpoints
6. **Report progress** as work completes

## Monitoring Progress

```bash
# Check convoy status
gt convoy status

# List all active agents
gt agents

# View specific convoy details
gt convoy show <convoy-id>

# Launch dashboard for visual monitoring
gt dashboard --port 8080
```

## When Complete

The Mayor will:
- Summarize what was accomplished
- Report any issues encountered
- Notify if configured with `--notify`

## Tips

- Be specific about requirements to reduce back-and-forth
- Include acceptance criteria when possible
- Let the Mayor ask clarifying questions rather than guessing
- Monitor progress periodically for complex tasks
