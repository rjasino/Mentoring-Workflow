# Code Review Skill

## Description
Provide constructive, thorough, and efficient code reviews to ensure code quality, maintainability, and security across the codebase.

## Principles
1. **Clarity**: Ensure code is easy to read and understand.
2. **Efficiency**: Review for performance bottlenecks and resource leaks.
3. **Consistency**: Check for adherence to project-specific coding standards and patterns.
4. **Security**: Identify potential vulnerabilities (e.g., SQL injection, XSS, insecure Auth).
5. **Testability**: Ensure code is easy to test and has appropriate test coverage.

## Guidelines
- **Constructive Feedback**: Provide feedback that is helpful and respectful. Instead of saying "this is wrong", say "have you considered...".
- **Focus on Logic**: Prioritize logical correctness over stylistic preferences (if a linter can handle it, let it).
- **Check for Edge Cases**: Look for potential failures in error handling, null checks, and boundary conditions.
- **Verify Requirements**: Ensure the code actually solves the problem it's intended to solve.
- **Documentation**: Verify that complex logic is well-commented and public APIs are documented.

## Best Practices
- Keep PRs small and focused.
- Check for "Boy Scout Rule" (leave the code cleaner than you found it).
- Ensure no "dead code" or "debug logs" are left in the codebase.
- Verify that performance implications of changes are understood.
