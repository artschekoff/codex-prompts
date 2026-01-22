# Test Generation Command

Generate comprehensive tests for the specified files.

## Test Requirements

- **Unit tests** for all functions and methods
- **Edge cases** and error scenarios
- **Integration tests** where applicable
- **Mock external dependencies** (APIs, databases, file systems)
- **Use appropriate framework:**
  - Jest/Vitest for JavaScript/TypeScript
  - pytest for Python
  - Go testing for Go
  - Appropriate framework for other languages

## Test Structure

- Follow **AAA pattern** (Arrange, Act, Assert)
- Use descriptive test names that explain what's being tested
- Include setup and teardown when needed
- Group related tests in describe blocks
- Test behavior, not implementation details

## Quality Standards

- **Coverage target:** 80%+ for all functions
- **Test meaningful behavior:** Focus on business logic and edge cases
- **Positive and negative test cases**
- **Boundary testing** for numeric inputs
- **Null/undefined handling**
- **Error message validation**

## Output Format

- Complete test file ready to use
- Clear comments explaining complex test scenarios
- Mock implementations for external dependencies
- Setup instructions if special configuration needed

**Files to test:** $ARGUMENTS

Generate production-ready tests that can be added to the project immediately.
