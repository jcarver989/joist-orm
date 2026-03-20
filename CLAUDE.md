# Joist ORM - Claude Development Notes

## Running Tests

To run tests in this project:

1. First navigate to the integration tests directory:
   ```bash
   cd packages/tests/integration/
   ```

2. Then run all tests using yarn:
   ```bash
   yarn test-stock
   ```

3. To run a specific test file:
   ```bash
   yarn jest -- [test-file-pattern]
   ```

## Project Structure

- `/packages/orm/` - Core ORM implementation
- `/packages/tests/integration/` - Integration tests
- `/packages/graphql-codegen/` - GraphQL code generation
- `/docs/` - Documentation site

## Debugging

- `packages/tests/integration/src/testEm.ts` has a `console.log(sql)` in `recordQuery` that can be uncommented to log all SQL queries during tests
- Use `PLUGINS=` (empty) to disable the join-preloading plugin when running tests

## Code Style

- Do not use extraneous local variables
- Do not use boilerplate comments that describe "what" the code is doing, only use comments to explain "why" or rationale
- Put helper/private functions at the bottom of the file, exported/public functions at the top
- Use ECMAScript private fields (`#field`) instead of TypeScript `private` keyword with `_` prefix for truly private class members
- Use explicit state classes with a common interface for complex state transitions (state machine pattern), rather than boolean flags with scattered conditionals
- When traversing entity graphs that may contain diamonds (same entity reachable via multiple paths), maintain a `Set` of visited entities and skip already-visited nodes

## Architecture

- `PostgresDriver` uses native `pg.Pool` directly, not Knex. Knex is retained only for test utilities and backwards compatibility
- Use `onQuery` callback in `PostgresDriverOpts` for query logging in tests/debugging (replaces Knex's `query` event)
- Do not escape postgres operators for knex compatibility — use actual operators like `@?` not `@\\?`
- Use `BatchLoader` (single shared `Promise<void>` with side-channel writes to identity map) instead of per-key `DataLoader` patterns for batch loading

## Testing

- Always use `yarn test` instead of `npm test`
- Tests should be run from the `packages/tests/integration/` directory
- The project uses Jest for testing

### Assertions

- Use `toMatchEntity` for entity assertions instead of `toEqual`
- Never use `expect.objectContaining`, `toContain`, or `not.toContain`; use `toMatchObject` instead
- For DB row assertions, use `toMatchObject` on the whole array instead of per-row `length` checks, e.g. `expect(rows).toMatchObject([{ publisher_id: null }, { publisher_id: 1 }])`

### Entity IDs in Tests

- Use tagged ids for `em.load`/`em.loadAll` calls, e.g. `em.load(Author, "a:1")` not `em.load(Author, "1")`
- Use factory IDs (`a#1`) not database IDs (`a:1`) for cross-references in factory calls, e.g. `newBook(em, { author: "a#1" })`
- Use `is` key in factory opts to assert a specific factory ID: `newAuthor(em, { books: [{ is: "b#1" }, { is: "b#2", prequel: "b#1" }] })`
- Use the `factories` proxy to retrieve entities by factory ID after creation: `const { a1, b1, b2 } = factories`

### Test Structure

- Write descriptive test names documenting the specific failure scenario, e.g. `"does not lose o2m entities when stale preload cache + forceReload after flush"`
- Use Given/When/Then inline comments in complex integration tests to explain state transitions and temporal sequences
- When adding a new required field to a metadata type (e.g. `DbMetadata`), update all test utility functions that create mock instances — enforced by `satisfies` assertions
