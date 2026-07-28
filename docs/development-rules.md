# Development Rules

## Core Principles
The following rules apply to all work on EduOS Beta.

- Never duplicate code when a shared abstraction can be used.
- Keep components reusable, composable, and easy to understand.
- Design for mobile first, then expand for larger screens.
- Use TypeScript in strict mode for all application code.
- Never hardcode colors, spacing values, or design decisions that should be systemized.
- Never hardcode permissions, roles, or access rules into UI logic without a centralized approach.
- Never break backward compatibility unless the change is explicitly planned and documented.
- Prefer clear documentation over clever shortcuts.
- Explain architectural decisions before implementing them.
- Keep features simple, testable, and aligned with the product vision.

## Engineering Expectations
- Write code that is easy for future contributors to read and extend.
- Favor consistency over local optimization.
- Keep interfaces and shared contracts explicit.
- Avoid hidden dependencies and unclear side effects.
- Make changes that are easy to review and safe to maintain over time.
