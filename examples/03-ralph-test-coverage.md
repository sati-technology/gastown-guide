# Example 3: Test Coverage Sprint with Ralph Wiggum

Use Ralph Wiggum's autonomous loops within a Gastown polecat for iterative test improvement.

## Setup

```bash
# Add your project
gt rig add myproject https://github.com/you/repo.git

# Spawn a dedicated polecat for testing work
gt sling improve-test-coverage myproject
```

## In the Polecat Session

Start a Ralph loop for iterative test improvement:

```bash
/ralph-loop "Improve test coverage in this codebase.

Current state: Run 'npm run test:coverage' to see current coverage.
Target: 85% line coverage minimum.

Process for each iteration:
1. Run coverage report: npm run test:coverage
2. Analyze the output to identify:
   - Files with lowest coverage
   - Uncovered functions and branches
   - Critical paths missing tests
3. Pick the most impactful uncovered code
4. Write comprehensive tests covering:
   - Happy path
   - Edge cases
   - Error conditions
5. Run tests to verify they pass
6. Check new coverage percentage
7. If coverage < 85%, continue to next iteration
8. If coverage >= 85%, output: <promise>COVERAGE_TARGET_MET</promise>

Priorities:
- Business logic over utility functions
- Error handling paths
- Integration points
- API endpoints

Do NOT:
- Write trivial tests just to increase numbers
- Skip edge cases
- Leave failing tests" \
--completion-promise "COVERAGE_TARGET_MET" \
--max-iterations 40
```

## What Happens

Ralph will iterate through the process:

**Iteration 1:**
- Run coverage report
- Identify `src/services/auth.ts` at 45% coverage
- Write tests for login, register, token refresh
- Coverage improves to 52%

**Iteration 2:**
- Run coverage report
- Identify `src/services/payment.ts` at 30% coverage
- Write tests for payment processing
- Coverage improves to 61%

**Iteration N:**
- Coverage reaches 85%
- Outputs `<promise>COVERAGE_TARGET_MET</promise>`
- Loop terminates

## Monitoring the Loop

```bash
# In another terminal, check progress
gt agents

# View polecat's work
git log --oneline -10  # See commits made

# Check coverage progress
npm run test:coverage  # Run manually to see current state
```

## Safety Considerations

1. **Always set max-iterations**: Prevents runaway costs
2. **Monitor periodically**: Check that progress is being made
3. **Use `/cancel-ralph`**: If loop is stuck or going in circles

## Cost Estimate

- ~40 iterations with moderate codebase
- Estimated cost: $20-50 depending on context size
- Break into smaller tasks if cost is a concern

## Tips

- Start with a higher coverage target and lower iterations to test the prompt
- Be specific about what "good tests" means for your codebase
- Include testing framework specifics if relevant (Jest, Vitest, etc.)
- Add constraints like "write tests in TypeScript" if needed
