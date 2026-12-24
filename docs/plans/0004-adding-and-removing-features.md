# Adding and removing features Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

Status: planned (2026-12-21). Branch `docs/feature-guide`, one PR into `dev`.

**Goal:** A developer or agent can add a feature, or remove the `testresult` example, by following one guide, without reading the whole codebase.

**Architecture:** Docs only. Add `docs/features.md` with two recipes: copy `testresult` for a new feature, and delete it cleanly. Link it from `AGENTS.md` and `README.md`. To prove the removal recipe works, follow it once in a throwaway worktree.

**Tech Stack:** Spring Boot 3.5, Java 21, Flyway, Testcontainers. Run Maven only through `./mvnw` and `make`.

**Spec:** the user's request of 2026-12-21. The FastAPI boilerplate was easy to use and understand. The user wants its good ideas applied here.

## Why (findings)

This repo already has most of what makes the FastAPI boilerplate easy. `AGENTS.md` has a layout map, a commands table, a definition of done and forbidden shortcuts. `docs/` has one guide per topic, and the code is organized by feature. Two FastAPI ideas are still missing:

1. **"Where to put new code" as a recipe.** FastAPI's `project-structure.md` names the files a new module needs. Here, `docs/architecture.md` describes the feature layout but gives no step-by-step for adding a feature.
2. **Removable examples.** FastAPI deletes a whole feature with its routes, models, settings and tests. Here, the `testresult` example leaks into shared tests: `common/ErrorHandlingIT`, `security/SecurityIT` and `user/UserAdminIT` call `/api/v1/test-results`. Deleting the package breaks the build, and nothing lists what else depends on it.

Not adopted: FastAPI's wiring package, removal-drill CI and `bp` CLI. This repo has 6 features and one example. A guide plus one manual drill covers it. AGENTS.md also forbids "Adding a framework or tool because another repo has it".

This repo has no UI, so the user's design-sameness problem is fixed in the Next.js repo, not here.

## Global Constraints

- Never edit, rename or delete an applied migration (`V1`–`V5`). Removing a table takes a new `V{next}__*.sql` migration.
- `ddl-auto` stays `validate`.
- Do not weaken checks: no `-DskipTests`, no `@Disabled`, no deleted assertions.
- Commits follow Conventional Commits with a scope where it fits, for example `docs(features): ...`.

## Review Focus

1. **The removal recipe misses a file that references `testresult`.** Expected: following the recipe gives a green `./mvnw verify`. Task 2 runs it.
2. **A new feature's endpoints are public by accident.** Expected: the guide says `anyRequest().authenticated()` covers new paths, and that any `permitAll()` matcher needs a `SecurityIT` case. Task 1 adds this to the guide.
3. **A new owner-scoped feature returns 403 for another user's row.** Expected: 404, as `testresult` does with `findByIdAndOwnerEmail`. Task 1 adds this to the guide.
4. **A copied entity drifts from its migration.** Expected: `ddl-auto: validate` fails at startup, and `*IT` tests catch it. Task 1 names this check.
5. **The guide goes stale when `testresult` changes.** Expected: the guide names only stable files (package, migration, IT, docs), not line numbers. Task 1 follows this rule.

---

### Task 1: Write `docs/features.md` and link it

**Files:**
- Create: `docs/features.md`
- Modify: `AGENTS.md` (the "Deeper guides" line)
- Modify: `README.md` (`## Documentation` list)

**Interfaces:**
- Produces: `docs/features.md` with the sections `## Add a feature` and `## Remove the testresult example`. Task 2 follows the second section word for word.

- [ ] **Step 1: Write `docs/features.md` with `## Add a feature`**

Use `testresult` as the template. Content to pin, in this order:
1. Package `src/main/java/com/example/boilerplate/<feature>/`: entity (extends `AuditableEntity`), repository, service (`@Transactional`, business rules), controller (`@Valid`, returns only `dto/` records), and `dto/` request and response records.
2. Migration `src/main/resources/db/migration/V{next}__add_<table>.sql`. Today `next` is `6`. The entity must match it, because `ddl-auto: validate` fails at startup otherwise.
3. Errors: throw `NotFoundException` / `ConflictException`, or add an exception and map it in `GlobalExceptionHandler`.
4. Owner-scoped data: repository methods filter by owner email (`findByIdAndOwnerEmail`). Another user's row returns 404.
5. Security: new `/api/v1/**` paths need a token by default (`anyRequest().authenticated()` in `SecurityConfig`). Adding `permitAll()` or `hasRole` needs a `SecurityIT` case.
6. Tests: `src/test/java/.../<feature>/<Feature>IT.java` extending `AbstractIntegrationTest`, covering create/read/update/delete, validation 400s and the other-owner 404. Add a `*Test` for logic that needs no Spring context.
7. Docs: an endpoint section in `docs/api.md`; the feature list in `docs/architecture.md` "Feature layout" and the `AGENTS.md` layout block.
8. Done when `make verify` passes.

- [ ] **Step 2: Add `## Remove the testresult example` to `docs/features.md`**

Content to pin:
1. Delete `src/main/java/com/example/boilerplate/testresult/` and `src/test/java/com/example/boilerplate/testresult/`.
2. Add `V{next}__drop_test_results.sql` containing `DROP TABLE test_results;`. Keep `V4__add_test_results.sql`: applied migrations are immutable.
3. Point the shared tests that use `/api/v1/test-results` at another authenticated endpoint, for example `/api/v1/files` or your own feature: `common/ErrorHandlingIT`, `security/SecurityIT`, `user/UserAdminIT`. Keep every assertion's intent (error shape, 401/404 behaviour, user-deletion cascade).
4. Remove the `testresult` mentions from `docs/api.md`, `docs/architecture.md`, `docs/database.md`, `docs/testing.md`, `AGENTS.md` and `README.md`.
5. Find leftovers: `git grep -n -i -E "testresult|test-results|test_results" -- . ":!src/main/resources/db/migration/V4__add_test_results.sql" ":!docs/plans/"`. Expected: only the new drop migration.
6. Done when `make verify` passes.

- [ ] **Step 3: Link the guide**

In `AGENTS.md`, add `[features](docs/features.md)` as the first entry of the "Deeper guides" line. In `README.md`, add a `docs/features.md` entry to the `## Documentation` list, with the description "add a feature, remove the example".

- [ ] **Step 4: Verify the links resolve**

Run: `git grep -n "docs/features.md" -- AGENTS.md README.md`
Expected: one match in each file.

- [ ] **Step 5: Commit**

```bash
git add docs/features.md AGENTS.md README.md
git commit -m "docs(features): add recipes for adding a feature and removing the testresult example"
```

---

### Task 2: Removal drill (proves Task 1's recipe)

This commits nothing. It checks that `## Remove the testresult example` is complete.

**Files:** none committed.

- [ ] **Step 1: Make a throwaway worktree**

Run: `git worktree add ../spring-removal-drill -b tmp/removal-drill`
Expected: the folder exists, containing the Task 1 commit.

- [ ] **Step 2: In that folder, follow `docs/features.md` § Remove the testresult example, steps 1–5 exactly**

Do no fix that the guide does not describe. When something is missing, note it.

- [ ] **Step 3: Run the full check** (Docker running)

Run: `./mvnw verify`
Expected: `BUILD SUCCESS`. If it fails, or Step 2 needed an unlisted fix, add the missing item to `docs/features.md` on `docs/feature-guide`, commit `docs(features): ...`, and repeat from Step 1.

- [ ] **Step 4: Remove the worktree** (from the main checkout)

Run: `git worktree remove --force ../spring-removal-drill; git branch -D tmp/removal-drill`
Expected: `git worktree list` shows only the main checkout.
