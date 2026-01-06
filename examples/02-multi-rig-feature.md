# Example 2: Multi-Rig Feature Development

Coordinate work across multiple repositories for a feature that spans your stack.

## Setup

```bash
# Add all relevant rigs
gt rig add backend https://github.com/you/api-service.git
gt rig add frontend https://github.com/you/web-app.git
gt rig add shared https://github.com/you/shared-types.git

# Attach to Mayor
gt mayor attach
```

## In the Mayor Session

```
I need to build a notifications feature that spans multiple rigs:

Backend (backend rig):
- Notification model with types: info, warning, error, success
- REST endpoints: GET /notifications, POST /notifications, PATCH /notifications/:id/read
- WebSocket support for real-time push
- Database migration

Frontend (frontend rig):
- NotificationBell component showing unread count
- NotificationDropdown with list of notifications
- Toast component for real-time notifications
- Integration with WebSocket

Shared (shared rig):
- TypeScript interfaces for Notification type
- Shared constants for notification types
- Validation schemas

Please coordinate this across all three rigs with proper dependency ordering.
```

## Expected Coordination

The Mayor will:

1. **Start with shared types** (no dependencies):
   - Spawn polecat for `shared-notification-types`

2. **Then backend** (depends on shared):
   - Spawn polecat for `backend-notification-model`
   - Spawn polecat for `backend-notification-api`
   - Spawn polecat for `backend-websocket` (can parallel with API)

3. **Then frontend** (depends on shared and backend):
   - Spawn polecat for `frontend-notification-components`
   - Spawn polecat for `frontend-websocket-integration`

4. **Track all in one convoy** for unified status

## Convoy Structure

```bash
gt convoy show notifications-feature

# Output:
# Convoy: notifications-feature
# Status: in_progress
# Issues:
#   - shared-notification-types [completed]
#   - backend-notification-model [completed]
#   - backend-notification-api [in_progress]
#   - backend-websocket [in_progress]
#   - frontend-notification-components [pending]
#   - frontend-websocket-integration [pending]
```

## Cross-Rig Considerations

- **Shared types first**: Prevents type mismatches between frontend/backend
- **API contracts**: Backend should complete before frontend integration
- **Parallel where possible**: Independent components can run simultaneously
- **Single convoy**: Unified view of cross-repo progress

## Tips

- Define clear interfaces in the shared rig first
- Specify API contracts explicitly in your request
- Let the Mayor determine optimal parallelization
- Use the dashboard for visual cross-rig progress tracking
