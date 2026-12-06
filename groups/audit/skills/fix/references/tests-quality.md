# Test Quality Check

Read-only scan. Adding a missing test for a bug you fix is allowed (Step 4 of the main skill).
Deleting or rewriting existing tests is **Needs you**.

## Look for

- **Uncovered risk**: no tests on auth, money/price logic, permissions, data migrations, parsers, or anything fixed before (`git log` for "fix" commits without a test).
- **Tests that prove nothing**: no assertions, assertions on constants, snapshot-only tests of large trees, `expect(true)`, tests that only check a mock was called.
- **Mocks hiding behavior**: the unit under test is itself mocked; the database or network mocked where an integration test is cheap; mocks that drift from the real contract.
- **Flaky patterns**: real timers and sleeps, order-dependent tests, shared mutable state, reliance on current date/time or randomness, unawaited promises.
- **Skipped or disabled**: `skip`, `xit`, `@Ignore`, commented-out tests, `--passWithNoTests`.
- **Setup**: no test command, tests not run in CI, coverage config excluding the risky directories.

## Reporting

`file:line | what the test misses or fakes | proposed test or change`. For each uncovered risk name the
one concrete test that would catch it (input, expected output). Run the existing suite twice if it is
cheap and report any test whose result differs.
