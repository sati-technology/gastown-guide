# Example 4: Codebase Migration with Convoy Tracking

Orchestrate a complex migration (e.g., React class components to hooks) using convoys for tracking.

## Setup

```bash
# Add project
gt rig add webapp https://github.com/you/react-app.git

# Attach to Mayor for planning
gt mayor attach
```

## Planning Phase (Mayor)

```
I need to migrate our React application from class components to functional components with hooks.

Current state:
- 47 class components
- Mix of lifecycle methods and state management
- Some components use Redux connect()

Requirements:
- Convert all class components to functional
- Replace lifecycle methods with useEffect
- Replace this.state with useState
- Update Redux connections to useSelector/useDispatch
- Maintain all existing tests (update as needed)
- No regressions in functionality

Please create a convoy with appropriate issues for this migration.
```

## Mayor Creates Convoy

The Mayor will create something like:

```bash
gt convoy create "React Hooks Migration" \
  analyze-components \
  migrate-simple-components \
  migrate-stateful-components \
  migrate-lifecycle-components \
  migrate-redux-components \
  update-tests \
  final-verification \
  --notify yourname
```

## Executing with Ralph (Per Polecat)

For each major migration issue, use Ralph within the polecat:

### Simple Components (stateless)

```bash
gt sling migrate-simple-components webapp
```

In polecat session:

```bash
/ralph-loop "Migrate stateless class components to functional components.

Find components that:
- Extend React.Component or React.PureComponent
- Have no state
- Have no lifecycle methods
- Only have a render() method

For each component:
1. Convert to arrow function component
2. Remove class syntax
3. Update imports if needed
4. Run tests for that component
5. Fix any test failures

After each component:
- Run: npm test -- --related
- If tests fail, fix before continuing

When ALL stateless components are converted and tests pass:
<promise>STATELESS_MIGRATION_COMPLETE</promise>" \
--completion-promise "STATELESS_MIGRATION_COMPLETE" \
--max-iterations 30
```

### Stateful Components

```bash
gt sling migrate-stateful-components webapp
```

```bash
/ralph-loop "Migrate stateful class components to hooks.

For each class component with state:
1. Identify all state properties
2. Convert each to useState hook
3. Update all this.setState calls
4. Update all this.state references
5. Convert to functional component syntax
6. Run component tests
7. Fix any failures

Patterns to handle:
- this.state = { foo: 1 } → const [foo, setFoo] = useState(1)
- this.setState({ foo: 2 }) → setFoo(2)
- this.setState(prev => ...) → setFoo(prev => ...)

When ALL stateful components are migrated and tests pass:
<promise>STATEFUL_MIGRATION_COMPLETE</promise>" \
--completion-promise "STATEFUL_MIGRATION_COMPLETE" \
--max-iterations 50
```

### Lifecycle Components

```bash
gt sling migrate-lifecycle-components webapp
```

```bash
/ralph-loop "Migrate lifecycle methods to useEffect.

Conversion patterns:
- componentDidMount → useEffect(() => {}, [])
- componentWillUnmount → useEffect(() => { return () => cleanup }, [])
- componentDidUpdate → useEffect(() => {}, [deps])
- shouldComponentUpdate → React.memo()

For each component:
1. Identify all lifecycle methods
2. Convert to appropriate useEffect patterns
3. Identify correct dependency arrays
4. Test the component behavior
5. Fix any regressions

When ALL lifecycle components are migrated:
<promise>LIFECYCLE_MIGRATION_COMPLETE</promise>" \
--completion-promise "LIFECYCLE_MIGRATION_COMPLETE" \
--max-iterations 40
```

## Monitoring Overall Progress

```bash
# Check convoy status
gt convoy status

# Should show something like:
# React Hooks Migration
#   analyze-components [completed]
#   migrate-simple-components [completed]
#   migrate-stateful-components [in_progress]
#   migrate-lifecycle-components [pending]
#   migrate-redux-components [pending]
#   update-tests [pending]
#   final-verification [pending]
```

## Final Verification

```bash
gt sling final-verification webapp
```

```bash
/ralph-loop "Final verification of React hooks migration.

Tasks:
1. Run full test suite: npm test
2. Run build: npm run build
3. Check for any remaining class components
4. Run lint: npm run lint
5. Fix any issues found

Verification checklist:
- [ ] All tests passing
- [ ] Build succeeds
- [ ] No class components remain
- [ ] No lint errors

When all checks pass:
<promise>MIGRATION_VERIFIED</promise>" \
--completion-promise "MIGRATION_VERIFIED" \
--max-iterations 20
```

## Tips

- Break migration into logical phases
- Use convoy to track overall progress
- Use Ralph within polecats for iterative work
- Run tests frequently to catch regressions early
- Keep issues small enough to complete in reasonable iterations
