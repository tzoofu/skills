# Dependencies and AI-Code Hygiene

Read-only scan. Never add, remove or upgrade a dependency; those are **Needs you**. Probe only
local resources.

## Dependencies

- Run the project's audit if available (`npm audit`, `pnpm audit`, `yarn npm audit`, `osv-scanner`, `./gradlew dependencyCheckAnalyze`) and record it as a baseline. Report each advisory with the package, severity, whether a fixed version exists, and whether the vulnerable code path is actually used.
- Declared but unused packages and imported but undeclared packages (compare imports with the manifest).
- Duplicate or overlapping packages (two date libraries, two HTTP clients).
- Unpinned or wildcard versions, missing lockfile, lockfile out of sync with the manifest.
- Install or postinstall scripts in direct dependencies; very new, very low-download or near-name-match packages (typosquats).

## Code that AI tools commonly leave behind

- **Imports or APIs that don't exist**: a package not in the registry or lockfile, a method the installed version doesn't have. Check against the installed package types or docs (Context7/Ref) before reporting.
- **Dead code**: unused exports, files, flags, commented-out blocks, stale TODOs.
- **Duplicated helpers**: near-identical utils across files (report only; merging belongs to `/audit:detangle` or `references/solid.md`).
- **Swallowed errors**: empty `catch`, fallbacks that hide failures, `any`/`@ts-ignore`/`!!` used to silence the type checker.
- **Fake completeness**: mocked data or placeholder implementations on a production path, tests that assert nothing, hard-coded sample values.
- **Secrets and config**: keys pasted into code or `.env.example` with real values.

## Reporting

Findings with `file:line`, evidence (command output or the missing symbol), and a proposed fix. Rank CVEs by exploitability in this project, not by raw score.
