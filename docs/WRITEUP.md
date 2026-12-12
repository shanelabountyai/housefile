# Housefile: technical write-up

*Written 2026-12-12 by a scheduled run, for `main` at `55ff0a8`. Build Log #22. Synthetic data only (D-1). Matcher numbers are the TypeScript pipeline scored on the generator's own defect catalog, against the generator's own answer key, agreeing with a reference matcher by the same author: an upper bound, not a claim about real donor files (D-30). The CRM roll-ups and segments are compared to a separate Python oracle (`tools/phase3_answers.py`); the Phase 2 hashes are this code's own snapshots, and the proof is that a hash after undo equals the hash before (D-53).*

## 1. Shape of the system

| Layer | Where | Rule |
|---|---|---|
| Import pipeline | `src/import/` (`csv.ts`, `map.ts`, `normalize/`, `validate.ts`, `resolve.ts`, `preview.ts`, `report.ts`, `pipeline.ts`) | own CSV reader and encoding detection (BOM → UTF-8 → cp1252, D-10); amounts parse straight to cents |
| Matcher | `src/matching/` (`blocking.ts`, `score.ts`, `similarity.ts`, `nicknames.ts`, `model.ts`) | pure: no database, clock, randomness, network or model client; symmetric in argument order (CLAUDE.md non-negotiable 4). Model and nickname list are data: `matching/model.v1.json` (content-hashed, D-16) and `matching/nicknames.json` (D-19) |
| Write path | `src/commit/` (`preview.ts`, `commit.ts`, `review.ts`, `merge.ts`, `unmerge.ts`, `undo.ts`, `gifts.ts`, `state.ts`, `serial.ts`, …) | the only path from a parsed file to the database; `write:lint` guards it |
| Derived views | `src/derive/` (roll-ups, households, pledges, recognition), `src/segments/`, `src/letters/` | computed from active gifts at read time; nothing derived is stored as truth (D-27, D-28) |
| Screens | `src/app/o/[org]/` (imports, review, constituents, gifts, campaigns, segments, letters) | server components and server actions that call `src/commit/` only (P-15) |
| Experiment | `experiments/assist/` | Phase 4 only; `model:lint` fails if anything under `src/` imports it or names the API host (D-95) |
| Oracle | `tools/` (`matchlib.py`, `reference_matcher.py`, `build_fixtures.py`, `phase3_answers.py`, `golden_answers.py`, `verify_fixtures.py`) | stdlib Python test oracles; product code never reads the answer keys or `decisions_*.csv` |

Stack: a clone of saas-foundation (cloned at v1.2.1, now v1.7.0 in `FOUNDATION_VERSION`), Next.js 16, Prisma 7, PostgreSQL 17, vitest, Playwright, port 5900 (D-44). Kept: orgs, roles, invites, audit, notifications as an outbox. Billing deleted (D-5, D-99 to D-101); share links unwired. RLS off (D-105).

## 2. The hard problems and how they were solved

### 2.1 Scoring you can read

Twenty additive features with fixed points, thresholds MERGE ≥ 70 / REVIEW ≥ 45, a suffix hard block, a first-name conflict cap and a DOB conflict cap (a pair with `FIRST_DIFF` or `DOB_DIFF` never auto-merges), an identifier floor, a name-change floor and a household-candidate flag (D-17). The caps exist because the first fixture run auto-merged four spouse pairs per file (GA-19). Jaro-Winkler, Soundex, the nickname sets and the CSV reader are written in the repo, not imported (CLAUDE.md, working rules). A nickname maps to a *set* of canonical names, so Sam does not become a wrong merge of Samuel and Samantha (D-19).

### 2.2 Blocking, and counting its misses

A pair that shares none of the keys B1 to B5 is never scored (D-18). Rather than hide that, `import:eval` reports true pairs never blocked: 2 in file A (A-0238, A-0312), 0 in B (`docs/EVAL.md`).

### 2.3 Rows that depend on earlier rows

Rows resolve in file order against the CRM plus rows accepted earlier in the same batch. Without that, the third appearance of a person whose second appearance merged into the first never blocks (D-15, found at kickoff on A-0041/A-0062). The harder variant came later. A row may score as an auto-merge into an earlier row that is itself waiting for review. D-77 (owner decision, 2026-10-26) sends such a row to a person as `TARGET_IN_REVIEW` instead of following the merge. On file A that is 13 rows, which raises the load from 55 review rows to 68 of 400 (17.0%).

### 2.4 Preview, commit and undo proven by a hash

`stateHash(orgId)` is SHA-256 over canonical JSON of the effective state: active constituents' current fields, aliases, alternates, household, active gifts and soft credits, sorted by business id, with no row ids or timestamps (D-11, D-53). The preview stores the plan and the `beforeHash`. Commit recomputes the hash, refuses with `STATE_MOVED` on any difference, and applies the stored plan in one transaction (D-12). Undo writes compensating rows. It retires created constituents, restores versions, voids gifts with superseding rows and reverses merges, then asserts the state hash equals `beforeHash` inside the transaction. If it does not, the undo rolls back and the batch is marked `UNDO_FAILED` (D-13). Batches undo in reverse order only (`UNDO_BLOCKED_BY_LATER_BATCH`). A `MergeEvent` snapshots both records, and unmerge is proven against both snapshot hashes (D-24).

### 2.5 Append-only money

Gifts are integer cents. A correction is a new row with `supersedesGiftId` and a reason, and "active" means no superseding row (D-6). Database triggers refuse UPDATE and DELETE on gifts, merge events, import batches, review decisions and, later, pledges, soft credits and letters (D-80, D-81, D-82). `money:lint` guards parsing and storage of amounts. It does not catch float arithmetic: the Phase 3 red run changed the roll-up average to float division, and only the oracle comparison caught it (D-85).

### 2.6 Letters that know when they are wrong

Letters queue to the outbox as `QUEUED` and are never sent. `LETTER_STALE` is derived when a covered gift's current row differs from the row the letter was rendered from (D-26, D-82). In the proof, correcting one gift stales exactly one letter (L0930). Undoing import A stales the 298 letters that covered its gifts (`docs/EVAL.md`, Phase 3; `docs/DEMO.md`).

### 2.7 Concurrency in CI

CI went red when Postgres cancelled an import's Serializable transaction because a concurrent e2e writer was working in another org (P2034). The fix is in the product, not the test: `src/commit/serial.ts` retries Serializable writes. That was 3 attempts at first (D-107, owner decision); the budget was raised to 6 with exponential backoff and jitter after a second red run (D-108).

## 3. Testing and gates

| Gate | Result | Source |
|---|---|---|
| `import:eval` | byte-identical to `fixtures/samples/reference_matcher.output.txt`; drift vs `decisions_*.csv` 0 rows. A: 679 pairs, 265 / 0 auto-merge correct / wrong, recall 0.9464. B: 394 pairs, 169 / 0, recall 0.9548 | `docs/EVAL.md` |
| The model is data, and the gate bites | a copy of the model with one feature's points changed: 60 drifting rows, exit 1, no code change | `docs/EVAL.md` |
| Goldens | GN-01..GN-21, GA-01..GA-20 (exact points, reasons in order, symmetry); `expected_validation` 650 / 650 rows; `golden_answers.py` OK | `docs/EVAL.md`, D-43 |
| Hand labels | Shane's 30 review-band pairs: 30 / 30 three-way agreement with the truth; labelled option listed first on every pair | `docs/EVAL.md`, D-31, D-41 |
| `phase2:proof` | undo B and undo A: stateHash == beforeHash; unmerge: survivor and loser hashes == snapshots; tamper tests show `STATE_MOVED` | `docs/EVAL.md`, Phase 2 |
| `phase3:proof` | roll-ups, campaigns, funds and six segments == `answers.json`; raised after A moves by exactly A's written gifts (9,962,500 cents); letters Σ == raised; 0 outbox rows; one correction → one stale letter; undo → hash and roll-ups back to the oracle | `docs/EVAL.md`, Phase 3, D-85 |
| Red runs on purpose | float average → `phase3:proof FAILED` (run 40615308383, PR #7, closed); planted `experiments/` import → `model:lint FAIL` (run 41091908999, PR #8, closed) | `NEXT.md`, D-85, D-95 |
| `assist:eval` | runs in CI from committed run files with no key; prints NO MEASURED GAIN for both models | D-94, D-95 |
| CI on `main` | `55ff0a8`: success, 2026-12-08 (run 48149118070) | GitHub Actions |

CI has three jobs (`.github/workflows/ci.yml`). `ci` runs lint, typecheck, migrations, vitest, `phase2:proof`, `phase3:proof` and Playwright on the production build. `phase1-gate` runs `fixtures:check`, `model:lint`, `money:lint`, `write:lint`, `test:phase1`, `import:eval` and `assist:eval`. `modules-removed` proves the tree builds without the deleted module. Both test jobs run with `TZ=America/Chicago`. The most recent full suite size in `NEXT.md` is vitest 79 files, 631 passed / 39 skipped, and Playwright 19 / 19, from a local run on 2026-11-17 against Postgres 16 because the sandbox could not download PG17.

## 4. What broke, and what it taught

- **CI was red for four weeks without anyone noticing** (D-99). From 2026-10-19 the GitHub `ci` job failed INV-14 on every `phase-1` push, because `STRIPE_*` had been removed from `.env.example` while the template's `env.ts` still declared them. The "gate PASSED" entries of that period were local runs. It was found and fixed on 2026-11-16.
- **A two-digit birth year became 2051** (D-43), found by a person labelling pairs, not by a test.
- **The browser harness caught ordering bugs** that unit tests did not. A Zod check ran before the ownership check, so a foreign id showed a form error instead of not-found (INV-02). Two pages awaited `params` before the org guard (`NEXT.md`, task 3.10).
- **Serializable conflicts under parallel e2e** (D-107, D-108): see 2.7.
- **Template drift** (D-101 to D-103). The template's RLS migrations altered a billing table that this clone had dropped, and a template test assumed billing existed. The table was handled with a stub-table migration pair, and the test was fixed upstream in saas-foundation v1.6.3 rather than skipped.
- **The comment stripper in `model:lint` ate `//` in `https://`**, so a planted host URL passed until the red check caught it (`NEXT.md`, task 4.8).

## 5. Limits and not verified

- **Agreement, not accuracy** (D-30). Same author for the generator, the answer key, the oracle and the code. The generator does not produce OCR noise, hyphenated double surnames, family-name-first order, international addresses, organizations, donor-advised funds, "Mr. & Mrs." rows or fee-deducted duplicate gifts (`docs/EVAL.md`, `docs/domain-brief.md` §3).
- **The hand-label sample has no true KEEP_SEPARATE pair**, so it says nothing about that class (`docs/EVAL.md`).
- **The Phase 4 result covers one prompt, two models and 98 synthetic items** with 11 non-merges and no KEEP_SEPARATE item (`docs/EVAL.md`, Phase 4).
- **Snapshot tests are not oracle tests.** The B-after-A counts, the TARGET_IN_REVIEW counts and the after-A segment counts have no independent reference (`docs/EVAL.md`).
- **Screens:** no pagination, no gift-correction button, the merge is CLI-only, there is no address block, and stale letters cannot be re-issued (`docs/DEMO.md`).
- **Not deployed** (D-96).
- **Not verified in this run:** whether the full test suite still has the counts given above on `main` today (not re-run; docs-only change); cost after 2026-11-02; the content of the private exec brief; whether Ledger posts #141 and #142 were published; any accessibility audit of the screens.

## 6. Sources

`CLAUDE.md` · `README.md` · `KICKOFF.md` · `NEXT.md` · `prd-housefile.md` · `docs/decisions.md` (D-1..D-108, O-1..O-9) · `docs/EVAL.md` · `docs/DEMO.md` · `docs/domain-brief.md` · `docs/phase-3-tasks.md` · `docs/portfolio-overlap.md` · `FOUNDATION_VERSION` · `.github/workflows/ci.yml` · `vercel.json` · PRs #1, #5, #7, #8, #13–#16.
