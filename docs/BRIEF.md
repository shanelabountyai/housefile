# Housefile in Brief

*Project write-up, 2026-12-11 (written 2026-12-12 by a scheduled run). Build Log #22 (`KICKOFF.md`). A sample build on synthetic data, not a client engagement. Every claim cites the file, decision (D-) or pull request it rests on; anything this run could not check says "not verified".*

## At a glance

| Question | Answer |
|---|---|
| **Who it's for** | The PRD's three roles at an invented small nonprofit: Dana, a development director who works the review queue and signs the thank-you letters; Priya, a data volunteer who arrives with the event spreadsheet, maps it, commits it and needs undo when it turns out to be last quarter's file; and Marcus in finance, who ties gift totals to the deposit to the cent (`prd-housefile.md`, Personas). Every person and gift is generated from a seed (D-1). Nobody real uses it; there are no users or customers. |
| **What was decided** | Nothing is written without a preview, and commit refuses if the database moved since the preview (D-12). The matcher is a hand-set additive scoring model kept as data, with no model call on the product path (D-2, D-16, D-17). Wrong merges are treated as the expensive error: thresholds stay at 70 / 45 because every lower merge threshold tried added wrong merges (D-41). Undo of a whole import is proven by a state hash, or it rolls back (D-13). Gifts are append-only integer cents (D-6). A row that would auto-merge into a row still in review goes to a person instead (D-77). The LLM review-assist was tried and not adopted (D-94). |
| **What was left out** | Payment processing, sending any email or letter, wealth screening, address or email verification, tax compliance (letters are samples), real data of any kind, volunteers, events and grants, organizations as constituents, recurring gifts, a public API (`prd-housefile.md`, Non-Goals; `docs/decisions.md`, "Not modeled"). In the screens: no gift-correction button, no pagination, no re-issue of a stale letter (`docs/DEMO.md`, "Concede before you're asked"). Not deployed (D-96). |
| **The complete journey** | Priya uploads `import_a.csv`; the preview reads rows 400 = merged 259 + reviewed 55 + new 71 + rejected 15, with reasons and points on every merge, and nothing is written yet. She commits exactly that preview. Dana opens the review queue (68 rows wait for a person) and decides each pair as MERGE, KEEP_SEPARATE, SAME_HOUSEHOLD or DEFER, with a reason. Letters are queued (1227, none sent, each marked SAMPLE LETTER). Then the whole import is undone: status UNDONE, and the page prints the state hash equal to the hash taken before the preview; the 298 letters that covered voided gifts show as stale. A merge of two records is undone the same way, with both records' hashes equal to their snapshots. This is the walk in `docs/DEMO.md`. |
| **Why someone comes back in week three** | Not designed for, not verified. The repo records no return-visit hook and no usage data, and nothing is deployed (D-96). In the product's own model, the reason to come back is the next event's spreadsheet, the review items left open or deferred from the last one, and the LYBUNT and lapsed-donor segments that change as gifts arrive (`prd-housefile.md`, Problem Statement; D-14, D-27). None of that has been observed with real people. |
| **Design** | No visual design work. The pages are server components rendering plain HTML tables and forms over the template's `src/core/ui` layout, with no component library and no project stylesheet, by choice: "Phase 3's lesson is the data surface, not a design system" (`docs/phase-3-tasks.md`, P-15). What the screens do commit to is explanation: every match lists its reasons and points, the batch page prints the undo proof, superseded gifts appear struck through with their reason, and the letter page carries the sample banner (D-84, `docs/DEMO.md`). No accessibility audit is recorded; not verified. |

## What it is

Donor management with a messy-import pipeline, for an invented nonprofit. It takes a spreadsheet whose rows might be people already on record and runs it through column mapping, validation, normalization, blocking, explainable scoring (merge, review or new), a review queue, survivorship rules, a preview of every write, and an undo of the whole batch proven by a hash. Around it sits a small CRM: households, gifts, pledges, soft credits, campaign roll-ups, segments and sample acknowledgement letters (`README.md`, `prd-housefile.md`).

**Scope, as the README states it:** every person, address, email, phone and gift is generated; phones sit in the reserved 555-01xx block and emails use `example.*` domains. Letters are sample letters and make no claim to meet US written-acknowledgment rules (IRS Publication 1771). No payment processing, no sending, no wealth screening, no tax advice. The matcher is a heuristic, reported by what was measured against the answer key, never "accurate" without a number.

## The problem it models

From the PRD: after every event a development director gets a spreadsheet. Some of those people are already in the database under a nickname, a maiden name, an old address or a shared family email; some are new; some are two different people with the same name, or a father and son at one address. Importing everything creates duplicates that split giving history and send two thank-you letters. Merging aggressively silently glues two people together, which is harder to notice and harder to undo (`prd-housefile.md`, Problem Statement).

## What was built

| Phase | What | Where it is proven |
|---|---|---|
| 1 | Import pipeline and matcher, no writes: parse, map, normalize, validate, block, score, decide; `import:eval` | output byte-identical to the Python reference matcher and 0 rows of drift against `fixtures/decisions_*.csv` (`docs/EVAL.md`); merged in PR #1 |
| 2 | Append-only schema, preview with a `beforeHash`, commit, the review queue, survivorship, merge and unmerge, batch undo | `phase2:proof`: undo B and undo A each return the state hash to its before-hash; unmerge returns both records to their snapshot hashes (`docs/EVAL.md`, Phase 2) |
| 3 | The CRM surface: households, pledges, soft credits, roll-ups, segments, letters, gift correction, the screens | `phase3:proof`: roll-ups ($375,725.00 in 929 gifts from 255 donors) and six segments equal the oracle's `answers.json`; a correction stales exactly one letter; undo restores the hash (`docs/EVAL.md`, Phase 3) |
| 4 | LLM review-assist experiment, outside the product path | `assist:eval`: NO MEASURED GAIN for both models (D-94) |

Phases 2 to 4 merged in PR #5 on 2026-11-17. Foundation security merges followed (PRs #13 to #15), and the clone is on saas-foundation v1.7.0 (`FOUNDATION_VERSION`).

**What the numbers mean (D-30).** On the generated files the matcher made 0 wrong auto-merges: 265 correct auto-merge pairs in file A and 169 in file B, pair recall 0.9464 and 0.9548 (`docs/EVAL.md`). That is the TypeScript matcher scored on the generator's own defect catalog, against the generator's own answer key, agreeing with a reference matcher by the same author. It is an upper bound, not a claim about real donor files, and `docs/domain-brief.md` §3 lists the kinds of mess the generator never produces. The only human signal is 30 hand labels by Shane: 30 / 30 agreement with the key. The labelled option was listed first on every pair, so treat that as an upper bound too (`docs/EVAL.md`, Hand labels).

**The price of caution.** On file A, 68 of 400 rows (17.0%) wait for a person under D-77. Lowering the merge threshold to 65 adds 2 wrong merges in A and 1 in B (D-41). The review load is the measured cost of 0 wrong auto-merges on this file.

## The decisions that shaped it

- **Preview is the only input to commit** (D-12). Commit recomputes the state hash and refuses with `STATE_MOVED` if anything changed since the preview.
- **Undo is compensating rows, proven by hash** (D-13). It does not soft-delete. If the hash after undo differs from the before-hash, the undo rolls back and the batch is marked `UNDO_FAILED` with both hashes.
- **Two first-name and DOB caps** (D-17). A pair with a conflicting first name or birth date never auto-merges, whatever its score. They were added after the first fixture run auto-merged four spouse pairs per file.
- **A bug found by labelling** (D-43). While labelling, Shane found two pairs flagged `DOB_DIFF` against the same date: `4/3/51` had been read as 2051. Birth dates now pivot on the as-of date.
- **The AI result is negative, and it is reported** (D-94). Asked to label the 98 review items, Haiku made 1 wrong merge and Sonnet made 2. The bar was 0, so neither was adopted. The wrong merges were father/son and shared-contact cases, the ones the matcher holds for a person on purpose. Spend: $0.241 over 196 calls.
- **Owner calls on 2026-11-17** (D-104 to D-107). An org holding donor data can be deleted by cascade, and its export carries every housefile table. Row-level security stays off. Serializable write conflicts are retried in code, not hidden by running tests serially.

## Status

- **Not deployed.** No Vercel project, no hosted database, nothing scheduled. The template cron in `vercel.json` is inert (D-96, closure cost review 2026-11-02). It runs on a laptop against local Postgres (`docs/DEMO.md`).
- **Cost:** $0.241004 of API spend, all from the Phase 4 run; Vercel $0; Neon none (D-96). Nothing was measured after 2026-11-02, so later months are not verified.
- **CI:** latest `main` (`55ff0a8`, PR #16) passed on 2026-12-08 (run 48149118070).
- **Earlier write-ups:** an exec brief (private link in `NEXT.md`, 2026-10-30) and Ledger posts #141 and #142, recorded as added to the post ledger (`NEXT.md`, 2026-11-02). This run did not open either, so whether they overlap this brief, and whether the posts went out, is not verified.

## What is next (from the repo, not new proposals)

- O-8: a second, hand-written messy file, the only way to measure beyond the generator's defects (`docs/decisions.md`, Open).
- O-5 (source trust for conflicting contact values) and O-9 (finding duplicates already in the CRM) stay at their defaults.
- Held post ideas: the threshold post (D-41/D-77) and the fingerprint-undo post (`NEXT.md`, 2026-11-02).
- The top of `NEXT.md` still says to review PR #5, but PR #5 merged on 2026-11-17. That pointer is stale.

Technical detail: `docs/WRITEUP.md`.
