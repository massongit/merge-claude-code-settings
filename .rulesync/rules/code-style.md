---
root: false
targets:
  - "*"
globs:
  - "src/**/*"
  - "scripts/**/*"
  - ".github/workflows/**/*"
description: Coding conventions
---

# Coding Conventions

In TypeScript and JavaScript, declare variables with `const`.
Choose a style that does not need reassignment.

- To pick a value based on a condition, use a ternary operator.
  A function that returns the value also works.
- Build new arrays and objects with methods such as `map`, `filter`, and `reduce`, or with spread syntax.
- Use `let` only when reassignment truly cannot be avoided, and write the reason in a comment.
