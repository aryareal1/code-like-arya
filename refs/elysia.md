# ElysiaJS Guidelines

Apply these framework-specific rules on top of the core `SKILL.md` conventions whenever building or modifying an ElysiaJS project.

## 1. Project & Folder Structure
Follow a strict **feature-based** architecture under `src/`:

```text
src/
  index.ts          # Server entrypoint (imports app and calls .listen)
  app.ts            # Main Elysia app instance (chains plugins and routes)
  lib/              # Shared helpers, utils, configs, and client libraries
    constants.ts    # Developer-configurable constants
    types.ts        # Shared/global types and interfaces
    utils.ts        # Multi-purpose utilities (or modular under lib/utils/)
    db/
    storage/
    redis/
  plugins/          # Elysia plugins (macros, auth guards, middleware)
  routes/           # Feature modules
    auth/
      index.ts      # Elysia controller (route definitions)
      model.ts      # TypeBox validation schemas & feature enums
      service.ts    # Core business logic
      repository.ts # (Optional) Complex database queries beyond basic CRUD

```

* **Shared Config & Types (`src/lib/`):** Place `constants.ts` and `types.ts` inside `src/lib/`.
* **Utilities (`src/lib/utils`):** Use either a single multi-purpose `src/lib/utils.ts` (with `// -- Section --...` separators) or modular single-purpose files inside `src/lib/utils/` (without separators), following the core file structure rules.

## 2. Entrypoint & App Setup

* **`src/app.ts`:** Declare the root Elysia instance using `export const app = new Elysia()` and chain all plugins and feature routes via `.use(...)`.
* **`src/index.ts`:** Keep strictly minimal—import `app` from `./app` and call `app.listen(...)`. Do not define routes or business logic here.

**Example (`src/app.ts` & `src/index.ts`):**

```ts
// src/app.ts
import { Elysia } from 'elysia';
import { auth } from './routes/auth';

export const app = new Elysia()
  .use(auth);

// src/index.ts
import { app } from './app';

app.listen(3000);

```

## 3. Feature Module Rules

Every feature folder under `src/routes/<feature>/` must contain `index.ts`, `model.ts`, and `service.ts` (plus an optional `repository.ts`).

### A. Controller (`routes/<feature>/index.ts`)

* Declare **only** a single exported Elysia instance using `export const <feature> = new Elysia({ prefix: '/<feature>' })` and chain its routes (`.get()`, `.post()`, etc.).
* **Strict Prohibitions:** Do **NOT** declare any other `const`, `function`, or `type` / `interface` inside `index.ts`. Delegate all logic to `service.ts` and schemas to `model.ts`.

**Example (`src/routes/auth/index.ts`):**

```ts
import { Elysia } from 'elysia';
import { AuthModel } from './model';
import { Auth } from './service';

export const auth = new Elysia({ prefix: '/auth' })
  .post('/sign-in', ({ body }) => Auth.signIn(body), {
    body: AuthModel.signInBody,
    response: {
      200: AuthModel.signInResponse,
      401: AuthModel.errorState,
    },
  })
  .post('/logout', ({ headers }) => Auth.logout(headers.authorization), {
    response: AuthModel.logoutResponse,
  });

```

### B. Model (`routes/<feature>/model.ts`)

* Define all TypeBox schemas for the feature as properties inside a single exported object: `export const <Feature>Model = { ... }`.
* If the feature requires enums, declare a single `const enums = { ... }` above the model object and spread/include it inside `<Feature>Model`.
* **Strict Prohibitions:**
* Do **NOT** declare any `function` inside `model.ts`.
* Do **NOT** declare any other `const` besides `enums` and `<Feature>Model`.
* Keep `type` declarations to an absolute minimum—only define a `type` if strictly necessary (e.g., via `typeof <Feature>Model.signInBody.static` when needed by services). Omit unnecessary types.



**Example (`src/routes/auth/model.ts`):**

```ts
import { t } from 'elysia';

const enums = {
  roles: t.Union([t.Literal('admin'), t.Literal('user')]),
};

export const AuthModel = {
  enums,
  signInBody: t.Object({
    email: t.String({ format: 'email' }),
    password: t.String({ minLength: 8 }),
  }),
  signInResponse: t.Object({
    token: t.String(),
    role: enums.roles,
  }),
  logoutResponse: t.Object({
    success: t.Boolean(),
  }),
  errorState: t.Object({
    message: t.String(),
  }),
};


export type SignInInput = typeof AuthModel.signInBody.static;

```

### C. Service (`routes/<feature>/service.ts`)

* Encapsulate all feature business logic as shorthand methods inside a single exported object: `export const <Feature> = { ... }` (e.g., `export const Auth = { ... }`).
* Internal `const` declarations at the top of the file are allowed (following core TypeScript vertical grouping rules).
* **Strict Prohibitions:** Do **NOT** declare top-level `function` helpers inside `service.ts`. If you need reusable helpers or complex queries, extract them to `src/lib/utils` or `repository.ts`.

**Example (`src/routes/auth/service.ts`):**

```ts
import { AuthRepo } from './repository';
import { type SignInInput } from './model';

const TOKEN_TTL_SECONDS = 3600;

export const Auth = {
  async signIn(input: SignInInput) {
    const user = await AuthRepo.findByEmail(input.email);
    return {
      token: `${user.id}_${TOKEN_TTL_SECONDS}`,
      role: user.role,
    };
  },
  async logout(token?: string) {
    return { success: Boolean(token) };
  },
};

```

### D. Repository (`routes/<feature>/repository.ts` — Optional)

* Use `repository.ts` only when a feature needs complex or specific database queries beyond basic CRUD handled in `service.ts`.
* Follow the exact same object-method pattern as `service.ts`: `export const <Feature>Repo = { ... }` (e.g., `export const AuthRepo = { ... }`), with no top-level `function` declarations.

**Example (`src/routes/auth/repository.ts`):**

```ts
import { db } from '../../lib/db';

export const AuthRepo = {
  async findByEmail(email: string) {
    return db.query.users.findFirst({
      where: (users, { eq }) => eq(users.email, email),
    });
  },
};

```