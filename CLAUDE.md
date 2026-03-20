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

## Important Notes

- Always use `yarn test` instead of `npm test`
- Tests should be run from the `packages/tests/integration/` directory
- The project uses Jest for testing
- Do not use extraneous local variables
- Do not use boilerplate comments that describe "what" the code is doing, only use comments to explain "why" or rationale
- Put helper/private functions at the bottom of the file, exported/public functions at the top

## Testing Conventions

- Use `toMatchEntity` for all entity assertions (not `toEqual`, `toContain`, or `expect.objectContaining`)
- For DB row assertions, use `toMatchObject` on the whole array instead of per-row `length` checks, e.g. `expect(rows).toMatchObject([{ publisher_id: null }, { publisher_id: 1 }])`
- Use `#` tagged IDs in factory/test setup: `newAuthor(em, { is: "a#1" })`, `newBook(em, { author: "a#1" })`
- Use `:` tagged IDs for persisted entity loads: `em.load(Author, "a:1")`

## TypeScript Conventions

- Use discriminated unions with a `kind` string literal discriminator for variant types (not a single interface with a union string field)
- Use `#` private fields for all private class members (not TypeScript `private` keyword or `_` prefix)
- Use state machine pattern for complex relation lifecycle: extract distinct states into explicit state classes that implement the same interface, instead of multiple optional arrays and boolean flags
- Use named function expressions in `.catch()` handlers for readable stack traces, e.g. `.catch(function load(err) { ... })`

## Performance

- Prefer `loadAll` batch operations over `Promise.all` wrapping individual `load` calls
- Pre-compute derived values (column names, offsets) outside hot loops rather than recalculating per iteration
- Use `for...of` or `for (let i = 0; ...)` loops over `Array.map`/`Object.fromEntries` in hot paths
