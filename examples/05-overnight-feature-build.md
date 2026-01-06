# Example 5: Overnight Feature Build

The ideal Ralph Wiggum use case: well-defined feature, walk away, return to completed work.

## Prerequisites

- Clear, specific requirements
- Automatic verification (tests, linting)
- Tolerance for iteration costs
- Project with good existing patterns to follow

## Setup

```bash
# Add project
gt rig add dashboard https://github.com/you/analytics-app.git

# Spawn dedicated polecat
gt sling analytics-dashboard dashboard
```

## The Overnight Prompt

```bash
/ralph-loop "Build a complete analytics dashboard feature.

## Requirements

### Components to Create
1. **AnalyticsDashboard** - Main container component
2. **MetricCard** - Display single metric with trend indicator
3. **LineChart** - Time series visualization using recharts
4. **BarChart** - Categorical data visualization
5. **PieChart** - Distribution visualization
6. **DateRangePicker** - Select time period for data
7. **ExportButton** - Export data to CSV

### Data Integration
- Fetch from: GET /api/analytics?start=DATE&end=DATE
- Response shape:
  {
    metrics: { visitors: number, pageViews: number, bounceRate: number },
    timeSeries: { date: string, value: number }[],
    categories: { name: string, value: number }[]
  }
- Handle loading and error states
- Implement data caching with 5-minute TTL

### Functionality
- Responsive layout (mobile, tablet, desktop)
- Dark mode support using existing theme system
- Real-time updates via WebSocket when available
- Keyboard navigation for accessibility

### Testing Requirements
- Unit tests for all components (>80% coverage)
- Integration test for full dashboard flow
- Accessibility tests using jest-axe

### Code Quality
- TypeScript with strict mode
- Follow existing code style
- No lint errors
- Proper error boundaries

## Process for Each Iteration

1. Check current state of implementation
2. Identify next component/feature to implement
3. Write tests first (TDD)
4. Implement the feature
5. Run tests: npm test
6. Run lint: npm run lint
7. Fix any failures
8. Commit progress with descriptive message
9. Move to next item

## Completion Criteria

ALL of the following must be true:
- [ ] All 7 components implemented
- [ ] API integration working
- [ ] All tests passing
- [ ] Coverage > 80%
- [ ] No lint errors
- [ ] Build succeeds: npm run build
- [ ] Responsive on all breakpoints

When ALL criteria are met, output:
<promise>ANALYTICS_DASHBOARD_COMPLETE</promise>

## Important Notes
- If stuck on one component, move to another and return later
- Commit working code frequently
- Follow existing patterns in the codebase
- Ask for clarification via comments in code if requirements are ambiguous" \
--completion-promise "ANALYTICS_DASHBOARD_COMPLETE" \
--max-iterations 100
```

## What to Expect

### First Few Iterations
- Project structure analysis
- Basic component scaffolding
- Initial test setup

### Middle Iterations
- Core component implementation
- API integration
- Test writing and fixing

### Final Iterations
- Polish and edge cases
- Coverage improvements
- Build verification

## Monitoring (Optional)

You can periodically check progress:

```bash
# From another terminal
cd ~/gt/dashboard

# Check git history
git log --oneline -20

# Run tests manually
npm test

# Check current coverage
npm run test:coverage
```

## Morning After

1. Check if completed:
   ```bash
   gt convoy status
   ```

2. Review the work:
   ```bash
   git log --oneline -50
   git diff main..HEAD --stat
   ```

3. Run verification:
   ```bash
   npm test
   npm run build
   npm run lint
   ```

4. Code review the changes manually

## Cost Considerations

For a feature of this scope:
- Expect 50-100 iterations
- Estimated cost: $50-150
- Consider breaking into smaller tasks if budget is tight

## Recovery if Incomplete

If max-iterations hit before completion:

```bash
# Check what's done
npm test
git status

# Continue with another loop
/ralph-loop "Continue building the analytics dashboard.

Current state: [describe what's done based on your review]

Remaining work: [list incomplete items]

Continue implementation following the same patterns.

When complete: <promise>ANALYTICS_DASHBOARD_COMPLETE</promise>" \
--completion-promise "ANALYTICS_DASHBOARD_COMPLETE" \
--max-iterations 50
```

## Tips for Overnight Success

1. **Be exhaustively specific** - More detail = fewer wasted iterations
2. **Include test commands** - So Claude can verify its own work
3. **Set realistic iteration limits** - Better to continue than waste budget
4. **Use existing patterns** - Reference existing code style
5. **Define completion clearly** - Unambiguous success criteria
6. **Commit progress** - Don't lose work on session cycle
