---
name: code-like-arya
description: Arya's personal coding guidelines and taste preferences. Always load and follow this skill whenever writing, refactoring, or reviewing any code across all languages and frameworks.
---

# Code Like Arya

Follow these personal coding conventions and taste guidelines strictly whenever writing, modifying, or reviewing code.

## Core TypeScript Guidelines

### 1. File Organization & Architecture
- **Configuration Constants (`constants.ts`):** Place constants in `constants.ts` **only** if they are meant to be configurable by developers (e.g., app settings, limits, default roles). Internal or non-configurable constants belong inside the main implementation file.
  - **Pure Data Only:** Never declare functions (helper functions, factories, or callbacks) inside `constants.ts` or any framework/library config files (e.g., `vite.config.ts`, `svelte.config.js`, `tailwind.config.ts`). Keep config files strictly declarative; extract any needed logic into separate utility files.
- **Types & Interfaces (`types.ts`):** Place shared/global types and interfaces in `types.ts`.
  - *Exception:* Lightweight types used only within a single specific file stay at the **very bottom** of that file.
- **Directory Placement:** Adapt `constants.ts` and `types.ts` placement to match the existing project structure (e.g., per-feature or global). For a brand-new project without a framework-specific structure yet, create a single global `constants.ts` and `types.ts` at the source root.

### 2. File Structure & Section Separators
- **Vertical Grouping (Applies Everywhere):** Group declarations strictly by kind from top to bottom—**never** interleave `const`, `function`, and `type`:
  1. All `const` declarations at the top
  2. All `function` declarations in the middle
  3. All local `type` / `interface` declarations at the bottom
- **Spacing Before Types:** Separate the main implementation (`const` / `function`) from the bottom `type` declarations using **two blank lines** (2 line breaks).
- **When to Use Separators (`// -- Name --...`):**
  - **Single-Purpose Files (e.g., `utils/ids.ts`):** Do **NOT** use any comment separators at all. Rely purely on vertical grouping and the 2 blank lines before local types.
  - **Multi-Purpose / Multi-Feature Files (e.g., `utils.ts`, `constants.ts`):** Use separators (`// -- Feature Name --...`) to divide sections by feature/domain. Inside each section, apply the same vertical grouping (`const` -> `function` -> 2 blank lines -> `type`).
- **Separator Length Rule:** The separator portion must be **36 characters** in total, counted starting from the first `-` (so the entire line including `// ` is 39 characters).

**Good Example — Single-Purpose File (`utils/ids.ts`):**
```ts
const ID_PREFIX = 'usr';
const ID_LENGTH = 8;

export function generateUserId() {
  const randomPart = Math.random().toString(36).slice(2, 2 + ID_LENGTH);
  return `${ID_PREFIX}_${randomPart}`;
}

export function isValidUserId(id: string) {
  return id.startsWith(`${ID_PREFIX}_`) && id.length === ID_PREFIX.length + 1 + ID_LENGTH;
}


type UserId = `${typeof ID_PREFIX}_${string}`;

```

**Good Example — Multi-Purpose File (`utils.ts`):**

```ts
// -- App -----------------------------
const APP_VERSION = '1.0.0';

export function getAppVersion(format: VersionFormat = 'short') {
  return format === 'full' ? `v${APP_VERSION}` : APP_VERSION;
}


type VersionFormat = 'short' | 'full';

// -- Time ----------------------------
const DEFAULT_TZ = 'Asia/Jakarta';

export function formatLocalTime(date: Date): Timed {
  return {
    timezone: DEFAULT_TZ,
    iso: date.toISOString(),
  };
}


interface Timed {
  timezone: string;
  iso: string;
}

```

### 3. Variables & Type Inference

* **Variable Declarations:** Follow standard scoping rules:
  * Use `const` for values that will not be reassigned.
  * Use `let` for mutable values that need reassignment.
  * Use `var` strictly for global-scoped variables when explicitly needed.


* **Type Inference:**
  * Do **NOT** explicitly annotate a variable's type if TypeScript can clearly infer it.
  * Do **NOT** explicitly annotate a function's return type if the return type is already obvious from the implementation.


* **Constants Assertion:** Prefer `as const` over explicit type annotations when defining constant objects, arrays, or literal values.

**Good vs. Bad:**

```ts
// ❌ Bad
const MAX_RETRY: number = 3;
const ROLES: string[] = ['admin', 'user'];
function getCount(): number {
  return 5;
}

// ✅ Good
const MAX_RETRY = 3;
const ROLES = ['admin', 'user'] as const;
function getCount() {
  return 5;
}

```

### 4. Functions & Exports

* **Root / Top-Level Scope:** Always use the `function` keyword for functions declared at the top/root level of a file.
* **Exports:** Combine `export` directly with the function declaration (`export function name() {}`). Do not separate exports at the bottom of the file.
* **Inner Scope & Callbacks:** Use arrow functions (`() => {}`) for functions nested inside another function/block scope, or when passing functions as arguments/callbacks.
* **No Functions in Configs:** Do not declare functions inside `constants.ts` or tool/framework configuration files (`vite.config.ts`, etc.). If dynamic logic is required, import a function from a dedicated utility module instead.

**Good vs. Bad:**

```ts
// ❌ Bad
const calculateTotal = (items: number[]) => {
  return items.reduce(function (acc, item) {
    return acc + item;
  }, 0);
};
export { calculateTotal };

// ✅ Good
export function calculateTotal(items: number[]) {
  return items.reduce((acc, item) => acc + item, 0);
}

```

### 5. Imports & Documentation

* **Type Imports:** Always use the `type` keyword when importing types or interfaces (e.g., `import { type User } from './types'` or `import type { User } from './types'`).
* **Self-Documenting Code:** Avoid unnecessary or obvious comments. Write expressive, descriptive variable and function names so the code explains its own intent without comments.

## Git Commit Guidelines
Follow the **Conventional Commits** specification whenever generating commit messages:

* **Format:** `<type>(<optional-scope>): <short description>` (e.g., `feat: add user id generator`, `fix(auth): handle expired token`).
* **Subject Line Rules:**
  * Must be written in **all lowercase** (no capitalized first letter, no trailing period).
  * Keep it **short and concise** (imperative mood, ideally under 50 characters).
* **Body / Description:** If more context, reasoning, or a list of changes is needed, leave **one blank line** after the subject and write the detailed explanation in the commit body.

**Good vs. Bad:**
```text
# ❌ Bad
Feat: Add new user ID generator function and update constants.

# ✅ Good (simple)
feat: add user id generator

# ✅ Good (with detailed description)
refactor(utils): group declarations by kind

Move all constants to the top and local types to the bottom
with two blank lines to match file structure guidelines.

```

## Framework-Specific Guidelines

When working within a specific framework, load and apply the corresponding reference file on top of these core guidelines:

* **ElysiaJS:** @refs/elysia.md
* **SvelteKit:** @refs/sveltekit.md
