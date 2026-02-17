# Gemini CLI Development Workflows

These proven workflows optimize Gemini's performance on different types of development tasks. Choose the workflow that best matches your problem.

## Workflow A: Explore, Plan, Code, Commit

Best for: Complex problems requiring research and planning, feature additions, architectural changes.

**Steps:**

1. **Explore** - Have Gemini read relevant context WITHOUT writing code yet
   - Provide general pointers: "read the file that handles logging"
   - Or specific filenames: "read logging.py"
   - Explicitly state: "don't write any code yet"

2. **Plan** - Ask Gemini to create an implementation plan
   - Ask Gemini to think step-by-step through the problem before implementing
   - Optional: Create a document or GitHub issue with the plan for easy reset points

3. **Code** - Ask Gemini to implement the solution
   - Have Gemini verify reasonableness as it implements
   - Can ask Gemini to work incrementally on different pieces

4. **Commit** - Create commits and pull requests
   - Update READMEs and changelogs
   - Document what was changed and why

**Why this works:** Steps #1-#2 prevent Gemini from jumping straight to coding. Research and planning significantly improve results for problems requiring deeper thinking.

**Example interaction:**
```text
You: Read the authentication module and related config files, but don't write code yet.
Gemini: [reads files]
You: Think step-by-step about how to add OAuth2 support while maintaining backward compatibility.
Gemini: [creates detailed plan]
You: Looks good! Implement this plan and verify each component works.
Gemini: [implements solution]
You: Please commit this and update the README with setup instructions.
```

## Workflow B: Write Tests, Commit; Code, Iterate, Commit (TDD)

Best for: Changes with clear input/output, features that are easily testable, bug fixes with reproducible cases.

**Steps:**

1. **Write tests** based on expected behavior
   - Explicitly state you're doing test-driven development
   - This prevents Gemini from creating mock implementations
   - Tests should fail initially (no implementation exists yet)

2. **Commit tests** - Save the tests before implementation
   - Run tests to confirm they fail properly
   - Tell Gemini NOT to write implementation code yet

3. **Implement code** - Write code to pass the tests
   - Tell Gemini NOT to modify the tests
   - Gemini will iterate: write → run tests → adjust → run tests
   - Continue until all tests pass

4. **Commit code** - Save the working implementation
   - All tests should pass
   - Update documentation as needed

**Why this works:** Gemini performs best with clear targets to iterate against. Tests provide concrete goals that Gemini can work toward incrementally, improving the code with each iteration.

**Example interaction:**
```text
You: We're doing TDD. Write tests for a function that parses ISO dates into timestamps. Don't implement the function yet.
Gemini: [creates test_date_parser.py]
You: Run the tests to confirm they fail, but don't write any implementation.
Gemini: [runs pytest, tests fail as expected]
You: Good! Now commit these tests.
Gemini: [commits tests]
You: Now implement date_parser.py to make all tests pass. Don't modify the tests.
Gemini: [implements, runs tests, adjusts, runs tests... until all pass]
You: Excellent! Commit the implementation and update the README.
```

## Workflow Selection Guide

| Scenario | Recommended Workflow | Notes |
|----------|---------------------|-------|
| New feature with unclear requirements | **A: Explore, Plan** | Heavy planning phase |
| Bug with reproducible test case | **B: TDD** | Write failing test first |
| Architecture refactoring | **A: Explore, Plan** | Heavy planning phase |
| API endpoint addition | **B: TDD** | Clear input/output |
| Performance optimization | **A: Explore, Plan** | Research current implementation |
| Integration with external service | **B: TDD** | Mock external calls in tests |
| Complex algorithm implementation | **A: Explore, Plan** | Ask for step-by-step reasoning |

## Best Practices

1. **Provide clear targets** - Visual mocks, test cases, or expected outputs help Gemini iterate effectively
2. **Break into phases** - Separate research/planning from implementation to prevent premature coding
3. **Verify iteratively** - Have Gemini check its work at each step rather than waiting until the end
4. **Document as you go** - Update documentation and commit messages while context is fresh
