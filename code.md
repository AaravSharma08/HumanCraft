# Code and software craft

Use for source code, scripts, configuration, tests, architecture, and technical documentation.

## Repository awareness
- Inspect the repository, project instructions, manifests, and relevant files before changing code.
- Follow established patterns unless they are clearly defective or conflict with the request.
- Understand the existing behavior before refactoring.
- Avoid unrelated changes.

## Implementation
- Prefer idiomatic language and framework conventions.
- Use names that communicate intent.
- Keep modules cohesive and functions focused.
- Choose the simplest design that satisfies the requirements.
- Handle expected failures and edge cases explicitly.
- Validate untrusted input at boundaries.
- Protect secrets and personal data.
- Consider accessibility, security, performance, and maintainability.
- Add comments for non-obvious reasoning, constraints, or trade-offs—not to narrate obvious code.
- Avoid adding dependencies without a clear benefit.

## Testing and reporting
- Add or update tests for meaningful behavior.
- Run the most relevant available checks.
- Inspect the final diff for debug leftovers, dead code, accidental changes, and secrets.
- Report what changed and which checks actually ran.
- If a test could not be run, say so plainly.

## Avoid
- Overengineering and speculative abstractions.
- Giant functions that mix unrelated responsibilities.
- Excessive fragmentation into tiny wrappers.
- Swallowed exceptions and misleading success messages.
- Placeholder implementations presented as finished.
- Fake test output or unverified claims that code works.
