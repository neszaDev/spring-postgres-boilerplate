# Features

How to add a feature, and how to remove the `testresult` example once you no longer need it.
`testresult` is the template: an owner-scoped CRUD feature with one table, written the way the
rest of the codebase expects. See [architecture](architecture.md) for why it is shaped this way.

## Add a feature

Copy `testresult` and rename; if you removed it, copy `file` instead. A feature `<feature>`
with table `<table>` needs:

1. **Package** `src/main/java/com/example/boilerplate/<feature>/`:
   - entity: extends `AuditableEntity`
   - repository: Spring Data interface
   - service: owns `@Transactional` and the business rules
   - controller: validates with `@Valid` and returns only `dto/` records, never the entity
   - `dto/`: request and response records
2. **Migration** `src/main/resources/db/migration/V{next}__add_<table>.sql`. With `V1` to `V5`
   applied, `next` is `6`. The entity must match the migration: `ddl-auto: validate` stops the
   app at startup when they differ, and every `*IT` fails with it. An owner column is
   `owner_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE`, as in `V4` and `V5`:
   deleting a user deletes their rows, and without the cascade the admin delete fails. Data
   kept outside the database (files, external records) is removed by listening for
   `UserDeletionEvent` after commit, as `FileService.deleteFilesOf` does.
3. **Errors**: throw `NotFoundException` or `ConflictException`, or add an exception and map it
   in `GlobalExceptionHandler`. Every error response uses the `ApiError` shape.
4. **Owner-scoped data**: every repository method filters by owner email, as
   `findByIdAndOwnerEmail` and `findByOwnerEmail` do. Another user's row is a 404, not a 403.
5. **Security**: new `/api/v1/**` paths need a token by default (`anyRequest().authenticated()`
   in `SecurityConfig`). Adding a `permitAll()` or `hasRole` matcher needs a `SecurityIT` case.
6. **Tests**: `src/test/java/com/example/boilerplate/<feature>/<Feature>IT.java`, extending
   `support/AbstractIntegrationTest`. Cover create, read, update and delete, validation 400s,
   and the other-owner 404. Add a `*Test` for logic that needs no Spring context.
7. **Docs**: an endpoint section in [api.md](api.md); the feature in the "Feature layout"
   list of [architecture.md](architecture.md) and in the `AGENTS.md` layout block.
8. Frontend: regenerate types in [nextjs-boilerplate](https://github.com/neszaDev/nextjs-boilerplate) (`make api-types`) and follow its docs/features.md → Add a feature.
9. **Done** when `make verify` passes.

## Remove the testresult example

1. Delete `src/main/java/com/example/boilerplate/testresult/` and
   `src/test/java/com/example/boilerplate/testresult/`.
2. Add `src/main/resources/db/migration/V{next}__drop_test_results.sql` containing
   `DROP TABLE test_results;`. Keep `V4__add_test_results.sql`: applied migrations are immutable.
3. Three shared tests use `/api/v1/test-results` as a convenient authenticated endpoint. Point
   each at another endpoint with the same shape, and keep what each assertion proves:
   - `common/ErrorHandlingIT`: client mistakes give 400 or 405, never 500: an out-of-range
     `size` query parameter, a non-numeric path id, a malformed JSON body, an unsupported
     method. It needs a paged `GET`, a `GET /{id}` and a JSON `POST`. `/api/v1/files` has the
     first two and answers `PUT` with 405; its upload is multipart, so for the malformed-JSON
     case use your own feature or `POST /api/v1/auth/login`.
   - `security/SecurityIT`: a protected path without a token is a 401. Any authenticated
     path works, such as `/api/v1/files`.
   - `user/UserAdminIT`: deleting a user deletes the rows they own. Create an owned row
     through another feature first, such as a file upload to `/api/v1/files`.
4. Remove the `testresult` mentions from [api.md](api.md), [architecture.md](architecture.md),
   [testing.md](testing.md), `AGENTS.md`, `README.md` and the comment above the
   `maven-surefire-plugin` in `pom.xml`. In [database.md](database.md), keep the `V4` row (it is history)
   and add a row for the drop migration.
5. Stage everything (`git add -A`; `git grep` skips untracked files), then find leftovers:

   ```sh
   git grep -n -i -E "testresult|test-results|test_results" -- . \
     ":!src/main/resources/db/migration/V4__add_test_results.sql" ":!docs/plans/" ":!docs/features.md"
   ```

   Expected: only the drop migration and the `V4` and drop rows in `docs/database.md`.
6. Frontend: remove the matching slice with nextjs-boilerplate's docs/features.md → Remove the test-results example.
7. **Done** when `make verify` passes.
