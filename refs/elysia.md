# ElysiaJS Guidelines

Apply these framework-specific rules on top of the core `SKILL.md` conventions whenever building or modifying an ElysiaJS project.

## 1. Project & Folder Structure
Follow a strict **feature-based** architecture under `src/`:

```text
src/
  index.ts          # Server entrypoint (imports app and calls .listen)
  app.ts            # Main Elysia app instance (chains plugins and routes)
  lib/              # Shared helpers, utils, configs, and client libraries
    constants.ts    # Global fixed constants (SCREAMING_SNAKE_CASE)
    types.ts        # Shared/global types and interfaces
    utils.ts        # Multi-purpose utilities (or modular under lib/utils/)
    db/
    storage/
    redis/
  plugins/          # Elysia plugins (macros, auth guards, middleware)
  routes/           # Feature modules
    posts/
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
import { posts } from './routes/posts';

export const app = new Elysia()
  .use(posts);

// src/index.ts
import { app } from './app';

app.listen(3000);

```

## 3. Feature Module Rules

Every feature folder under `src/routes/<feature>/` must contain `index.ts`, `model.ts`, and `service.ts` (plus an optional `repository.ts`).

### A. Controller (`routes/<feature>/index.ts`)

* Declare **only** a single exported Elysia instance using `export const <feature> = new Elysia({ prefix: '/<feature>' })` and chain its routes (`.get()`, `.post()`, etc.).
* **Strict Prohibitions:** Do **NOT** declare any other `const`, `function`, or `type` / `interface` inside `index.ts`. Delegate all logic to `service.ts` and schemas to `model.ts`.

**Example (`src/routes/posts/index.ts`):**

```ts
import { Elysia } from 'elysia';
import { PostsModel } from './model';
import { Posts } from './service';

export const posts = new Elysia({ prefix: '/posts' })
  .post('/', ({ body }) => Posts.create(body), {
    body: PostsModel.createBody,
    response: {
      200: PostsModel.postResponse,
      400: PostsModel.errorState,
    },
  })
  .get('/:slug', ({ params }) => Posts.getBySlug(params.slug), {
    response: {
      200: PostsModel.postResponse,
      404: PostsModel.errorState,
    },
  });

```

### B. Model (`routes/<feature>/model.ts`)

* Define all TypeBox schemas for the feature as properties inside a single exported object: `export const <Feature>Model = { ... }`.
* If the feature requires enums, declare a single `const enums = { ... }` above the model object and include it inside `<Feature>Model`.
* **Strict Prohibitions:**
* Do **NOT** declare any `function` inside `model.ts`.
* Do **NOT** declare any other `const` besides `enums` and `<Feature>Model`.
* Keep `type` declarations to an absolute minimum—only define a `type` if strictly necessary (e.g., via `typeof <Feature>Model.createBody.static` when needed by services). Omit unnecessary types.



**Example (`src/routes/posts/model.ts`):**

```ts
import { t } from 'elysia';

const enums = {
  status: t.Union([t.Literal('draft'), t.Literal('published')]),
};

export const PostsModel = {
  enums,
  createBody: t.Object({
    title: t.String({ minLength: 3 }),
    content: t.String(),
    status: enums.status,
  }),
  postResponse: t.Object({
    id: t.String(),
    slug: t.String(),
    title: t.String(),
    status: enums.status,
  }),
  errorState: t.Object({
    message: t.String(),
  }),
};


export type CreatePostInput = typeof PostsModel.createBody.static;

```

### C. Service (`routes/<feature>/service.ts`)

* Encapsulate all feature business logic as shorthand methods inside a single exported object: `export const <Feature> = { ... }` (e.g., `export const Posts = { ... }`).
* Only dynamic `camelCase` constants are allowed at the top of `service.ts` (fixed `SCREAMING_SNAKE_CASE` constants must live in `src/lib/constants.ts` or `src/lib/utils`).
* **Strict Prohibitions:** Do **NOT** declare top-level `function` helpers inside `service.ts`. If you need reusable helpers or complex queries, extract them to `src/lib/utils` or `repository.ts`.

**Example (`src/routes/posts/service.ts`):**

```ts
import { PostsRepo } from './repository';
import { type CreatePostInput } from './model';

export const Posts = {
  async create(input: CreatePostInput) {
    const slug = input.title.toLowerCase().trim().replace(/\s+/g, '-');
    return PostsRepo.insert({ ...input, slug });
  },
  async getBySlug(slug: string) {
    return PostsRepo.findBySlug(slug);
  },
};

```

### D. Repository (`routes/<feature>/repository.ts` — Optional)

* Use `repository.ts` only when a feature needs complex or specific database queries beyond basic CRUD handled in `service.ts`.
* Follow the exact same object-method pattern as `service.ts`: `export const <Feature>Repo = { ... }` (e.g., `export const PostsRepo = { ... }`), with no top-level `function` declarations.

**Example (`src/routes/posts/repository.ts`):**

```ts
import { db } from '../../lib/db';
import { type CreatePostInput } from './model';

export const PostsRepo = {
  async insert(data: CreatePostInput & { slug: string }) {
    return db.posts.create({ data });
  },
  async findBySlug(slug: string) {
    return db.query.posts.findFirst({
      where: (posts, { eq }) => eq(posts.slug, slug),
    });
  },
};

```
