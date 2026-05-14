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

**Toolchain:** Workspaces use **Bun** (`packageManager` + scripts). Prefer `bun add --filter <packageName> <dep>` (not `pnpm`) when adding dependencies.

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
| 2 | No client-side state caching | Stale data causes silent bugs. Banned: React Query, SWR, `@trpc/react-query`, module-scoped server-state caches. **Allowed**: pure-function memoization, CDN caching, HTTP `Cache-Control` headers. |
| 3 | No optimistic UI on admin surfaces | Reduces state divergence. **Storefront exception**: customer-facing e-commerce surfaces may use optimistic UI (Decision #23). |
| 4 | Repos and Presenters return `DTO<T>` / `PAGINATED_DTO<T>` — never throw; every failure return MUST be preceded by `logger.error` | Uniform error handling + full observability |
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
import type { DTO, PAGINATED_DTO } from "@core/dto";
import type { ParsedContact, CreateContactDTO, ContactQueryDTO } from "@features/contacts/models/contacts.types";

export interface ContactRepo {
  getAll(query: ContactQueryDTO,                      signal: AbortSignal): Promise<PAGINATED_DTO<ParsedContact>>;
  getById(id: number,                                 signal: AbortSignal): Promise<DTO<ParsedContact>>;
  create(body: CreateContactDTO,                      signal: AbortSignal): Promise<DTO<ParsedContact>>;
  update(id: number, body: Partial<CreateContactDTO>, signal: AbortSignal): Promise<DTO<ParsedContact>>;
  remove(id: number,                                  signal: AbortSignal): Promise<DTO<null>>;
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
  getAll(query: ContactQueryDTO, signal: AbortSignal) {
    // FetchOptions has no `params` key — build the URL manually
    const p = new URLSearchParams();
    if (query.page)   p.append("page",   String(query.page));
    if (query.limit)  p.append("limit",  String(query.limit));
    if (query.search?.trim()) p.append("search", query.search.trim());
    return api.list<ParsedContact>(`${ENDPOINTS.contacts.list}?${p}`, { signal });
  }
  getById(id: number, signal: AbortSignal)                                 { return api.get<ParsedContact>(ENDPOINTS.contacts.byId(id), { signal }); }
  create(body: CreateContactDTO, signal: AbortSignal)                      { return api.post<ParsedContact>(ENDPOINTS.contacts.list, body, { signal }); }
  update(id: number, body: Partial<CreateContactDTO>, signal: AbortSignal) { return api.put<ParsedContact>(ENDPOINTS.contacts.byId(id), body, { signal }); }
  remove(id: number, signal: AbortSignal)                                  { return api.delete<null>(ENDPOINTS.contacts.byId(id), { signal }); }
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

  async getAll(query: ContactQueryDTO, signal: AbortSignal) {
    try { return ContactListDTO.parse(await this.client.contact.list.query(query, { signal })); }
    catch (err) { return trpcPaginatedErr(err); }
  }
  async getById(id: number, signal: AbortSignal) {
    try { return ContactDTO.parse(await this.client.contact.getById.query({ id }, { signal })); }
    catch (err) { return trpcErr(err); }
  }
  async create(body: CreateContactDTO, signal: AbortSignal) {
    try { return ContactDTO.parse(await this.client.contact.create.mutate({ body }, { signal })); }
    catch (err) { return trpcErr(err); }
  }
  async update(id: number, body: Partial<CreateContactDTO>, signal: AbortSignal) {
    try { return ContactDTO.parse(await this.client.contact.update.mutate({ id, body }, { signal })); }
    catch (err) { return trpcErr(err); }
  }
  async remove(id: number, signal: AbortSignal) {
    try { return ContactDTO.parse(await this.client.contact.remove.mutate({ id }, { signal })); }
    catch (err) { return trpcErr(err); }
  }
}
```

#### Frontend — Presenter interface & HTTP implementation

```ts
// lib/contacts/presenter/contact.presenter.ts  ← INTERFACE
import type { DTO, PAGINATED_DTO } from "@core/dto";
import type { ParsedContact, CreateContactDTO, ContactQueryDTO } from "@features/contacts/models/contacts.types";

export interface ContactPresenter {
  getAll(query: ContactQueryDTO,                      signal: AbortSignal): Promise<PAGINATED_DTO<ParsedContact>>;
  onSubmit(body: CreateContactDTO,                    signal: AbortSignal): Promise<DTO<ParsedContact>>;
  onUpdate(id: number, body: Partial<CreateContactDTO>, signal: AbortSignal): Promise<DTO<ParsedContact>>;
  onDelete(id: number,                                signal: AbortSignal): Promise<DTO<null>>;
  /** Used by async validation (§ 12.3) — add when email-uniqueness endpoint exists */
  checkEmailAvailable(email: string,                  signal: AbortSignal): Promise<DTO<{ available: boolean }>>;
}
```

```ts
// lib/contacts/presenter/contact.http.presenter.ts  ← IMPLEMENTATION
import type { ContactPresenter }  from "./contact.presenter";
import type { ContactRepo }       from "../repositories/contact.repo";

export class ContactHttpPresenter implements ContactPresenter {
  constructor(private readonly repo: ContactRepo) {}

  getAll(query: ContactQueryDTO, signal: AbortSignal)                      { return this.repo.getAll(query, signal); }
  onSubmit(body: CreateContactDTO, signal: AbortSignal)                    { return this.repo.create(body, signal); }
  onUpdate(id: number, body: Partial<CreateContactDTO>, signal: AbortSignal) { return this.repo.update(id, body, signal); }
  onDelete(id: number, signal: AbortSignal)                                { return this.repo.remove(id, signal); }
  checkEmailAvailable(email: string, signal: AbortSignal)                  { return this.repo.checkEmailAvailable(email, signal); }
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

Every Repo, Presenter, and Service method returns one of:

```ts
DTO<T>           // single item
PAGINATED_DTO<T> // paginated list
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

// Paginated variants — pagination fields are FLAT on the object, not nested
interface PaginatedSuccessDTO<T> {
  success:     true;
  code:        SUCCESS_CODES;
  message:     string | null;
  data:        T[];
  currentPage: number;
  limit:       number;
  total:       number;
  totalPages:  number;
}

interface PaginatedFailedDTO<E = unknown> {
  success:     false;
  code:        HANDLED_ERROR_CODES | UNHANDLED_ERROR_CODES;
  message:     string;
  data:        null;
  error:       E | null;
  currentPage: number;
  limit:       number;
  total:       number;
  totalPages:  number;
}

export type PAGINATED_DTO<T, E = unknown> = PaginatedSuccessDTO<T> | PaginatedFailedDTO<E>;
```

The discriminated union means TypeScript narrows `data` to `T` (non-null) whenever `success === true`.

### DTO raw builders (from `@core/dto`)

Use these directly when the helpers below don't cover your case:

| Builder | When to use |
|---------|-------------|
| `DTO.Success(data, code, message)` | Explicit success with a specific `DTO_CODE` |
| `DTO.HandledError(message, code, error?)` | Known 4xx errors (NOT_FOUND, BAD_REQUEST, etc.) |
| `DTO.UnhandledError(message, code, error?)` | 5xx / unexpected errors |
| `DTO.FromFailure(message, code, error?)` | When the code may be either handled OR unhandled (e.g. forwarding an error from a lower layer where you don't know which branch it is) |
| `DTO.FromHttpStatus(message, httpStatus, error?)` | When you only have a numeric HTTP status (e.g. in `trpcErr`) — maps ≥500 to `INTERNAL_SERVER_ERROR`, else `BAD_REQUEST` |
| `PAGINATED.Success(data, code, currentPage, limit, total, totalPages)` | Paginated success |
| `PAGINATED.HandledError(message, code, error?)` | Known 4xx on a list endpoint |
| `PAGINATED.UnhandledError(message, code, error?)` | 5xx on a list endpoint |
| `PAGINATED.FromFailure(message, code, error?)` | Paginated equivalent of `DTO.FromFailure` |

### DTO helpers (from `@core/dto/helpers`)

> **Setup required:** Create `packages/core/src/dto/helpers.ts`, add `"./dto/helpers"` to `packages/core/package.json` exports, and add `"@core/dto/helpers"` to `tsconfig.base.json` paths before using these imports.

Use these instead of hand-rolling literal objects. Each is a thin wrapper over the `DTO.*` / `PAGINATED.*` builders:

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

// Paginated success — note: currentPage NOT page
export interface PaginationMeta {
  currentPage: number;  // ← flat field — no nested `pagination` key
  limit:       number;
  total:       number;
  totalPages:  number;
}

export const okPaginated = <T>(data: T[], p: PaginationMeta): PAGINATED_DTO<T> =>
  PAGINATED.Success(data, DTO_CODE.SUCCESS, p.currentPage, p.limit, p.total, p.totalPages);

// Paginated failure — use when a list endpoint fails entirely
export const serverErrorPaginated = <E = unknown>(message = "Internal error", error: E | null = null): PAGINATED_DTO<never, E> =>
  PAGINATED.UnhandledError(message, DTO_CODE.INTERNAL_SERVER_ERROR, error);

export const notFoundPaginated = <E = unknown>(message = "Not found", error: E | null = null): PAGINATED_DTO<never, E> =>
  PAGINATED.HandledError(message, DTO_CODE.NOT_FOUND, error);
```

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

Every async Repo and Presenter method MUST accept `signal: AbortSignal` as last parameter.

```ts
// ✓ correct
async getAll(query: FeatureQueryDTO, signal: AbortSignal): Promise<PAGINATED_DTO<ParsedItem>>

// ✗ banned
async getAll(query: FeatureQueryDTO): Promise<PAGINATED_DTO<ParsedItem>>
```

### Optional vs Nullable rule

**Prefer `T | null` over `T?` (optional) except in query parameters and API inputs.**

Optional (`?:`) is appropriate only for:
- Query parameters (`{ page?: number }`)
- API request shapes (input DTOs)
- Function parameters where absence is semantically meaningful

For all other cases, use **nullable** (`T | null`) to make nullability explicit:

```ts
// ✓ correct — nullable for domain types
interface User {
  name: string;
  nickname: string | null;   // explicitly nullable
  email: string | null;
}

// ✓ correct — optional for query/API inputs only
interface UserQueryDTO {
  page?: number;
  limit?: number;
  search?: string;
}

// ✗ banned — optional in domain types creates ambiguity
interface User {
  name: string;
  nickname?: string;   // is this undefined or null? can't tell without docs
}
```

**Why**: Optional (`T?`) conflates "absent from object" with "present but null." Nullable (`T | null`) makes the intent clear: the field exists, its value is null. This prevents subtle bugs where a field is undefined instead of null.
```

**Why**: Optional (`T?`) conflates "absent from object" with "present but null." Nullable (`T | null`) makes the intent clear: the field exists, its value is null. This prevents subtle bugs where a field is undefined instead of null.

### Shared UI Components rule

**All generic UI components must live in the shared `packages/ui` package — never duplicated in individual apps.**

When adding a generic component (GenericInput, GenericButton, GenericTable, GenericModal, etc.):
- Check `packages/ui/` first — if it exists there, import from `@repo/ui`
- Only create app-local components for **feature-specific** UI (e.g., `ContactForm`, `OrderTable`)
- Never copy-paste generic components across apps — contribute to `@repo/ui` instead

```ts
// ✓ correct — import from shared package
import { GenericInput, GenericButton } from "@repo/ui";

// ✗ banned — duplicating generic components in app
import { GenericInput } from "@/components/generic/GenericInput";
```

**Why**: Duplicated generic components diverge over time, creating inconsistent UX and maintenance nightmares. A single source of truth in `@repo/ui` ensures consistency across all frontends.

### `@repo/ui-next` — UI-only package

The `@repo/ui-next` package contains **pure UI components only** — no business logic, no presenter calls, no app-specific dependencies.

**Banned in ui-next:**
- `PresenterProvider`, `cloudUploadPresenter`, or any presenter/service references
- `@telemetry/logger` or any telemetry
- `@/config/tenant` or any tenant-specific imports
- `@core/*`, `@features/*`, `@database/*`, `@providers/*`
- `@/` path aliases to app code

**Allowed in ui-next:**
- `@repo/ui-next/*` — self-references
- External libs: `react`, `lucide-react`, `clsx`, `tailwind-merge`
- Props that accept callbacks/handlers from the consuming app

```tsx
// ✓ CORRECT — upload handler injected via prop
export interface ImageUploaderProps {
  uploadHandler: (file: File) => Promise<string>;
}

// ✗ WRONG — hardcoded business logic
import { PresenterProvider } from "@/lib/PresenterProvider";
PresenterProvider.cloudUploadPresenter.uploadImage(file, { ... });
```

**Why**: UI packages should be framework-agnostic and theme-agnostic. Business logic lives in the consuming app, not in shared components.

### Import paths in `@repo/ui-next`

All imports within `@repo/ui-next` must use `@repo/ui-next/*` path aliases, not relative paths.

```tsx
// ✓ CORRECT — uses path alias
import { cn } from "@repo/ui-next/utils";
import { GenericButton } from "@repo/ui-next/GenericButton";

// ✗ WRONG — relative path
import { cn } from "./utils";
import { GenericButton } from "./GenericButton";
```

**Why**: Consistency with monorepo conventions. Path aliases make refactoring easier and make imports self-documenting.

### No barrel index.ts files

**Never create `index.ts` files that re-export everything from a folder.**

```ts
// ✗ banned — barrel re-export
export * from "./GenericButton";
export * from "./GenericInput";
export * from "./GenericTable";

// ✓ correct — direct named imports
import { GenericButton } from "@repo/ui-next/GenericButton";
import { GenericInput } from "@repo/ui-next/GenericInput";
```

**Why**: Barrel files hide the actual file structure, make imports non-deterministic, and slow down IDE tooling. Direct imports are explicit and tree-shakeable.

### Generic UI Components — CSS customization

All generic UI components in `@repo/ui-next` must accept CSS customization props that can be overridden from the consuming app (theme-studio).

**Required props for every component:**

```ts
interface CSSProps {
  className?: string;     // Additional CSS classes
  style?: React.CSSProperties; // Inline styles
}
```

**Optional text case props (for components displaying text):**

```ts
interface TextCaseProps {
  uppercase?: boolean;     // text-transform: uppercase
  lowercase?: boolean;     // text-transform: lowercase
  capitalize?: boolean;   // text-transform: capitalize
  normalCase?: boolean;    // text-transform: none (reset)
}
```

**Required prop patterns:**

| Component | Required props |
|-----------|---------------|
| GenericButton | `className`, `style`, text case props |
| GenericInput | `className`, `style`, `wrapperClassName` |
| GenericBadge | `className`, `style`, text case props |
| GenericTable | `className`, `style` for table wrapper |
| GenericModal | `className`, `style` for modal body |
| GenericCard | `className`, `style` |
| GenericSelect | `className`, `style` |

**Why**: Hardcoded styles prevent brand customization. Every generic component must accept `className` and `style` so the theme-studio can override via Tailwind config or custom CSS without modifying the package.

### Generic UI Components — CSS Variables (Theme Injection)

All generic UI components in `@repo/ui-next` must use CSS custom properties (`var(--color-*)`, `var(--shadow-*)`, `var(--radius-*)`) instead of hardcoded Tailwind color/shadow/radius classes. The consuming app (theme-studio) injects theme values via CSS custom properties on `:root`.

**CSS Variables to use:**

```css
/* Colors */
--color-background, --color-foreground
--color-card, --color-card-foreground
--color-primary, --color-primary-foreground
--color-secondary, --color-secondary-foreground
--color-muted, --color-muted-foreground
--color-accent, --color-accent-foreground
--color-destructive, --color-destructive-foreground
--color-success, --color-success-foreground
--color-warning, --color-warning-foreground
--color-border, --color-input, --color-ring
--color-sidebar, --color-sidebar-foreground
--color-table-header, --color-table-row-hover, --color-table-border

/* Radius */
--radius-sm, --radius-md, --radius-lg, --radius-xl, --radius-2xl

/* Shadows */
--shadow-card, --shadow-card-hover, --shadow-dropdown

/* Typography */
--font-sans, --font-mono, --font-size-base, --font-size-heading, --font-size-data
```

**How to use in components:**

```tsx
// ✓ CORRECT — uses CSS variable
<button className="bg-[var(--color-primary)] text-[var(--color-primary-foreground)]" />

// ✗ WRONG — hardcoded Tailwind class
<button className="bg-primary text-primary-foreground" />
```

**Why**: CSS variables enable theme injection without rebuilding the package. theme-studio's `ThemeProvider` applies theme config to CSS variables on `:root`, and all generic components automatically pick up the new values. No per-component props needed for colors/shadows/radius.

**Additional rule**: Components must still accept `className` and `style` for fine-grained overrides that go beyond the theme.

**Font sizes**: Use `--font-size-heading` for headings/titles (default: 16px) and `--font-size-data` for data/tabular content (default: 13px). The base font size `--font-size-base` (default: 14px) is for body text. All font sizes are uniform across the entire repo via theme injection.

---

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
| Service methods return `DTO<T>` / `PAGINATED_DTO<T>` — never throw | Same contract as Repos and Presenters |
| Every failure return MUST be preceded by `logger.error` | Law #4 — full observability of every server-side error |
| Use DTO helpers (`ok`, `created`, `notFound`, `serverError`, `okPaginated`) — never hand-roll literal objects | Consistency; helpers enforce the discriminated union shape |
| Services receive `user: ParsedAuthenticatedCoreuser` where needed | Auth context flows down from tRPC context, not re-fetched |
| Services import `@database/*` — no other layer may | Single point of DB access; enforced by ESLint boundaries |
| No business logic in tRPC routers — delegate to the service | Routers are thin: validate input, call service, return result |

### Service class pattern

```ts
// EXAMPLE — replace Contact with your domain
// packages/features/src/contacts/contact.service.ts
import type { DTO, PAGINATED_DTO }    from "@core/dto";
import { DTO_CODE, PAGINATED }        from "@core/dto";
import { ok, created, notFound, serverError, okPaginated } from "@core/dto/helpers";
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
  ): Promise<PAGINATED_DTO<ParsedContact>> {
    try {
      const page  = Math.max(1, query.page  ?? 1);
      const limit = Math.min(query.limit ?? 20, MAX_LIMIT);
      const rows  = await db.select().from(contacts).limit(limit).offset((page - 1) * limit);
      const total = await db.$count(contacts);
      return okPaginated(rows, { currentPage: page, limit, total, totalPages: Math.ceil(total / limit) });
    } catch (err) {
      logger.error({ error: err, userId: user.id }, "ContactService.getAll failed");
      return PAGINATED.UnhandledError("Failed to fetch contacts", DTO_CODE.INTERNAL_SERVER_ERROR, err);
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

### Checklist — adding a new DTO

- [ ] Create `packages/models/src/<domain>/<feature>/`
- [ ] Write `<feature>.types.ts` with JSDoc on every export
- [ ] Write `<feature>.schema.ts` with `satisfies z.ZodType<T>`
- [ ] Add branded primitive if new ID type needed
- [ ] Export from domain index and package root `index.ts`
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
| 8 | 2025 | AbortSignal on every async method | Prevents memory leaks and zombie requests during navigation | React Concurrent becomes standard |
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
| Methods missing `signal: AbortSignal` | Add signal param | Medium |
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
import { GenericTable }                     from "@/components/generic/GenericTable";
import { GenericConfirmDialog }             from "@/components/generic/GenericConfirmDialog";
import { TableSearchBar }                   from "@/components/generic/TableSearchBar";
import { showSuccessToast, showErrorToast } from "@/lib/toast";
import { ContactUtils }                     from "@/lib/contacts/utils/contact.utils";
import type { ParsedContactListing }        from "@features/contacts/models/contacts.types";

const COLUMNS = ContactUtils.COLUMNS;

export default function ContactsView() {
  const t                             = useTranslations("contacts");
  const [rows,       setRows]       = useState<ParsedContactListing[]>([]);
  const [loading,    setLoading]    = useState(true);
  const [deleteId,   setDeleteId]   = useState<number | null>(null);
  const [deleteOpen, setDeleteOpen] = useState(false);

  useEffect(() => {
    const ctrl = new AbortController();
    PresenterProvider.contactPresenter
      .getAll({}, ctrl.signal)
      .then(dto => {
        if (!dto.success) { showErrorToast(dto.message); return; }
        setRows(dto.data);  // discriminated union: data is T[] here, never null
      })
      .finally(() => setLoading(false));
    return () => ctrl.abort();
  }, []);

  return (
    <>
      <TableSearchBar filters={ContactUtils.STATUS_FILTERS} />
      <GenericTable
        rows={rows}
        columns={COLUMNS}
        loading={loading}
        onDelete={(id) => { setDeleteId(id); setDeleteOpen(true); }}
      />
      <GenericConfirmDialog
        open={deleteOpen}
        onConfirm={() => {
          if (deleteId === null) return;
          const ctrl = new AbortController();
          PresenterProvider.contactPresenter
            .onDelete(deleteId, ctrl.signal)
            .then(dto => {
              if (!dto.success) { showErrorToast(dto.message); return; }
              showSuccessToast(t("deleted"));  // translation key
              setRows(rows.filter(r => r.id !== deleteId));
              setDeleteOpen(false);
            });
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
import { useState, useEffect, useRef }      from "react";
import { useRouter }                        from "next/navigation";
import { useTranslations }                  from "next-intl";
import { PresenterProvider }                from "@/lib/PresenterProvider";
import { GenericInput }                     from "@/components/generic/GenericInput";
import { GenericSelect }                    from "@/components/generic/GenericSelect";
import { GenericButton }                    from "@/components/generic/GenericButton";
import { showSuccessToast, showErrorToast } from "@/lib/toast";
import { ContactUtils }                     from "@/lib/contacts/utils/contact.utils";
import type { ParsedContact, ContactFormState } from "@features/contacts/models/contacts.types";

export default function ContactForm({ initial }: { initial?: ParsedContact }) {
  const router        = useRouter();
  const t             = useTranslations("contacts");
  const submitCtrlRef = useRef<AbortController | null>(null);
  // useRef (not useState) so aborting on unmount never triggers a re-render
  useEffect(() => () => { submitCtrlRef.current?.abort(); }, []);

  const [form,   setForm]   = useState<ContactFormState>(ContactUtils.toFormDefaults(initial));
  const [errors, setErrors] = useState<Record<string, string>>({});
  const [saving, setSaving] = useState(false);

  return (
    <form onSubmit={(e) => {
      e.preventDefault();
      const errs = ContactUtils.validate(form);
      if (Object.keys(errs).length) { setErrors(errs); return; }
      setSaving(true);
      submitCtrlRef.current?.abort();
      const ctrl = new AbortController();
      submitCtrlRef.current = ctrl;
      const call = initial
        ? PresenterProvider.contactPresenter.onUpdate(initial.id, form, ctrl.signal)
        : PresenterProvider.contactPresenter.onSubmit(form, ctrl.signal);
      call.then(dto => {
        if (!dto.success) { showErrorToast(dto.message); return; }
        showSuccessToast(t(initial ? "updated" : "created"));  // translation key
        router.push("/contacts");
      }).finally(() => setSaving(false));
    }}>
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
      <GenericButton type="submit" loading={saving}>Save</GenericButton>
    </form>
  );
}
```

---

### § 12.1 Testing

**Test runner:** Bun's built-in test runner (`bun test`). No Jest, no Vitest.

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
  getAll  = async (_q: ContactQueryDTO, _s: AbortSignal) =>
    okPaginated([mockContact], { currentPage: 1, limit: 20, total: 1, totalPages: 1 });
  getById = async (_id: number, _s: AbortSignal) => ok(mockContact);
  create  = async (_b: CreateContactDTO, _s: AbortSignal) => created(mockContact);
  update  = async (_id: number, _b: Partial<CreateContactDTO>, _s: AbortSignal) => ok(mockContact);
  remove  = async (_id: number, _s: AbortSignal) => ok(null as null);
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
  const signal    = new AbortController().signal;

  it("getAll delegates to repo and returns paginated DTO", async () => {
    const dto = await presenter.getAll({}, signal);
    expect(dto.success).toBe(true);
    if (dto.success) expect(dto.data.length).toBeGreaterThanOrEqual(0);
  });

  it("onSubmit delegates to repo.create", async () => {
    const body: CreateContactDTO = { first_name: "Ada", last_name: "", email: "ada@example.com", status: "active" };
    const dto = await presenter.onSubmit(body, signal);
    expect(dto.success).toBe(true);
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

For fields that require server-side checking (e.g. email uniqueness), add a `validateAsync` static method to the feature's Utils class:

```ts
// EXAMPLE — replace Contact with your domain
// lib/<feature>/utils/<feature>.utils.ts
static async validateAsync(
  form:      FeatureFormState,
  presenter: FeaturePresenter,
  signal:    AbortSignal,
): Promise<Record<string, string>> {
  const syncErrors = FeatureUtils.validate(form);
  if (Object.keys(syncErrors).length) return syncErrors;

  // Call the async-check method defined on the Presenter (e.g. checkEmailAvailable)
  const dto = await presenter.checkEmailAvailable(form.email, signal);
  if (!dto.success) return { _form: dto.message };
  if (!dto.data.available) return { email: "validation.emailTaken" };
  return {};
}
```

Rules:
- **Debounce** each on-blur async check by **300ms** (use `setTimeout`/`clearTimeout` — no library needed).
- **Abort on re-type**: pass a fresh `AbortSignal` each time; cancel the previous call.
- **Re-validate on submit**: never skip async validation on the final submit call.
- **Show "checking..." state**: set a `validating` boolean while the async call is in-flight.
- Async validators return translation keys (e.g. `"validation.emailTaken"`) — not raw English strings (see § 13).

**Debounce + abort wiring in `_form.tsx`:**

```tsx
const asyncCtrlRef  = useRef<AbortController | null>(null);
const debounceRef   = useRef<ReturnType<typeof setTimeout> | null>(null);
const [validating, setValidating] = useState(false);

const handleEmailBlur = () => {
  if (debounceRef.current) clearTimeout(debounceRef.current);
  asyncCtrlRef.current?.abort();
  debounceRef.current = setTimeout(async () => {
    const ctrl = new AbortController();
    asyncCtrlRef.current = ctrl;
    setValidating(true);
    const errs = await FeatureUtils.validateAsync(form, PresenterProvider.featurePresenter, ctrl.signal);
    setValidating(false);
    if (!ctrl.signal.aborted) setErrors(errs);
  }, 300);
};
```

---

### REST API Layer

Used for features not yet migrated to tRPC.

```ts
// lib/api/client.ts
export const api = {
  get:    <T>(url: string, opts?: FetchOptions) => Promise<DTO<T>>,
  list:   <T>(url: string, opts?: FetchOptions) => Promise<PAGINATED_DTO<T>>,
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
      ],
      "no-console": "error",
      "no-restricted-imports": [
        "error",
        { patterns: [{ regex: "^\\.\\./\\.\\./", message: "Use a path alias instead of ../../" }] },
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

```tsx
// EXAMPLE — replace featurePresenter with your presenter getter
useEffect(() => {
  const controller = new AbortController();
  PresenterProvider.featurePresenter
    .getAll({}, controller.signal)
    .then(dto => {
      if (!dto.success) { setError(dto.message); return; }
      setData(dto.data);
    });
  return () => controller.abort();
}, []);
```

- Every `useEffect` with async work creates an `AbortController`
- Cleanup MUST call `controller.abort()`
- Check `dto.success` before accessing `dto.data`
- Never `await` inside `useEffect` — use `.then()`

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

When a tRPC procedure's input/output shape changes incompatibly, old mobile clients and stale browser tabs break.

### Rule

**Procedure inputs are append-only by default. Breaking changes require a versioned procedure beside the old one.**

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

`PAGINATED_DTO<T>` is offset/limit. This is the default and works for most lists.

### When to switch to cursor `[DECIDE — confirm]`

Use cursor pagination when **any** are true:
- The list has > 100k rows.
- New rows arrive faster than a user pages through (skipping/duplicates).
- The list is ordered by a non-unique field (offset becomes unstable).

Use offset/limit otherwise — it's simpler, supports "jump to page N", and the UX is more familiar.

### Cursor DTO shape `[TARGET — not yet implemented]`

```ts
// EXAMPLE — additive, not a replacement
export interface CursorSuccessDTO<T> {
  success:    true;
  code:       SUCCESS_CODES;
  message:    string | null;
  data:       T[];
  nextCursor: string | null;  // opaque; null = end of list
}
```

`PAGINATED_DTO<T>` (offset) and `CURSOR_DTO<T>` (cursor) coexist. The Service decides per endpoint.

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
  if (!result.success) throw new Error(result.message);  // error.tsx boundary handles
  return <ContactList initialData={result.data} pagination={{
    currentPage: result.currentPage, limit: result.limit, total: result.total, totalPages: result.totalPages,
  }} />;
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

### What never to do

- Don't import a Presenter from a Server Component — Presenters expect a browser environment.
- Don't import `useState` or any React hook into a Server Component.
- Don't pass a `Service` instance through props — Server Components run once on the server; pass plain data to Client Components.

---

## § 28 Accessibility Baseline

Every Generic component meets WCAG 2.1 AA:

- **Keyboard:** all interactive elements reachable by Tab; visible focus ring (theme token, never `outline: none`).
- **Screen readers:** every input has a `<label>`; every icon-only button has `aria-label`.
- **Modals:** trap focus while open; restore focus to the trigger on close.
- **Contrast:** ≥ 4.5:1 body text, ≥ 3:1 large text and UI components.
- **Form errors:** announced via `aria-live="polite"`, associated to inputs via `aria-describedby`.

A11y is enforced by `eslint-plugin-jsx-a11y`. Don't disable rules without a written justification in the surrounding comment.

---

## § 29 CI Pipeline `[DECIDE — confirm matches reality]`

| Trigger | Required checks |
|---------|----------------|
| PR | `tsc --noEmit`, `eslint`, `vitest run`, `next build` for affected frontend apps, `turbo build` for affected packages |
| Main | All PR checks + integration tests against a real DB + deployment |

- Cache: Turborepo remote cache keyed on package hash.
- Branch protection: PRs require 1 review, all checks green, rebase-only (no merge commits).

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

Backend: `[DECIDE — Sentry / OTLP / Honeycomb / Datadog]`.

---

## § 32 Rate-Limit Response Handling

**Server side:** rate limits return a `FailedDTO` with HTTP 429 (extend `DTO_CODE` if not present). Body includes `retryAfter: number` (seconds).

**Client side:**
- `_view.tsx` shows a toast: `t("rateLimit.tryAgainIn", { seconds: result.error.retryAfter })`.
- Repos do **not** auto-retry on 429 — that's the user's choice.
- Background jobs (§ 18) DO auto-retry on 429 with backoff.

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
- [ ] All async Repo/Presenter methods accept `signal: AbortSignal`
- [ ] No direct fetch/axios calls in components or hooks
- [ ] `DTO<T>` / `PAGINATED_DTO<T>` returned from Repo and Presenter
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
- [ ] `tsc --noEmit` passes with zero errors

---
