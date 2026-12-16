# Code Like Arya

An agent skill defining Arya's personal coding conventions, architecture patterns, and taste preferences for writing, refactoring, and reviewing code.

## What's Inside

- **Core TypeScript Guidelines** ([`SKILL.md`](./SKILL.md))
  - **File Organization & Architecture:** Pure-data `constants.ts`, shared `types.ts`, and framework-agnostic directory placement.
  - **File Structure & Section Separators:** Strict top-to-bottom vertical grouping (`const` → `function` → local `type` / `interface`), blank-line spacing, and 36-character section separators for multi-purpose files.
  - **Variables, Types & Interfaces:** No single-use variables or type aliases, inferred types where obvious, `as const` for constant data, and `interface` for object shapes.
  - **Functions, Methods & Exports:** Top-level `function` declarations with inline `export`, arrow functions for inner scopes/callbacks, method shorthand on object literals, and no functions in config files.
  - **Imports & Documentation:** Explicit `type` imports and self-documenting code over obvious comments.
- **Git Commit Guidelines** ([`SKILL.md`](./SKILL.md))
  - Conventional Commits with all-lowercase imperative subjects (under 50 characters, no trailing period) and optional detailed bodies.
- **Framework-Specific Guidelines**
  - **ElysiaJS** ([`refs/elysia.md`](./refs/elysia.md)): Feature-based `src/` layout, minimal `index.ts` / `app.ts` setup, and strict controller (`index.ts`), TypeBox `model.ts`, `service.ts`, and optional `repository.ts` patterns.

## Repository Structure

```text
code-like-arya/
├── SKILL.md          # Core TypeScript & Git commit guidelines
└── refs/
    └── elysia.md     # ElysiaJS architecture & module conventions
```

## Usage

Install the skill using the Skills CLI:

```bash
npx skills add aryareal1/code-like-arya
```
