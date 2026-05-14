---
name: omnisuite-root
description: Monorepo-wide engineering convention — applies to all apps and packages
owner: TechInjectIndia
version: 1.1.0
amendable_by: senior-architect
---

# OmniSuite — Monorepo Engineering Convention

> This document defines the **target state** for the entire monorepo. App-specific conventions extend this file without contradicting it. New code MUST follow this convention. Existing code migrates incrementally (see § 11 Migration Backlog).

> **Reading guide** — labels mark implementation status.
> - `[CURRENT]` — this is how the codebase works **today** (REST + axios, types in `@features/`); for tRPC, `[CURRENT]` applies once the domain has been migrated (see § 11 backlog).
> - `[TARGET]` — where we're heading (`@repo/models` extraction; tRPC migration of remaining domains)
>
> The `packages/trpc` package and the `@repo/trpc` alias are **shipped** — domain-by-domain migration is in flight. Sections without a label apply to both.

### Document map

| Document | Scope |
|----------|--------|
| This file (`AGENTS.md`) | Monorepo-wide architecture, DTO/tRPC **target** patterns, `@repo/models` target, decision log, **Next.js frontend apps (§ 12)** |
| `.cursor/rules/*.mdc` | IDE hints; may describe older patterns — **do not contradict sealed layers or laws here without a § 10 decision** |

### Repository inventory (verified)

**Apps:** One or more **Next.js** frontends and one or more **Bun HTTP API** apps, plus supporting services. Run `ls apps/` to see the current list — do not assume specific names from this document.

**Packages today:** `core`, `database` (Drizzle), `features` (domain logic + most shared types), `telemetry`, `providers` (`ServiceProvider`), `permissions`, `pipeline`, `razorpay`, `ui`, `zoho-sign`, `print-utils`.

**Target packages — not yet present:** `packages/models/` (`@repo/models`) and `packages/trpc` (`@repo/trpc`) are the target shared packages. Until both are populated, keep the **layer rules** and **DTO laws**; implement transport with the **current** REST/AppServer stack and colocated types under `packages/features/**/models/`. Treat absent packages as absent for import purposes — do not add tsconfig paths until the package exists.

**Toolchain:** Workspaces use **Bun** with a pinned version — `"packageManager": "bun@1.1.x"` in the root `package.json` and a matching `.bun-version` file at the repo root so CI and dev environments resolve identically. Linker mode: **hoisted** (`bun install --linker=hoisted`) — a single resolved copy of each shared dep across the workspace; root `package.json` `resolutions` pin transitive versions when they drift. Prefer `bun add --filter <packageName> <dep>` (not `pnpm`) when adding dependencies. Task orchestration uses **Turborepo** (`turbo.json`) with cached tasks for `build`, `check:types`, `check:lint`, and `test`; CI shares the cache via Turborepo remote cache.

---

## § 1 Philosophy

1. **Simple beats clever.** Readable > performant > brief.
2. **Layers must be sealed.** A component never calls an API directly.
3. **Conventions scale; heroes don't.** Rules enforced by tools, not code reviews.
4. **Fail loudly.** No silent swallowing of errors. No caching to hide latency.

---

## § 2 The Seven Laws

| # | Law | Why |
|---|-----|-----|
| 1 | MVP + Repository architecture | Testable, layer-isolated |
| 2 | No cross-component server-state caching | Stale data causes silent bugs. **Banned**: React Query, SWR, `@trpc/react-query`, module-scoped server-state caches, any library that survives component unmount. **Allowed**: per-component `useState` holding a fetch result (dies with the component), per-request memoization within a single Service call, pure-function memoization, CDN caching, HTTP `Cache-Control` headers, **React Hook Form** (form state ≠ server state). The principle is *no shared, persistent cache of server responses* — not *no local copies of data*. |
| 3 | No optimistic UI on admin surfaces | Reduces state divergence. **Storefront exception**: customer-facing e-commerce surfaces may use optimistic UI (Decision #23). |
| 4 | Repos and Presenters return `DTO<T>` (lists are `DTO<Paginated<T>>`) — never throw; every failure return MUST be preceded by `logger.error` | Uniform error handling + full observability; one envelope shape across the codebase |
| 5 | DTOs and models live in `@repo/models` | Single source of truth, shared across apps |
| 6 | TypeScript strict mode, no `any`, no `enum` | Type safety pays off at scale |
| 7 | No `console.*` | All observability goes through `@repo/telemetry` logger |

Until `packages/models` exists, **Law 5** is satisfied by keeping shared DTOs in `packages/features/**/models/` under the same boundaries as § 9 (no DB/app imports into those modules).

Violating any law requires a recorded decision in § 10.

---

## § 3 Architecture — MVP + Repository

### Monorepo layout

```
OmniSuite/
├── apps/
│   ├── <frontend-app>/        ← Next.js App Router front-end (one per product surface)
│   ├── <api-app>/             ← Bun HTTP API — REST + AppServer today (one per domain)
│   └── <service>/             ← Supporting services (observability, workers, etc.)
├── packages/
│   ├── core/                  ← AppServer, Router, DTO, middleware, pagination helpers
│   ├── features/              ← Domain services, repos, **most DTOs/types today** (see § 9)
│   ├── database/              ← Drizzle client, schemas, db scripts
│   ├── telemetry/             ← Logger + tracing helpers
│   ├── providers/             ← ServiceProvider (server-side DI)
│   ├── permissions/           ← Permission catalog
│   ├── pipeline/, razorpay/, zoho-sign/, print-utils/, ui/  ← integrations & shared UI
│   ├── models/                ← (target) extracted DTOs + Zod — see § 9 / backlog
│   └── trpc/                  ← AppRouter — see § 7 (package shipped; per-domain migration in flight)
└── tsconfig.base.json         ← Path aliases (`@core/*`, `@features/*`, …)
```

### Package aliases (monorepo-wide)

Aliases are defined in `tsconfig.base.json`. Common ones:

| Alias | Resolves to | Used in |
|-------|------------|---------|
| `@core/dto` | `packages/core/src/dto/dto.ts` | All apps + packages |
| `@core/types/*` | `packages/core/src/types/*` | All apps + packages |
| `@core/*` | `packages/core/src/*` | Server apps, packages |
| `@features/*` | `packages/features/src/*` (+ legacy `CRM`, `erp` paths) | Features, all apps |
| `@repo/telemetry` | `packages/telemetry/src/index.ts` | All apps + packages |
| `@telemetry/*` | `packages/telemetry/src/*` | Low-level logger imports |
| `@database/*` | `packages/database/src/*` | API apps, `packages/features` |
| `@providers/*` | `packages/providers/src/*` | API servers, routers (package name `@repo/providers`) |
| `@repo/models/*` | **Target:** `packages/models/src/*` (not in `tsconfig` until package exists) | Future — use `@features/**/models` today |
| `@repo/trpc` | `packages/trpc/src/router.ts` | Frontend tRPC client + backend AppRouter consumers |

**Target-only (add paths when packages land):** `@repo/models/*` → `packages/models/src/*` once the package is extracted.

App-specific aliases (e.g. `@/*` → `<your-app>/src/*`) are defined in each app's own `tsconfig.json` — **not** in `tsconfig.base.json`. See § 12 for the full alias table and pattern.

### `tsconfig.base.json` reference

Every app and package extends this base. Apps add their own `@/*` path in their own `tsconfig.json` (which `extends: "../../tsconfig.base.json"`).

```jsonc
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": true,
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "baseUrl": ".",
    "paths": {
      "@core/dto":          ["packages/core/src/dto/dto.ts"],
      "@core/dto/helpers":  ["packages/core/src/dto/helpers.ts"],
      "@core/types/*":      ["packages/core/src/types/*"],
      "@core/*":            ["packages/core/src/*"],
      "@features/*":        ["packages/features/src/*"],
      "@database/*":        ["packages/database/src/*"],
      "@providers/*":       ["packages/providers/src/*"],
      "@repo/telemetry":    ["packages/telemetry/src/index.ts"],
      "@telemetry/*":       ["packages/telemetry/src/*"]
      // Add "@repo/models/*" and "@repo/trpc" entries when those packages land.
    }
  }
}
```

The four strictness flags (`noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `verbatimModuleSyntax`, `isolatedModules`) are non-negotiable. They underpin patterns the DTO layer relies on — most importantly, `const [row] = await db...returning()` types `row` as `Row | undefined`, which forces the `if (!row) return notFound(...)` check shown throughout § 7b.

### Package dependency rules

Enforced by `eslint-plugin-boundaries`. New cross-package edges require a § 10 decision.

| Package | May import | Must NOT import |
|---------|-----------|-----------------|
| `@core/*` | `zod`, stdlib | Any other `@repo/*`, `@features/*`, `@database/*`, apps |
| `@repo/telemetry` | stdlib, pino | Anything else in the monorepo |
| `@repo/models` (target) | `zod`, `@core/types` | `@features/*`, `@database/*`, apps, `@providers/*` |
| `@database/*` | `@core/*`, Drizzle, `@repo/telemetry` | `@features/*`, `@providers/*`, `@repo/trpc`, apps |
| `@features/<domain-A>` | `@core/*`, `@database/*`, `@repo/telemetry`, `@repo/models`. May call another domain's Service **only via `ServiceProvider`** (e.g. `ServiceProvider.orderService.x(...)`), never via direct cross-domain package imports | `@providers/*` types directly, `@repo/trpc`, apps. Direct imports from `@features/<domain-B>/` (the indirection through `ServiceProvider` keeps the cross-domain edge visible in one place) |
| `@providers/*` | `@features/*` | `@database/*` directly, apps |
| `@repo/trpc` (target) | `@core/dto`, `@providers/*`, `@repo/models` | `@database/*` directly, apps |
| `apps/<frontend>` — **client code** (`use client`, hooks, `_view.tsx`, `_form.tsx`, components) | `@core/*`, `@features/**/models` (types only), `@repo/models`, `@repo/trpc` (types only) | `@database/*`, `@providers/*`, `@features/*` runtime code, other apps |
| `apps/<frontend>` — **server code** (Server Components, route handlers, server actions, `lib/auth/server.ts`) | Same as client code **plus** `@providers/*` and `@features/*` runtime — to call Services directly per § 27. Note: `lib/api/trpc.ts` is browser-only and stays out of server files. | `@database/*` directly, other apps |
| `apps/<api>` | `@core/*`, `@features/*`, `@providers/*`, `@repo/trpc`, `@database/*` | Code from another app, `@features/**/models` shaped types that belong to another bounded context |

**Cross-app rule:** `apps/<X>` never imports from `apps/<Y>`. Shared code goes into a package.

**`peerDependencies` vs `dependencies`:** internal `@repo/*` packages list workspace deps as `dependencies` with `"workspace:*"`. External libs the consumer is expected to bring (e.g. `react` for `@repo/ui`) live in `peerDependencies`.

### Layer table

| Layer | Lives in | Depends on | Returns |
|-------|----------|------------|---------|
| Page / Component | `app/`, `components/` | Presenter only | JSX |
| Presenter (interface) | `lib/<feature>/presenter/` | Repo interface only | `DTO<T>` |
| Presenter (impl) | `lib/<feature>/presenter/` | Repo interface only | `DTO<T>` |
| Repo (interface) | `lib/<feature>/repositories/` | — | `DTO<T>` |
| Repo (impl) | `lib/<feature>/repositories/` | `api` HTTP client (REST domains) / injected tRPC client (migrated domains) | `DTO<T>` |
| tRPC router | `packages/trpc/src/routers/` | Service layer | `DTO<T>` |
| REST route module | `apps/*/src/routes/` (today) | `ServiceProvider` / controllers | `DTO<T>` |
| Service | `packages/features/src/<domain>/` | Database / external API | `DTO<T>` |

**Sealed rule**: no layer may skip a layer. A component never imports from `repositories/`. A repo never imports a service directly.

**Backend today:** API apps use `createApp` from `@core/server/AppServer`, register routes under `/api`, and call domain code through `@providers/ServiceProvider` — not through tRPC until `packages/trpc` exists.

### Worked example — `Contact` feature (full stack)

> This section uses Contact as the illustrative domain. Apply the same pattern to any feature.

#### Frontend — Repo interface (shared by `[CURRENT]` and `[TARGET]`)

```ts
// lib/contacts/repositories/contact.repo.ts  ← INTERFACE (no I prefix)
import type { DTO, Paginated } from "@core/dto";
import type { ParsedContact, CreateContactDTO, ContactQueryDTO } from "@features/contacts/models/contacts.types";

export interface ContactRepo {
  getAll(query: ContactQueryDTO,                      signal?: AbortSignal): Promise<DTO<Paginated<ParsedContact>>>;
  getById(id: number,                                 signal?: AbortSignal): Promise<DTO<ParsedContact>>;
  create(body: CreateContactDTO,                      signal?: AbortSignal): Promise<DTO<ParsedContact>>;
  update(id: number, body: Partial<CreateContactDTO>, signal?: AbortSignal): Promise<DTO<ParsedContact>>;
  remove(id: number,                                  signal?: AbortSignal): Promise<DTO<null>>;
}
```

#### Frontend — HTTP Repo `[CURRENT]`

```ts
// lib/contacts/repositories/contact.http.repo.ts  [CURRENT]
import { api }              from "@/lib/api/client";
import { ENDPOINTS }        from "@/lib/api/config";
import type { ContactRepo } from "./contact.repo";
import type { ParsedContact, CreateContactDTO, ContactQueryDTO }
                            from "@features/contacts/models/contacts.types";

export class ContactHttpRepo implements ContactRepo {
  getAll(query: ContactQueryDTO, signal?: AbortSignal) {
    // FetchOptions has no `params` key — build the URL manually
    const p = new URLSearchParams();
    if (query.page)   p.append("page",   String(query.page));
    if (query.limit)  p.append("limit",  String(query.limit));
    if (query.search?.trim()) p.append("search", query.search.trim());
    return api.list<ParsedContact>(`${ENDPOINTS.contacts.list}?${p}`, { signal });
  }
  getById(id: number, signal?: AbortSignal)                                 { return api.get<ParsedContact>(ENDPOINTS.contacts.byId(id), { signal }); }
  create(body: CreateContactDTO, signal?: AbortSignal)                      { return api.post<ParsedContact>(ENDPOINTS.contacts.list, body, { signal }); }
  update(id: number, body: Partial<CreateContactDTO>, signal?: AbortSignal) { return api.put<ParsedContact>(ENDPOINTS.contacts.byId(id), body, { signal }); }
  remove(id: number, signal?: AbortSignal)                                  { return api.delete<null>(ENDPOINTS.contacts.byId(id), { signal }); }
}
```

#### Backend — tRPC router (`packages/trpc/`)

```ts
// packages/trpc/src/routers/contact.router.ts
import { z } from "zod";
import { createRouter, permissionProc } from "../trpc";
import { ServiceProvider } from "@providers/ServiceProvider";
import { CONTACT_PERMISSIONS } from "@repo/permissions";
import { CreateContactSchema } from "@repo/models/crm/contacts"; // [TARGET] use @features path until @repo/models exists

export const contactRouter = createRouter({
  list:     permissionProc(CONTACT_PERMISSIONS.READ)
    .input(z.object({ page: z.number().default(1), limit: z.number().default(20) }))
    .query(({ input, ctx }) => ServiceProvider.contactService.getAll(input, ctx.user)),

  getById:  permissionProc(CONTACT_PERMISSIONS.READ)
    .input(z.object({ id: z.number() }))
    .query(({ input }) => ServiceProvider.contactService.getById(input.id)),

  create:   permissionProc(CONTACT_PERMISSIONS.CREATE)
    .input(z.object({ body: CreateContactSchema }))
    .mutation(({ input, ctx }) => ServiceProvider.contactService.create(input.body, ctx.user)),

  update:   permissionProc(CONTACT_PERMISSIONS.UPDATE)
    .input(z.object({ id: z.number(), body: CreateContactSchema.partial() }))
    .mutation(({ input, ctx }) => ServiceProvider.contactService.update(input.id, input.body, ctx.user)),

  remove:   permissionProc(CONTACT_PERMISSIONS.DELETE)
    .input(z.object({ id: z.number() }))
    .mutation(({ input }) => ServiceProvider.contactService.delete(input.id)),
});
```

#### Frontend — tRPC Repo `[TARGET]`

```ts
// lib/contacts/repositories/contact.trpc.repo.ts  ← tRPC IMPLEMENTATION
import { dtoSchema, paginatedDtoSchema } from "@core/dto";
import type { TRPCProvider }             from "@/lib/api/trpc";
import { trpcErr, trpcPaginatedErr }     from "@/lib/api/trpc";
import type { ContactRepo }              from "./contact.repo";
import type { CreateContactDTO, ContactQueryDTO }
                                         from "@features/contacts/models/contacts.types";
import { ParsedContactSchema }           from "@features/contacts/models/contacts.types";

// Runtime envelope validation — catches server/client schema drift.
const ContactDTO     = dtoSchema(ParsedContactSchema);
const ContactListDTO = paginatedDtoSchema(ParsedContactSchema);

export class ContactTRPCRepo implements ContactRepo {
  constructor(private readonly client: TRPCProvider) {}

  async getAll(query: ContactQueryDTO, signal?: AbortSignal) {
    try { return await this.client.contact.list.query(query, { signal }); }
    catch (err) { return trpcErr(err); }
  }
  async getById(id: number, signal?: AbortSignal) {
    try { return await this.client.contact.getById.query({ id }, { signal }); }
    catch (err) { return trpcErr(err); }
  }
  async create(body: CreateContactDTO, signal?: AbortSignal) {
    try { return await this.client.contact.create.mutate({ body }, { signal }); }
    catch (err) { return trpcErr(err); }
  }
  async update(id: number, body: Partial<CreateContactDTO>, signal?: AbortSignal) {
    try { return await this.client.contact.update.mutate({ id, body }, { signal }); }
    catch (err) { return trpcErr(err); }
  }
  async remove(id: number, signal?: AbortSignal) {
    try { return await this.client.contact.remove.mutate({ id }, { signal }); }
    catch (err) { return trpcErr(err); }
  }
}
```

#### Frontend — Presenter interface & HTTP implementation

```ts
// lib/contacts/presenter/contact.presenter.ts  ← INTERFACE
import type { DTO, Paginated } from "@core/dto";
import type { ParsedContact, CreateContactDTO, ContactQueryDTO } from "@features/contacts/models/contacts.types";

export interface ContactPresenter {
  getAll(query: ContactQueryDTO,                      signal?: AbortSignal): Promise<DTO<Paginated<ParsedContact>>>;
  onSubmit(body: CreateContactDTO,                    signal?: AbortSignal): Promise<DTO<ParsedContact>>;
  onUpdate(id: number, body: Partial<CreateContactDTO>, signal?: AbortSignal): Promise<DTO<ParsedContact>>;
  onDelete(id: number,                                signal?: AbortSignal): Promise<DTO<null>>;
  /** Used by async validation (§ 12.3) — add when email-uniqueness endpoint exists */
  checkEmailAvailable(email: string,                  signal?: AbortSignal): Promise<DTO<{ available: boolean }>>;
}
```

```ts
// lib/contacts/presenter/contact.http.presenter.ts  ← IMPLEMENTATION
import type { ContactPresenter }  from "./contact.presenter";
import type { ContactRepo }       from "../repositories/contact.repo";

export class ContactHttpPresenter implements ContactPresenter {
  constructor(private readonly repo: ContactRepo) {}

  getAll(query: ContactQueryDTO, signal?: AbortSignal)                      { return this.repo.getAll(query, signal); }
  onSubmit(body: CreateContactDTO, signal?: AbortSignal)                    { return this.repo.create(body, signal); }
  onUpdate(id: number, body: Partial<CreateContactDTO>, signal?: AbortSignal) { return this.repo.update(id, body, signal); }
  onDelete(id: number, signal?: AbortSignal)                                { return this.repo.remove(id, signal); }
  checkEmailAvailable(email: string, signal?: AbortSignal)                  { return this.repo.checkEmailAvailable(email, signal); }
}
```

#### Frontend — PresenterProvider `[CURRENT — REST/HTTP]`

```ts
// lib/PresenterProvider.ts  [CURRENT — REST/HTTP]
import type { ContactPresenter }  from "./contacts/presenter/contact.presenter";
import { ContactHttpPresenter }   from "./contacts/presenter/contact.http.presenter";
import { ContactHttpRepo }        from "./contacts/repositories/contact.http.repo";

export class PresenterProvider {
  private static _contact?: ContactPresenter;

  static get contactPresenter(): ContactPresenter {
    return (this._contact ??= new ContactHttpPresenter(new ContactHttpRepo()));
  }
  // ... one static getter per feature
}
// When @repo/trpc lands: swap new ContactHttpRepo() for new ContactTRPCRepo(trpc)
```

#### Frontend — PresenterProvider `[TARGET — tRPC]`

```ts
// lib/PresenterProvider.ts  — ONE import of trpc lives here; repos never import it
import { trpc } from "@/lib/api/trpc";
import type { ContactPresenter }  from "./contacts/presenter/contact.presenter";
import { ContactHttpPresenter }   from "./contacts/presenter/contact.http.presenter";
import { ContactTRPCRepo }        from "./contacts/repositories/contact.trpc.repo";

export class PresenterProvider {
  private static _contact?: ContactPresenter;

  static get contactPresenter(): ContactPresenter {
    return (this._contact ??= new ContactHttpPresenter(new ContactTRPCRepo(trpc)));
  }
  // ... one static getter per feature
}
```

---

## § 4 Naming Convention

### 4.1 TypeScript identifiers

| Kind | Rule | Example |
|------|------|---------|
| Interface | PascalCase, **no `I` prefix** | `ContactRepo`, `ContactPresenter` |
| Class (HTTP impl) | `<Name>HttpRepo`, `<Name>HttpPresenter` | `ContactHttpRepo`, `ContactHttpPresenter` |
| Class (tRPC impl) | `<Name>TRPCRepo` | `ContactTRPCRepo` |
| Class (fake/test) | `<Name>FakeRepo`, `<Name>FakePresenter` | `ContactFakeRepo` |
| Class (other strategy) | `<Name><Strategy>Repo` | `ContactInMemoryRepo` |
| Type alias | PascalCase, **no `T` prefix** | `ContactStatus`, `SortDirection` |
| Enum replacement | `as const` + union | see § 4.3 |
| Branded primitive | PascalCase | `ContactId`, `ISODate`, `Cents` |
| React component | PascalCase | `ContactTable`, `ContactForm` |
| Hook | `use` + PascalCase | `useContactForm` |
| Util function | camelCase | `formatCurrency`, `parseDate` |
| Constant | SCREAMING_SNAKE_CASE | `MAX_PAGE_SIZE` |
| CSS class | kebab-case | `contact-table__row` |

**Strategy suffix vocabulary** (the only valid suffixes for repo/presenter implementations):

`Http` · `Rest` · `GraphQL` · `TRPC` · `Fake` · `InMemory` · `Composite`

> Use `Fake` for **all** non-production test doubles — regardless of internal style (canned responses, working alt impl, behavior verification). The terms `Mock`/`Stub` are deliberately not part of the vocabulary: in practice their meanings drift across teams, and aligning on `Fake` keeps file names (§ 4.4 → `*.fake.repo.ts`) consistent with class names.

### 4.2 `interface` vs `type`

| Use `interface` for | Use `type` for |
|--------------------|---------------|
| Object shapes (Repo, Presenter, DTO) | Union types: `"active" \| "inactive"` |
| Shapes that classes `implement` | Branded primitives |
| Shapes that get extended | Mapped/conditional types |
| React component props | Function signatures |

### 4.3 No `enum` — use `as const`

```ts
// ✗ banned — TypeScript enum keyword
enum ContactStatus { Active = "active", Inactive = "inactive" }

// ✓ correct — as const + union type
export const CONTACT_STATUS = {
  Active:   "active",
  Inactive: "inactive",
} as const;
export type ContactStatus = typeof CONTACT_STATUS[keyof typeof CONTACT_STATUS];

// ✓ also correct in Zod schemas — z.enum() is a Zod runtime method, not the TS enum keyword
z.enum(["active", "inactive"])
```

> **Exception**: `@core/dto` exports `enum DTO_CODE` for numeric HTTP status codes. This is a recorded exception (§ 10, Decision #19). Do **not** add new enums elsewhere — this exception is limited to `@core/dto` only.

### 4.4 File naming — dot-role convention

All TypeScript lib/package files use **`<kebab-feature>.<role>.ts`**. The exported symbol is still PascalCase. React component files (`.tsx`) stay PascalCase.

| What the file exports | File name pattern | Example file | Example symbol |
|-----------------------|------------------|--------------|----------------|
| Repo interface | `<feature>.repo.ts` | `contact.repo.ts` | `ContactRepo` |
| Repo — HTTP impl | `<feature>.http.repo.ts` | `contact.http.repo.ts` | `ContactHttpRepo` |
| Repo — tRPC impl | `<feature>.trpc.repo.ts` | `contact.trpc.repo.ts` | `ContactTRPCRepo` |
| Repo — fake (tests) | `<feature>.fake.repo.ts` | `contact.fake.repo.ts` | `ContactFakeRepo` |
| Presenter interface | `<feature>.presenter.ts` | `contact.presenter.ts` | `ContactPresenter` |
| Presenter — HTTP impl | `<feature>.http.presenter.ts` | `contact.http.presenter.ts` | `ContactHttpPresenter` |
| Utils abstract class | `<feature>.utils.ts` | `contact.utils.ts` | `ContactUtils` |
| Feature-local types | `<feature>.types.ts` | `contact.types.ts` | _(multiple)_ |
| Zod schemas | `<feature>.schema.ts` | `contact.schema.ts` | `ParsedContactSchema` |
| Constants | `<feature>.constants.ts` | `contact.constants.ts` | `CONTACT_PERMISSIONS` |
| tRPC domain router | `<domain>.router.ts` | `contact.router.ts` | `contactRouter` |
| React component | `<ComponentName>.tsx` (PascalCase) | `ContactTable.tsx` | `ContactTable` |
| Route list view | `_view.tsx` | `app/contacts/_view.tsx` | _(default export)_ |
| Route form | `_form.tsx` | `app/contacts/_form.tsx` | _(default export)_ |
| React hook | `use-<feature>-<name>.ts` | `use-contact-list.ts` | `useContactList` |
| Test file | `<file-under-test>.test.ts` | `contact.trpc.repo.test.ts` | — |

**Mapping rule**: `contact.repo.ts` → `ContactRepo` — kebab-case filename, PascalCase symbol.
**No barrel `index.ts` files** in `lib/<feature>/` folders — use direct named imports always.

---

## § 5 DTO Envelope

Every Repo, Presenter, and Service method returns `DTO<T>`. Lists return `DTO<Paginated<T>>` — there is **no separate `PAGINATED_DTO`** envelope (Decision #30).

```ts
DTO<T>              // single item, or any non-list payload
DTO<Paginated<T>>   // paginated list — pagination meta nested inside `data`
```

### DTO shape — discriminated union (from `@core/dto`)

```ts
interface SuccessDTO<T> {
  success: true;
  code:    SUCCESS_CODES;     // subset of DTO_CODE enum
  message: string | null;     // nullable — may be absent on success
  data:    T;
}

interface FailedDTO<E = unknown> {
  success: false;
  code:    HANDLED_ERROR_CODES | UNHANDLED_ERROR_CODES;
  message: string;
  data:    null;
  error:   E | null;          // structured error payload (e.g. original exception)
}

export type DTO<T, E = unknown> = SuccessDTO<T> | FailedDTO<E>;
```

The discriminated union means TypeScript narrows `data` to `T` (non-null) whenever `success === true`.

### `Paginated<T>` — the list payload (from `@core/dto`)

```ts
export interface Paginated<T> {
  items:       T[];
  currentPage: number;
  limit:       number;
  total:       number;
  totalPages:  number;
}
```

A list endpoint returns `DTO<Paginated<T>>`. On success, `dto.data` is a `Paginated<T>` — read items via `dto.data.items` and pagination meta via `dto.data.currentPage` / `.limit` / `.total` / `.totalPages`. On failure, `dto.data` is `null` and `dto.message` carries the error string, same as any other `DTO<T>`.

> **Legacy `PAGINATED_DTO<T>` is deprecated** (still exported from `@core/dto` for callers that haven't migrated — see § 11 backlog). New code MUST use `DTO<Paginated<T>>`.

### DTO raw builders (from `@core/dto`)

Use these directly when the helpers below don't cover your case:

| Builder | When to use |
|---------|-------------|
| `DTO.Success(data, code, message)` | Explicit success with a specific `DTO_CODE` |
| `DTO.HandledError(message, code, error?)` | Known 4xx errors (NOT_FOUND, BAD_REQUEST, etc.) |
| `DTO.UnhandledError(message, code, error?)` | 5xx / unexpected errors |
| `DTO.FromFailure(message, code, error?)` | When the code may be either handled OR unhandled (e.g. forwarding an error from a lower layer where you don't know which branch it is) |
| `DTO.FromHttpStatus(message, httpStatus, error?)` | When you only have a numeric HTTP status (e.g. in `trpcErr`) — maps ≥500 to `INTERNAL_SERVER_ERROR`, else `BAD_REQUEST` |

### DTO helpers (from `@core/dto/helpers`)

> **Setup required:** Create `packages/core/src/dto/helpers.ts`, add `"./dto/helpers"` to `packages/core/package.json` exports, and add `"@core/dto/helpers"` to `tsconfig.base.json` paths before using these imports.

Use these instead of hand-rolling literal objects. Each is a thin wrapper over the `DTO.*` builders:

```ts
// Success helpers
export const ok      = <T>(data: T, message: string | null = null): SuccessDTO<T> =>
  DTO.Success(data, DTO_CODE.SUCCESS, message);

export const created = <T>(data: T, message: string | null = null): SuccessDTO<T> =>
  DTO.Success(data, DTO_CODE.CREATED, message);

// Failure helpers — all accept an optional typed `error` payload
export const notFound    = <E = unknown>(message = "Not found",      error: E | null = null): FailedDTO<E> =>
  DTO.HandledError(message, DTO_CODE.NOT_FOUND, error);

export const badRequest  = <E = unknown>(message = "Bad request",    error: E | null = null): FailedDTO<E> =>
  DTO.HandledError(message, DTO_CODE.BAD_REQUEST, error);

export const serverError = <E = unknown>(message = "Internal error", error: E | null = null): FailedDTO<E> =>
  DTO.UnhandledError(message, DTO_CODE.INTERNAL_SERVER_ERROR, error);

// Pagination meta — used to build a Paginated<T> payload
export interface PaginationMeta {
  currentPage: number;
  limit:       number;
  total:       number;
  totalPages:  number;
}

// Paginated success — returns DTO<Paginated<T>>, NOT PAGINATED_DTO<T>
export const okPaginated = <T>(items: T[], p: PaginationMeta): SuccessDTO<Paginated<T>> =>
  DTO.Success({ items, ...p }, DTO_CODE.SUCCESS, null);

// Paginated failure — same DTO<Paginated<T>> envelope; data is null on failure
export const notFoundPaginated = <T = unknown, E = unknown>(message = "Not found", error: E | null = null): FailedDTO<E> =>
  DTO.HandledError(message, DTO_CODE.NOT_FOUND, error);

export const serverErrorPaginated = <T = unknown, E = unknown>(message = "Internal error", error: E | null = null): FailedDTO<E> =>
  DTO.UnhandledError(message, DTO_CODE.INTERNAL_SERVER_ERROR, error);
```

> The `*Paginated` helper names exist only to make the intent explicit at the callsite. They return the **same `DTO<T>` envelope** as their non-paginated counterparts — there's no second envelope type to learn.

### DTO_CODE catalog

| Code | Name | Client behavior |
|------|------|----------------|
| 200 | SUCCESS | Render data |
| 201 | CREATED | Show success toast, redirect |
| 400 | BAD_REQUEST | Show field errors |
| 401 | UNAUTHORIZED | Redirect to login |
| 403 | FORBIDDEN | Show 403 page |
| 404 | NOT_FOUND | Show empty state |
| 409 | CONFLICT | Show specific conflict message |
| 422 | UNPROCESSABLE_ENTITY | Show field-level errors |
| 500 | INTERNAL_SERVER_ERROR | Show generic error toast |

### Validation failure DTO

For 422 responses, the `error` payload carries field-level detail. The shape is exported as `ValidationFailedDTO`:

```ts
export interface FieldError {
  field:   string;   // dot-path for nested fields: "address.city"
  message: string;   // translation key (§ 13), never raw English
}

export type ValidationFailedDTO = FailedDTO<{ fields: FieldError[] }>;

export const validationFailed = (fields: FieldError[], message = "Validation failed"): ValidationFailedDTO =>
  DTO.HandledError(message, DTO_CODE.UNPROCESSABLE_ENTITY, { fields });
```

tRPC procedures get this shape automatically when Zod input parsing fails — `errorFormatter` (§ 7) attaches `zodError.flatten()`. REST handlers must construct it explicitly via `validationFailed(...)` (or `serverError`/`notFound` for the other failure shapes).

### HTTP method × status matrix

Applies to every REST route under `/api/v1/<resource>` and every tRPC procedure mapped to one:

| Method | Path | Allowed statuses |
|--------|------|------------------|
| GET | `/<resource>` | 200, 401, 403, 429 |
| GET | `/<resource>/:id` | 200, 401, 403, 404, 429 |
| POST | `/<resource>` | 201, 400, 401, 403, 409, 422, 429 |
| PUT | `/<resource>/:id` | 200, 400, 401, 403, 404, 422, 429 |
| PATCH | `/<resource>/:id` | 200, 400, 401, 403, 404, 422, 429 |
| DELETE | `/<resource>/:id` | 200, 401, 403, 404, 429 |

**DELETE returns 200 with a `DTO<null>` body, not 204 No Content** (Decision #31). Law #4 requires every response to carry the DTO envelope; 204 forbids a body and would force clients to branch on status code.

---

## § 5a REST Wire Contract

The on-wire JSON for every REST response under `/api/v1/*`. This is the **public contract** that mobile clients, partners, and out-of-tree consumers depend on. Breaking the shape requires a versioned route per § 19.

### 200 — single-item success

```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
X-Request-Id: 5a8c1f...

{
  "success": true,
  "code":    200,
  "message": null,
  "data":    { "id": 1, "first_name": "Ada", "email": "ada@example.com" }
}
```

### 200 — paginated list success

```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "success":     true,
  "code":        200,
  "message":     null,
  "data":        [ { "id": 1, "...": "..." } ],
  "currentPage": 1,
  "limit":       20,
  "total":       142,
  "totalPages":  8
}
```

Pagination fields are **flat** on the envelope, not nested under a `meta` key (Decision #32). The discriminated union narrows `data` to `T[]` only when `success === true`, and field-level narrowing requires flat keys.

### 422 — validation failed

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json; charset=utf-8

{
  "success": false,
  "code":    422,
  "message": "Validation failed",
  "data":    null,
  "error":   {
    "fields": [
      { "field": "email",      "message": "validation.emailInvalid" },
      { "field": "first_name", "message": "validation.required" }
    ]
  }
}
```

`error.fields[].message` is always a translation key (§ 13).

### 500 — unhandled error

```http
HTTP/1.1 500 Internal Server Error
Content-Type: application/json; charset=utf-8

{
  "success": false,
  "code":    500,
  "message": "Internal error",
  "data":    null,
  "error":   null
}
```

`error` is **always `null` in production responses** for 5xx — internal exception details never cross the wire (§ 22). The full exception lives in the server log under the same `X-Request-Id`.

### Guaranteed invariants

| Field | Success path | Failure path |
|-------|-------------|--------------|
| `success` | `true` (literal) | `false` (literal) |
| `code` | one of `SUCCESS_CODES` (200, 201) | one of `HANDLED_ERROR_CODES` / `UNHANDLED_ERROR_CODES` |
| `message` | `string \| null` | `string` (never `null`) |
| `data` | `T` or `T[]` | always `null` |
| `error` | absent | `unknown \| null` |
| `currentPage`, `limit`, `total`, `totalPages` | present only on paginated responses | present only on paginated responses |

Every response carries an `X-Request-Id` header. Clients SHOULD echo it in bug reports — it correlates to the full server log and any trace span.

---

## § 6 Type Strictness

### Banned patterns (all apps and packages)

| Banned | Replace with |
|--------|-------------|
| `any` | `unknown` + type guard, or specific type |
| `enum` | `as const` + union type |
| `I`-prefixed interface | Plain PascalCase interface |
| `T`-prefixed type alias | Plain PascalCase type alias |
| `// @ts-ignore` | Fix the type error |
| `// @ts-expect-error` | Only allowed in test files, must have explanation |
| `console.log/warn/error` | `logger.info/warn/error` from `@repo/telemetry` |
| Non-null assertion `!` | Narrow with `if` or optional chain `?.` |
| Optional `?: T` in domain types | Use nullable `T | null` instead (optional only for query/API inputs) |
| `Object.keys(x).forEach` | `for...of Object.entries(x)` |
| `../../` relative imports | Always use path alias (`@/`, `@features/`, etc.) |
| Type declared in a page or component file | Declare in `packages/models/` |
| Barrel `index.ts` re-exports in `lib/` | Direct named imports; banned in feature folders |
| Importing `trpc` inside a Repo class | Inject via constructor (`TRPCProvider` param) |

### AbortSignal rule

Every async Repo, Presenter, and Service method accepts **`signal?: AbortSignal`** as an optional last parameter and forwards it through to the underlying transport. Cancellation lifecycle is owned by hooks, not by callers (see Decision #28).

```ts
// ✓ correct — optional signal, forwarded through; list payload is DTO<Paginated<T>>
async getAll(query: FeatureQueryDTO, signal?: AbortSignal): Promise<DTO<Paginated<ParsedItem>>>

// ✗ banned — required signal forces callers to construct throwaway controllers
async getAll(query: FeatureQueryDTO, signal: AbortSignal): Promise<DTO<Paginated<ParsedItem>>>

// ✗ banned — fake signal that can never be aborted
presenter.getAll(query, new AbortController().signal);
```

**Cancellation is sourced from one of four places, never inline:**

| Source | Use for |
|--------|---------|
| `usePresenterQuery(fn, deps, opts?)` | List/detail fetches in `_view.tsx` — auto-aborts on unmount and on deps change |
| `usePresenterMutation(fn)` | Form submits / destructive actions — aborts previous in-flight call when re-run |
| `useDebouncedPresenterCheck(fn, ms)` | Async validation (email-uniqueness, etc.) — debounces and aborts on re-type |
| `AbortSignal.timeout(ms)` / `AbortSignal.abort()` | Time-based cancel or test-time already-aborted signal — built-in, no `new` needed |

**`new AbortController()` is restricted to four files in `@repo/ui-next`** (ESLint-enforced):
- `packages/ui-next/src/hooks/cancellable.ts`
- `packages/ui-next/src/hooks/use-presenter-query.ts`
- `packages/ui-next/src/hooks/use-presenter-mutation.ts`
- `packages/ui-next/src/hooks/use-debounced-presenter-check.ts`

Anywhere else, including tests, omit `signal` or use the static `AbortSignal.*` factories.

---

## § 7 tRPC — Generic Provider Pattern

tRPC provides end-to-end type safety across API apps (backend) and Next.js frontends. The design uses a **generic provider** on each side — one shared context factory on the backend, one shared client instance on the frontend — both injected, never imported directly inside business code.

### Rule table

| Rule | Why |
|------|-----|
| `@trpc/client` vanilla only — NOT `@trpc/react-query` | React Query adds caching — Law #2 |
| `import type { AppRouter }` only on the client | Never import server code into the browser bundle |
| Domain procedures use `safeProc` (no auth check), `authedProc` only via `safeProc`/`permissionProc`, or `permissionProc(...perms)` for permission-gated procedures — never `authedProc` directly | `authedProc` propagates unhandled errors raw; `safeProc` wraps them as `INTERNAL_SERVER_ERROR` with `cause`; `permissionProc` adds capability enforcement on top of `safeProc` |
| `permissionProc(...required)` is the default for protected domain procedures; pass one or more permission keys (every one must be granted on `ctx.user.role_permissions.permissions`) | Co-locates auth-z with the procedure definition; missing permission → `FORBIDDEN` |
| All repos receive the tRPC client via constructor injection | Makes repos testable with a fake client |
| Procedures throw `TRPCError` — Repos catch and return `DTO<T>` | Keeps Repo interface contract intact; callers never see tRPC internals |
| `trpcErr` / `trpcPaginatedErr` imported from `@/lib/api/trpc` — never re-declared per repo | Single source of truth for tRPC → DTO error conversion |
| Repos validate the response shape at runtime with `dtoSchema(...)` / `paginatedDtoSchema(...)` from `@core/dto` | Catches server/client schema drift; turns Zod failures into a typed failure DTO instead of throwing |
| All procedure inputs validated with Zod | Single validation layer |
| All procedure inputs are wrapped in `z.object({...})` — never bare `z.number()` / `z.string()` | Forward-compatibility when adding parameters; consistent `.query({...})` call shape on the client |
| Procedure names are camelCase verbs/nouns mirroring the Repo interface: `list`, `getById`, `create`, `update`, `remove` | 1:1 mapping between Repo and Router; grep-friendly |
| Business errors return `DTO<T>` with `success: false` — they do NOT throw `TRPCError` | `await trpc.contact.create.mutate(...)` resolves successfully even for "email taken"; clients never wrap calls in `try/catch`. `TRPCError` is reserved for `UNAUTHORIZED` (raised by `authedProc`) and `INTERNAL_SERVER_ERROR` (raised by `safeProc` for unhandled exceptions). This is a deliberate inversion of standard tRPC convention. |
| New features use tRPC; existing REST routes migrate incrementally | No big-bang rewrite |

---

### Backend — `packages/trpc/`

All domain routers are built from five primitives exported by `packages/trpc/src/trpc.ts`. No domain router ever calls `initTRPC` directly.

```
packages/trpc/
├── package.json         ← name: "@repo/trpc"
└── src/
    ├── trpc.ts          ← THE generic backend provider (createRouter, publicProc, authedProc, safeProc, permissionProc)
    ├── context.ts       ← TRPCContext type + createTRPCContext factory
    ├── router.ts        ← root AppRouter assembled from domain routers
    └── routers/
        ├── contact.router.ts
        ├── order.router.ts
        └── ...
```

```ts
// packages/trpc/src/trpc.ts — generic backend provider
import { initTRPC, TRPCError } from "@trpc/server";
import { ZodError } from "zod";
import { logger } from "@repo/telemetry";
import type { TRPCContext } from "./context";

const t = initTRPC.context<TRPCContext>().create({
  errorFormatter({ shape, error }) {
    return {
      ...shape,
      data: {
        ...shape.data,
        zodError: error.cause instanceof ZodError ? error.cause.flatten() : null,
      },
    };
  },
});

/** Use to assemble routers from procedures */
export const createRouter = t.router;

/** Unauthenticated procedure — public endpoints only */
export const publicProc = t.procedure;

/** Authenticated procedure — throws UNAUTHORIZED if ctx.user is null */
export const authedProc = t.procedure.use(({ ctx, next }) => {
  if (!ctx.user) throw new TRPCError({ code: "UNAUTHORIZED" });
  return next({ ctx: { ...ctx, user: ctx.user } });
});

/** Authenticated + wraps unhandled errors as INTERNAL_SERVER_ERROR.
 *  ALL domain procedures must use this — never authedProc directly. */
export const safeProc = authedProc.use(async ({ next, ctx }) => {
  try {
    return await next();
  } catch (err) {
    if (err instanceof TRPCError) throw err;
    logger.error({ error: err, requestId: ctx.requestId, userId: ctx.user.id }, "tRPC procedure failed");
    throw new TRPCError({ code: "INTERNAL_SERVER_ERROR", cause: err });
  }
});

/**
 * safeProc + permission check. Pass one or more permission keys; the user
 * must hold every one (intersection, not union). Missing permission → FORBIDDEN.
 * This is the default for protected domain procedures.
 */
export function permissionProc(...required: string[]) {
  return safeProc.use(({ ctx, next }) => {
    const granted = ctx.user?.role_permissions?.permissions ?? [];
    if (!Array.isArray(granted) || !required.every((p) => granted.includes(p))) {
      throw new TRPCError({ code: "FORBIDDEN", message: "Missing required permission" });
    }
    return next();
  });
}
```

```ts
// packages/trpc/src/context.ts
import type { ParsedAuthenticatedCoreuser } from "@features/authenticated-coreuser/models/authenticated-coreuser.types";

export interface TRPCContext {
  user:      ParsedAuthenticatedCoreuser | null;
  requestId: string;
}

// AppRequest extends Request and carries the authenticated user set by auth middleware
export function createTRPCContext(req: Request): TRPCContext {
  return {
    user:      (req as AppRequest).user ?? null,  // AppRequest defined in @core/types
    requestId: crypto.randomUUID(),
  };
}
```

```ts
// EXAMPLE — replace contactRouter with your domain routers
// packages/trpc/src/router.ts
import { createRouter }    from "./trpc";
import { contactRouter }   from "./routers/contact.router";

export const appRouter = createRouter({
  contact: contactRouter,
  // order:  orderRouter,
});

export type AppRouter = typeof appRouter;
```

#### Mounting in `<api-app>`

```ts
// apps/<api-app>/src/server.ts
import { fetchRequestHandler } from "@trpc/server/adapters/fetch";
import { appRouter }           from "@repo/trpc";
import { createTRPCContext }   from "@repo/trpc/context";

if (new URL(req.url).pathname.startsWith("/api/trpc")) {
  return fetchRequestHandler({
    endpoint:      "/api/trpc",
    req,
    router:        appRouter,
    createContext: ({ req }) => createTRPCContext(req),
  });
}
```

---

### Frontend — `lib/api/trpc.ts`

The `trpc` export is the **single frontend tRPC provider**. Created once, injected into every Repo via constructor. Repos never import it directly.

```ts
// lib/api/trpc.ts — THE generic frontend tRPC provider
import { createTRPCClient, httpBatchStreamLink, TRPCClientError } from "@trpc/client";
import type { AppRouter } from "@repo/trpc";
import type { FailedDTO } from "@core/dto";
import { DTO, DTO_CODE }  from "@core/dto";

// Real auth uses Firebase getIdToken(), NOT localStorage
async function getAuthToken(): Promise<string> {
  if (typeof window === "undefined") return "";
  const { getFirebaseAuth } = await import("@/lib/firebase");
  const auth = getFirebaseAuth();
  return auth.currentUser?.getIdToken(false) ?? "";
}

export const trpc = createTRPCClient<AppRouter>({
  links: [
    httpBatchStreamLink({
      url:     `${process.env.NEXT_PUBLIC_API_URL}/api/trpc`,
      headers: async () => ({ Authorization: `Bearer ${await getAuthToken()}` }),
    }),
  ],
});

/** Constructor parameter type for all *TRPCRepo classes */
export type TRPCProvider = typeof trpc;

/**
 * Converts a tRPC error into the standard DTO failure shape.
 * Import this in every *TRPCRepo — never re-declare it per repo.
 */
export function trpcErr(err: unknown): FailedDTO {
  if (err instanceof TRPCClientError) {
    return DTO.FromHttpStatus(err.message, err.data?.httpStatus ?? 500, err);
  }
  return DTO.UnhandledError("Unexpected error", DTO_CODE.INTERNAL_SERVER_ERROR, err);
}
```

#### Testing with a fake provider

```ts
// EXAMPLE — replace Contact with your domain
// lib/contacts/__tests__/contact.trpc.repo.test.ts
import { ContactTRPCRepo } from "@/lib/contacts/repositories/contact.trpc.repo";
import { okPaginated, created } from "@core/dto/helpers";
import type { TRPCProvider } from "@/lib/api/trpc";
import type { ParsedContact } from "@features/contacts/models/contacts.types";

const mockContact: ParsedContact = { id: 1, first_name: "Ada", last_name: "Lovelace", email: "ada@example.com", status: "active", created_at: "2026-01-01T00:00:00Z" };

const fakeClient = {
  contact: {
    list:   { query:  async () => okPaginated([], { currentPage: 1, limit: 20, total: 0, totalPages: 0 }) },
    create: { mutate: async () => created(mockContact) },
  },
} as unknown as TRPCProvider;

const repo = new ContactTRPCRepo(fakeClient);
// test repo in isolation — no real network call
```

### Install commands

After `packages/trpc` is added to the workspace:

```sh
bun add @trpc/server zod --filter @repo/trpc
bun add @trpc/server --filter @repo/<api-app>
bun add @trpc/client --filter @repo/<frontend-app>
# ✗ DO NOT install @trpc/react-query — it adds caching (Law #2)
```

---

## § 7c Cancellation primitives (frontend)

Decision #28 (§10) restricts `new AbortController()` to the four files below, which live in `@repo/ui-next/src/hooks/` so every Next.js app shares one implementation. Apps import directly via `@repo/ui-next/hooks/<file>` — no per-app re-exports.

### `packages/ui-next/src/hooks/cancellable.ts` — the only non-hook file that may construct `AbortController`

```ts
// EXAMPLE
export function cancellable<T>(
  call: (signal: AbortSignal) => Promise<T>,
): { promise: Promise<T>; cancel: () => void; signal: AbortSignal } {
  const ctrl = new AbortController();
  return { promise: call(ctrl.signal), cancel: () => ctrl.abort(), signal: ctrl.signal };
}

export function isAbortError(err: unknown): boolean {
  return err instanceof DOMException && err.name === "AbortError";
}
```

Used for non-React callers (axios uploads in § 17, prefetch hooks, exports) where a hook isn't appropriate.

### `packages/ui-next/src/hooks/use-presenter-query.ts` — list/detail fetches

```ts
// EXAMPLE — replace ParsedContact with your domain type
import { useCallback, useEffect, useState, type DependencyList } from "react";
import type { DTO, Paginated } from "@core/dto";

interface QueryOptions {
  enabled?:   boolean;   // skip the fetch entirely (default true)
  timeoutMs?: number;    // optional auto-abort
}

type QueryResult<T> = {
  data:    T | null;
  error:   string | null;
  loading: boolean;
  refetch: () => void;
};

export function usePresenterQuery<T>(
  fn:   (signal: AbortSignal) => Promise<DTO<T>>,                  // T is Paginated<U> for lists
  deps: DependencyList,
  opts: QueryOptions = {},
): QueryResult<T> {
  const { enabled = true, timeoutMs } = opts;
  const [data, setData]       = useState<T | null>(null);
  const [error, setError]     = useState<string | null>(null);
  const [loading, setLoading] = useState(enabled);
  const [reloadKey, setReloadKey] = useState(0);

  useEffect(() => {
    if (!enabled) { setLoading(false); return; }
    const ctrl = new AbortController();
    const signal = timeoutMs
      ? AbortSignal.any([ctrl.signal, AbortSignal.timeout(timeoutMs)])
      : ctrl.signal;

    setLoading(true);
    fn(signal).then(dto => {
      if (signal.aborted) return;
      if (dto.success) { setData(dto.data); setError(null); }
      else             { setError(dto.message); setData(null); }
    }).finally(() => { if (!signal.aborted) setLoading(false); });

    return () => ctrl.abort();
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [...deps, reloadKey, enabled]);

  return { data, error, loading, refetch: useCallback(() => setReloadKey(k => k + 1), []) };
}
```

### `packages/ui-next/src/hooks/use-presenter-mutation.ts` — form submits & destructive actions

```ts
// EXAMPLE
import { useEffect, useRef, useState } from "react";
import type { DTO } from "@core/dto";

type MutationResult<TArgs, T> = {
  run:     (args: TArgs) => Promise<DTO<T> | null>;  // null = aborted
  cancel:  () => void;
  loading: boolean;
};

export function usePresenterMutation<TArgs, T>(
  fn: (args: TArgs, signal: AbortSignal) => Promise<DTO<T>>,
): MutationResult<TArgs, T> {
  const ctrlRef = useRef<AbortController | null>(null);
  const [loading, setLoading] = useState(false);

  useEffect(() => () => ctrlRef.current?.abort(), []);

  async function run(args: TArgs) {
    ctrlRef.current?.abort();                          // abort previous in-flight
    const ctrl = new AbortController();
    ctrlRef.current = ctrl;
    setLoading(true);
    try {
      const dto = await fn(args, ctrl.signal);
      return ctrl.signal.aborted ? null : dto;
    } finally {
      if (!ctrl.signal.aborted) setLoading(false);
    }
  }

  return { run, cancel: () => ctrlRef.current?.abort(), loading };
}
```

### `packages/ui-next/src/hooks/use-debounced-presenter-check.ts` — async validation (§ 12.3)

```ts
// EXAMPLE
import { useCallback, useEffect, useRef, useState } from "react";
import type { DTO } from "@core/dto";

export function useDebouncedPresenterCheck<TArgs, T>(
  fn:      (args: TArgs, signal: AbortSignal) => Promise<DTO<T>>,
  delayMs: number = 300,
) {
  const ctrlRef  = useRef<AbortController | null>(null);
  const timerRef = useRef<ReturnType<typeof setTimeout> | null>(null);
  const [validating, setValidating] = useState(false);

  useEffect(() => () => {
    ctrlRef.current?.abort();
    if (timerRef.current) clearTimeout(timerRef.current);
  }, []);

  const check = useCallback((args: TArgs): Promise<DTO<T> | null> => {
    return new Promise(resolve => {
      if (timerRef.current) clearTimeout(timerRef.current);
      ctrlRef.current?.abort();
      timerRef.current = setTimeout(async () => {
        const ctrl = new AbortController();
        ctrlRef.current = ctrl;
        setValidating(true);
        try {
          const dto = await fn(args, ctrl.signal);
          resolve(ctrl.signal.aborted ? null : dto);
        } finally {
          if (!ctrl.signal.aborted) setValidating(false);
        }
      }, delayMs);
    });
  }, [fn, delayMs]);

  /** Bypass the debounce — call directly. Use on form-submit, where re-validation must not be skipped (§ 12.3). */
  const runImmediate = useCallback(async (args: TArgs): Promise<DTO<T>> => {
    return fn(args, AbortSignal.timeout(5_000));
  }, [fn]);

  return { check, runImmediate, validating };
}
```

### ESLint enforcement

Add to the repo root ESLint config so `new AbortController()` cannot leak into callsites:

```ts
// EXAMPLE — add to the rules block in eslint.config.ts
{
  files: ["**/*.ts", "**/*.tsx"],
  ignores: [
    "**/packages/ui-next/src/hooks/cancellable.ts",
    "**/packages/ui-next/src/hooks/use-presenter-query.ts",
    "**/packages/ui-next/src/hooks/use-presenter-mutation.ts",
    "**/packages/ui-next/src/hooks/use-debounced-presenter-check.ts",
  ],
  rules: {
    "no-restricted-syntax": [
      "error",
      {
        selector: "NewExpression[callee.name='AbortController']",
        message: "Construct AbortController only inside the four canonical files (see § 7c, Decision #28). Use usePresenterQuery / usePresenterMutation / useDebouncedPresenterCheck, or AbortSignal.timeout()/abort()/any() instead.",
      },
    ],
  },
},
```

---

## § 7a Operational conventions (current repo)

These rules reflect **what is in the tree today** and complement the tRPC **target** sections above.

### Environment configuration

- **Load order:** API apps load the **repo root** `.env` first, then the **app** `.env`. App-level `.env` MUST be loaded with `{ override: true }` so app-specific values always win (Decision #26):

```ts
dotenv.config({ path: "../../.env" });                    // repo root — loaded first
dotenv.config({ path: "./.env", override: true });        // app — takes precedence
```

- **Required variables** should **fail fast** at startup (e.g. missing `PORT` throws). **Optional** integrations should log a structured `warn` and degrade gracefully (see Firebase optional pattern in `getAppConfig`).
- **Do not** scatter raw `process.env` reads across services; extend the app `getAppConfig` (or shared env module) so validation stays in one place.

### Database (Drizzle)

- **Schema and client:** `packages/database` — Drizzle + `postgres` driver; apps call `checkConnection()` (and related helpers) before serving.
- **Scripts (root `package.json`):** `db:create-schemas`, `db:push`, `db:generate`, `db:migrate`, `db:seed`, etc. Prefer these entrypoints over ad-hoc `drizzle-kit` from random directories.
- **Migrations:** Generate with `drizzle-kit`; **never** rewrite applied migration files in git history. Coordinate `db:push` vs migrate flows per environment.

### HTTP middleware and observability (Bun APIs)

- **Request/response logging:** `createLoggingMiddleware` in `packages/core/src/middleware/logging.middleware.ts` — use structured fields (`event`, `method`, `path`, `duration_ms`, `user_id`, `ip`). Extend with a **request correlation id** when you add one at the edge; include it on every log line for that request.
- **Rate limiting:** `createRateLimitMiddleware` + Redis store (window / max configured per app). New public surfaces should go behind the same pattern unless exempted in § 10.
- **API DB logging:** Optional persistence via an `ApiLogWriter` (e.g. `DrizzleApiLogWriter`) — disable with `API_DB_LOGGING=false` when appropriate.

### List endpoints and `limit`

- **Always clamp** user-supplied `limit` (and validate `page`) on the server. Existing code uses per-domain caps (e.g. `Math.min(query.limit ?? 20, 100)`); follow the strictest cap appropriate to the feature.
- **Deep search / admin exports** may use higher internal limits via dedicated helpers (e.g. query-builder utilities) — do not copy those caps into ordinary CRUD list APIs.

### Secrets and internal callers

- **Never** log bearer tokens, refresh tokens, API keys, or service tokens. If you add a trusted **service token** bypass (e.g. for background jobs), document new callers and keep synthetic user ids configurable via env — not hardcoded secrets.

### Git hooks

- **Husky** is enabled (`prepare` in root `package.json`). `.husky/pre-commit` blocks `console.*` in staged files (with narrow exceptions), runs `bun run check:types` and `bun run check:lint` for touched `apps/*` / `packages/*`. Keep commits passing these checks.

---

## § 7b Backend Service Layer

The Service layer lives in `packages/features/src/<domain>/` and is the only layer that touches the database. **tRPC routers** (target) call it via `ServiceProvider`; **REST routes** (today) do the same — route modules must not construct services with `new MyService()` ad hoc.

### Rules

| Rule | Why |
|------|-----|
| Service methods return `DTO<T>` (lists are `DTO<Paginated<T>>`) — never throw | Same contract as Repos and Presenters |
| Every failure return MUST be preceded by `logger.error` | Law #4 — full observability of every server-side error |
| Use DTO helpers (`ok`, `created`, `notFound`, `serverError`, `okPaginated`) — never hand-roll literal objects | Consistency; helpers enforce the discriminated union shape |
| Services receive `user: ParsedAuthenticatedCoreuser` where needed | Auth context flows down from tRPC context, not re-fetched |
| Services import `@database/*` — no other layer may | Single point of DB access; enforced by ESLint boundaries |
| No business logic in tRPC routers — delegate to the service | Routers are thin: validate input, call service, return result |
| List queries that need related data use Drizzle's relational query API — `db.query.contacts.findMany({ with: { assignedUser: true } })` — never per-row follow-up queries | Avoids N+1. Per-request memoization within a single Service call is the only allowed in-process cache (pure-function carve-out from Law #2). |

### Service class pattern

```ts
// EXAMPLE — replace Contact with your domain
// packages/features/src/contacts/contact.service.ts
import type { DTO, Paginated }        from "@core/dto";
import { DTO_CODE }                   from "@core/dto";
import { ok, created, notFound, serverError, okPaginated, serverErrorPaginated } from "@core/dto/helpers";
// [TARGET] @repo/models/crm/contacts — [CURRENT] use the path below until packages/models exists
import type { ParsedContact, CreateContactDTO, ContactQueryDTO }
                                      from "@features/contacts/models/contacts.types";
import type { ParsedAuthenticatedCoreuser }
                                      from "@features/authenticated-coreuser/models/authenticated-coreuser.types";
import { db }                         from "@database/client";
import { contacts }                   from "@database/schema";
import { logger }                     from "@repo/telemetry";
import { eq }                         from "drizzle-orm";

const MAX_LIMIT = 100;

export class ContactService {

  async getAll(
    query: ContactQueryDTO,
    user:  ParsedAuthenticatedCoreuser,
  ): Promise<DTO<Paginated<ParsedContact>>> {
    try {
      const page  = Math.max(1, query.page  ?? 1);
      const limit = Math.min(query.limit ?? 20, MAX_LIMIT);
      const rows  = await db.select().from(contacts).limit(limit).offset((page - 1) * limit);
      const total = await db.$count(contacts);
      return okPaginated(rows, { currentPage: page, limit, total, totalPages: Math.ceil(total / limit) });
    } catch (err) {
      logger.error({ error: err, userId: user.id }, "ContactService.getAll failed");
      return serverErrorPaginated("Failed to fetch contacts", err);
    }
  }

  async getById(id: number): Promise<DTO<ParsedContact>> {
    try {
      const [row] = await db.select().from(contacts).where(eq(contacts.id, id));
      if (!row) {
        logger.error({ contactId: id }, "ContactService.getById — not found");
        return notFound("Contact not found");
      }
      return ok(row);
    } catch (err) {
      logger.error({ error: err, contactId: id }, "ContactService.getById failed");
      return serverError("Failed to fetch contact");
    }
  }

  async create(
    body: CreateContactDTO,
    user: ParsedAuthenticatedCoreuser,
  ): Promise<DTO<ParsedContact>> {
    try {
      const [row] = await db.insert(contacts).values({ ...body, created_by: user.id }).returning();
      logger.info({ contactId: row.id, userId: user.id }, "contact created");
      return created(row);
    } catch (err) {
      logger.error({ error: err, userId: user.id }, "ContactService.create failed");
      return serverError("Failed to create contact");
    }
  }

  async update(
    id:   number,
    body: Partial<CreateContactDTO>,
    user: ParsedAuthenticatedCoreuser,
  ): Promise<DTO<ParsedContact>> {
    try {
      const [row] = await db.update(contacts).set(body).where(eq(contacts.id, id)).returning();
      if (!row) {
        logger.error({ contactId: id, userId: user.id }, "ContactService.update — not found");
        return notFound("Contact not found");
      }
      logger.info({ contactId: id, userId: user.id }, "contact updated");
      return ok(row);
    } catch (err) {
      logger.error({ error: err, contactId: id, userId: user.id }, "ContactService.update failed");
      return serverError("Failed to update contact");
    }
  }

  async delete(id: number): Promise<DTO<null>> {
    try {
      const result = await db.delete(contacts).where(eq(contacts.id, id)).returning({ id: contacts.id });
      if (result.length === 0) {
        logger.error({ contactId: id }, "ContactService.delete — not found");
        return notFound("Contact not found");
      }
      logger.info({ contactId: id }, "contact deleted");
      return ok(null);
    } catch (err) {
      logger.error({ error: err, contactId: id }, "ContactService.delete failed");
      return serverError("Failed to delete contact");
    }
  }
}
```

### ServiceProvider — backend DI registry

`ServiceProvider` is the backend mirror of `PresenterProvider`. It is a **static class with lazy getters** that lives in `packages/providers/`. tRPC routers import it; nothing else does.

```ts
// EXAMPLE — add one static getter per domain service
// packages/providers/src/ServiceProvider.ts
import { ContactService } from "@features/contacts/contact.service";
import { OrderService }   from "@features/orders/order.service";

export class ServiceProvider {
  private static _contact?: ContactService;
  private static _order?:   OrderService;

  static get contactService(): ContactService {
    return (this._contact ??= new ContactService());
  }
  static get orderService(): OrderService {
    return (this._order ??= new OrderService());
  }
  // ... one static getter per domain
}
```

```
packages/providers/
├── package.json          ← name: "@repo/providers"  (alias: @providers/*)
└── src/
    └── ServiceProvider.ts
```

### File naming

Service files follow the same dot-role convention as the rest of the codebase:

| File | Symbol |
|------|--------|
| `contact.service.ts` | `ContactService` |
| `order.service.ts` | `OrderService` |

### What does NOT belong in a Service

| Banned in service | Where it belongs |
|-------------------|-----------------|
| Input validation (shape checking) | tRPC router `.input(z.object(...))` |
| Auth gate | `authedProc` / `safeProc` middleware |
| HTTP-specific logic | tRPC router or REST controller |
| Formatting / display logic | `packages/features/src/<domain>/` utils |

---

## § 8 Logger

Import from `@repo/telemetry`. Use pino-style: **context object first, message string second**.

```ts
import { logger } from "@repo/telemetry";

// ✓ correct
logger.info({ contactId: id }, "contact created");
logger.error({ error: err, contactId: id }, "failed to create contact");

// ✗ banned
console.log("contact created", id);
logger.error("failed: " + err.message);  // no string concatenation
```

| Level | When |
|-------|------|
| `debug` | Dev-only diagnostic info |
| `info` | Normal business events |
| `warn` | Recoverable anomaly |
| `error` | Failures requiring attention |

---

## § 9 @repo/models Package Convention

`packages/models/` is the **target** single source of truth for all DTOs, Zod schemas, and branded primitives shared across apps. **Today**, most shared types live under `packages/features/**/models/*.types.ts` (and related Zod) with imports like `@features/...`; migrating them here is § 11 backlog. The laws below apply **now** to any type that is (or will be) shared — whether the file lives in `features` or in `packages/models`.

### Five laws

1. **No business logic.** No methods, formatters, or computed fields.
2. **Import only `zod` and `@core/types`.** No `@features/*`, `@database/*`, or app code. *(While types still live in `packages/features`, keep the same boundary: models modules must not import DB or app code.)*
3. **Every exported DTO has a Zod schema** co-located and kept in sync with `satisfies z.ZodType<T>`.
4. **Never throw.** Types-only package — no runtime side effects.
5. **Deprecate, never delete.** Remove a field only after two releases.

### Package boundaries

```
@repo/models
  ✓ may import: zod, @core/types
  ✗ must NOT import: @features/*, @database/*, apps/*, @providers/*
```

### Folder layout

```
packages/models/src/
├── primitives/
│   ├── id.ts              ← Branded ID types (one per aggregate root)
│   ├── date.ts            ← ISODate, ISODateTime
│   ├── money.ts           ← Cents, CurrencyCode
│   └── email.ts           ← Email
├── shared/
│   ├── pagination.ts      ← PaginatedListDTO<T>
│   ├── select-option.ts   ← SelectOption
│   └── delete-effect.ts   ← DeleteEffectDTO
└── <domain>/              ← One folder per business domain (e.g. crm/, erp/, ecommerce/)
    └── <feature>/         ← One folder per feature (e.g. contacts/, orders/)
        ├── <feature>.types.ts
        └── <feature>.schema.ts
```

### DTO naming

| Suffix | Purpose | Example |
|--------|---------|---------|
| `Parsed*` | What the API returns after parsing | `ParsedContact` |
| `CreateDTO` | Body for POST | `CreateContactDTO` |
| `UpdateDTO` | Body for PUT full-replace | `UpdateContactDTO` |
| `PatchDTO` | Body for PATCH partial | `PatchContactDTO` |
| `QueryDTO` | URL / tRPC query params | `ContactQueryDTO` |

### Branded primitives

```ts
// packages/models/src/primitives/id.ts
declare const __brand: unique symbol;
export type Brand<T, B extends string> = T & { readonly [__brand]: B };

export type ContactId = Brand<number, "ContactId">;
export function contactId(n: number): ContactId {
  if (!Number.isInteger(n) || n <= 0) throw new TypeError(`Invalid ContactId: ${n}`);
  return n as ContactId;
}
```

### Zod schema lockstep

```ts
// contact.schema.ts
import { z } from "zod";
import type { ParsedContact } from "./contact.types";

export const ParsedContactSchema = z.object({
  id:         z.number().int().positive(),
  first_name: z.string().min(1),
  email:      z.string().email(),
  status:     z.enum(["active", "inactive"]),  // ✓ z.enum() is a Zod method — the banned `enum` keyword is TypeScript's
  created_at: z.string().datetime(),
}) satisfies z.ZodType<ParsedContact>;
// ↑ compile error if schema diverges from type
```

### JSDoc rule

Every exported type/interface MUST have a one-line JSDoc:

```ts
/** Canonical contact record returned by GET /contacts/:id */
export interface ParsedContact { ... }
```

### Deprecation flow (two-version)

```ts
export interface ParsedContact {
  first_name: string;
  /** @deprecated Use `first_name`. Removed in v3. */
  name?: string;
}
```

v2: keep `name`, add `first_name`. v3: delete `name`, update all consumers first.

### Version control (`@repo/models` semver — Decision #27)

`packages/models` has its own independent semver, separate from the monorepo root.

| Bump | When |
|------|------|
| **patch** | Fix a type (e.g., `string` → `string \| null`) — backward-compatible |
| **minor** | Add a new field or DTO — backward-compatible |
| **major** | Remove or rename a field — breaking change, requires two-minor deprecation first |

Apps declare a range: `"@repo/models": "^2.x"`. The two-minor deprecation window means consumers have at least two minor releases to migrate before any field is deleted.

### Required artefacts (`@repo/models` only)

- `packages/models/README.md` — links to the § 9 deprecation flow; states the current major version and consumer expectations.
- `packages/models/CHANGELOG.md` — append-only; one entry per published version. Format: `## 2.4.0 — 2026-05-14` followed by Added / Changed / Deprecated / Removed bullets. Required to land before any `version` bump in `package.json`.

### Checklist — adding a new DTO

- [ ] Create `packages/models/src/<domain>/<feature>/`
- [ ] Write `<feature>.types.ts` with JSDoc on every export
- [ ] Write `<feature>.schema.ts` with `satisfies z.ZodType<T>`
- [ ] Add branded primitive if new ID type needed
- [ ] Export from domain index and package root `index.ts`
- [ ] Record the change in `CHANGELOG.md` (Added / Changed / Deprecated)
- [ ] `tsc --noEmit` — zero errors

### What does NOT belong in @repo/models

| Item | Where it belongs |
|------|-----------------|
| Business logic / formatters | `packages/features/src/<domain>/` |
| Computed fields (`fullName`) | `lib/<feature>/utils/<feature>.utils.ts` |
| Drizzle table schemas | `packages/database/src/schema/` |
| UI-only types | `lib/<feature>/types/` |
| tRPC router types | `packages/trpc/src/` |

---

## § 10 Decision Log

| # | Year | Decision | Why | Reconsider when |
|---|------|----------|-----|----------------|
| 1 | 2024 | MVP + Repository architecture | Testability without mocking fetch | Team > 20 devs |
| 2 | 2024 | No client-side state caching (React Query, SWR, module-scoped caches banned) | Stale data caused silent bugs in production; CDN/pure-function memoization remain allowed | Never |
| 3 | 2025 | Drop `I` prefix on interfaces | TypeScript structural typing makes prefix redundant | Never |
| 4 | 2025 | Strategy-suffixed class names (`HttpRepo`, `TRPCRepo`, `FakeRepo`) | Describes how, not what — conveys meaningful info | New strategy type |
| 5 | 2025 | `as const` instead of `enum` | Enums compile to runtime objects; unions are erased | TS adds native const-enum |
| 6 | 2025 | No `T` prefix on type aliases | Same reasoning as no `I` on interfaces | Never |
| 7 | 2025 | pino-style logger (context first, message second) | Context-first is machine-parseable; string concat is not | Never |
| 8 | 2025 | AbortSignal forwarded through every async Repo/Presenter/Service method as `signal?: AbortSignal` | Prevents memory leaks and zombie requests during navigation; optional so callers without a lifecycle (scripts, server jobs) don't have to fabricate a controller | Superseded by Decision #28 (lifecycle ownership moved into hooks) |
| 9 | 2025 | No optimistic UI on admin/internal surfaces | Complexity of rollback outweighs perceived benefit for internal tools | See Decision #23 (storefront exemption already made) |
| 10 | 2026 | tRPC replaces manual REST typing | End-to-end type safety with zero manual type maintenance | Never |
| 11 | 2026 | `@trpc/client` vanilla only, no `@trpc/react-query` | React Query adds caching — Law #2 | Never |
| 12 | 2026 | tRPC errors caught in Repo, wrapped into `DTO<T>` | Repo interface contract stays identical; callers never see tRPC internals | Never |
| 13 | 2026 | tRPC client injected into Repos via constructor | Repos testable with a fake provider; no real network in unit tests | Never |
| 14 | 2026 | `safeProc` on all domain procedures | Unhandled errors surface as INTERNAL_SERVER_ERROR with cause | Never |
| 15 | 2026 | Zero functions in `_view.tsx` / `_form.tsx` — all methods in Utils | Pages become pure declaration + wiring | Never |
| 16 | 2026 | All types in `packages/models/` — none in page or component files | Single source of truth; shared across apps and tests | Never |
| 17 | 2026 | `<feature>.<role>.ts` file naming for all lib TypeScript files | Grep-friendly; distinguishes interface from impl without relying on casing | Never |
| 18 | 2026 | `exhaustive-deps` as warn not error | Stable signal/ref deps trigger false positives | react-hooks v7 stable |
| 19 | 2026 | `enum DTO_CODE` in `@core/dto` exempted from no-enum rule | Predates this rule; migrating would break all consumers simultaneously | After a major version bump |
| 20 | 2026 | No barrel `index.ts` files in `lib/` feature folders | Barrel files hide dead imports; direct imports are always traceable | Never |
| 21 | 2026 | `trpcErr` lives in `lib/api/trpc.ts`, imported by all `*TRPCRepo` | Single source of truth prevents diverging DTO error shapes | Never |
| 22 | 2026 | Root `AGENTS.md` documents monorepo layout + Bun toolchain generically | Docs describe conventions for any app; tRPC/`@repo/models` remain target | When packages land |
| 23 | 2026 | Storefront exemption to Law #3 (optimistic UI allowed on customer-facing e-commerce) | Admin rollback complexity outweighs benefit; storefront perceived-performance matters to conversions | Never for admin surfaces |
| 24 | 2026 | `SuccessDTO<T> \| FailedDTO<E>` discriminated union replaces `{ data: T \| null, success: boolean }` | TypeScript narrows `data` to non-null when `success === true` — eliminates null-checks at call sites | Never |
| 25 | 2026 | DTO helpers (`ok`, `created`, `notFound`, `serverError`, `okPaginated`) in `@core/dto/helpers` | Prevent diverging literal objects; enforce discriminated union shape automatically | Never |
| 26 | 2026 | App-level `.env` must use `dotenv { override: true }` | Without it, root `.env` values silently win when both files define the same key | Never |
| 27 | 2026 | `@repo/models` has independent semver with two-minor deprecation window | Apps pin to a range; breaking changes are always preceded by a deprecation minor | Never |
| 28 | 2026 | Cancellation lifecycle owned by `usePresenterQuery` / `usePresenterMutation` / `useDebouncedPresenterCheck`; Repos/Presenters/Services accept `signal?: AbortSignal` (optional); direct `new AbortController()` restricted to four files (ESLint-enforced) | Required `signal` forced callers to fabricate throwaway controllers (the banned `new AbortController().signal` inline pattern) and lacked race-condition guards. Hooks centralize lifecycle, add `signal.aborted` checks before `setState`, and reduce callsite boilerplate to zero | Bun/browser drops `AbortSignal.any()` / `AbortSignal.timeout()` support, or React replaces the effect-cleanup model |
| 29 | 2026 | SEO is a first-class concern for storefront surfaces; admin surfaces enforce `X-Robots-Tag: noindex` in routing middleware; CWV budgets gate storefront PRs (LCP ≤ 2.5s, INP ≤ 200ms, CLS ≤ 0.10 at P75 mobile) | Search visibility drives storefront conversions, so SEO can't be retrofitted; admin must never leak into search results; CWV regressions compound silently without a CI gate | Storefront SEO ceases to be a revenue driver, or Google replaces CWV |
| 30 | 2026 | Single envelope `DTO<T>` everywhere; lists return `DTO<Paginated<T>>` with `items + currentPage/limit/total/totalPages` nested inside `data`. Legacy `PAGINATED_DTO<T>` (flat pagination fields, separate envelope) is deprecated and being removed (§ 11 backlog) | Two envelopes (`DTO<T>` and `PAGINATED_DTO<T>`) duplicated narrowing logic at every callsite and required a separate `PAGINATED.*` builder family. Collapsing to one envelope plus a `Paginated<T>` payload type means one narrowing pattern, one helper family, and uniform error handling. Trade-off: one extra dot at the callsite (`dto.data.items` vs `dto.data`, `dto.data.currentPage` vs `dto.currentPage`) — accepted | A future envelope shape is forced by an external protocol (e.g. JSON:API), or list responses need first-class non-pagination meta the envelope can't host |
| 28 | 2026 | Anaemic domain models — DTOs are pure data; behaviour lives in Services and Utils | Most domains are CRUD. Rich-domain patterns (DDD aggregates, value objects with invariants) would inflate the type layer without payoff. Invariant-heavy domains (payments, inventory) MAY introduce value-object types *inside their own service folder*, but those types do not travel through `@repo/models` | Domains with deep invariants outgrow CRUD ergonomics |
| 29 | 2026 | Services accept Drizzle's `db` directly — no `DataSource` abstraction layer | One DB engine for the foreseeable future. Abstraction would buy theoretical portability at the cost of harder Service unit tests. Service tests use a real Postgres test schema or a fake at the Service interface level, not at the DB level | Multi-engine support becomes a real product requirement |
| 30 | 2026 | No React Hook Form — raw `useState` + `Utils.validate` for form state | Admin forms are short (5–15 fields); the helper layer plus shared `Generic*` inputs covers them. RHF is **not** banned by Law #2 (form state ≠ server state) — it may be revisited per-app when a single form exceeds ~20 fields or needs deeply nested arrays | A form-heavy product surface (onboarding wizard, multi-step flow) appears |
| 31 | 2026 | DELETE returns 200 with `DTO<null>` body — never 204 No Content | Law #4 mandates a DTO envelope on every response; 204 forbids a body and would force every client to branch on status code. Cost: one extra string per DELETE response | Never |
| 32 | 2026 | Pagination fields are **flat** on the response envelope (`currentPage`, `limit`, `total`, `totalPages`) — not nested under `meta` | Discriminated-union narrowing (`success === true` ⇒ `data: T[]`) works field-by-field; nesting `meta` would force a separate union type for the metadata object | Never |

---

## § 10a Open Decisions

Every `[DECIDE]` marker elsewhere in this document is tracked here. Each row names an owner, a target decision date, and the cost of letting it slide. **Untracked `[DECIDE]` markers are a doc bug — file a PR moving them into this table.**

| # | Topic | Section | Owner | Decide by | Cost of delay |
|---|-------|---------|-------|-----------|---------------|
| D-1 | DTO migration timeline (Phase 1/2/3 rollout) | § 14 | core team | 2026-06-01 | Two DTO shapes coexist; every new file picks one inconsistently |
| D-2 | Service-to-service composition — A (services call services) vs B (Workflow class) | § 15 | core team | 2026-06-15 | Cross-domain services accumulate ad-hoc; refactoring grows harder |
| D-3 | Tenant column name — default `tenant_id` | § 16 | platform | 2026-05-30 | Every new domain table guesses; rename later is a coordinated migration |
| D-4 | Failed-job visibility — A (dead-letter + alert) vs B (status column on record) | § 18 | platform | 2026-06-30 | Failures invisible to product; oncall noise |
| D-5 | tRPC + REST deprecation window (default 90 days) | § 19 | per-app teams | 2026-06-01 | Mobile clients pin to dead procedures |
| D-6 | Deletion semantics — soft-delete default, hard-delete exceptions | § 23 | per-app teams | 2026-05-30 | Tables disagree; recovery flows can't be written |
| D-7 | `preferred_timezone` on user record (now or later?) | § 24 | product | 2026-Q3 | Display TZ is browser-only until decided |
| D-8 | Rounding mode for money — banker's vs floor/ceil/standard | § 25 | finance + core | 2026-05-30 | Tax/discount lines diverge across services |
| D-9 | Per-app pagination strategy — offset vs cursor | § 26 | per-app teams | per feature | Lists ≥100k rows degrade silently |
| D-10 | Server Component data path per app — direct Service vs fetch-to-API | § 27 | per-app teams | 2026-06-15 | Inconsistent SSR latency story; codepath drifts |
| D-11 | CI pipeline confirmation — Turborepo cache, real-DB integration tests | § 29 | platform | 2026-05-20 | CI gaps surface as production regressions |
| D-12 | Deployment platform & promotion flow | § 30 | platform | 2026-06-01 | Each app rolls its own; rollback is manual |
| D-13 | Telemetry vendor — Sentry / OTLP / Honeycomb / Datadog | § 31, § 31a | platform | 2026-05-30 | No metrics dashboards; SLOs cannot be measured |
| D-14 | Idempotency conflict policy — wait vs 409 on duplicate in-flight | § 17a | platform | 2026-06-15 | Inconsistent payment retry behaviour across endpoints |

Update this table whenever an entry is decided (move it to § 10 with a recorded year and rationale; delete the row here).

---

## § 11 Migration Backlog

| Current pattern | Target pattern | Priority |
|----------------|---------------|----------|
| All `I`-prefixed interface files in `lib/` | Rename file + drop `I` from symbol | High |
| All PascalCase `.ts` lib files | Rename to `<feature>.<role>.ts` | High |
| Any repo file with local `function trpcErr(...)` | Delete; import from `@/lib/api/trpc` | High |
| `packages/trpc/` not yet created | Create package, define routers; mount in each API app | High |
| Shared DTOs scattered in `packages/features/**/models/` | Extract to `packages/models` + `tsconfig` paths | High |
| REST-only frontend repos | Add `@trpc/client` + `*TRPCRepo` per feature (incremental) | High |
| `@trpc/server` not in API apps | `bun add @trpc/server --filter @repo/<api-app>` (after `@repo/trpc` exists) | High |
| `@trpc/client` not in Next.js apps | `bun add @trpc/client --filter @repo/<frontend-app>` | High |
| `export enum Status` in `@features/shared/types` | `as const` + union | Medium |
| Methods missing `signal: AbortSignal` | Add `signal?: AbortSignal` param (optional — Decision #28) | Medium |
| Required `signal: AbortSignal` on existing Repo/Presenter/Service methods | Convert to `signal?: AbortSignal` (Decision #28) | High |
| Inline `new AbortController()` at callsites (page/form/test) | Replace with `usePresenterQuery` / `usePresenterMutation` / `useDebouncedPresenterCheck`, or `AbortSignal.timeout()` / `AbortSignal.abort()` | High |
| Method signatures returning `PAGINATED_DTO<T>` | Change to `DTO<Paginated<T>>` (Decision #30); update callers from `dto.data` + `dto.currentPage` to `dto.data.items` + `dto.data.currentPage` | High |
| `PAGINATED.Success(...)` / `PAGINATED.UnhandledError(...)` / `PAGINATED.HandledError(...)` callsites | Replace with `okPaginated(items, meta)` / `serverErrorPaginated(message, error?)` / `notFoundPaginated(message, error?)` helpers (Decision #30) | High |
| `import type { PAGINATED_DTO } from "@core/dto"` | Replace with `import type { Paginated } from "@core/dto"`; remove `PAGINATED_DTO` from the public surface once no callers reference it | Medium |
| Direct `console.log` calls | `logger.info(...)` | Medium |
| `index.ts` barrel files inside `lib/<feature>/` | Delete; update importers to direct paths | Medium |
| Hand-rolled `{ success: false, data: null, ... }` literals in Services | Replace with `serverError()`, `notFound()`, etc. from `@core/dto/helpers` | Medium |
| `DTO<T>` typed as `{ data: T \| null, success: boolean }` (old shape) | Update `@core/dto` to discriminated union; update all consumers | High |
| `dotenv.config({ path: "./.env" })` without `override: true` in app configs | Add `override: true` to app-level dotenv calls | High |
| Services using `success: true, data: row, message: "OK", code: 200` literals | Replace with `ok(row)` / `created(row)` helpers | Medium |
| Missing `logger.error` before failure DTO returns in Services | Add `logger.error(...)` before every `return notFound(...)` / `return serverError(...)` | High |
| Hardcoded English in page/component toast calls and labels | Wrap all strings with `t("key")` from `next-intl` — see § 13 | Medium |
| Service failure messages (`serverError("Failed to fetch...")`) exposed to the UI | Map to translation keys at the Presenter or component level | Low |

---

## § 12 Next.js App Conventions

These rules apply to every Next.js app in `apps/`. They complement—and never contradict—§§ 1–11 above.

### Folder structure

#### App root

```
apps/<your-app>/
├── next.config.ts
├── tailwind.config.ts
├── tsconfig.json
├── package.json
└── src/
```

#### src/app/ — all routes

Each route folder: `page.tsx` (permission gate) · `_view.tsx` (list UI) · `_form.tsx` (add/edit form) · `add/` · `edit/[id]/`

```
src/app/
├── layout.tsx          ← Root layout (fonts, providers)
├── loading.tsx
├── error.tsx
├── login/
├── no-permission/
├── dashboard/
├── <feature>/          ← One folder per business domain (repeat as needed)
│   ├── page.tsx
│   ├── _view.tsx
│   ├── _form.tsx
│   ├── add/
│   └── edit/[id]/
└── ...
```

#### src/components/ — shared UI

```
src/components/
├── AppRouter.tsx              ← Client-side route guard
├── auth/
├── generic/                   ← Mandatory building blocks (see Generic Components below)
├── layout/                    ← AppShell, Sidebar, Header, NotificationPanel
├── modals/
├── providers/
│   ├── ThemeProvider.tsx      ← Theme context — ALL components consume from here
│   └── ...
├── ui/                        ← shadcn/ui primitives
└── <domain>/                  ← Domain-specific shared components (one folder per domain)
```

#### src/lib/ — business logic

```
src/lib/
├── api/
│   ├── client.ts              ← api.get / api.post / api.list / api.put / api.delete
│   ├── config.ts              ← All API endpoint strings
│   ├── trpc.ts                ← tRPC vanilla client + TRPCProvider type + trpcErr
│   └── types.ts               ← ApiOpts, ApiError
├── PresenterProvider.ts       ← Static class: wires repos → presenters (see § 3)
├── RepoProvider.ts            ← Static class: creates bare repo instances (for direct repo injection in tests)
├── auth/
│   └── usePermissions.ts      ← usePermissions() hook — returns { can(permission): boolean }
├── permissions.ts
├── toast.ts                   ← showSuccessToast(msg) / showErrorToast(msg) wrappers
├── utils.ts                   ← cn() helper
└── <feature>/
    ├── presenter/
    │   ├── <feature>.presenter.ts
    │   └── <feature>.http.presenter.ts
    ├── repositories/
    │   ├── <feature>.repo.ts
    │   ├── <feature>.http.repo.ts   ← [CURRENT]
    │   ├── <feature>.trpc.repo.ts   ← [TARGET]
    │   └── <feature>.fake.repo.ts   ← tests only
    ├── hooks/
    │   └── use-<feature>-list.ts
    ├── types/
    │   └── <feature>.types.ts
    ├── utils/
    │   └── <feature>.utils.ts
    └── __tests__/
        └── <feature>.trpc.repo.test.ts
```

> **Cancellation primitives** (Decision #28) live in the shared package and are imported as `@repo/ui-next/hooks/use-presenter-query` etc. — not duplicated per-app. See § 7c for the file list and ESLint allowlist.

#### Feature folder rules

| Rule | Rationale |
|------|-----------|
| Max 3 levels of nesting under `src/lib/` | Deeper = harder to navigate |
| Each folder has one architectural role | `presenter/` contains ONLY presenter files |
| Route-private components go next to `page.tsx` as `_view.tsx` / `_form.tsx` | `_` prefix = not importable from outside |
| Shared components go in `src/components/` | Single discovery point |
| No `index.ts` barrel files in `lib/<feature>/` | Direct named imports only |

#### "Where do I put this?"

| What | Where |
|------|-------|
| Type used only by one feature | `lib/<feature>/types/<feature>.types.ts` |
| DTO shared across features or apps | `packages/models/src/<domain>/` (target — use `packages/features/**/models/` until `@repo/models` exists) |
| Zod schema for a DTO | `packages/models/src/<domain>/<feature>.schema.ts` (same interim rule) |
| UI component used in 1 route only | `app/<route>/_view.tsx` or `_form.tsx` |
| UI component used in 2+ routes | `src/components/<domain>/<ComponentName>.tsx` |
| Generic reusable UI | `src/components/generic/<ComponentName>.tsx` |
| Feature utility functions | `lib/<feature>/utils/<feature>.utils.ts` |
| Cross-feature utility | `lib/utils/<UtilName>.ts` |
| React hook for one feature | `lib/<feature>/hooks/use-<feature>-<name>.ts` |
| React hook used across features | `lib/hooks/use<Name>.ts` |
| Constants for a feature | `lib/<feature>/<feature>.constants.ts` |
| API endpoint strings | `lib/api/config.ts` |
| Permission definitions | `lib/permissions.ts` |
| Global React providers | `src/components/providers/` |
| tRPC router for a domain | `packages/trpc/src/routers/<domain>.router.ts` |
| Domain service | `packages/features/src/<domain>/<feature>.service.ts` |
| Backend DI registry | `packages/providers/src/ServiceProvider.ts` |

---

### Next.js app import aliases

`@/*` → `apps/<your-app>/src/*` is defined in each app's own `tsconfig.json` (not in `tsconfig.base.json`).

| Import path | Resolves to | Purpose |
|-------------|------------|---------|
| `@/*` | `apps/<your-app>/src/*` | Internal app imports (defined per app) |
| `@features/*` | `packages/features/src/*` | Business logic |
| `@core/dto` | `packages/core/src/dto/dto.ts` | DTO types |
| `@core/types/*` | `packages/core/src/types/*` | Core type utilities |
| `@repo/models/*` | **Target:** `packages/models/src/*` (not in `tsconfig` yet — use `@features/**/models/` today) | Shared DTOs, Zod schemas, branded primitives |
| `@repo/trpc` | **Target:** `packages/trpc/src/router.ts` (not in `tsconfig` yet) | tRPC AppRouter type |
| `@repo/telemetry` | `packages/telemetry/src/index.ts` | Logger |

**HARD RULE: Always use a path alias (`@/`). Never use relative paths (`./`, `../`).**

All imports within an app MUST use the `@/` path alias. This includes:
- `PresenterProvider.ts` — all presenter/repo imports
- Page components — all lib, component, and feature imports
- Any other TypeScript file

```ts
// ✓ correct — use @/ for everything
import { PresenterProvider }  from "@/lib/PresenterProvider";
import { LoginPresenter }     from "@/login/presenter/login.presenter";
import { GenericTable }      from "@/components/generic/GenericTable";
import type { ParsedThing }  from "@features/<domain>/models/<feature>.types";

// ✗ banned — relative paths (except ./ for same-folder only)
import { FeatureUtils } from "../../<feature>/utils/<feature>.utils";
import { Repo }          from "./repositories/my.repo";
```

**Why**: Relative paths break when files are moved or nested deeper. `@/` is stable, refactor-friendly, and grep-friendly.

The **only** exception: imports from the **same directory** may use `./` (e.g., `./types` → `./utils`, both in the same folder). Never use `../`.

### Deliberately rejected tools

| Tool | Reason |
|------|--------|
| Redux / Zustand | Presenters are the state layer |
| React Query / SWR | Adds caching — Law #2 |
| `@trpc/react-query` | Adds caching — banned |
| Class Transformer | Zod handles transformation |

> Do not introduce additional HTTP clients alongside the existing `api` client in `lib/api/client.ts`.

---

### Theme & Generic Components — MANDATORY

#### ThemeProvider

All components MUST consume colours, spacing, and typography **exclusively from `ThemeProvider`**. No hardcoded colour values anywhere.

```ts
// src/components/providers/ThemeProvider.tsx
"use client";
import { createContext, useContext, useState } from "react";

export type Theme = "light" | "dark" | "system";

interface ThemeContextValue {
  theme:    Theme;
  setTheme: (t: Theme) => void;
}

export const ThemeContext = createContext<ThemeContextValue>({
  theme: "system", setTheme: () => {},
});

export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<Theme>("system");
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      <div data-theme={theme} className="contents">{children}</div>
    </ThemeContext.Provider>
  );
}

export function useTheme() { return useContext(ThemeContext); }
```

| Banned | Replace with |
|--------|-------------|
| `className="bg-white text-black"` | `className="bg-background text-foreground"` |
| `style={{ color: "#333" }}` | CSS variable token via Tailwind |
| Importing colour from a constant file | `useTheme()` or Tailwind semantic token |

#### Every form MUST use Generic components

**No raw `<input>`, `<select>`, `<textarea>`, or `<button>` in `_form.tsx` or any route component.**

| What you need | Component to use |
|---------------|-----------------|
| Text / number / date input | `GenericInput` |
| Multi-line text | `GenericTextarea` |
| Single dropdown | `GenericSelect` |
| Dropdown with search | `GenericSearchSelect` |
| Dropdown that fetches options | `GenericRemoteSelect` |
| Checkbox | `GenericCheckbox` |
| Toggle switch | `GenericToggle` |
| Submit / action button | `GenericButton` |
| Form wrapper | `GenericForm` |

#### Every table MUST use Generic components

**No raw `<table>`, `<thead>`, `<tbody>`, `<tr>`, or `<td>` in `_view.tsx` or any route component.**

| What you need | Component to use |
|---------------|-----------------|
| Data table with pagination | `GenericTable<T>` |
| Loading skeleton | `GenericSkeleton` |
| Search + filter bar | `TableSearchBar` |
| Delete confirmation | `GenericConfirmDialog` |
| Status pill | `GenericBadge` |
| Cascade-delete preview | `DeletionEffectModal` |

#### Every modal MUST use Generic components

| What you need | Component to use |
|---------------|-----------------|
| General modal | `GenericModal` |
| Confirm / destructive action | `GenericConfirmDialog` |

#### Generic component catalogue

All live in `src/components/generic/`. All use the `Generic` prefix.

| Component | Purpose |
|-----------|---------|
| `GenericTable<T>` | Paginated sortable table |
| `GenericInput` | Input with label + error state |
| `GenericForm` | Form wrapper with submit handling |
| `GenericButton` | Button with variants (primary, ghost, destructive) |
| `GenericModal` | Base modal with header + body + footer |
| `GenericConfirmDialog` | Delete / destructive action confirmation |
| `GenericBadge` | Status badge with variants (success, warning, destructive) |
| `GenericSelect` | Single select dropdown |
| `GenericSearchSelect` | Select with search input |
| `GenericRemoteSelect` | Select that fetches options via API |
| `GenericTextarea` | Textarea with label + error state |
| `GenericCheckbox` | Checkbox with label |
| `GenericToggle` | Toggle switch |
| `GenericAlert` | Info / warning / error alert bar |
| `GenericCard` | Card container |
| `GenericSkeleton` | Loading skeleton placeholder |
| `GenericStats` | Stats/metric card |
| `GenericTabs` | Tab navigation |
| `TableSearchBar` | Search + filter bar for tables |
| `DeletionEffectModal` | Shows cascade effects before delete |
| `GenericEmptyState` | Empty list / zero results placeholder |
| `InfoTooltip` | Icon + tooltip |

Generic components MUST be: zero business logic · props-only (no internal API calls) · fully typed with `<ComponentName>Props` · theme-aware (Tailwind semantic tokens, never hardcoded colours).

---

### Utils Pattern

**Every method a page needs lives in `<feature>.utils.ts`. Pages contain zero function bodies.**

```ts
// EXAMPLE — replace Contact with your domain
// lib/contacts/utils/contact.utils.ts
import type { ColumnDef }          from "@/components/generic/GenericTable";
import type { ParsedContact, ParsedContactListing, ContactFormState, SelectOption }
                                   from "@features/contacts/models/contacts.types";

export abstract class ContactUtils {

  static formatName(c: ParsedContact | ParsedContactListing): string {
    return `${c.first_name} ${c.last_name}`.trim();
  }

  static formatDate(val: string | null | undefined): string {
    if (!val) return "—";
    return new Date(val).toLocaleDateString("en-IN", { day: "2-digit", month: "short", year: "numeric" });
  }

  static readonly COLUMNS: ColumnDef<ParsedContactListing>[] = [
    { key: "name",       header: "Name",    render: (r) => ContactUtils.formatName(r) },
    { key: "email",      header: "Email" },
    { key: "created_at", header: "Created", render: (r) => ContactUtils.formatDate(r.created_at) },
  ];

  static statusVariant(status: string): "success" | "warning" | "destructive" {
    const map: Record<string, "success" | "warning" | "destructive"> = {
      active: "success", inactive: "warning", deleted: "destructive",
    };
    return map[status] ?? "destructive";
  }

  static readonly STATUS_FILTERS = [
    { label: "All",      value: ""         },
    { label: "Active",   value: "active"   },
    { label: "Inactive", value: "inactive" },
  ] as const;

  static toSelectOptions(list: ParsedContactListing[]): SelectOption[] {
    return list.map(c => ({ value: c.id, label: ContactUtils.formatName(c) }));
  }

  static toFormDefaults(c?: ParsedContact): ContactFormState {
    return {
      first_name: c?.first_name ?? "",
      last_name:  c?.last_name  ?? "",
      email:      c?.email      ?? "",
      status:     c?.status     ?? "active",
    };
  }

  static validate(form: ContactFormState): Record<string, string> {
    const errors: Record<string, string> = {};
    if (!form.first_name.trim()) errors.first_name = "validation.required";
    if (!form.email.includes("@")) errors.email    = "validation.emailInvalid";
    return errors;  // returns translation keys — see § 13
  }
}
```

| What | Utils method |
|------|-------------|
| Column definitions | `Utils.COLUMNS` static readonly |
| Status badge variant | `Utils.statusVariant(status)` |
| Filter options | `Utils.STATUS_FILTERS` static readonly |
| Date / currency / name formatting | `Utils.format*()` |
| Select option mapping | `Utils.toSelectOptions(list)` |
| Form initial state | `Utils.toFormDefaults(item?)` |
| Form validation | `Utils.validate(form)` → `Record<string, string>` |

All types used by Utils must be declared in `packages/models/` (or `packages/features/**/models/` interim) — never inline.

---

### Page Patterns

#### Allowed vs banned in page files

| Allowed in `page.tsx` / `_view.tsx` / `_form.tsx` | Banned |
|----------------------------------------------------|--------|
| `useState` declarations | Function declarations |
| `useEffect` blocks calling PresenterProvider | Named `const` with a function body |
| JSX return block | Inline data transformations |
| `Utils.COLUMNS`, `Utils.STATUS_FILTERS` (static refs) | Column definitions with logic inline |
| Bare event handler refs: `onClick={() => handler(id)}` | Inline render helpers |
| `router.push(...)` | `if/else` chains computing display values |
| `showSuccessToast` / `showErrorToast` | Hardcoded colour values |
| Generic components only | Raw `<input>`, `<table>`, `<button>`, `<select>` |

**One test**: if you are writing a `{`, `}` pair that contains logic (not JSX), it belongs in Utils.

#### Route folder structure

```
app/<feature>/
├── page.tsx           ← permission gate only — no "use client"
├── _view.tsx          ← list/table UI       — "use client"
├── _form.tsx          ← add/edit form       — "use client"
├── add/
│   └── page.tsx
└── edit/
    └── [id]/
        └── page.tsx
```

#### `page.tsx` — permission gate only

```tsx
// EXAMPLE — replace <feature> and <FEATURE>_PERMISSIONS with your domain
// app/<feature>/page.tsx
import { ProtectedPage }       from "@/components/auth/ProtectedPage";
import { CONTACT_PERMISSIONS } from "@/lib/permissions";
import ContactsView            from "./_view";

export default function Page() {
  return (
    <ProtectedPage requiredPermissions={[CONTACT_PERMISSIONS.READ]}>
      <ContactsView />
    </ProtectedPage>
  );
}
```

#### `_view.tsx` — state + effects + JSX (GenericTable mandatory)

```tsx
// EXAMPLE — replace Contact/contacts with your domain
// app/<feature>/_view.tsx
"use client";
import { useState, useEffect }              from "react";
import { useTranslations }                  from "next-intl";
import { PresenterProvider }                from "@/lib/PresenterProvider";
import { usePresenterQuery }                from "@repo/ui-next/hooks/use-presenter-query";
import { usePresenterMutation }             from "@repo/ui-next/hooks/use-presenter-mutation";
import { GenericTable }                     from "@/components/generic/GenericTable";
import { GenericConfirmDialog }             from "@/components/generic/GenericConfirmDialog";
import { TableSearchBar }                   from "@/components/generic/TableSearchBar";
import { showSuccessToast, showErrorToast } from "@/lib/toast";
import { ContactUtils }                     from "@/lib/contacts/utils/contact.utils";
import type { ParsedContactListing }        from "@features/contacts/models/contacts.types";
import type { Paginated }                   from "@core/dto";

const COLUMNS = ContactUtils.COLUMNS;

export default function ContactsView() {
  const t = useTranslations("contacts");

  // Fetch — hook owns the AbortController. Aborts on unmount and on deps change.
  // List endpoints return DTO<Paginated<T>>, so the hook's `data` is `Paginated<T> | null`.
  const { data: page, loading, error, refetch } = usePresenterQuery<Paginated<ParsedContactListing>>(
    signal => PresenterProvider.contactPresenter.getAll({}, signal),
    [],
  );

  // Delete — hook aborts any previous in-flight delete when re-run.
  const deleteMutation = usePresenterMutation<number, null>(
    (id, signal) => PresenterProvider.contactPresenter.onDelete(id, signal),
  );

  const [deleteId,   setDeleteId]   = useState<number | null>(null);
  const [deleteOpen, setDeleteOpen] = useState(false);

  useEffect(() => { if (error) showErrorToast(error); }, [error]);

  return (
    <>
      <TableSearchBar filters={ContactUtils.STATUS_FILTERS} />
      <GenericTable
        rows={page?.items ?? []}
        columns={COLUMNS}
        loading={loading}
        pagination={page ? { currentPage: page.currentPage, totalPages: page.totalPages } : undefined}
        onDelete={(id) => { setDeleteId(id); setDeleteOpen(true); }}
      />
      <GenericConfirmDialog
        open={deleteOpen}
        onConfirm={async () => {
          if (deleteId === null) return;
          const dto = await deleteMutation.run(deleteId);
          if (!dto) return;                                       // aborted
          if (!dto.success) { showErrorToast(dto.message); return; }
          showSuccessToast(t("deleted"));                         // translation key
          setDeleteOpen(false);
          refetch();
        }}
        onCancel={() => setDeleteOpen(false)}
      />
    </>
  );
}
```

#### `_form.tsx` — state + JSX (Generic inputs mandatory)

```tsx
// EXAMPLE — replace Contact/contacts with your domain
// app/<feature>/_form.tsx
"use client";
import { useState }                          from "react";
import { useRouter }                         from "next/navigation";
import { useTranslations }                   from "next-intl";
import { PresenterProvider }                 from "@/lib/PresenterProvider";
import { usePresenterMutation }              from "@repo/ui-next/hooks/use-presenter-mutation";
import { GenericInput }                      from "@/components/generic/GenericInput";
import { GenericSelect }                     from "@/components/generic/GenericSelect";
import { GenericButton }                     from "@/components/generic/GenericButton";
import { showSuccessToast, showErrorToast }  from "@/lib/toast";
import { ContactUtils }                      from "@/lib/contacts/utils/contact.utils";
import type { ParsedContact, ContactFormState } from "@features/contacts/models/contacts.types";

export default function ContactForm({ initial }: { initial?: ParsedContact }) {
  const router = useRouter();
  const t      = useTranslations("contacts");

  // Hook owns the AbortController; aborts on unmount and aborts any previous submit on re-run.
  const submit = usePresenterMutation<ContactFormState, ParsedContact>(
    (body, signal) => initial
      ? PresenterProvider.contactPresenter.onUpdate(initial.id, body, signal)
      : PresenterProvider.contactPresenter.onSubmit(body, signal),
  );

  const [form,   setForm]   = useState<ContactFormState>(ContactUtils.toFormDefaults(initial));
  const [errors, setErrors] = useState<Record<string, string>>({});

  async function onSubmit(e: React.FormEvent) {
    e.preventDefault();
    const errs = ContactUtils.validate(form);
    if (Object.keys(errs).length) { setErrors(errs); return; }

    const dto = await submit.run(form);
    if (!dto) return;                                       // aborted (unmount or re-submit)
    if (!dto.success) { showErrorToast(dto.message); return; }
    showSuccessToast(t(initial ? "updated" : "created"));   // translation key
    router.push("/contacts");
  }

  return (
    <form onSubmit={onSubmit}>
      <GenericInput
        label="First name"
        value={form.first_name}
        error={errors.first_name}
        onChange={(v) => setForm({ ...form, first_name: v })}
      />
      <GenericInput
        label="Email"
        value={form.email}
        error={errors.email}
        onChange={(v) => setForm({ ...form, email: v })}
      />
      <GenericSelect
        label="Status"
        value={form.status}
        options={ContactUtils.STATUS_FILTERS.filter(f => f.value)}
        onChange={(v) => setForm({ ...form, status: v })}
      />
      <GenericButton type="submit" loading={submit.loading}>Save</GenericButton>
    </form>
  );
}
```

---

### § 12.1 Testing

**Test runners (split by file type):**

| What to test | Runner | Reason |
|--------------|--------|--------|
| Pure TS (Utils, Repos, Presenters, Services, schemas) | `bun test` | Fastest; matches the production runtime |
| React components (`.tsx`) | `vitest` + `@testing-library/react` + `happy-dom` | `bun:test`'s DOM integration is still fragile as of Bun 1.1; vitest is the pragmatic pick for component tests |
| End-to-end flows | `playwright` | Headless, scriptable, cross-browser |
| Accessibility | `axe-core` via `@axe-core/playwright` or `vitest-axe` | See § 28 — required for every `Generic*` component and every route-level e2e |

The blanket "no Jest, no Vitest" rule does not apply to `.tsx` files — those use vitest. Everything else uses `bun test`.

| What to test | How |
|--------------|-----|
| Repos | Inject a fake client; verify DTO shape returned |
| Presenters | Inject a `FakeRepo`; verify delegation |
| Utils | Pure functions — test input/output directly |
| Services | Inject a Drizzle test DB or a fake; verify DTO shape |

**Fakes over mocks.** Write a `ContactFakeRepo implements ContactRepo` returning hardcoded DTOs. Avoid `jest.fn()` style mocking — fakes make contract violations a compile error.

```ts
// EXAMPLE — replace Contact with your domain
// lib/contacts/repositories/contact.fake.repo.ts
import { ok, created, okPaginated } from "@core/dto/helpers";
import type { ContactRepo }         from "./contact.repo";
import type { ParsedContact, CreateContactDTO, ContactQueryDTO }
                                    from "@features/contacts/models/contacts.types";

const mockContact: ParsedContact = { id: 1, first_name: "Ada", last_name: "Lovelace", email: "ada@example.com", status: "active", created_at: "2026-01-01T00:00:00Z" };

export class ContactFakeRepo implements ContactRepo {
  // Returns DTO<Paginated<ParsedContact>> — okPaginated wraps items + meta into `data`.
  getAll  = async (_q: ContactQueryDTO, _s?: AbortSignal) =>
    okPaginated([mockContact], { currentPage: 1, limit: 20, total: 1, totalPages: 1 });
  getById = async (_id: number, _s?: AbortSignal) => ok(mockContact);
  create  = async (_b: CreateContactDTO, _s?: AbortSignal) => created(mockContact);
  update  = async (_id: number, _b: Partial<CreateContactDTO>, _s?: AbortSignal) => ok(mockContact);
  remove  = async (_id: number, _s?: AbortSignal) => ok<null>(null);
}
```

**Full test example:**

```ts
// EXAMPLE — replace Contact with your domain
// lib/contacts/__tests__/contact.http.presenter.test.ts
import { describe, it, expect }     from "bun:test";
import type { CreateContactDTO }    from "@features/contacts/models/contacts.types";
import { ContactHttpPresenter }     from "../presenter/contact.http.presenter";
import { ContactFakeRepo }          from "../repositories/contact.fake.repo";

describe("ContactHttpPresenter", () => {
  const repo      = new ContactFakeRepo();
  const presenter = new ContactHttpPresenter(repo);

  it("getAll delegates to repo and returns paginated DTO", async () => {
    const dto = await presenter.getAll({});            // signal omitted — not needed in tests
    expect(dto.success).toBe(true);
    // dto.data is Paginated<ParsedContact> on success — items live under data.items
    if (dto.success) expect(dto.data.items.length).toBeGreaterThanOrEqual(0);
  });

  it("onSubmit delegates to repo.create", async () => {
    const body: CreateContactDTO = { first_name: "Ada", last_name: "", email: "ada@example.com", status: "active" };
    const dto = await presenter.onSubmit(body);
    expect(dto.success).toBe(true);
  });

  it("respects an already-aborted signal", async () => {
    // Use the static factory — never `new AbortController().signal` inline (Decision #28)
    const dto = await presenter.getAll({}, AbortSignal.abort());
    // Fake repos ignore the signal; real TRPC repos return a FailedDTO via trpcErr.
    expect(dto).toBeDefined();
  });
});
```

**Coverage floor:** 80% line coverage for all new Presenter and Utils files.

**`@ts-expect-error` policy:** allowed in test files only; must be followed by a comment explaining the deliberate type violation.

---

### § 12.2 Error, Loading, and Empty States

Every route MUST handle all three states. No silent blank pages.

| State | Component | Location |
|-------|-----------|----------|
| Error boundary | `error.tsx` | Per route segment (co-located with `page.tsx`) |
| Loading skeleton | `GenericSkeleton` or `loading.tsx` | Per route segment |
| Empty list | `GenericEmptyState` | Inside `_view.tsx` when `rows.length === 0` |

```tsx
// _view.tsx — handle all three states
if (loading) return <GenericSkeleton rows={5} />;
if (error)   return <GenericAlert variant="destructive" message={error} />;
if (!rows.length) return <GenericEmptyState message={t("feature.empty")} />;
return <GenericTable rows={rows} columns={COLUMNS} ... />;
```

`error.tsx` receives the thrown error boundary error; it MUST render a user-friendly message and a "Try again" button. Never expose raw error messages or stack traces to the UI.

---

### § 12.3 Async Validation

For fields that require server-side checking (e.g. email uniqueness), use `useDebouncedPresenterCheck` (§ 7c). The hook owns debounce timing, abort on re-type, and the `validating` state — pages contain no manual `setTimeout` / `AbortController` wiring.

Rules:
- **Debounce** on-blur async check by **300ms** (default — pass a second arg to override).
- **Abort on re-type**: hook aborts the previous in-flight call automatically.
- **Re-validate on submit**: call `runImmediate(args)` from the hook to bypass debounce; never skip async validation on the final submit.
- **Show "checking..." state**: bind the input's "loading" hint to the hook's `validating` flag.
- Async validators return translation keys (e.g. `"validation.emailTaken"`) — not raw English strings (see § 13).

```ts
// EXAMPLE — feature Utils only contains pure mapping; no debounce/abort logic
// lib/<feature>/utils/<feature>.utils.ts
static mapEmailCheck(dto: DTO<{ available: boolean }>): Record<string, string> {
  if (!dto.success)        return { _form: dto.message };
  if (!dto.data.available) return { email: "validation.emailTaken" };
  return {};
}
```

**Debounced check + submit-time bypass in `_form.tsx`:**

```tsx
import { useDebouncedPresenterCheck } from "@repo/ui-next/hooks/use-debounced-presenter-check";

const emailCheck = useDebouncedPresenterCheck(
  (email: string, signal) => PresenterProvider.contactPresenter.checkEmailAvailable(email, signal),
  300,
);

// On blur — debounced, abortable, race-safe
async function handleEmailBlur() {
  const dto = await emailCheck.check(form.email);
  if (!dto) return;                                            // aborted by next keystroke
  setErrors(prev => ({ ...prev, ...ContactUtils.mapEmailCheck(dto) }));
}

// On submit — bypass debounce, never skip async validation
async function onSubmit(e: React.FormEvent) {
  e.preventDefault();
  const dto = await emailCheck.runImmediate(form.email);
  const asyncErrs = ContactUtils.mapEmailCheck(dto);
  if (Object.keys(asyncErrs).length) { setErrors(asyncErrs); return; }
  // …proceed with submit mutation
}
```

---

### § 12.4 Why `useEffect` Everywhere?

Banning React Query, SWR, and `@trpc/react-query` (Decision #11, Law #2 as clarified in § 2) means every `_view.tsx` runs its own `useEffect` + `AbortController` lifecycle. We accept that cost — and reduce it to **zero callsite boilerplate** with the three lifecycle hooks defined in § 7c:

| Need | Hook | Notes |
|------|------|-------|
| List / detail fetch | `usePresenterQuery(fn, deps, opts?)` | Returns `{ data, error, loading, refetch }`; unwraps `DTO<T>` (for lists `T` is `Paginated<U>` — read items via `data?.items`); aborts on unmount and on deps change; checks `signal.aborted` before `setState` (race-safe); supports `enabled` and `timeoutMs` options |
| Form submit / destructive action | `usePresenterMutation(fn)` | Returns `{ run, cancel, loading }`; aborts previous in-flight call on re-run; `run()` returns `null` if aborted, else the `DTO<T>` |
| Async validation | `useDebouncedPresenterCheck(fn, ms)` | Returns `{ check, runImmediate, validating }`; debounce + abort-on-retype; `runImmediate` bypasses debounce for submit-time |

Rules:
- The hooks **do NOT cache** between mounts — unmount throws the data away, next mount refetches. Re-mount-on-navigate is the desired behaviour, not a bug (Law #2).
- For *infrequently changing* data (permission lists, lookup tables), prefer fetching once in a Server Component (§ 12.5) and passing it as a prop.
- Mutations use `usePresenterMutation` — never imperative `.then` chains with manually constructed `AbortController`s (Decision #28).
- Callsites never write `new AbortController()` — ESLint-enforced.

### § 12.5 Server Component Preference

For page-level data, the preferred path is **Server Component → Service → DB** (§ 27), not client `useEffect`. Reach for client fetching only when:

- The data depends on browser-only state (filter chips not in URL params).
- The data is owned by another origin and CORS forbids server-to-server fetching.
- The view needs to refetch on a user action (filter change, sort), and a full route reload is too heavy.

### § 12.6 Long Lists & Virtualization

`GenericTable<T>` paginates first. When pagination is insufficient (spreadsheet edits, infinite scroll, ≥1000 rendered rows), use **`@tanstack/react-virtual`** as the rendering layer beneath the table. Wrap behind a `GenericVirtualTable<T>` so consumers don't reach for the library directly. Do not introduce a second table primitive without a § 10 decision.

### § 12.7 ThemeProvider — Re-render Containment

Because every `Generic*` component subscribes to `ThemeProvider`, a naïve `useState`-backed context re-renders the entire tree on `setTheme`. Mitigations, in preference order:

1. **Push theme to `data-theme` + CSS variables.** No React re-render — the browser repaints from CSS. Preferred when theme changes only colour/spacing tokens.
2. **Split the context** into `ThemeContext` (read) and `ThemeSetterContext` (write), so non-setter consumers don't re-render on `setTheme`.
3. **Memoize the context value** (`useMemo(() => ({ theme, setTheme }), [theme])`) so referential equality holds across renders that don't change the theme.

For a system-toggle that fires once per page lifetime, the default `useState` is fine.

---

### REST API Layer

Used for features not yet migrated to tRPC.

```ts
// lib/api/client.ts
export const api = {
  get:    <T>(url: string, opts?: FetchOptions) => Promise<DTO<T>>,
  list:   <T>(url: string, opts?: FetchOptions) => Promise<DTO<Paginated<T>>>,
  post:   <T>(url: string, body: unknown, opts?: FetchOptions) => Promise<DTO<T>>,
  put:    <T>(url: string, body: unknown, opts?: FetchOptions) => Promise<DTO<T>>,
  patch:  <T>(url: string, body: unknown, opts?: FetchOptions) => Promise<DTO<T>>,
  delete: <T>(url: string, opts?: FetchOptions) => Promise<DTO<T>>,
};
```

`FetchOptions extends RequestInit` with two extra fields: `token?: string` (explicit Bearer override) and `skipAuth?: boolean`.

- Uses `fetch` internally for all regular requests — `axios` is only used in `fetchDataUsingAxios` for multipart file uploads
- Auth token retrieved from **Firebase `getIdToken()`**, not `localStorage`
- No `params` key — build query strings with `URLSearchParams` before passing the URL
- On 401: retries once with a refreshed Firebase token, then redirects to login
- On error: returns `DTO` with `success: false`, never throws

---

### Permissions

```ts
import { usePermissions } from "@/lib/auth/usePermissions";

const { can } = usePermissions();
if (!can("<resource>:<action>")) return <Forbidden />;  // e.g. "contacts:write"
```

Permission strings follow `<resource>:<action>`. Defined in `packages/features/src/role-permission/`.

---

### Styling

- Tailwind CSS for all styling
- `cn()` from `@/lib/utils` for conditional classes
- Tailwind semantic tokens (`bg-background`, `text-foreground`, `border-border`) — never hardcode colours
- No inline `style` props except purely dynamic values (e.g., `width: somePercentage`)
- shadcn/ui components from `src/components/ui/`
- Custom design tokens in `tailwind.config.ts`
- No CSS modules, no styled-components

---

### Pre-Push Hook (Husky)

> **Status**: Not yet installed.
> ```sh
> bun add -D husky lint-staged && bunx husky init
> ```

**Target `.husky/pre-push`:**

```sh
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"
CHANGED=$(git diff --name-only --diff-filter=ACMR origin/main...HEAD -- '*.ts' '*.tsx')
if [ -n "$CHANGED" ]; then
  echo "$CHANGED" | xargs npx eslint --max-warnings=0
fi
npx tsc --noEmit
```

**Manual pre-push (use now):**

```sh
bun run tsc --noEmit && bun run eslint src --max-warnings=0
```

---

### ESLint config

```ts
import tseslint   from "typescript-eslint";
import boundaries from "eslint-plugin-boundaries";

export default tseslint.config(
  {
    files: ["**/*.ts", "**/*.tsx"],
    rules: {
      "@typescript-eslint/no-explicit-any": "error",
      "@typescript-eslint/consistent-type-imports": "error",
      "@typescript-eslint/naming-convention": [
        "error",
        { selector: "interface", format: ["PascalCase"], custom: { regex: "^(?!I[A-Z])", match: true } },
        { selector: "typeAlias", format: ["PascalCase"], custom: { regex: "^(?!T[A-Z])", match: true } },
      ],
      "no-restricted-syntax": [
        "error",
        { selector: "TSEnumDeclaration", message: "Use 'as const' + union type instead of enum." },
        {
          selector: "NewExpression[callee.name='AbortController']",
          message: "Construct AbortController only inside the four canonical files (§ 7c, Decision #28). Use usePresenterQuery / usePresenterMutation / useDebouncedPresenterCheck, or AbortSignal.timeout()/abort()/any() instead.",
        },
      ],
      "no-console": "error",
      "no-restricted-imports": [
        "error",
        { patterns: [{ regex: "^\\.\\./\\.\\./", message: "Use a path alias instead of ../../" }] },
      ],
    },
  },
  {
    // Exempt the four canonical cancellation files from the AbortController ban (§ 7c).
    // They live in @repo/ui-next so every Next.js app shares one implementation.
    files: [
      "**/packages/ui-next/src/hooks/cancellable.ts",
      "**/packages/ui-next/src/hooks/use-presenter-query.ts",
      "**/packages/ui-next/src/hooks/use-presenter-mutation.ts",
      "**/packages/ui-next/src/hooks/use-debounced-presenter-check.ts",
    ],
    rules: {
      "no-restricted-syntax": [
        "error",
        { selector: "TSEnumDeclaration", message: "Use 'as const' + union type instead of enum." },
      ],
    },
  },
  {
    files: ["src/app/**", "src/components/**"],
    plugins: { boundaries },
    rules: {
      "boundaries/no-unknown-files": "error",
      "no-restricted-imports": ["error", { patterns: ["**/repositories/*"] }],
    },
  },
);
```

| Rule | Status | Reason |
|------|--------|--------|
| `react-hooks/exhaustive-deps` | `warn` | False positives on stable signal/ref deps |
| `@typescript-eslint/explicit-function-return-type` | off | Inference sufficient for components |
| `@typescript-eslint/no-non-null-assertion` | `error` | Use optional chaining instead |

---

### Effects, Async & Abort

Components do not write `useEffect + AbortController` by hand. Use the lifecycle hooks from § 7c.

```tsx
// EXAMPLE — replace featurePresenter / ParsedFeature with your domain
import { usePresenterQuery } from "@repo/ui-next/hooks/use-presenter-query";

const { data, error, loading } = usePresenterQuery<ParsedFeature[]>(
  signal => PresenterProvider.featurePresenter.getAll({}, signal),
  [],
);
```

- The hook owns the `AbortController` — never construct one at the callsite (Decision #28).
- The hook unwraps the `DTO<T>` envelope (for paginated calls `T` is `Paginated<U>` — read items via `data?.items`), surfacing `data` (non-null on success) and `error` (the `dto.message` on failure).
- The hook guards `setState` with `signal.aborted` — late responses after unmount or deps-change never overwrite fresh state.
- For one-shot mutations use `usePresenterMutation` (§ 7c). For debounced async checks use `useDebouncedPresenterCheck` (§ 12.3).
- The only constructs allowed in a `useEffect` for cancellation: `AbortSignal.timeout(ms)`, `AbortSignal.abort()`, `AbortSignal.any([...])`. Nothing else.

---

### Server vs Client Components

| Default | Use `"use client"` when |
|---------|------------------------|
| Server Component | `useState`, `useEffect`, or event handlers needed |
| Server Component | Browser APIs needed |
| Server Component | React Context needed |

Server Component rules: may NOT import Presenters · may `fetch()` directly · prefer `async/await`.

---

## § 13 Internationalization

**Library:** `next-intl` — **not yet installed**. Add it with:
```sh
bun add next-intl --filter @repo/<your-app>
```

### Rules

| Rule | Why |
|------|-----|
| Utils methods return **translation keys** (e.g. `"validation.required"`) — never raw English strings | Strings belong in locale files, not TypeScript code |
| Hardcoded English strings in components are banned | Every user-visible string must go through `t("key")` |
| Server-side error messages in Services return keys too (e.g. `"error.contactNotFound"`) — the frontend maps them | Keeps the API locale-agnostic |
| Locale files live in `apps/<your-app>/messages/<locale>.json` | Single location; easy to hand off to translators |

### Pattern

```ts
// EXAMPLE — replace <feature> with your domain
// lib/<feature>/utils/<feature>.utils.ts
static validate(form: FeatureFormState): Record<string, string> {
  const errors: Record<string, string> = {};
  if (!form.name.trim()) errors.name = "validation.required";
  return errors;  // return translation keys, never raw English
}
```

```tsx
// EXAMPLE
// app/<feature>/_form.tsx
const t = useTranslations("<feature>");
// errors contain translation keys — t() resolves them to display strings
<GenericInput error={errors.name ? t(errors.name) : undefined} />
```

### Banned

| Banned | Replace with |
|--------|-------------|
| `"First name is required"` directly in Utils | `"validation.required"` key |
| Hardcoded English in `<GenericAlert message="...">` | `t("someKey")` |
| Server error message strings returned from Services to the **UI** | Translation keys; map to display strings in the Presenter or component — see § 11 backlog |

---

## § 13a SEO & Indexability

SEO is a **storefront-only** concern. Admin and internal surfaces (CRM, ERP, theme-studio) MUST NOT be indexable. This section sets the per-surface rules and the canonical Next.js patterns.

### Scope — who indexes what

| Surface | Indexable? | Enforcement |
|---------|-----------|-------------|
| Public storefront (`apps/<storefront>`) | **Yes** — every public page | Metadata API + JSON-LD + `sitemap.ts` + canonical URLs |
| Admin web apps (`crm-web`, `erp-web`, `theme-studio`, etc.) | **No** | `X-Robots-Tag: noindex, nofollow` header set in routing middleware on every response |
| API apps (`*-api`) | **No** | JSON endpoints — no relevance |
| Login / auth / no-permission pages on the storefront | **No** | Per-route `metadata.robots = { index: false }` |
| Storefront preview / staging deployments | **No** | `X-Robots-Tag: noindex` keyed off `process.env.VERCEL_ENV !== "production"` |

### Metadata API — the only way to set page metadata

Use Next.js's built-in metadata API. **No `<Head>` tags, no `react-helmet`, no manual `<meta>` injection.**

```ts
// EXAMPLE — apps/<storefront>/src/app/products/[slug]/page.tsx
import type { Metadata } from "next";
import { ServiceProvider } from "@providers/ServiceProvider";

// Next.js 15+: `params` is a Promise — await it before reading.
export async function generateMetadata(
  { params }: { params: Promise<{ slug: string }> },
): Promise<Metadata> {
  const { slug } = await params;
  const dto = await ServiceProvider.productService.getBySlug(slug);
  if (!dto.success) return { title: "Not found", robots: { index: false } };

  const p = dto.data;
  return {
    title:       p.seo_title       ?? p.name,
    description: p.seo_description ?? p.short_description,
    alternates:  { canonical: `/products/${p.slug}` },
    openGraph: {
      title:       p.name,
      description: p.short_description,
      images:      [{ url: p.primary_image_url, width: 1200, height: 630, alt: p.name }],
      type:        "website",      // product pages set this to "product" — see Extended Open Graph below
    },
    twitter: { card: "summary_large_image", title: p.name, description: p.short_description },
    robots:  { index: p.status === "active", follow: true },
  };
}
```

Rules:
- **Storefront page metadata is derived from server data** (`Service` direct, per § 27). Never hardcode product titles or descriptions in the page file.
- **Title length:** 50–60 chars. Truncate at the Service layer with a `seo_title` column, not in the component.
- **Description length:** 140–160 chars. Same column rule.
- **Canonical URLs are mandatory** on every indexable page — even when the URL has no query params. Set via `alternates.canonical` as an **absolute path** (Next.js resolves against `metadataBase`).
- **`metadataBase`** is set once in `app/layout.tsx` to the production origin (read from env). Preview environments override to their own URL.

### Root layout metadata

```ts
// apps/<storefront>/src/app/layout.tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  metadataBase: new URL(process.env.NEXT_PUBLIC_SITE_URL ?? "https://example.com"),
  title:       { default: "Example Store", template: "%s | Example Store" },
  description: "Default store description (overridden per page).",
  applicationName: "Example Store",
  formatDetection: { telephone: false, address: false, email: false },
  openGraph:   { siteName: "Example Store", type: "website", locale: "en_IN" },
  twitter:     { card: "summary_large_image", site: "@examplestore" },
};
```

### Structured data (JSON-LD)

Every indexable page emits structured data appropriate to its type. Use **JSON-LD** (`application/ld+json`), never microdata.

**One helper component, used everywhere:**

```tsx
// EXAMPLE — apps/<storefront>/src/components/seo/JsonLd.tsx
export function JsonLd({ data }: { data: object }) {
  // Escapes:
  //   <         → <  (prevents </script> injection from any string field)
  //   U+2028    →   (LINE SEPARATOR — breaks JSON parsers when unescaped)
  //   U+2029    →   (PARAGRAPH SEPARATOR — same)
  // Last two matter when content comes from rich-text editors / CMS imports.
  const safe = JSON.stringify(data)
    .replace(/</g, "\\u003c")
    .replace(//g, "\\u2028")
    .replace(//g, "\\u2029");
  return (
    <script type="application/ld+json" dangerouslySetInnerHTML={{ __html: safe }} />
  );
}
```

**Required structured-data types by page:**

| Page | schema.org `@type` | Where it lives |
|------|-------------------|----------------|
| Root layout | `Organization` (logo, name, sameAs) | `app/layout.tsx` |
| Product page | `Product` (with `offers`, `aggregateRating` if available) | `app/products/[slug]/page.tsx` |
| Listing / category page | `ItemList` referencing the products on this page | `app/category/[slug]/page.tsx` |
| Article / blog post | `Article` | `app/blog/[slug]/page.tsx` |
| Any page with breadcrumbs | `BreadcrumbList` | rendered alongside the breadcrumb UI |
| FAQ section | `FAQPage` | rendered alongside the FAQ UI |
| Site search box | `WebSite` with `potentialAction: SearchAction` | root layout |

**Required Next.js metadata files (auto-discovered):**

| File | Purpose |
|------|---------|
| `app/manifest.ts` | PWA manifest — `name`, `short_name`, `start_url`, `display: "standalone"`, `theme_color`, `icons`. Required for Add-to-Home-Screen and influences mobile search appearance |
| `app/icon.tsx` (or `app/icon.png` / `.ico`) | Favicon — auto-rendered into `<link rel="icon">`. Shown in browser tabs and Google SERP results |
| `app/apple-icon.tsx` (or `.png`) | iOS home-screen icon (180×180) — Apple ignores the standard favicon |
| `app/opengraph-image.png` | Brand-level static OG fallback — served when a route doesn't provide its own `opengraph-image.tsx` |
| `app/twitter-image.png` | Optional Twitter-specific image; usually omit and reuse the OG image |
| `app/robots.ts` | See "robots.ts and sitemap.ts" below |
| `app/sitemap.ts` | See "robots.ts and sitemap.ts" below |

**Product example:**

```tsx
<JsonLd data={{
  "@context": "https://schema.org",
  "@type":    "Product",
  name:        p.name,
  image:       [p.primary_image_url, ...p.gallery_urls],
  description: p.short_description,
  sku:         p.sku,
  brand:       { "@type": "Brand", name: p.brand_name },
  offers: {
    "@type":         "Offer",
    url:             `${process.env.NEXT_PUBLIC_SITE_URL}/products/${p.slug}`,
    priceCurrency:   p.currency,
    price:           (p.price_cents / 100).toFixed(2),
    availability:    p.in_stock ? "https://schema.org/InStock" : "https://schema.org/OutOfStock",
    itemCondition:   "https://schema.org/NewCondition",
  },
}} />
```

Rules:
- **Build JSON-LD from the same `Parsed*` DTO** the page renders — drift between visible content and structured data is a Google penalty.
- **Money** in JSON-LD is decimal-with-currency-code (e.g. `"1499.00"` + `"INR"`). Convert from § 25 `Cents` at the boundary; do **not** store decimals.
- **Never duplicate** structured data — one block per `@type` per page. Combine into an array if multiple types are needed.

### `robots.ts` and `sitemap.ts` — Next.js metadata files

```ts
// apps/<storefront>/src/app/robots.ts
import type { MetadataRoute } from "next";

export default function robots(): MetadataRoute.Robots {
  const isProd = process.env.VERCEL_ENV === "production";
  return {
    rules: isProd
      ? [{ userAgent: "*", allow: "/", disallow: ["/cart", "/checkout", "/account", "/api/"] }]
      : [{ userAgent: "*", disallow: "/" }],            // block non-prod entirely
    sitemap: `${process.env.NEXT_PUBLIC_SITE_URL}/sitemap.xml`,
  };
}
```

```ts
// apps/<storefront>/src/app/sitemap.ts — dynamic, server-rendered
import type { MetadataRoute } from "next";
import { ServiceProvider } from "@providers/ServiceProvider";

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const dto = await ServiceProvider.productService.listIndexable();
  const base = process.env.NEXT_PUBLIC_SITE_URL ?? "https://example.com";
  if (!dto.success) return [{ url: base, lastModified: new Date(), priority: 1 }];
  return [
    { url: base,                  lastModified: new Date(), priority: 1.0, changeFrequency: "daily" },
    ...dto.data.map(p => ({
      url:             `${base}/products/${p.slug}`,
      lastModified:    new Date(p.updated_at),
      priority:        0.8,
      changeFrequency: "weekly" as const,
    })),
  ];
}
```

Rules:
- **Sitemaps are generated, not hand-written.** They MUST reflect the DB at request time (or be rebuilt nightly via § 18 job for very large catalogs).
- **Cap at 50,000 URLs per sitemap.** Beyond that, generate a sitemap index (`sitemap-products.xml`, `sitemap-categories.xml`).
- **Never include** non-canonical URLs, `noindex` pages, or admin paths.
- **`lastModified`** must come from `updated_at` on the actual record — not `new Date()` for every entry (Google ignores sitemaps that update every URL on every fetch).

### Hreflang — multi-locale SEO (ties into § 13)

When a storefront ships in multiple locales, every page MUST emit `hreflang` alternates:

```ts
// EXAMPLE — generateMetadata
return {
  alternates: {
    canonical: `/products/${p.slug}`,
    languages: {
      "en-IN":   `/en/products/${p.slug}`,
      "hi-IN":   `/hi/products/${p.slug}`,
      "x-default": `/products/${p.slug}`,           // for users whose locale doesn't match any
    },
  },
};
```

Rule: every locale page links to **every other locale's equivalent page**, plus `x-default`. If a translation doesn't exist, omit that locale from the alternates — never link to a fallback that auto-redirects.

### Admin noindex (routing middleware)

```ts
// EXAMPLE — apps/<admin>/middleware.ts (or routing-middleware-equivalent)
import { NextResponse } from "next/server";

export function middleware() {
  const res = NextResponse.next();
  res.headers.set("X-Robots-Tag", "noindex, nofollow, noarchive, nosnippet");
  return res;
}

export const config = { matcher: "/:path*" };
```

Belt-and-braces: also set `metadata.robots = { index: false, follow: false }` in the admin app's root `layout.tsx`. The middleware header is the load-bearing rule because it covers every response, including 404 / 500.

### Performance budgets (Core Web Vitals)

Storefront pages have **hard SLOs** (Decision #29):

| Metric | Target (P75 mobile, 4G) | How to measure |
|--------|------------------------|----------------|
| LCP (Largest Contentful Paint) | ≤ 2.5s | CrUX / Lighthouse / Vercel Analytics |
| INP (Interaction to Next Paint) | ≤ 200ms | CrUX / Vercel Analytics |
| CLS (Cumulative Layout Shift) | ≤ 0.10 | CrUX / Lighthouse |
| TTFB (Time to First Byte) | ≤ 800ms | server timing header |

Storefront PRs that regress P75 LCP by > 200ms or CLS by > 0.05 are blocked by CI (Lighthouse CI gate). Admin apps are exempt.

### Image rules (LCP + CLS critical)

- **All `<img>` use `next/image`.** Raw `<img>` banned in storefront route components (ESLint: `@next/next/no-img-element`).
- **Above-the-fold product hero:** `priority`, `fetchPriority="high"`, explicit `width` + `height`.
- **Width/height must be set** on every image to reserve layout space (CLS).
- **Format:** AVIF first, WebP fallback, JPEG last. `next/image` handles this; do not bypass.
- **Don't lazy-load above-the-fold images** — defeats LCP.
- **Don't use background-image** for primary product imagery — search engines can't index it.

### Fonts

- Use `next/font` for self-hosting (`next/font/google` or `next/font/local`). No `<link rel="preconnect">` to fonts.googleapis.com.
- Set `display: "swap"` on every font.
- Only preload the font weight used above the fold.

### URL structure rules

| Rule | Reason |
|------|--------|
| Slugs are kebab-case, lowercase, ASCII | Stable, indexable, copy-pasteable |
| Product slugs include the product name; never the numeric ID | Long-tail keyword coverage |
| **No trailing slashes** on canonical URLs (`/products/x` not `/products/x/`) | Pick one; mixed forms split link equity |
| **No query params for primary content** (`/products/red-shoes` not `/products?slug=red-shoes`) | Search engines treat `?` URLs as parameter variants |
| Filter/sort UI uses query params (`/category/shoes?sort=price-asc`) | Canonical points to the unfiltered URL |
| Pagination uses `?page=2` | Each paginated page's canonical points to **itself**, not to page 1 (rel=prev/next was deprecated in 2019) |
| Renamed slugs MUST 301-redirect from the old slug for at least 12 months | Preserve link equity; track in a `slug_redirects` table |

### 404 / 410 / soft-404

- **404 for "this resource never existed":** `notFound()` from `next/navigation`.
- **410 for "this resource permanently deleted":** custom `notFound()` variant that sets `status: 410` — prevents Google from re-crawling.
- **Soft-404 is banned**: returning 200 with "no results found" body is detected by Google and demotes the site. If the route returns no content, return 404 or 410.

### Pagination SEO

```ts
// EXAMPLE — category page with pagination
// Next.js 15+: `searchParams` is a Promise — await it before reading.
export async function generateMetadata(
  { searchParams }: { searchParams: Promise<{ page?: string }> },
): Promise<Metadata> {
  const { page: pageParam } = await searchParams;
  const page = Number(pageParam ?? 1);
  return {
    title:      page > 1 ? `Shoes — Page ${page}` : "Shoes",
    alternates: { canonical: page > 1 ? `/category/shoes?page=${page}` : `/category/shoes` },
    robots:     { index: page <= 5, follow: true },         // deep pages: noindex,follow
  };
}
```

Rules:
- Each paginated page is canonical to **itself** (Google deprecated `rel=prev/next` in 2019).
- Deep pages (`page > 5` is a reasonable default) are `noindex, follow` to preserve crawl budget while still letting bots walk to the last product.

### Title and description rules

| Field | Min | Max | Rules |
|-------|-----|-----|-------|
| `<title>` | 30 chars | 60 chars (≈ 580 px) | Primary keyword in first 50 chars; brand name suffix via `template`; unique per page; no `\|` chains > 2 segments; no ALL-CAPS; no clickbait |
| `meta description` | 70 chars | 160 chars | Active voice; includes a soft CTA; unique per page; never auto-generated from the first paragraph; do **not** repeat the H1 verbatim |
| `<h1>` | 1 | 1 | Exactly one `<h1>` per page; visually matches the page topic and the title tag's primary keyword |

Storefront PRs that ship a page with a duplicate `<title>` or empty `<meta description>` are blocked by CI (Lighthouse SEO gate + custom check).

### HTML semantics & heading hierarchy

| Rule | Why |
|------|-----|
| Use semantic elements: `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>`, `<footer>` | Search engines weight content inside `<main>` and `<article>` higher than generic `<div>` soup |
| **Exactly one `<h1>` per page** | Multiple H1s dilute the page topic signal |
| Heading levels descend without gaps: `<h1>` → `<h2>` → `<h3>` — never skip from `<h1>` straight to `<h3>` | Crawler builds an outline from heading levels; gaps break the outline |
| Set `<html lang="...">` on every page — value reflects the current locale | Determines which language model Google applies and powers `hreflang` |
| Set `<meta charset="utf-8">` and `<meta name="viewport" content="width=device-width,initial-scale=1">` (Next.js does both by default) | Charset prevents mojibake; viewport is required for mobile-friendliness |
| Wrap clickable items in `<a>` with `href` — never `<div onClick>` | Bots only follow real anchors; div-clicks are invisible to indexing |
| Use `<button>` for in-page actions, `<a>` for navigation | Same reason: bots follow `<a>` |

### Alt text rules

| Image type | Alt text rule |
|------------|--------------|
| Decorative (icons, dividers) | `alt=""` — empty string, not omitted |
| Functional (icon-only button) | `alt` describes the **action** (`"Add to cart"`), not the icon |
| Content (product hero, article images) | `alt` describes the **subject**, ≤ 125 chars, no keyword stuffing |
| Logo | `alt="<Brand>"` (not `"<Brand> logo"` — screen readers already announce "image"). If the logo links to home, that's the only place it needs alt text |

Banned: `alt="image"`, `alt="photo"`, `alt="product image"`, `alt` containing the file name. ESLint rule `jsx-a11y/img-redundant-alt`.

### Internal & external linking

| Rule | Reason |
|------|--------|
| **Internal:** descriptive anchor text — "see the size guide", not "click here" | Anchor text is one of Google's strongest relevance signals |
| **Internal:** every important page reachable within 3 clicks from the homepage | Crawl depth correlates with index priority |
| **Internal:** breadcrumb component on every category and product page (also emits `BreadcrumbList` JSON-LD) | Reinforces site structure |
| **Internal:** no `rel="nofollow"` on internal links | You don't gain anything; you lose link equity flow |
| **External user-generated** (reviews, comments): `rel="ugc"` | Google treats `ugc` as a hint (introduced 2019); use it to disclose user-authored links so they aren't counted as your editorial endorsement |
| **External sponsored / affiliate**: `rel="sponsored"` | Hint to Google plus FTC disclosure obligation; pair with visible "Sponsored" / "Affiliate" copy in-page |
| **External `target="_blank"`**: `rel="noopener noreferrer"` | Security + prevents reverse `window.opener` exploits |
| Avoid `JavaScript:` URLs, fragment-only links for routing, and links that only resolve after a client-side event | Crawlers don't execute arbitrary JS handlers |
| **Max ~100 unique outbound links per page** (informal Google guidance — still useful for crawl budget) | Diminishing relevance signal beyond that |

### Redirects

| Status | When |
|--------|------|
| **301 Moved Permanently** | Renamed slug, consolidated page, HTTPS upgrade — preserves ≈ 100% of link equity |
| **308 Permanent Redirect** | Same as 301 but preserves method (POST stays POST). Use for API endpoints, not page URLs |
| **302 Found** | Temporary — A/B tests, region rollouts, maintenance windows |
| **307 Temporary Redirect** | Same as 302 but method-preserving |

Rules:
- **No redirect chains.** A 301 → 301 → 200 is two redirects; flatten to one. CI gate: crawl staging and fail PR if any URL needs > 1 hop.
- **HTTPS upgrade** is a **single** 301 from `http://` to `https://`. Configured at the platform (Vercel) edge, never in app code.
- **`www` vs apex** is a single 301 in one direction; pick one canonical host **per storefront** and never switch. Default: apex (`example.com`), redirecting `www.example.com` → apex with a single 301 at the edge. The choice MUST be recorded in the per-app README; switching later forfeits link equity.
- **Slug rename** writes a row to `slug_redirects (old_slug, new_slug, expires_at)` — at least 12 months retention, served as 301 by middleware.
- **404 → 301 backfill** is forbidden mid-session: if a user lands on a 404 that you fix later, don't retroactively add a redirect — Google has already crawled the 404 once; the second crawl will pick up the live page on its own.

### HTTPS, HSTS, and mixed content

| Rule | Setting |
|------|---------|
| HTTPS only — HTTP redirects to HTTPS at the edge | Vercel default |
| HSTS header on production: `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload` | Set in routing middleware once site is fully HTTPS |
| No mixed content: every `<img>` / `<script>` / `<link>` / `fetch()` URL is HTTPS or protocol-relative | CSP enforces at runtime (run report-only in staging to surface offenders before promoting to enforce); ESLint can't reliably catch dynamic URLs |
| Submit to the HSTS preload list once `max-age >= 31536000` and `includeSubDomains; preload` are set | Permanent — only do this when sure |

### Server-rendering rule for indexable pages

Indexable storefront pages MUST be **server-rendered** — Server Components (default in App Router) or `generateStaticParams` for static generation. Client-Component-only pages with empty initial HTML are deprioritized by Google ("rendered later" queue) and may not appear in search for hours.

| Allowed | Banned for indexable pages |
|---------|---------------------------|
| Server Components fetching data via `ServiceProvider` (§ 27) | Whole-page Client Components that fetch in `useEffect` |
| `generateStaticParams` for known slugs | `"use client"` at the route root |
| Streaming Server Components with `<Suspense>` | Returning empty `<main>` and filling it on the client |
| Client islands for interactivity (cart button, reviews widget) **inside** a server-rendered page | Client-only pagination that hides products from bots |

CI check: Lighthouse + a custom curl-and-grep script verifies the **server response HTML** contains the H1 and primary content of every storefront page.

### Faceted navigation

Filter/sort UI generates many URL variants (`/category/shoes?color=red&sort=price-asc`). Without rules they explode the index and dilute equity.

Rules:
- **Every filtered URL canonicals to the unfiltered category URL.** `<link rel="canonical" href="/category/shoes">` on `/category/shoes?color=red`.
- **`robots.txt` blocks high-cardinality query params:** `Disallow: /*?*sort=` and `Disallow: /*?*color=` — keeps bots focused on category and product pages.
- **No links to filtered URLs from header/footer/sitemap.** Filtered URLs exist only when users click filter UI.
- **Exception:** a small allowlist of high-intent filters (e.g. `?category=men` if it's effectively a sub-category) gets its own canonical sub-category page with full metadata, JSON-LD, and sitemap entry.

### Out-of-stock, discontinued, and seasonal products

| State | Page status | Sitemap | JSON-LD `availability` | Indexable |
|-------|-------------|---------|-----------------------|-----------|
| In stock | 200 | yes | `InStock` | yes |
| Out of stock (temporary) | 200 — keep the page | yes | `OutOfStock` or `BackOrder` | yes (preserves rankings; never 404 a temporarily OOS product) |
| Discontinued (forever) | 410 Gone | no | n/a | no — and ideally 301-redirect to the parent category or a successor product |
| Seasonal (returns next year) | 200 with explicit "Back in [Season]" copy | yes | `OutOfStock` | yes |

### Cache headers (HTML vs static assets)

| Resource | `Cache-Control` |
|----------|----------------|
| HTML (storefront page) | `public, max-age=0, must-revalidate, s-maxage=60, stale-while-revalidate=300` — short edge cache, instant invalidation on deploy |
| `/_next/static/*` (Next.js immutable bundles) | `public, max-age=31536000, immutable` (Next sets this) |
| User-uploaded images via `next/image` optimizer | `public, max-age=60, s-maxage=31536000, immutable` (Next sets this) |
| `robots.txt`, `sitemap.xml` | `public, max-age=0, must-revalidate, s-maxage=3600` |
| `/api/*` JSON endpoints | `private, no-store` unless explicitly cacheable (Law #2 still applies to user-state) |
| Admin app HTML | `private, no-store` (admin is never cached at the CDN) |

### Resource hints

```tsx
// app/layout.tsx — only the hints that actually pay off
<link rel="dns-prefetch" href="https://images.cdn.example.com" />
<link rel="preconnect"   href="https://images.cdn.example.com" crossOrigin="" />
```

Rules:
- **`preconnect`** only for origins on the critical render path (image CDN, font CDN if not self-hosted). More than 3–4 preconnects degrade performance.
- **`preload`** only for the LCP image and the above-the-fold font weight. Everything else is a regression.
- **No `prefetch`** of pages — Next.js handles it for `<Link>` automatically; don't add manual hints.

### Open Graph image generation (`next/og`)

```tsx
// app/products/[slug]/opengraph-image.tsx — auto-discovered by Next.js
import { ImageResponse } from "next/og";
import { ServiceProvider } from "@providers/ServiceProvider";

// No `runtime = "edge"` — Fluid Compute (default Node.js runtime on Vercel) handles
// ImageResponse natively. Edge Functions are not recommended on the current platform.
export const size        = { width: 1200, height: 630 };
export const contentType = "image/png";

// Next.js 15+: `params` is a Promise.
export default async function OGImage(
  { params }: { params: Promise<{ slug: string }> },
) {
  const { slug } = await params;
  const dto = await ServiceProvider.productService.getBySlug(slug);
  if (!dto.success) {
    // Fall through to the brand-level static fallback at app/opengraph-image.png
    // by returning a minimal placeholder; the static file is served when this route
    // isn't matched, so most missing-data cases never hit this branch.
    return new ImageResponse(<div style={{ width: "100%", height: "100%", background: "#fff" }} />, size);
  }
  return new ImageResponse(
    <div style={{ display: "flex", width: "100%", height: "100%", background: "#fff", color: "#000", fontSize: 64, padding: 64 }}>
      <div style={{ flex: 1 }}>{dto.data.name}</div>
    </div>,
    size,
  );
}
```

Rules:
- **OG image is 1200×630** (Facebook / LinkedIn standard, works for Twitter `summary_large_image`).
- **Twitter-specific** image only if it diverges meaningfully — usually omit and reuse the OG image.
- **Always set `og:image:alt`** in `generateMetadata`.
- **Static brand-level fallback** at `app/opengraph-image.png` is mandatory — every dynamic `opengraph-image.tsx` route MUST have a static sibling at the parent route segment, so missing source data never returns a broken image to scrapers.
- **Rate-limit dynamic OG routes.** Image generation is expensive (font loading, JSX → PNG); without a rate limit, a bot can spike your invocation bill. Apply the §7a `createRateLimitMiddleware` pattern to `opengraph-image.tsx` paths, or cache aggressively via `Cache-Control: public, s-maxage=86400, stale-while-revalidate=604800` so the CDN absorbs repeat fetches.

### Extended Open Graph (storefront product pages)

```ts
return {
  openGraph: {
    type:        "product",                  // ← REQUIRED for the product:* namespace below to be parsed
    title:       p.name,
    description: p.short_description,
    url:         `${base}/products/${p.slug}`,
    siteName:    "Example Store",
    locale:      "en_IN",
    images:      [{ url: p.primary_image_url, width: 1200, height: 630, alt: p.name }],
  },
  other: {
    // Facebook Shops / Pinterest Rich Pin product tags — only honored when og:type = "product"
    "product:price:amount":     (p.price_cents / 100).toFixed(2),
    "product:price:currency":   p.currency,
    "product:availability":     p.in_stock ? "in stock" : "out of stock",
    "product:brand":            p.brand_name,
    "product:retailer_item_id": p.sku,
  },
};
```

> Rule: any `product:*` / `article:*` / `video:*` namespaced OG tag MUST be paired with the matching `og:type`. Sending `product:price:amount` under `og:type=website` is silently ignored by every parser.

### Schema.org — extended types

Beyond the table in "Structured data (JSON-LD)" earlier, these types apply where relevant:

| `@type` | Use when | Notes |
|--------|----------|-------|
| `Review` + `AggregateRating` | Product page has user reviews | Reviews MUST be real and from your own platform; fake or aggregated-elsewhere reviews violate Google's reviews policy (penalized since 2023) |
| `LocalBusiness` (or `Store`) | Physical storefront(s) | Include `address`, `geo`, `openingHoursSpecification`, `telephone`; NAP must match Google Business Profile exactly |
| `Person` | Author bylines on articles | Required for E-E-A-T — include `sameAs` linking to author's profiles (LinkedIn etc.) |
| `Article` / `NewsArticle` / `BlogPosting` | Editorial content | Set `datePublished`, `dateModified`, `author` (Person), `image` (1200×630 min) |
| `VideoObject` | Embedded video on a page | Set `name`, `description`, `thumbnailUrl`, `uploadDate`, `duration` (ISO 8601), `contentUrl` |
| `OfferCatalog` | Category page listing offers | Combine with `ItemList` |
| `WebSite` + `SearchAction` | Root layout | Enables Google site-search box for branded queries |
| `SiteNavigationElement` | Header / footer nav | Optional but reinforces site structure |
| `Recipe`, `Event`, `Course`, `JobPosting` | If applicable | Each has its own required field set — consult Google's rich-result docs before adding |
| ~~`HowTo`~~ | **Don't add** — Google deprecated `HowTo` rich results in 2023 |

Validation gate: every PR that adds or modifies JSON-LD runs against the **Schema.org validator** and Google's **Rich Results Test** in CI. A failing validation blocks the merge.

### Twitter Card extended

```ts
twitter: {
  card:        "summary_large_image",
  site:        "@examplestore",
  creator:     "@authorhandle",          // article pages — author's Twitter handle
  title:       p.name,
  description: p.short_description,
  images:      [{ url: p.primary_image_url, alt: p.name }],
},
```

`twitter:card` values: `summary` (small thumbnail), `summary_large_image` (default for storefront), `player` (video), `app` (mobile app deep-link). Use `summary_large_image` unless you have a specific reason.

### Sitemap variants

| Variant | When |
|--------|------|
| `sitemap.xml` | Default — pages |
| `sitemap-index.xml` | > 50,000 URLs or > 50 MB uncompressed → split into per-domain sitemaps and reference all from the index |
| Image sitemap (extension on the page sitemap) | If image discovery is important (visual catalog) — adds `<image:image>` entries |
| Video sitemap | Only if video is primary content |
| News sitemap | Only for Google News-eligible publishers |

Submit `sitemap.xml` URL in **Google Search Console** and **Bing Webmaster Tools** at site launch. Resubmit only on structural changes.

### Mobile rules (mobile-first indexing is the default since 2023)

| Rule | Threshold |
|------|-----------|
| Body font size | ≥ 16px |
| Tap target size | ≥ 48 × 48 CSS px with ≥ 8 px gap to adjacent targets |
| Viewport meta | `width=device-width, initial-scale=1` (Next.js default — never override with `user-scalable=no` per § 28 a11y) |
| No horizontal scroll at 360px viewport | Container max-width + responsive Tailwind classes |
| Same content on mobile and desktop | Hidden-on-mobile content is ignored by Google's mobile-first index |
| Same structured data on mobile and desktop | Parity check |

### Search Console & ownership verification

| Tool | Verification method |
|------|---------------------|
| Google Search Console | DNS TXT record OR `google[hash].html` file in `public/` — prefer DNS |
| Bing Webmaster Tools | DNS TXT or `BingSiteAuth.xml` in `public/` |
| Cloudflare/Vercel Analytics (optional) | Per-platform integration |

Verification files in `apps/<storefront>/public/` are committed to the repo so deployments don't lose verification. **Never commit the API keys** the verification token might gate — only the static verification artifact.

### Content quality (Helpful Content & E-E-A-T)

| Rule | Why |
|------|-----|
| Every page has a unique value proposition — no near-duplicate "city pages" generated from a template with substituted city names | Google's spam policy explicitly penalizes scaled doorway pages |
| Long-form pages ≥ 800 words **only** when the topic warrants depth; never pad for word count | Helpful Content update demotes thin and padded content |
| Articles carry a visible author byline linking to a `Person` page with photo, bio, and credentials | E-E-A-T signal: Experience, Expertise, Authoritativeness, Trust |
| Editorial articles include `datePublished` and `dateModified` (visibly and in `Article` JSON-LD) | Freshness signal |
| First-person experience signals on review/howto content ("we tested", real photos, original quotes) | "Experience" signal added to E-A-T in 2022 |
| Reviews are real, from real customers, with verified-purchase markers where applicable; AI-generated or scraped reviews are forbidden | Google Reviews policy — penalized since 2023 |
| AI-assisted content is allowed if it meets the same quality bar as human content **and** carries human editorial oversight; pure auto-generated content at scale is penalized | Google's stance: focus on quality, not method |
| Disclose paid/sponsored relationships in-page **and** via `rel="sponsored"` on links | FTC + Google requirement |

### Crawl-budget hygiene

| Rule | Why |
|------|-----|
| Block known parameter explosions (`?sessionid=`, `?utm_*`, `?fbclid=`) via canonical tags + Search Console parameter handling | Wasted crawl on infinite duplicates |
| No infinite calendar / date-picker URLs (`/events/2026/05/14/15/...`) — cap depth at a real horizon | Bots wander forever otherwise |
| Server-rendered listing pages, never lazy-load-on-scroll for the primary product listing | Bots don't scroll |
| Internal search results (`/search?q=...`) `noindex, nofollow` | They're infinite and low-quality from Google's POV |
| Print views, "view as PDF", etc. either omitted or `<link rel="canonical">` to the canonical HTML page | Duplicate content |

### Status codes for SEO

| Code | When |
|------|------|
| 200 | Page exists and is the canonical version |
| 301 | Permanent redirect (slug rename, HTTPS, www→apex) — single hop |
| 302 / 307 | Temporary redirect (A/B test, geo-rollout, maintenance) |
| 308 | Permanent redirect for non-GET methods |
| 404 | Resource never existed; do not include in sitemap |
| 410 | Resource permanently deleted; tells Google to drop the URL faster than 404 |
| 451 | Legally restricted (GDPR removal, court order) |
| 503 | Maintenance — include `Retry-After` header; short outages don't impact rankings, long ones do |

Banned: returning 200 with a "Not found" body (**soft-404**). Returning 200 for a page that's `noindex` and empty defeats both rankings and crawl budget.

### Renames & migrations

- **Slug renames:** write to `slug_redirects` (12-month retention min), serve 301 in routing middleware.
- **Domain migrations:** plan-of-record document required; map every old URL to a new URL (1:1); 301 the entire mapping; submit change of address in Search Console; keep the old domain serving redirects for ≥ 12 months.
- **Site-wide redesigns:** preserve URL structure unless the rename is the explicit goal. Changing HTML structure alone is safe; changing URLs requires the slug-redirect process.

### What never to do

- Don't put SEO logic in the component body — derive metadata in `generateMetadata` on the server.
- Don't use `client`-side meta-tag mutation libraries.
- Don't inject structured data with user-supplied HTML — escape `<` in stringified JSON (already in the `JsonLd` helper).
- Don't `noindex` a page **and** include it in the sitemap. Pick one signal.
- Don't change canonical URLs across deploys without a 301 redirect.
- Don't ship `robots.txt` blocking everything to production. The non-prod gate (`VERCEL_ENV !== "production"`) is the rule.
- Don't keyword-stuff `<title>` / `<meta description>` / `alt` — Google's spam policies penalize it.
- Don't add `Review` / `AggregateRating` JSON-LD without real reviews backing it — fake-review schema is a manual-action offense.
- Don't 302-redirect what should be a 301 — equity loss compounds across deploys.
- Don't redirect a deleted product to the homepage — use 410 or 301 to the parent category / successor product.
- Don't hide content behind a click-to-expand purely to defeat scrollers — content hidden under interaction is partly discounted.
- Don't translate URLs without `hreflang` — duplicate-content penalties on near-identical pages.
- Don't ship a `sitemap.xml` containing `noindex`, 404, 410, or `Disallow`'d URLs — every contradictory signal weakens the rest.
- Don't use `<a target="_blank">` without `rel="noopener noreferrer"` — security + bots treat it as suspicious.

---

## § 14 DTO Migration to Discriminated Union

The migration from `{ data: T | null, success: boolean, message?: string }` to `SuccessDTO<T> | FailedDTO<E>` is a repo-wide breaking change. Every callsite that reads `dto.data` without first narrowing on `dto.success === true` becomes a TypeScript error simultaneously.

### Rollout strategy `[DECIDE — confirm or override]`

| Phase | Owner | Scope | Rollback |
|-------|-------|-------|----------|
| 1. Land types | core team | Add `SuccessDTO`/`FailedDTO` to `@core/dto`. Keep legacy shape exported as deprecated alias `LegacyDTO<T>`. ESLint warns on `LegacyDTO`. | Revert single PR. |
| 2. Migrate per-app | per-app teams | Each app migrates its own callsites. Helpers (`ok`, `created`, `notFound`, `serverError`) hide the union shape — most edits are mechanical. | Per-app PR; can land independently. |
| 3. Remove legacy | core team | Delete `LegacyDTO` and the ESLint rule. | Revert single PR. |

**Timeline:** `[DECIDE]`. Don't start Phase 3 until every app's Phase 2 is merged.

### What breaks

- Code reading `dto.data.X` without an `if (dto.success)` guard.
- Code reading `dto.message` on success (the new shape allows `message: string | null`).
- Tests asserting `expect(result.data).toEqual(...)` without first asserting `result.success === true`.

### Codemod

A jscodeshift mod handles the common case: wrap `dto.data.X` in `if (dto.success) { dto.data.X }`. Hand-edit the rest. `[DECIDE — write the codemod or hand-edit?]`

---

## § 15 Transactions & Multi-Step Writes

§ 7b shows single-statement Service writes. Real Services usually do multi-step work — *create + audit log + emit event*. Those must be atomic.

### Rule

**Any Service method that performs more than one write wraps them in `db.transaction(...)`.**

### Pattern

```ts
// EXAMPLE
async create(body: CreateContactDTO, user: ParsedAuthenticatedCoreuser): Promise<DTO<ParsedContact>> {
  try {
    const contact = await db.transaction(async (tx) => {
      const [row] = await tx.insert(contacts).values({ ...body, created_by: user.id }).returning();
      await tx.insert(auditLog).values({
        actor_id: user.id, action: "contact.create", subject_id: row.id, at: new Date(),
      });
      return row;
    });
    logger.info({ contactId: contact.id, userId: user.id }, "contact created");
    return created(contact);
  } catch (err) {
    logger.error({ error: err, userId: user.id }, "ContactService.create failed");
    return serverError("Failed to create contact");
  }
}
```

### Partial-failure semantics

| Situation | Convention |
|-----------|-----------|
| Step N of M fails inside `db.transaction` | Drizzle rolls back automatically — return `serverError(...)`. |
| External side effect (email, webhook) fails AFTER a successful DB transaction | Log `logger.error`, **enqueue a retry job** (§ 18), return `created(...)` — the DB is the source of truth. |
| External side effect that must happen BEFORE the DB write | Refactor — move it after the transaction, or do both via the transactional outbox pattern (§ 18). |
| Two independent writes that don't need atomicity | Don't wrap them — separate try/catch each. |

### Service-to-service calls `[DECIDE]`

- **Option A (default):** Services may call other Services. Every Service method accepts an optional `tx?: Transaction` and uses it if provided, else opens its own. Composability: yes; nested-tx hazard: low (Drizzle savepoints).
- **Option B:** Services may NOT call other Services. Composition lives in a higher-level "Workflow" class.

If unspecified, assume A.

### What never to do

- Don't `await fetch(...)` or any external I/O inside `db.transaction()` — long calls hold DB locks.
- Don't return `ok(...)` from a Service when any required step failed — partial success is failure.

---

## § 16 Authorization Model

`safeProc` enforces **authentication** ("a user is logged in"). It does NOT enforce **authorization** ("this user may do this thing"). Authz lives in the Service.

### Three layers

| Layer | Question | Where enforced |
|-------|----------|----------------|
| Authentication | "Is there a user?" | `safeProc` middleware (§ 7) |
| Capability (RBAC) | "Does this user have permission `<resource>:<action>`?" | First lines of every Service method |
| Row-level (ownership / tenant) | "Does this user own this specific row?" | Inside Service method, after fetching the row |

### Capability check

```ts
// EXAMPLE
import { requirePermission } from "@core/auth/require-permission";

async getById(id: number, user: ParsedAuthenticatedCoreuser): Promise<DTO<ParsedContact>> {
  const denied = requirePermission(user, "contacts:read");
  if (denied) return denied;  // FailedDTO<{ permission: string }> with code FORBIDDEN
  // ...rest
}
```

`requirePermission` returns `null` if allowed, else a `FailedDTO` with code `FORBIDDEN`.

### Row-level check (multi-tenant)

```ts
// EXAMPLE
async update(id: number, body: Partial<CreateContactDTO>, user: ParsedAuthenticatedCoreuser) {
  const [row] = await db.select().from(contacts).where(eq(contacts.id, id));
  if (!row) return notFound("Contact not found");
  if (row.tenant_id !== user.tenant_id) {
    logger.error({ userId: user.id, contactId: id }, "tenant scope violation");
    return notFound("Contact not found");  // never leak existence across tenants
  }
  // ...update
}
```

### Multi-tenancy rule `[DECIDE — confirm tenant column]`

- Default tenant column: **`tenant_id`**. Override per-repo if you use `organization_id`, `workspace_id`, etc.
- Every queryable table includes the tenant column.
- Every Service `getById` / `getAll` / `update` / `delete` filters or checks by tenant.
- Cross-tenant existence leaks are forbidden — return `notFound`, **not** `forbidden`, when the row exists but belongs to a different tenant.

### What never to do

- Don't put authz checks in tRPC routers — they belong in Services so off-tRPC callers (jobs, scripts, REST routes) get the same checks.
- Don't return `forbidden` for ownership mismatches — return `notFound` to avoid existence leaks.
- Don't trust permissions from the client (`user.permissions[]` from a session) without re-checking server-side.

---

## § 17 File Uploads

`fetch` does not handle multipart with progress events cleanly. Uploads use `fetchDataUsingAxios` — the **only** sanctioned axios callsite.

### Frontend Repo pattern

```ts
// EXAMPLE
import { fetchDataUsingAxios } from "@/lib/api/upload";

export class ContactHttpRepo implements ContactRepo {
  async uploadAvatar(
    contactId: number,
    file:      File,
    onProgress: (pct: number) => void,
    signal:    AbortSignal,
  ): Promise<DTO<{ url: string; size: number; mimeType: string }>> {
    const formData = new FormData();
    formData.append("file", file);
    return fetchDataUsingAxios<{ url: string; size: number; mimeType: string }>({
      url:    `/api/contacts/${contactId}/avatar`,
      method: "POST",
      data:   formData,
      onUploadProgress: (e) => onProgress(Math.round((e.loaded / (e.total ?? 1)) * 100)),
      signal,
    });
  }
}
```

### Conventions

- Upload returns `DTO<{ url, size, mimeType }>` — never a raw URL string.
- Progress reports via `onProgress` callback; do **not** bake progress into the DTO.
- `AbortSignal` cancels the upload — axios honours it natively.
- Server-side, the upload route validates: file size limit, MIME type allowlist, virus-scan hook (if applicable).
- Files are stored in object storage (S3, GCS, etc.). Never on the API server's local disk.

### What never to do

- Don't use `fetch` for multipart — use `fetchDataUsingAxios`.
- Don't expose object-storage URLs directly in the DB — store an opaque key, generate signed URLs at read time.
- Don't pass file bytes through the tRPC layer — uploads are REST-only.

---

## § 17a Idempotency Keys

For POST endpoints that trigger external side effects or money movement, accept an `Idempotency-Key` header from the client and replay the cached response on duplicate keys.

### When it applies

| Endpoint class | Required | Reason |
|----------------|----------|--------|
| `POST /payments/*` (capture, refund, intent create) | yes | External money movement; double-charge is unacceptable |
| `POST /orders` (checkout submit) | yes | Triggers payment + inventory + email |
| `POST /invoices` (issue, regenerate) | yes | Triggers external doc-signing or PDF generation |
| Any POST that emits a webhook or enqueues a job (§ 18) | yes | Side effects survive the request |
| Pure DB-only writes (`POST /contacts`) | optional | Recommended for write-heavy admin UIs; the cost is low |

### Storage

```ts
// EXAMPLE — packages/database/src/schema/idempotency.ts
export const idempotencyKeys = pgTable("idempotency_keys", {
  key:         text("key").primaryKey(),          // "<user_id>:<endpoint>:<client_key>" — partitioned
  response:    jsonb("response").notNull(),       // serialized DTO body
  status_code: integer("status_code").notNull(),
  created_at:  timestamp("created_at", { withTimezone: true }).defaultNow().notNull(),
  // TTL 24h; a background job (§ 18) prunes rows older than 24h.
});
```

### Middleware

```ts
// EXAMPLE
export async function withIdempotency(
  req:     Request,
  handler: () => Promise<DTO<unknown>>,
): Promise<Response> {
  const clientKey = req.headers.get("idempotency-key");
  if (!clientKey) return jsonResponse(await handler());

  const userId   = (req as AppRequest).user?.id ?? "anon";
  const endpoint = `${req.method} ${new URL(req.url).pathname}`;
  const fullKey  = `${userId}:${endpoint}:${clientKey}`;

  const [existing] = await db.select().from(idempotencyKeys).where(eq(idempotencyKeys.key, fullKey));
  if (existing) {
    return new Response(JSON.stringify(existing.response), {
      status: existing.status_code,
      headers: { "content-type": "application/json", "idempotent-replay": "true" },
    });
  }

  const result = await handler();
  // Cache 2xx and 4xx; never cache 5xx — let the client retry against fresh state.
  if (result.code < 500) {
    await db.insert(idempotencyKeys).values({
      key: fullKey, response: result, status_code: result.code,
    });
  }
  return jsonResponse(result, result.code);
}
```

### Rules

- **Key partitioning** — `(user_id, endpoint, client_key)`. Two users can submit the same client-supplied key without colliding; the same user can reuse keys across endpoints.
- **TTL = 24 hours.** After that, the same key is allowed to produce a fresh side effect.
- **Replays** carry an `Idempotent-Replay: true` response header and the original status code.
- **5xx responses are NOT cached** — let the client retry against fresh state.
- **In-flight duplicates** wait for the original to complete (or return 409 — tracked as D-14 in § 10a).
- `Idempotency-Key` is REST-only. tRPC procedures that trigger external side effects accept the key as an explicit input field: `z.object({ idempotencyKey: z.string().uuid(), ... })` and call the same middleware-equivalent inside the Service.

### What never to do

- Don't reuse a single key across endpoints — partition by endpoint.
- Don't replay if the cached response was 5xx.
- Don't log the key unredacted; treat it as an opaque identifier.

---

## § 18 Background Jobs (`@repo/pipeline`)

Long-running work — email sending, webhook delivery, report generation, retried external calls — lives in `packages/pipeline/`. Imported via `@repo/pipeline`.

### Pattern

A job is a **Service method invoked by a worker process**. It is not a separate layer — the Service is reused.

```ts
// EXAMPLE — packages/pipeline/src/jobs/send-contact-welcome.ts
import { defineJob }       from "@repo/pipeline";
import { ServiceProvider } from "@providers/ServiceProvider";

export const sendContactWelcome = defineJob({
  name:    "contact.welcome",
  retries: 3,
  backoff: "exponential",
  handler: async (payload: { contactId: number }) => {
    const result = await ServiceProvider.contactService.sendWelcomeEmail(payload.contactId);
    if (!result.success) throw new Error(result.message);  // throw → retry
  },
});
```

### Conventions

- Jobs do **not** return DTOs to the caller — the caller is a queue worker. Throw → retry; return → ack.
- Inside the handler: call a Service, inspect the DTO, throw on `success: false` to trigger retry.
- Job names are dotted: `<feature>.<verb>` — `invoice.send`, `contact.welcome`.
- Idempotency: every handler must be safe to invoke twice. Use a stable job key (`payload.contactId + payload.attemptId`) when enqueuing.

### Failure visibility `[DECIDE]`

- **A:** Failed-after-retry jobs land in a dead-letter queue and emit `logger.error` with `{ severity: "alert" }` — surfaced to oncall.
- **B:** Failed jobs flip a `status` column on the originating record (e.g. `contact.welcome_status = "failed"`) so the user sees it in the UI.

Default: **A** for system-internal jobs, **B** for user-visible ones.

### Transactional outbox

To enqueue a job atomically with a DB write, write a row to an `outbox` table inside `db.transaction()`. A separate worker reads `outbox` and ships rows to the queue. This guarantees: *if the DB transaction commits, the job runs; if it rolls back, the job never runs.*

### What never to do

- Don't put business logic exclusively in a job handler — put it in a Service so REST/tRPC callers can reuse it.
- Don't enqueue from inside a `db.transaction` directly — if it rolls back, the job is already in the queue. Use the outbox.
- Don't mutate user-visible state from a job without writing an audit row.

---

## § 19 API Versioning

When a tRPC procedure's input/output shape (or a REST resource shape) changes incompatibly, old mobile clients and stale browser tabs break.

### Rule

**Procedure inputs and REST resource shapes are append-only by default. Breaking changes require a versioned procedure or route beside the old one.**

### REST versioning during the tRPC transition

Until `packages/trpc` is the only transport, REST is also a wire contract. The REST policy mirrors tRPC's:

- **Default namespace:** `/api/v1/<resource>` for all current REST endpoints. New REST routes added during the transition land under `/api/v1/`.
- **Breaking changes:** introduce `/api/v2/<resource>` beside `v1`. Keep `v1` operational for the deprecation window.
- **Header alternative:** clients MAY send `Accept-Version: 2` instead of using the URL. The server prefers the header when both are present.
- **Sunset signalling:** during the deprecation window, every `v1` response includes a `Sunset: <RFC 3339 date>` header and a `Deprecation: true` header. Log each `v1` call with `logger.warn({ route, clientVersion }, "deprecated route used")`.
- **No version bump for additive change.** Adding a field or an endpoint stays on the current version.

### Append-only (safe)

- Add a new optional input field.
- Add a new output field (DTO `data`).
- Add a new procedure.

### Breaking (requires versioning)

- Remove a field, rename a field, change a field's type, change optional → required.

### Versioned-procedure pattern

```ts
// EXAMPLE
export const contactRouter = createRouter({
  // v1 — kept for backward compat. Will be removed 2026-08-01.
  list:   safeProc.input(ListInputV1).query(({ input, ctx }) =>
            ServiceProvider.contactService.getAll_v1(input, ctx.user)),
  // v2 — current. New clients use this.
  listV2: safeProc.input(ListInputV2).query(({ input, ctx }) =>
            ServiceProvider.contactService.getAll(input, ctx.user)),
});
```

### Deprecation policy `[DECIDE — confirm window]`

- Default deprecation window: **90 days** from `vN+1` shipping to `vN` removal.
- During the window, log usage of the old procedure: `logger.warn({ procedure: "contact.list", clientVersion }, "deprecated procedure used")`.

### What never to do

- Don't change a procedure's input shape in place if any client other than yours could call it.
- Don't bump `@repo/models` semver without bumping API versions in lockstep.

---

## § 20 Webhooks

Inbound webhooks (Razorpay, Zoho-Sign, etc.) are a different surface than tRPC: external services call you with payloads you must verify before trusting.

### Pattern

Webhooks are **REST routes**, not tRPC procedures. A dedicated middleware verifies the provider's signature, then dispatches to a Service.

```ts
// EXAMPLE — apps/<api-app>/src/routes/webhooks/razorpay.ts
import crypto from "node:crypto";
import { ServiceProvider } from "@providers/ServiceProvider";
import { logger }          from "@repo/telemetry";
import { env }             from "../../env";

export async function handleRazorpayWebhook(req: Request): Promise<Response> {
  const rawBody   = await req.text();
  const signature = req.headers.get("x-razorpay-signature");
  const expected  = crypto
    .createHmac("sha256", env.RAZORPAY_WEBHOOK_SECRET)
    .update(rawBody)
    .digest("hex");

  if (
    !signature ||
    !crypto.timingSafeEqual(Buffer.from(signature), Buffer.from(expected))
  ) {
    logger.error({ provider: "razorpay" }, "webhook signature mismatch");
    return new Response("Invalid signature", { status: 401 });
  }

  const payload = JSON.parse(rawBody);
  const result  = await ServiceProvider.paymentService.handleRazorpayEvent(payload);
  if (!result.success) {
    logger.error({ provider: "razorpay", event: payload.event }, result.message);
    return new Response("Internal error", { status: 500 });  // provider will retry
  }
  return new Response("OK", { status: 200 });
}
```

### Conventions

- **Verify signature first** — before parsing JSON, before logging the body.
- Use `crypto.timingSafeEqual` — never `===` for signature comparison.
- Read the **raw** body for verification.
- The handler delegates immediately to a Service — no business logic in the route.
- Return 2xx **only** when the event is durably processed (DB write committed). Else 5xx so the provider retries.
- **Idempotency:** providers may deliver the same event twice. Persist the provider's event ID with a unique constraint.

### What never to do

- Don't gate webhooks behind `safeProc` — there's no user, just a provider signature.
- Don't skip verification "just for testing" on a code path that ships.
- Don't log raw payloads at info level — they often contain customer PII (§ 22).

---

## § 21 Environment Variables

### Rules

1. **Every app has its own `.env.example`** checked in. Required vars listed; values are fake but type-correct.
2. **Every app has a single `env.ts`** that reads `process.env` once and exports a typed object. **No code outside `env.ts` reads `process.env` directly.**
3. **Validation fails fast at startup** — missing required vars throw before the server accepts traffic.
4. **Secrets never appear in client-side code.** Only `NEXT_PUBLIC_*` vars are safe in the browser.

### Pattern

```ts
// EXAMPLE — apps/<api-app>/src/env.ts
import { z } from "zod";

const schema = z.object({
  NODE_ENV:                z.enum(["development", "test", "production"]),
  DATABASE_URL:            z.string().url(),
  RAZORPAY_WEBHOOK_SECRET: z.string().min(1),
  FIREBASE_PROJECT_ID:     z.string().min(1),
});

export const env = schema.parse(process.env);  // throws on missing/invalid
```

```ts
// EXAMPLE — apps/<storefront>/src/env.ts (Next.js app — SEO-relevant vars)
import { z } from "zod";

const schema = z.object({
  NODE_ENV:                z.enum(["development", "test", "production"]),

  // Used by § 13a SEO: metadataBase, canonical URLs, sitemap base, OG/JSON-LD URLs.
  // MUST be the production origin in prod and the deploy preview origin in non-prod.
  NEXT_PUBLIC_SITE_URL:    z.string().url(),

  // Platform "is this production?" marker — drives robots.txt / X-Robots-Tag gating
  // in § 13a. Vercel sets VERCEL_ENV automatically; replace with your platform's
  // equivalent on non-Vercel hosts (e.g. RAILWAY_ENVIRONMENT, FLY_REGION_KIND).
  // Optional in dev; required to equal "production" before robots.txt allows indexing.
  VERCEL_ENV:              z.enum(["production", "preview", "development"]).optional(),
});

export const env = schema.parse(process.env);
```

### Adding a new env var (checklist)

1. Add to `apps/<app>/src/env.ts` with a Zod validator.
2. Add to `apps/<app>/.env.example` with a placeholder.
3. Add to the deployment platform's secret manager.
4. Document its purpose in `apps/<app>/README.md` (one line).

### What never to do

- Don't read `process.env.X` from anywhere except `env.ts`.
- Don't default secrets to `""` or `"fixme"` — fail loud at startup.
- Don't share env vars across apps via `import` — each app loads its own.
- Don't commit `.env` (real values) — only `.env.example`.

---

## § 22 Logging & PII Redaction

§ 8 covers logger plumbing. This section covers **what's safe to log**.

### Three buckets

| Bucket | Examples | Logging policy |
|--------|----------|----------------|
| Identifiers | `userId`, `contactId`, `tenantId`, `requestId`, internal numeric IDs | Always safe |
| PII | email, phone, full name, address, IP, device ID | **Never at info level**; permitted at error level only when essential to debug, and must be redacted by logger config |
| Secrets | bearer tokens, refresh tokens, API keys, raw webhook payloads, password hashes, signed URLs | **Never logged at any level** |

### Redaction config

Pino's `redact` option strips known-sensitive paths from every log line. Configure in `packages/telemetry/src/logger.ts`:

```ts
// EXAMPLE
const logger = pino({
  redact: {
    paths: [
      "req.headers.authorization",
      "req.headers.cookie",
      "*.password",
      "*.token",
      "*.refreshToken",
      "*.apiKey",
      "*.email",
      "*.phone",
      "*.address",
    ],
    censor: "[REDACTED]",
  },
});
```

### Conventions

- Prefer logging the **ID**, not the value: `logger.info({ contactId: 42 }, "contact created")` — never `logger.info({ email: "..." })`.
- When the value is genuinely needed for debugging, log it at error level and rely on redaction config in production.
- Every log line includes `requestId` for correlation — the tRPC context provides it.
- Never `JSON.stringify` an entire request/response object into a log — fields you didn't expect will leak.

### What never to do

- Don't log raw webhook payloads (§ 20).
- Don't write a custom logger inside a Service — import from `@repo/telemetry`.
- Don't disable redaction "for local debugging" in committed code.

---

## § 23 Deletion Semantics

### Defaults `[DECIDE — confirm or override]`

- **Soft delete is the default** for user-facing entities (contacts, orders, invoices, documents). Hard delete only for transient data (sessions, caches, idempotency keys).
- Soft-delete column: **`deleted_at: timestamp | null`**. A row is "deleted" when `deleted_at IS NOT NULL`.
- Every `getAll` / `getById` query filters `deleted_at IS NULL` by default. Including deleted rows requires an explicit flag.

### Pattern

```ts
// EXAMPLE
async delete(id: number, user: ParsedAuthenticatedCoreuser): Promise<DTO<null>> {
  try {
    const [row] = await db.update(contacts)
      .set({ deleted_at: new Date(), deleted_by: user.id })
      .where(and(eq(contacts.id, id), isNull(contacts.deleted_at)))
      .returning();
    if (!row) {
      logger.error({ contactId: id, userId: user.id }, "ContactService.delete — not found or already deleted");
      return notFound("Contact not found");
    }
    logger.info({ contactId: id, userId: user.id }, "contact soft-deleted");
    return ok(null);
  } catch (err) {
    logger.error({ error: err, contactId: id, userId: user.id }, "ContactService.delete failed");
    return serverError("Failed to delete contact");
  }
}
```

### Cascade rules

- Soft deletes do **not** cascade automatically — declare cascades explicitly in the Service.
- Hard deletes (rare) use Drizzle's `onDelete: "cascade"` on the FK, and only on relations conceptually owned by the parent (e.g. `contact_addresses` belongs to a contact).

### Audit trail

- Every soft delete writes an `audit_log` row inside the same transaction (§ 15).
- `deleted_by` column on the entity records the actor.
- Restoration (setting `deleted_at = NULL`) writes an audit row too.

### `DeleteEffectDTO` flow

For destructive flows that cascade (e.g. *"this will also remove 12 related contacts"*), the Service returns `DTO<DeleteEffectDTO>` listing the impact. The UI shows `DeletionEffectModal` for confirmation, then re-calls with `confirm: true`.

### What never to do

- Don't hard-delete records referenced by audit logs.
- Don't return rows with `deleted_at IS NOT NULL` from a default `getAll`.
- Don't soft-delete via `is_active = false` — use `deleted_at` so timestamps are meaningful for restoration order.

---

## § 24 Date & Timezone

### Rule

**Store UTC. Compute UTC. Display in user TZ.**

### Storage

| Layer | Format |
|-------|--------|
| DB | `timestamptz` (Postgres) — UTC at rest |
| Application | `Date` (UTC under the hood) or ISO strings |
| API DTO (datetime) | ISO 8601 with explicit `Z` — `"2026-05-07T13:00:00Z"`. Branded `ISODateTime`. |
| API DTO (date-only) | ISO date — `"2026-05-07"`. Branded `ISODate`. |

### Display

- The frontend decides the display TZ. Default: browser TZ via `Intl.DateTimeFormat().resolvedOptions().timeZone`.
- User-preference override: stored as `preferred_timezone` (IANA name, e.g. `"Asia/Kolkata"`) on the user record. `[DECIDE — implement now or later?]`
- Locale: defaults to browser locale, falls back to `"en-IN"`. **Hardcoding `"en-IN"` inside `formatDate` is a bug** — pass locale through.

### Pattern

```ts
// EXAMPLE — apps/<frontend-app>/src/lib/format/date.ts
export function formatDateTime(
  iso:  ISODateTime,
  opts: { tz?: string; locale?: string } = {},
): string {
  const tz     = opts.tz     ?? Intl.DateTimeFormat().resolvedOptions().timeZone;
  const locale = opts.locale ?? navigator.language ?? "en-IN";
  return new Intl.DateTimeFormat(locale, {
    dateStyle: "medium",
    timeStyle: "short",
    timeZone:  tz,
  }).format(new Date(iso));
}
```

### What never to do

- Don't store datetimes without a TZ marker (e.g. `"2026-05-07T13:00:00"` is ambiguous).
- Don't do TZ math on the server with the user's TZ — keep the server stateless in UTC.
- Don't trust client-supplied "now" — get current time on the server.

---

## § 25 Money & Currency

### Rule

**Money is stored as integer minor units (cents, paise) plus a currency code. Never as `number` representing dollars-with-decimals.**

### Types

```ts
// @core/types/money.ts
export type Cents        = number & { readonly __brand: "Cents" };  // integer minor units
export type CurrencyCode = "USD" | "INR" | "EUR" | "GBP";           // ISO 4217 — extend as needed
export interface Money {
  amount:   Cents;
  currency: CurrencyCode;
}
```

### Conventions

- All arithmetic on integer cents — `+`, `-`, `*` are safe.
- Display formatting converts to decimal **only at the boundary** via `Intl.NumberFormat`.
- Multi-currency arithmetic is forbidden — callers convert via an explicit `convert(money, targetCurrency, rate)` helper. No silent unit mixing.
- Rounding: **banker's rounding (round-half-to-even)** for tax/discount. `[DECIDE — confirm or pick floor/ceil/standard]`

### Display

```ts
// EXAMPLE
export function formatMoney(m: Money, locale = "en-IN"): string {
  return new Intl.NumberFormat(locale, {
    style:    "currency",
    currency: m.currency,
  }).format(m.amount / 100);  // cents → dollars at the display boundary only
}
```

### What never to do

- Don't store money as `decimal(10,2)` — use `bigint` or integer column representing cents.
- Don't multiply two `Cents` values — `cents * cents = cents²`, meaningless. Multiply by a unit-less rate.
- Don't round during arithmetic — round only at the final display step.
- Don't hardcode `"INR"` in formatters — always pass the currency code from the data.

---

## § 26 Pagination Strategies

`DTO<Paginated<T>>` is offset/limit. This is the default and works for most lists.

### When to switch to cursor `[DECIDE — confirm]`

Use cursor pagination when **any** are true:
- The list has > 100k rows.
- New rows arrive faster than a user pages through (skipping/duplicates).
- The list is ordered by a non-unique field (offset becomes unstable).

Use offset/limit otherwise — it's simpler, supports "jump to page N", and the UX is more familiar.

### Cursor payload shape `[TARGET — not yet implemented]`

Cursor pagination keeps the same `DTO<T>` envelope; only the data shape changes:

```ts
// EXAMPLE — additive, not a replacement
export interface Cursored<T> {
  items:      T[];
  nextCursor: string | null;  // opaque; null = end of list
}

// Return type for cursor endpoints:
//   Promise<DTO<Cursored<ParsedContact>>>
```

`DTO<Paginated<T>>` (offset) and `DTO<Cursored<T>>` (cursor) coexist. The Service decides per endpoint.

### One shape per procedure

When a domain genuinely needs both pagination styles, expose them as **two procedures**, not one polymorphic procedure:

| Use | Procedure | Returns |
|-----|-----------|---------|
| Admin list view ("page 3 of 42") | `contact.list` | `DTO<Paginated<ParsedContact>>` |
| Feed view / infinite scroll | `contact.feed` | `DTO<Cursored<ParsedContact>>` |

Two named procedures preserve discriminated-union narrowing on the client (one static shape per call site), simplify edge caching (different cache keys per shape), and keep types static. Do not introduce a runtime flag that switches the response shape — that's hidden polymorphism.

### What never to do

- Don't expose internal IDs as cursors — encode/sign them so they're opaque.
- Don't switch offset ↔ cursor in the same endpoint based on a runtime flag — that's two endpoints.

---

## § 27 Server Components & Data Access

Next.js App Router Server Components run on the server but are not part of the API layer. Where do they get data?

### Rule `[DECIDE per app — direct vs fetch-to-API]`

**Default: Server Components call Services directly via `ServiceProvider`.** They do not call Repos, Presenters, or `fetch` to their own API.

```tsx
// EXAMPLE — apps/<frontend-app>/app/<feature>/page.tsx (Server Component)
import { ServiceProvider } from "@providers/ServiceProvider";
import { getCurrentUser }  from "@/lib/auth/server";
import { redirect }        from "next/navigation";
import { ContactList }     from "./_view";

export default async function ContactsPage() {
  const user = await getCurrentUser();
  if (!user) redirect("/login");
  const result = await ServiceProvider.contactService.getAll({ page: 1, limit: 20 }, user);
  if (!result.success) throw new Error(result.message);   // error.tsx boundary handles
  // result.data is Paginated<ParsedContact> — items + pagination meta nested inside `data`
  const { items, currentPage, limit, total, totalPages } = result.data;
  return <ContactList initialData={items} pagination={{ currentPage, limit, total, totalPages }} />;
}
```

### Why direct Service access (not fetch-to-self)

- Eliminates a round-trip and a serialization pass.
- Services already return `DTO<T>` — same contract as tRPC.
- Authn/authz still fires — `getCurrentUser()` reads the Firebase session; the Service runs its capability checks.

### When the Service can't be called directly

If the frontend app and the API app are in separate processes (different deployments), the Server Component must `fetch` to the API:

```tsx
// EXAMPLE — when the Service is in a different process
const result: DTO<ParsedContact[]> = await fetch(`${env.API_URL}/api/contacts`, {
  headers: { Authorization: `Bearer ${await getServerToken()}` },
  next:    { revalidate: 60 },
}).then(r => r.json());
```

`[DECIDE — for each app, document which mode it uses: direct or fetch-to-api]`

### Server Components and the tRPC client

**Server Components do NOT use the tRPC client.** The `trpc` export in `lib/api/trpc.ts` is browser-only — it reads `NEXT_PUBLIC_API_URL` and a Firebase token from the browser session. Server Components reach the Service through `ServiceProvider` directly. Two reasons:

1. The tRPC client adds an HTTP round-trip to the same process — wasted latency.
2. The tRPC context expects a `Request` with browser auth headers; a Server Component has neither.

If the API truly runs in a different process (cross-app), use `fetch` with a server-issued token — not a tRPC client.

### What never to do

- Don't import a Presenter from a Server Component — Presenters expect a browser environment.
- Don't import `useState` or any React hook into a Server Component.
- Don't pass a `Service` instance through props — Server Components run once on the server; pass plain data to Client Components.
- Don't import `trpc` from `lib/api/trpc.ts` in a Server Component — see above.

---

## § 28 Accessibility Baseline

Every Generic component meets WCAG 2.1 AA:

- **Keyboard:** all interactive elements reachable by Tab; visible focus ring (theme token, never `outline: none`).
- **Screen readers:** every input has a `<label>`; every icon-only button has `aria-label`.
- **Modals:** trap focus while open; restore focus to the trigger on close.
- **Contrast:** ≥ 4.5:1 body text, ≥ 3:1 large text and UI components.
- **Form errors:** announced via `aria-live="polite"`, associated to inputs via `aria-describedby`.

A11y is enforced at three layers:

| Layer | Tool | Scope |
|-------|------|-------|
| Lint | `eslint-plugin-jsx-a11y` | Static rules on every `.tsx` file |
| Unit (component) | `axe-core` via `vitest-axe` | Every `Generic*` ships with `expect(await axe(component)).toHaveNoViolations()` in its test file |
| Integration | `@axe-core/playwright` in e2e | At minimum: every route-level `_view.tsx` and `_form.tsx` |

Don't disable lint rules without a written justification in the surrounding comment. Don't add a `Generic*` component without an axe assertion in its test file.

---

## § 29 CI Pipeline `[DECIDE — confirm matches reality]`

| Trigger | Required checks |
|---------|----------------|
| PR | `tsc --noEmit`, `eslint`, `vitest run`, `next build` for affected frontend apps, `turbo build` for affected packages |
| PR touching `apps/<storefront>` | All PR checks **plus** Lighthouse CI (mobile preset, P75 budgets per Decision #29) **plus** SEO assertion script (curl every storefront route in the preview deploy and grep for `<h1>`, `<meta name="description">`, `alternates.canonical`, JSON-LD `@type`) |
| Main | All PR checks + integration tests against a real DB + deployment |

- Cache: Turborepo remote cache keyed on package hash.
- Branch protection: PRs require 1 review, all checks green, rebase-only (no merge commits).
- **Storefront performance gate (Decision #29):** Lighthouse CI fails the PR when P75 LCP regresses by > 200 ms, CLS by > 0.05, or any of LCP > 2.5 s / INP > 200 ms / CLS > 0.10 / TTFB > 800 ms is breached. Configured in `.github/workflows/lighthouse.yml`.
- **Storefront SEO gate (§ 13a):** the SEO assertion script fails the PR when any storefront route ships with a missing/duplicate `<title>`, missing `meta description`, missing `alternates.canonical`, or page-type without its required JSON-LD block.

---

## § 30 Deployment & Versioning `[DECIDE]`

- `@repo/*` packages are **internal** (`workspace:*`) — never published.
- The `main` branch is what's deployed. Preview deploys per PR.
- Schema migrations run via Drizzle Kit before app startup. Breaking migrations gated by a feature flag.
- Mobile/external clients pin to a specific tRPC version (§ 19); deprecation warnings logged for 90 days before removal.

---

## § 31 Telemetry & Tracing

§ 8 covers structured logs. Distributed tracing lives in `packages/telemetry/src/telemetry-service.ts`.

- Every tRPC procedure is auto-instrumented with a span.
- Service methods may add child spans: `withSpan("ContactService.getAll", async () => { ... })`.
- Span attributes always include `requestId`, plus `userId` and `tenantId` when present.

Backend: `[DECIDE — Sentry / OTLP / Honeycomb / Datadog]` — tracked as D-13 in § 10a.

---

## § 31a Metrics & SLOs

Logs (§ 8, § 22) tell you *what happened*. Traces (§ 31) tell you *where time went*. Neither answers "what's the p95 latency on `contact.list`?" — that's metrics.

### The four signals

Every API app exports the following metrics via OpenTelemetry meters. Default scrape: Prometheus exposition at `/metrics` (auth-gated). Switch to OTLP push when D-13 lands.

| Metric | Type | Labels | What it answers |
|--------|------|--------|------------------|
| `http_requests_total` | counter | `method`, `route`, `status` | Rate (R of RED) |
| `http_request_duration_seconds` | histogram | `method`, `route`, `status` | Duration (D of RED), p50/p95/p99 |
| `trpc_procedure_duration_seconds` | histogram | `procedure`, `success` | Per-procedure latency |
| `service_method_errors_total` | counter | `service`, `method`, `code` | Errors (E of RED) — increments on every `logger.error` from a Service |
| `db_query_duration_seconds` | histogram | `service`, `query_kind` | DB saturation indicator |
| `queue_jobs_total` | counter | `job_name`, `status` (`enqueued` / `succeeded` / `failed` / `dlq`) | Background-job throughput (§ 18) |

`route` and `procedure` labels are **low-cardinality** — never path params, never user IDs.

### SLOs

Per app, declare the SLI/SLO at the top of the app's README:

| SLI | SLO target | Window |
|-----|-----------|--------|
| Availability — successful response rate on `/api/*` | 99.5% (internal admin), 99.9% (storefront / checkout) | 30-day rolling |
| Latency — p95 of `http_request_duration_seconds` on user-visible routes | < 500 ms (admin), < 200 ms (storefront read) | 30-day rolling |

**Error budget** = `1 − SLO`. When the budget is exhausted, non-critical deploys pause until it recovers. Critical fixes (security, P1 bugs) always ship.

### Wiring

```ts
// EXAMPLE — packages/telemetry/src/metrics.ts
import { metrics } from "@opentelemetry/api";

const meter = metrics.getMeter("@omnisuite/api");

export const httpRequestsTotal = meter.createCounter("http_requests_total");
export const httpRequestDuration = meter.createHistogram("http_request_duration_seconds", {
  unit:        "s",
  description: "HTTP request latency by route and status",
});
```

The request-logging middleware (§ 7a) records both the counter and the histogram on every request — same span as the structured log line.

### What never to do

- Don't add high-cardinality labels (user IDs, request IDs, raw paths). Use traces (§ 31) for that.
- Don't expose `/metrics` publicly — auth-gate it.
- Don't measure latency in the application layer if a sidecar / proxy already does so (avoid double-counting).

---

## § 32 Rate-Limit Response Handling

### Server side

429 responses MUST carry:

- HTTP `Retry-After: <seconds>` header (mandatory — clients respect the header, not a JSON field).
- HTTP `X-RateLimit-Limit: <max>`, `X-RateLimit-Remaining: 0`, `X-RateLimit-Reset: <unix-seconds>` headers on every response (not just 429s), so clients can back off proactively.
- Body: `FailedDTO` with code 429 and `error: { retryAfter: number }` for parity with the wire contract (§ 5a).

### Quota tiers

| Tier | Default limit | Override |
|------|---------------|----------|
| Per-IP (unauthenticated) | 60 req / min | Public routes only — login, signup |
| Per-user (authenticated) | 600 req / min | Default for `safeProc` and authed REST routes |
| Per-tenant (when applicable) | 6000 req / min | Aggregated across users in the same tenant |
| Per-endpoint (sensitive) | 10 req / min | Auth endpoints, password reset, account creation |

The strictest applicable limit wins. Service-token bypass (§ 7a) is exempt from per-user but NOT from per-tenant.

### Client side

- `_view.tsx` shows a toast: `t("rateLimit.tryAgainIn", { seconds: result.error.retryAfter })`.
- Repos do **not** auto-retry on 429 — that's the user's choice.
- Background jobs (§ 18) DO auto-retry on 429 with exponential backoff, capped at 5 attempts.

---

## § 33 Stale Data on Errors

§ 12.2 covers stale data during refetch. After a **write** fails:

- Optimistic UI rolls back to pre-write state.
- Toast shows a translated key, not the raw `result.message`.
- Form preserves user input — never auto-clear after a server error.
- The list refetches on next focus to surface any partial server state.

---

## § 34 RepoProvider

Some apps include a `RepoProvider` analogous to `PresenterProvider` — used by tests, by data-export scripts, and by code that needs Repo access without Presenter wrapping.

```ts
// EXAMPLE — lib/RepoProvider.ts
import type { ContactRepo } from "./contacts/repositories/contact.repo";
import { ContactHttpRepo }  from "./contacts/repositories/contact.http.repo";

export class RepoProvider {
  private static _contact?: ContactRepo;

  static get contactRepo(): ContactRepo {
    return (this._contact ??= new ContactHttpRepo());
  }
}
```

Usage is rare. Prefer Presenters everywhere a UI consumes data; reach for `RepoProvider` only when there's no presentation layer (data exports, prefetch hooks).

---

### § 35 Verification Checklist

Before opening a PR:

- [ ] No `I`-prefixed interfaces in new files
- [ ] Lib `.ts` files follow `<feature>.<role>.ts` naming
- [ ] React `.tsx` component files use PascalCase
- [ ] Classes are strategy-named (`*HttpRepo`, `*TRPCRepo`, `*HttpPresenter`, `*FakeRepo`)
- [ ] No `enum` — uses `as const` + union
- [ ] No `T`-prefixed type aliases
- [ ] No `console.*`
- [ ] All async Repo/Presenter/Service methods accept `signal?: AbortSignal` (optional — Decision #28)
- [ ] No `new AbortController()` outside the four canonical files (§ 7c) — components use `usePresenterQuery` / `usePresenterMutation` / `useDebouncedPresenterCheck`; tests omit `signal` or use `AbortSignal.abort()` / `AbortSignal.timeout(ms)`
- [ ] No direct fetch/axios calls in components or hooks
- [ ] `DTO<T>` returned from Repo, Presenter, and Service — lists use `DTO<Paginated<T>>` (no `PAGINATED_DTO<T>` in new code — Decision #30)
- [ ] New shared types in `packages/models/` (interim: `packages/features/**/models/` until `@repo/models` exists)
- [ ] No `../../` relative imports — all cross-folder imports use a path alias
- [ ] No logic in `page.tsx` / `_view.tsx` / `_form.tsx` — logic lives in Utils
- [ ] No non-null assertions (`!`) — narrow with `if` or `?.`
- [ ] No barrel `index.ts` in `lib/<feature>/` — direct named imports only
- [ ] **Every form uses only Generic components — no raw `<input>`, `<select>`, `<button>`**
- [ ] **Every table uses `GenericTable` — no raw `<table>`, `<tr>`, `<td>`**
- [ ] **No hardcoded colours — all colours from ThemeProvider / Tailwind semantic tokens**
- [ ] Column definitions come from `Utils.COLUMNS`, not inline
- [ ] `@trpc/react-query` NOT used — vanilla `@trpc/client` only
- [ ] All `*TRPCRepo` classes receive `TRPCProvider` via constructor
- [ ] All domain tRPC procedures use `safeProc`, not `authedProc` directly
- [ ] `trpcErr` imported from `@/lib/api/trpc`, not re-declared in the repo
- [ ] All new Services log `logger.error` before every failure DTO return
- [ ] DTO helpers (`ok`, `created`, `notFound`, `serverError`) used — no hand-rolled literal objects
- [ ] Async validation: debounced, abortable, re-validated on submit
- [ ] All user-visible strings use translation keys (no hardcoded English)
- [ ] App-level `.env` loaded with `{ override: true }`
- [ ] REST 429 responses include `Retry-After` and `X-RateLimit-*` headers (§ 32)
- [ ] POST endpoints that trigger external side effects accept `Idempotency-Key` (§ 17a)
- [ ] List queries that need joined data use Drizzle relational queries — no per-row follow-up (§ 7b)
- [ ] tRPC procedure inputs are wrapped in `z.object({...})` — no bare scalars (§ 7)
- [ ] New `Generic*` component ships with an axe-core test assertion (§ 28)
- [ ] **Storefront** route exports `generateMetadata` with `title` / `description` / canonical URL / OG image (§ 13a)
- [ ] **Storefront** indexable pages emit JSON-LD via the `JsonLd` component — `Product` / `BreadcrumbList` / etc. as appropriate (§ 13a)
- [ ] **Storefront** images use `next/image` with explicit `width` + `height`; above-the-fold uses `priority` (§ 13a)
- [ ] **Storefront** `sitemap.ts` / `robots.ts` reflect this route if indexable; never both `noindex` and listed in sitemap (§ 13a)
- [ ] **Admin** routes set `X-Robots-Tag: noindex, nofollow` in routing middleware (§ 13a)
- [ ] **Storefront** CWV budgets met — P75 mobile LCP ≤ 2.5s, INP ≤ 200ms, CLS ≤ 0.10 (Lighthouse CI green) (§ 13a, Decision #29)
- [ ] `tsc --noEmit` passes with zero errors

---
