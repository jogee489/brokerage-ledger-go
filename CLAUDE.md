# brokerage-ledger-go — Double-Entry Brokerage Ledger

Portfolio project for a Senior Engineer (New Markets Japan) role at Alpaca. A Go service records Alpaca trade activity in a Postgres double-entry ledger and reconciles it against what Alpaca reports. It exists to close real gaps (financial APIs, double-entry accounting, ledgers, reconciliation, settlement), so the owner must be able to understand and defend every line in an interview.

**Owner:** JJ, a software engineer in Osaka. About 8 years of Ruby on Rails and some Java, and new to Go. JJ designs the architecture and tests and reviews all code. Claude implements.

**Stack:** Go, Postgres, Alpaca Trading API (paper) for Phase A, Alpaca Broker API (sandbox) for Phase B. The Go version, module path, DB driver, migration tool and query layer are still open: see Open decisions.

## Hard constraints

- **Paper and sandbox only. Never real money.** Base URLs and keys must point at paper/sandbox endpoints. A live-trading URL in config is a bug. Fail at startup if one is detected.
- **Check current Alpaca docs before using any endpoint, stream or field.** Don't rely on memory, because their APIs change. Cite the doc URL in the PR or design doc when an API detail drives a design choice.
- **No secrets in the repo.** Keys come from env vars (`.env` is gitignored). Commit a `.env.example` with placeholder names only.

## Commands

Fill these in once the toolchain is chosen. Expected shape:

- Tests: `go test ./... -race` · One package: `go test ./internal/<pkg> -run <TestName> -v`
- Vet/format: `go vet ./...` · `gofmt -l .` (must print nothing)
- Integration tests need a local Postgres. How it runs (Docker, testcontainers, etc.) is an open decision.

## File map (read this instead of exploring)

| File | What's in it |
|---|---|
| `README.md` | Placeholder. Becomes the project README in Phase A. |
| `TODO.md` | Roadmap and task tracker (create it with the Phase A build plan) |
| `docs/decisions.md` | Design decisions by ID (D-xx). The source of truth when code and docs disagree. |
| `docs/pushback-log.md` | Moments JJ questioned or overrode a choice. Interview stories. |

Update this table whenever a package or doc is added.

## Ledger invariants (non-negotiable)

These are the project's core claims. Every one must have a test that would fail if it broke.

- **Balanced:** every journal entry's debits equal its credits, per currency. This is enforced in the domain layer *and* the database, not by convention.
- **No floats for money or quantities.** Never `float64`. How amounts, prices and fractional share quantities are represented is an open decision (D-xx). Don't pick one silently.
- **Idempotent writes:** each broker event is keyed on Alpaca's event/activity ID. Replaying the same event is a no-op, not a duplicate entry, including under concurrent delivery.
- **Append-only (proposed, confirm in decisions):** posted entries are never updated or deleted. Corrections are new reversing entries.
- **Reconciliation never "fixes" the ledger silently.** It reports breaks. Any adjustment is an explicit, reviewed entry.

## Domain rules

- Times: store exact moments in UTC (`timestamptz`). Trade date vs. settlement date are separate concepts. Don't derive one from the other with naive day math.
- Core logic takes `now` (a clock) as a parameter. No `time.Now()` inside domain code.
- Ledger rules per event type (fill, transfer, journal, fee) are defined in `docs/decisions.md` once agreed. Code follows that doc.

## Go conventions

- JJ is learning Go. When an idiom appears for the first time (errors as values, interfaces satisfied implicitly, `context.Context`, goroutines/channels, struct embedding, zero values), explain it in one or two lines, in Ruby/Rails terms where that helps. Don't repeat explanations already given.
- Prefer the standard library. **Ask before adding any dependency.**
- Errors: return them and wrap with context (`fmt.Errorf("posting fill %s: %w", id, err)`). No `panic` outside `main`/test setup. Never discard an error with `_` without a comment saying why.
- Pass `context.Context` as the first parameter to anything doing I/O.
- Accept interfaces, return concrete types. Define interfaces where they're consumed, keep them small, and don't add one until there's a second implementation or a test needs it.
- Domain packages don't import DB, HTTP or Alpaca client code. Side effects sit behind interfaces at the edges.
- Naming: short lowercase package names, no `util`/`common`/`helpers` packages. Tests are co-located as `*_test.go`.
- Table-driven tests for rules with many cases.
- No dead code, commented-out code, speculative abstractions, or unrelated reformatting.

## Testing (TDD)

1. Write the failing test first and **see it fail** for the right reason.
2. Make it pass with the smallest change.
3. On a failure, first judge whether the test is sound and actually tests its intent. Then fix the code or the test.

- Never weaken, skip, or delete a test to get green. Ask instead.
- Unit tests never hit Alpaca. Use recorded/fixture payloads shaped like the current documented responses. Note the doc URL and date in the fixture's directory README.
- Ledger tests cover: imbalance rejected, duplicate event ignored, concurrent duplicate ignored, partial fills, and reversals.
- Integration tests against real Postgres are required for DB-enforced invariants. A mock can't prove a constraint exists.

## Workflow

- **Ask first:** non-trivial changes (give a short plan), new dependencies, schema changes, deleting files, and pushing to any branch other than the current one.
- **Ask before assuming JJ's experience** with a concept or tool. Don't skip explaining a choice because it seems obvious.
- Branches: `feature/…`, `fix/…`, `chore/…`, `docs/…`, with a name that says what the work is (e.g. `feature/fill-posting`). If a session assigns a non-conforming branch (e.g. `claude/…`), create a conforming branch from `main` without asking, and work there.
- Merging: open a PR with a short summary. Merge only after JJ says OK in chat and CI is green.
- Commits: Conventional Commits (`feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`), one logical change each. The message ends with a `Generated by Claude Code` line, plus any trailers the session specifies.
- **`TODO: <item>`** from JJ: add it to `TODO.md` with one line of context and move on, without discussion.
- **Pushback:** when JJ questions or overrides a choice, add an entry to `docs/pushback-log.md` in its format (context → pushback → outcome → what it shows).
- **Decisions:** when a design choice is agreed, record it in `docs/decisions.md` with the next D-xx ID before or alongside the code.
- **Done means:** `go vet` and `gofmt -l` are clean, relevant tests pass, the full suite (including `-race`) passes before commit, and `TODO.md` is updated.

## Honesty about scope

- Never claim the project shows more than it does: in the README, the design doc, commit messages, or summaries to JJ. Paper trading is not production. A toy reconciliation is not a back office.
- Be direct. Challenge JJ's ideas when there's a better option, and say why.
- The README and design doc list known limitations explicitly.

## Communication (JJ has ADHD)

- No narration between tool calls. Work silently and ask when unsure, batching questions.
- Final summary: ≤5 short bullets covering what changed, test status, and anything needing JJ's decision.

## Token discipline

- Use the file map above. Grep/glob before opening files, and read only the line ranges you need.
- Don't re-read files you just edited. Use Edit over Write for existing files.
- Keep tool output small: `| tail -20` on build/test output, `-run` to target tests. Cite `file:line` instead of pasting code.
- Run the single relevant package's tests while iterating. Run the full suite once at the end.
- Don't spawn subagents unless asked.

## Open decisions (resolve in planning, then move to `docs/decisions.md`)

- Go version and module path
- Postgres driver (e.g. `pgx`) and query layer (hand-written SQL vs. `sqlc`)
- Migration tool
- How tests get a Postgres (Docker Compose, testcontainers, CI service container)
- Representation of cash amounts, prices and fractional share quantities
- Chart of accounts and per-event posting rules
- Package layout
