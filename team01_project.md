# Research Compass: Team Project Prompt

## 1. Role

Engineer a Python CLI for thesis research. Prioritize requirements, data integrity, maintainability and testability, security and privacy, then simplicity.

## 2. Context

**Problem.** Graduate students scatter literature notes and choose topics subjectively. Organize surveys, compare topics and draft proposals for one graduate student on a laptop, a few times weekly for 1–2 semesters. Assume no programming expertise and possible screen reader use. Semester load: about 20 searches, 50 papers, 100 notes.

**Boundary.** The CLI, project JSON and exports to stdout or a chosen file are in scope. Filesystem and optional live Paperclip are external. No server, database, accounts, web UI, sharing, AI feature or deployment.

**Approved data sources.** Bundled fictional papers for demos and tests. Live mode only uses the optional `gxl_paperclip` SDK, installed separately. Use only `PaperclipClient.from_env()` (raises if not signed in) and `client.search(query, limit=n, timeout=60)`. The result exposes `.result_id` and `.papers`, a list of dicts with `document_id` or `id`, `title`, `authors` (string or list), `pub_date` or `year`, `doi`, `abstract`. Named exceptions: `AuthError`, `RateLimitError`, `RequestTimeoutError`, `NetworkError`, `ServerError`.

**Project environment and assumptions.** Section 4 is authoritative. No existing system or separate requirements phase. Models document behavior and specify the data model and project-file format.

## 3. Task/Objective

Implement all three increments in order. Deliver an integrated, runnable app, complete source and tests, stable interfaces, docs and traceability. No stubs, placeholders, empty implementations, pseudocode or tests that bypass behavior. Identify unfinished R-IDs and files if incomplete. Separate implementation from execution evidence.

## 4. Requirements

Implement all 31 requirements. Keep Full Specification priorities and increments. **Optional, excluded from this run:** narrower-topic suggestions, an AI reader and corpus filters.

**Data.** Project: name, interest, chosen topic, research questions, method, phases, last search results, survey entries. SurveyEntry: one Paper plus theme, method, finding, limitation and relevance (0 unrated, else 1–5). Paper: id, title, authors, year or none, doi, abstract, source. Phase: name, whole weeks. Cite by last name: first author, “A & B” for two, “A et al.” for three or more; “n.d.” without a year, e.g. “(Alpha et al., 2025)”.

**Program-level CLI (R1, R11, R12).** One `compass.py` parser contract: global options `--offline` and `--project <path>` are accepted only before the subcommand, alone or together. Post-subcommand placement and other parse errors follow R11 without project mutation.

**Must, Increment 1 — Literature survey and foundations**

- **R1** `init <name> --interest <text>` creates the project file, default `project.json`, overridden by global `--project`.
- **R2** `init` refuses overwrite unless `--force`.
- **R3** `search <query> [--limit N]` (default 20) prints 1..N with title, citation, id, source and `*` if surveyed (R6).
- **R4** `add 1,2 3` or `add all` adds results from the last search.
- **R5** Reject selections outside 1..N, nonnumbers and add before search. Keep survey unchanged.
- **R6** Mark and deduplicate by the same rule: match id, normalized title (lower-case, punctuation and extra spaces removed), or two nonempty trimmed DOIs case-insensitively. Missing, null, empty and whitespace-only DOIs are absent. Skip duplicates on add and print "skipped N duplicate(s)".
- **R7** `note <id>` flags: `--theme`, `--method`, `--finding`, `--limitation`, `--relevance`. Collapse text whitespace, lower-case theme, clear supplied blank text and keep omitted fields. Reject unrecognized ids. Validate all fields before mutation.
- **R8** Supplied relevance must parse as integer 1–5. Blank or invalid (e.g. 0, 6, −1, "high") → reject the whole update under R11. Stored 0 is unrated, unavailable via `note`.
- **R9** `matrix` prints a Markdown row per paper: Ref, Title, Theme, Method, Key finding, Limitation, Relevance. Escape pipes in text.
- **R10** `outline` groups by theme, largest first and "unsorted" last. List citations and findings, then every limitation under "Gaps reported in the literature".
- **R11** A handled error exits 1 with one actionable `error:` line on stderr and no traceback. Keep the project byte-identical except on failed restore rollback (R23). In that case report what failed and how to recover using retained copies.
- **R12** With `--offline`, use bundled papers and allow every command without network or account.
- **R26** Stage new primary beside it, flush and fsync, then `os.replace` after R27. On handled save failure preserve primary bytes, clean temps and report per R11. Replacements are separate.
- **R27** On overwrite, stage prior primary bytes, flush and fsync, then replace `<file>.bak` before primary. Backup stage/flush/sync/replace failure preserves both original files. Subsequent primary replacement failure keeps original primary and refreshed backup. R26 cleanup and R11 apply. Initial save creates no backup.
- **R28** Reject and identify invalid JSON, a non-object root, `schema_version` other than 1, duplicate paper ids, relevance outside 0–5 or phases under 1 week.
- **R29** With 200 papers, save + load + matrix + outline take under 2 s. Full suite under 10 s.
- **R30** Plain-text output with no meaning conveyed by colour alone.
- **R31** Paperclip key only from SDK login or `PAPERCLIP_API_KEY`. Never write it to the project, exports, logs or code.
- **R32** SDK absent, signed out or named SDK exception: one-line hint naming `--offline`, exit 1 (R11).
- **R33** No paid AI calls. Tests cost nothing and need no network.
- **R34** Logic modules never import the CLI. Only `sources.py` imports `gxl_paperclip`.

**Should, Increment 2 — Topic comparison**

- **R13** `check` warns for fewer than 10 papers, missing theme, finding or relevance, one-paper themes, no paper from the last 3 years, and no recorded limitation.
- **R14** `topics q1 q2 …` takes 1–8 queries. Trim, collapse internal whitespace to one space and case-fold to normalize. Reject invalid count, blank normalized queries or duplicate normalized queries under R11 before retrieval. Retrieve and display original text. Show score 0–100, verdict, count, and recent, gap and review percentages or N/A.
- **R15** Score and verdict:
  - **Inputs.** n = returned papers. Recent = share from this year or last among usable years. Gap = share among nonblank abstracts containing "remains unclear", "open question", "future work", "limitation", "challenge", "not yet", "gap" or "unexplored". Volume = min(n, 40)/40. Review = share of all returned papers with review, survey, overview, systematic or meta-analysis in title. Unsaturated = 1 − min(review/0.4, 1).
  - **Calculation.** For n > 0, score = round(100 × (0.35·recent + 0.30·gap + 0.20·volume + 0.15·unsaturated)). Use Python's round to produce the displayed integer score and retain the unrounded score for ranking under R17. State that indicators use metadata only.
  - **Exceptions.** Follow R16 for unavailable indicators and bypass the formula at n = 0.
  - **Verdict, in order.** n < 5 "too narrow"; review ≥ 0.4 "saturated"; displayed score ≥ 60 "promising", ≥ 40 "possible", otherwise "weak".
- **R16** Usable year = positive integer calendar year after normalization. Show separate missing-year and missing-abstract counts. Zero denominator → N/A, with zero for its scoring indicator and unchanged weights. For n > 0, show "low confidence" when either count exceeds n/2. For n = 0, report no papers, score 0, "too narrow", three N/A shares and both missing counts 0 under every weighting.
- **R17** Rank n ≥ 5 before narrower topics, then by descending unrounded score within each group, then alphabetically by normalized R14 query on exact ties. Other verdicts do not affect rank. Re-rank using five alternatives: equal weights, then omit each indicator in turn and rescale remaining weights to sum to 1. Use the same ranking and R16 exception each time, even when all topics are narrow. Count runs with the same normalized first query as baseline, e.g. "stays first under 4 of 5".

**Should, Increment 3 — Proposal, planning, bibliography and restore**

- **R19** `proposal` prints Topic, Background by theme, Gap, Research questions, Method, Timeline, Risks (sections 1–7), and References, with citations.
- **R20** Missing proposal parts appear as `_TODO: …_`. Readiness warnings go to stderr.
- **R21** `plan --rq TEXT --method TEXT --phase "Name:weeks"` (repeatable phases). Whole weeks 1–52. Show each end week and total (4, 8, 4 → 4, 12, 16, "Total: 16 weeks").
- **R22** `bib` prints one BibTeX entry per paper, unique keys (e.g. `alpha2025federated`, then suffixes `b`, `c`).
- **R23** Staged `restore`:
  - **Validation.** Validate both files before mutation. Missing or invalid → R11.
  - **Staging.** Stage both originals beside the project. Flush and fsync before replacement. Preserve originals for rollback.
  - **Success.** Swap primary and backup using file replacements. Two successes reproduce both originals byte for byte.
  - **Handled failure.** Before replacement preserve both files. After first replacement attempt byte-identical rollback of both. Clean temps and report under R11 if no replacement occurred or rollback succeeds.
  - **Failed rollback.** Keep remaining recovery copies, including any sole recoverable copy. Report failure and recovery instructions (R11).
  - **Limits.** Single writer, best-effort rollback. Document process termination, power loss, filesystem guarantees, concurrent writers and rollback failure. No startup recovery, persistent journal, database or new commands.

**Release tests.** Inject year 2026. Use offline mode except in scenario 5. Argument vectors below omit the executable. Every negative case checks R11.

1. After search, argv `["--offline", "add", "99"]` → error, exit 1, project bytes unchanged.
2. After adding demo_01, argv `["--offline", "note", "demo_01", "--relevance", "7"]` → error, relevance unchanged.
3. `topics` with "federated learning medical imaging", "LLM hallucination", "quantum crop scheduling" → federated first, hallucination "saturated", quantum "too narrow".
4. Plan phases 4, 8, 4 → timeline ends at week 16.
5. Simulate SDK unavailable, argv `["search", "x"]` → install/`--offline` hint, exit 1, no traceback or network.
6. Fresh temporary working directory: `python compass.py --offline init thesis --interest "x"` → exit 0, creates `project.json` storing name `thesis` and interest `x`, no network. Then run offline search, add all, note a surveyed id, matrix and outline successfully.

Test explicit `--project` before a subcommand, alone and with `--offline`, verifying the chosen path. Test both global options after the subcommand for R11 errors and no mutation.

## 5. Constraints

- Python 3.10+ standard library on Windows, macOS and Linux (host = target). Pytest is the sole test dependency. Lazy optional SDK import under R34. Keep source and tests flat.
- `sample_data.py` contains 16 fictional records `demo_01`…`demo_16` with source "demo (fictional)" and placeholder authors such as "Author Alpha": 7 federated learning for medical imaging (2025–2026, every abstract has a gap phrase, no review titles), 6 LLM hallucination (3 "Survey" or "Review" titles), 3 quantum annealing for crop scheduling. No group uses another group's scenario 3 query words. Offline search matches title + abstract against at least half the query words of 3+ letters, ordered by match count, newest year, then id.
- No real people or personal data. No secrets or credentials in code, tests, docs, logs or output (R31). Validate inputs at the CLI boundary. Write only the project, its backup, adjacent staging files (retain recovery copies per R23) and a user-named export. Network access is limited to approved live Paperclip retrieval.

## 6. Process

Reuse prompt methods and handoff schemas. Router controls selection and limits. Hand off interface decisions, invariants, file inventory, issues and evidence by R-ID. Keep docs concise.

- **ch05_process_model.md:** Model student, CLI, files, offline data and external Paperclip boundary. Give Project, SurveyEntry, Paper, Phase and TopicCandidate attributes, ownership, relationships, multiplicities and invariants. Trace interactions, preconditions, states and failures, including validation and recovery, to R-IDs. Notes and ratings are independently editable.
- **ch06_architecture.md:** Document layered single-process architecture with Mermaid component and dependency views and a decision table. `compass.py` orchestrates and translates CLI errors. Domain `survey.py`, `topics.py` (scoring/ranking), `proposal.py` import neither CLI nor infrastructure. `storage.py` owns persistence/recovery, `sources.py` retrieval/SDK errors, `sample_data.py` fixtures, `models.py` shared contracts. Define PaperSource, OfflineSource, PaperclipSource (Adapter + Strategy), interfaces, error propagation, trust boundaries and localized source extension. Justify JSON vs SQLite, stdlib vs click and adapter vs direct SDK on quality attributes. Explain single-writer/filesystem limits.
- **ch07-design.md:** All three increments: complete runnable code, test-first by R-ID. Separate modules and concerns, document stable contracts. Share identity, centralize deterministic scoring/ranking, inject `now_year`, validate before mutation, normalize metadata without invention, share load/restore validation and stage writes. Preserve fictional labels and distinguish notes from evidence. Sanitize typed CLI errors. Report incomplete R-IDs/files.
- **ch08-software-testing.md:** Unit: identity, notes, citations, scoring, timeline. Component: storage, fault injection, fake SDK. System: `main(argv)` in temp projects. Release and regression: measure Section 4 acceptance outcomes, trace by R-ID, parameterize boundaries and failures with deterministic fixtures. Budget approximately 60 tests at most. Mark results not executed without execution evidence. Cover CLI placement, R6–R8, R14–R17 (both tie types), R21, R26–R28 (bytes and temporary-file cleanup), R32, R29 timing and R34 AST checks. For R23 test successful restore, invalid backup, failure before replacement, failure between replacements, successful rollback, failed rollback, recovery-copy preservation, and two successful restores returning both files to their original bytes. Assert R23 temporary-file cleanup where required. User testing is plan-only.

## 7. Output Format

- Supply these 16 complete flat Python files, one fenced `python` code block per file with a filename comment on the first line. Re-emit complete files only when changed.
- Source: `models.py`, `storage.py`, `sources.py`, `sample_data.py`, `survey.py`, `topics.py`, `proposal.py`, `compass.py`.
- Tests: `test_storage.py`, `test_sources.py`, `test_survey.py`, `test_topics.py`, `test_proposal.py`, `test_compass.py`, `test_quality.py`, `test_release.py`.
- Provide Markdown models and architecture, README and ISSUES.md content as prose in the response. The router saves response text in step reports and extracts labeled Python blocks into app files. README covers purpose, Python and dependencies, install/run/test for all target platforms, offline examples consistent with Section 4, `python -m pytest -q`, project location, restore and its storage limits. ISSUES.md records assumptions, limitations and open issues.

## 8. Verification

Provide a matrix for all 31 requirements: R-ID → model → component → file/function → test → implementation and verification status. Distinguish implemented from incomplete, and verified from not executed or not verifiable. List every mismatch and incomplete requirement or file. Verify all increments, filenames, imports, interfaces, parser/README/test parity, business rules, integrity and recovery, privacy, security, accessibility, R29 and localized source extension. Claim test results only with actual execution evidence.
