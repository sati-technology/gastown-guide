# Example 6: Bug Investigation and Fix

Use Gastown for systematic bug hunting with optional Ralph iteration for complex fixes.

## Scenario

Users report being logged out randomly after ~5 minutes of inactivity.

## Setup

```bash
# Add project
gt rig add auth-service https://github.com/you/auth-service.git

# Attach to Mayor
gt mayor attach
```

## Initial Investigation (Mayor)

```
There's a critical bug: Users are being logged out after approximately 5 minutes of inactivity, even though our session timeout should be 30 minutes.

Please investigate this in the auth-service rig:
1. Analyze the authentication flow
2. Check session/token configuration
3. Identify potential causes
4. Create issues for the investigation and fix

Focus areas:
- JWT token expiration settings
- Session management code
- Token refresh mechanisms
- Any recent changes to auth code
```

## Mayor Creates Investigation Convoy

```bash
gt convoy create "Auth Timeout Bug" \
  investigate-jwt-config \
  investigate-session-mgmt \
  investigate-refresh-flow \
  implement-fix \
  add-regression-tests
```

## Investigation Phase (Polecats)

### JWT Configuration Investigation

```bash
gt sling investigate-jwt-config auth-service
```

Polecat investigates and reports:

```
Investigation Results:

1. JWT Configuration found in src/config/auth.ts:
   - accessTokenExpiry: '5m'  // <- FOUND IT
   - refreshTokenExpiry: '7d'

2. The access token expires in 5 minutes, matching user reports.

3. However, refresh token is 7 days, so auto-refresh should work.

4. Checking refresh mechanism...

Conclusion: Access token expiry is correct at 5m for security,
but the refresh mechanism may not be triggering properly.

Next step: Investigate refresh flow.
```

### Refresh Flow Investigation

```bash
gt sling investigate-refresh-flow auth-service
```

Polecat investigates:

```
Investigation Results:

1. Refresh endpoint exists at POST /auth/refresh

2. Frontend code check needed - the refresh interceptor may not be
   calling this endpoint before token expiry.

3. Found issue in src/middleware/auth.ts:
   - Token is validated but no "about to expire" warning is sent
   - Frontend has no way to know when to refresh proactively

4. Also found: Refresh endpoint requires valid (not expired) access token
   - This is wrong! Refresh should work with expired access token
   - Line 47: validateAccessToken() called before refresh

ROOT CAUSE IDENTIFIED:
- Access token expires in 5m
- Refresh requires valid access token
- Once expired, user cannot refresh → logged out

Fix needed: Allow refresh with expired access token (validate refresh token only)
```

## Fix Implementation with Ralph

```bash
gt sling implement-fix auth-service
```

```bash
/ralph-loop "Fix the authentication timeout bug.

ROOT CAUSE: Refresh endpoint incorrectly requires valid access token.
Users can't refresh after access token expires (5 minutes).

REQUIRED FIX:
1. Modify POST /auth/refresh to only validate refresh token
2. Remove access token validation from refresh flow
3. Add test case for refreshing with expired access token
4. Add test case for refreshing with invalid refresh token (should fail)

Location: src/middleware/auth.ts and src/routes/auth.ts

Steps:
1. Find refresh endpoint handler
2. Remove validateAccessToken middleware from refresh route
3. Ensure validateRefreshToken is still applied
4. Write test: expired access token + valid refresh token → success
5. Write test: any access token + invalid refresh token → 401
6. Run all auth tests: npm test -- --grep auth
7. Verify existing tests still pass

When fix is implemented and all tests pass:
<promise>AUTH_BUG_FIXED</promise>" \
--completion-promise "AUTH_BUG_FIXED" \
--max-iterations 20
```

## Regression Tests

```bash
gt sling add-regression-tests auth-service
```

```bash
/ralph-loop "Add comprehensive regression tests for auth timeout.

New tests needed in test/auth.test.ts:

1. 'should refresh token when access token is expired'
   - Create user, get tokens
   - Wait/mock access token expiry
   - Call refresh with expired access + valid refresh
   - Assert: new tokens returned

2. 'should reject refresh with invalid refresh token'
   - Call refresh with any access + invalid refresh
   - Assert: 401 Unauthorized

3. 'should reject refresh with expired refresh token'
   - Mock expired refresh token
   - Assert: 401 Unauthorized

4. 'should maintain session across token refresh'
   - Login, refresh, verify user data accessible

5. 'should handle concurrent refresh requests'
   - Multiple simultaneous refresh calls
   - All should succeed or gracefully handle

Run tests after each addition: npm test -- --grep auth

When all tests are written and passing:
<promise>REGRESSION_TESTS_COMPLETE</promise>" \
--completion-promise "REGRESSION_TESTS_COMPLETE" \
--max-iterations 15
```

## Convoy Completion

```bash
gt convoy status

# Output:
# Auth Timeout Bug
#   investigate-jwt-config [completed]
#   investigate-session-mgmt [completed]
#   investigate-refresh-flow [completed]
#   implement-fix [completed]
#   add-regression-tests [completed]
#
# Status: COMPLETED
# Duration: 2h 34m
```

## Summary Report (Mayor)

Return to Mayor session for summary:

```
The auth timeout bug investigation and fix is complete.

Summary:
- Root cause: Refresh endpoint required valid access token
- Fix: Removed access token validation from refresh flow
- Tests: 5 new regression tests added
- All tests passing

Commits made:
- fix(auth): Allow refresh with expired access token
- test(auth): Add regression tests for token refresh

Ready for code review and deployment.
```

## Tips for Bug Investigation

1. **Start with Mayor** for initial analysis and planning
2. **Use polecats** for focused investigation tasks
3. **Document findings** in the polecat session
4. **Use Ralph** only for the implementation/fix phase
5. **Always add regression tests** to prevent recurrence
6. **Track in convoy** for visibility and history
