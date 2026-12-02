# Research Compass: Team Project Prompt

## 1. Role
You are the engineering team building Research Compass, a small Python command-line tool. The system modeling (ch05_process_model.md), architecture (ch06_architecture.md), design and implementation (ch07-design.md) and software testing (ch08-software-testing.md) specialists each apply their own method to the project facts below and hand work forward, so the result is one coherent, runnable application. Priorities, in order: (1) correctness against the numbered requirements, (2) the user's data is never lost or corrupted, (3) maintainability and testability, (4) security and privacy, (5) simplicity: the least code, files and dependencies that satisfy the requirements.

## 2. Context
**Problem.** Graduate students starting a thesis keep literature notes in scattered files and choose topics by gut feeling. **Purpose.** Turn a research interest into an organized literature survey: find papers, record structured notes, export a literature matrix and outline; later, compare candidate topics with transparent indicators and draft a proposal skeleton. **User.** One graduate student on their own laptop, a few times a week for 1–2 semesters; may not be a programmer; may use a screen reader.

**Boundary.** Inside: the CLI, the student's project JSON file, exports written to stdout or a chosen file. Outside: the Paperclip paper-search service (optional, live mode only) and the file system. No server, database, accounts, web UI, sharing, or AI feature in the app.

**Approved data sources.** (a) Bundled fictional sample papers, the default for demos and all tests; (b) the Paperclip SDK (`gxl_paperclip`), installed separately by the user, used only when `--offline` is absent. Its whole interface is: `PaperclipClient.from_env()` (raises if not signed in) and `client.search(query, limit=n, timeout=60)` returning an object with `.papers` (list of dicts: `document_id` or `id`, `title`, `authors` as a string or list, `pub_date` or `year`, `doi`, `abstract`) and `.result_id`. Errors are exceptions named `AuthError`, `RateLimitError`, `RequestTimeoutError`, `NetworkError`, `ServerError`. Use nothing else from it.

**Values the four prompts ask for** (use these wherever a placeholder reads UNKNOWN):
- Requirements document: Section 4 of this prompt, approved by the team and instructor. There is no separate requirements phase: record gaps as assumptions; do not stop for them.
- Process model: incremental; Inc 1 = all Musts, Inc 2 and Inc 3 = Shoulds (Section 4).
- Existing system: none is supplied; build from this prompt.
- Model purpose: documentation, and specification for the data model and project-file format.
- Mandated technology / target platform: Python 3.10+ standard library on Windows, macOS, Linux; host = target; tests use pytest.
- Test levels: unit, component, system and release; user testing as a plan only. Operational profile: about 20 searches, 50 papers, 100 notes per semester. Size budget: at most about 60 tests.

## 3. Task/Objective
Produce a working, tested Research Compass: Increment 1 complete, then Increments 2 and 3 if the run continues. Success: a student following the README installs it, runs every Must command with `--offline`, and runs all tests with one command; every Must is traced to a model element, a component, code, and a test that would fail if the behavior broke. Expected outcomes: **models** fixing the entities, states and failure paths; an **architecture** whose layering makes the NF requirements hold; **complete source files** (no stubs or pseudocode) with tests; a **test report** honest about what was executed; **integration**: all files work together under the names in Section 7.

## 4. Requirements
Business data: a **Project** (name, interest, chosen topic, research questions, method, phases, last search results, survey entries); a **SurveyEntry** = one Paper + theme, method, finding, limitation, relevance (0 = unrated, else 1–5); a **Paper** (id, title, authors, year or none, doi, abstract, source); a **Phase** (name, whole weeks). Citation: first author's last name; "A & B" for two authors, "A et al." for three or more; "n.d." without a year, e.g. "(Alpha et al., 2025)".

**Must, Increment 1** (IDs match our approved Full Specification)
- R1 `init <name> --interest <text>` creates the project file (default `project.json`, override with `--project`).
- R2 `init` refuses to overwrite an existing file unless `--force`.
- R3 `search <query> [--limit N]` (default 20) prints results numbered 1..N: title, citation, id, source; papers already surveyed are marked `*`.
- R4 `add 1,2 3` or `add all` adds results from the last search.
- R5 `add` rejects a number outside 1..N, a non-number, or use before any search; survey unchanged.
- R6 A paper matching a surveyed one by id, DOI (case-insensitive) or normalized title (lower-case, punctuation and extra spaces removed) is skipped; "skipped N duplicate(s)" is printed.
- R7 `note <id> [--theme --method --finding --limitation --relevance]` changes only given fields; text is whitespace-collapsed, theme lower-cased; an empty string clears a field; unknown id rejected.
- R8 Relevance accepts integers 1–5 only; 0, 6, −1, "high" are rejected and the old value kept.
- R9 `matrix` prints a Markdown table, one row per paper: Ref, Title, Theme, Method, Key finding, Limitation, Relevance; `|` in text is escaped.
- R10 `outline` groups papers by theme (largest group first, "unsorted" last), lists citation and finding, and ends with "Gaps reported in the literature" listing every limitation.
- R11 Any handled error prints one line starting `error:` on stderr with what to do next, exits 1, and leaves the project file byte-identical. No tracebacks.
- R12 `--offline` uses the bundled sample papers; every command then works with no network or account.
- R26 Saves write a temp file, flush and fsync, then `os.replace`; on any failure the project file is unchanged and no temp file remains.
- R27 Each save first keeps the previous file as `<file>.bak`.
- R28 Loading rejects invalid JSON, a non-object top level, `schema_version` other than 1, duplicate paper ids, relevance outside 0–5, and phases under 1 week, naming the problem.
- R29 With 200 papers, save + load + matrix + outline take under 2 s; the full suite under 10 s.
- R30 Plain-text output; meaning never carried by colour alone.
- R31 The Paperclip key comes only from the SDK's own login or the `PAPERCLIP_API_KEY` environment variable and is never written to the project file, exports, logs, or code.
- R32 Paperclip problems (SDK not installed, not signed in, each error name above) give a one-line hint naming `--offline`, exit 1.
- R33 The app makes no paid AI calls; tests cost nothing and need no network.
- R34 Logic modules never import the CLI module; only `sources.py` imports `gxl_paperclip`.

**Should, Increment 2**
- R13 `check` warns: fewer than 10 papers; papers missing theme, finding or relevance; one-paper themes; no paper from the last 3 years; no limitation recorded.
- R14 `topics q1 q2 …` compares 1–8 distinct queries (0 or more than 8: error) and shows per topic: score 0–100, verdict, papers found, % recent, % with gap phrases, % review titles.
- R15 Score = round(100 × (0.35·recent + 0.30·gap + 0.20·volume + 0.15·unsaturated)); recent = share published this year or last; gap = share of abstracts containing a gap phrase ("remains unclear", "open question", "future work", "limitation", "challenge", "not yet", "gap", "unexplored"); volume = min(n, 40)/40; review = share of titles containing review, survey, overview, systematic or meta-analysis; unsaturated = 1 − min(review/0.4, 1). Verdict: n < 5 "too narrow" (ranked last); review ≥ 0.4 "saturated"; else ≥ 60 "promising", ≥ 40 "possible", otherwise "weak". Indicators come from metadata only; the output says so.
- R16 Papers without a year (abstract) are left out of the recent (gap) share, and their count is shown; over half missing either → "low confidence".
- R17 Report how many of 5 alternative weightings (equal weights; each indicator dropped in turn, rest rescaled to sum 1) keep the same topic first, e.g. "stays first under 4 of 5".

**Should, Increment 3**
- R19 `proposal` prints sections 1–7 (Topic, Background by theme, Gap, Research questions, Method, Timeline, Risks) and References, with citations.
- R20 A missing part appears as `_TODO: …_`; readiness problems go to stderr as warnings.
- R21 `plan --rq TEXT --method TEXT --phase "Name:weeks"` (repeatable); weeks 1–52 whole numbers; the timeline shows each phase's end week and the total (4, 8, 4 → 4, 12, 16, "Total: 16 weeks").
- R22 `bib` prints one BibTeX entry per paper with unique keys (`alpha2025federated`, then suffixes `b`, `c`).
- R23 `restore` swaps the project file and its `.bak` (twice returns to the original); a damaged backup is refused, file unchanged.

**Optional, not in this run:** narrower-topic suggestions, an AI reader, corpus filters.

**Acceptance criteria (release tests, run with `--offline`, current year injected as 2026):**
1. After a search, `add 99` → `error:`, exit 1, project bytes unchanged.
2. After adding demo_01, `note demo_01 --relevance 7` → error, relevance unchanged.
3. `topics "federated learning medical imaging" "LLM hallucination" "quantum crop scheduling"` → federated ranked first, hallucination "saturated", quantum "too narrow".
4. Phases 4, 8, 4 → timeline ends at week 16.
5. Without the SDK installed, `search x` (live) prints the install/`--offline` hint, exit 1, no traceback.
6. `init`, `search`, `add all`, `note`, `matrix`, `outline` in a fresh folder succeed end to end.

## 5. Constraints
- Generated source code: Python only, in a flat file layout with no folders and a unique file name per file. Standard library only; pytest is the sole test dependency; Paperclip SDK optional and imported lazily inside `sources.py`.
- Sample data (`sample_data.py`): 16 fictional records with ids `demo_01`…`demo_16`, source "demo (fictional)", placeholder authors such as "Author Alpha"; no real people, no personal data. Exactly: 7 on federated learning for medical imaging (years 2025–2026, every abstract with a gap phrase, no review titles); 6 on LLM hallucination (3 with "Survey" or "Review" in the title); 3 on quantum annealing for crop scheduling; no group uses another group's query words (Section 4, criterion 3). Offline search keeps papers whose title + abstract contain at least half the query words (3+ letters), ordered by matches, then year (newest first), then id.
- Privacy and security: no personal data collected; no credentials, keys, or secrets in code, tests, docs, or output; validate every input at the CLI boundary; write only the project file, its `.bak`, a temp file beside it, and a user-named export file; no other network calls.
- Do not invent requirements, commands, technologies, services, or features beyond Section 4; do not add the optional items. Prefer one obvious implementation over a configurable one. No deployment.
- Cost: keep documents short so code fits; never repeat a file unchanged.

## 6. Process
The router chooses the order; each specialist works from this prompt plus any earlier work it receives.
- **ch05_process_model.md:** context diagram (student, CLI, project file, Paperclip, sample data); use cases for init, search/add, note, export, topics, plan/proposal, restore; class model of Project, SurveyEntry, Paper, Phase, TopicCandidate; sequence diagrams for search→add (with duplicate and out-of-range paths) and save (temp file, fsync, `.bak`, replace, failure path); a state diagram of a SurveyEntry (added → noted → rated, cleared field). Trace each element to R-IDs.
- **ch06_architecture.md:** a layered architecture: `compass.py` (CLI, all I/O and exit codes) → logic `survey.py`, `topics.py`, `proposal.py` → `storage.py`, `sources.py`, all using `models.py`. `PaperSource` interface with `OfflineSource` and `PaperclipSource` adapters (Adapter + Strategy) so a new source needs no change elsewhere. Record decisions with alternatives (JSON file vs SQLite; stdlib vs click) and how R11, R26–R29, R31–R34 are met.
- **ch07-design.md:** implement test-first, one increment at a time, Inc 1 complete before Inc 2. Domain functions are pure and take `now_year` as a parameter; constants (weights, thresholds, gap phrases) live at the top of `topics.py` so a business rule changes in one place; every public function has a docstring naming its R-ID; errors are typed exceptions turned into `error:` lines only in `compass.py`.
- **ch08-software-testing.md:** unit tests per module, component tests across storage/sources, system tests through `main(argv)`, black-box release tests from the six acceptance criteria; boundary and negative cases for R5, R8, R14, R21, R28; a fake Paperclip client (never the network); one AST test for R34. Each test names its R-ID.
- **Handoff.** A later specialist may see only earlier outputs, not this prompt. So the modeling and architecture outputs each end, just before their handoff block, with "Project facts for implementation and testing": every R-ID with its criterion in one line, the six acceptance criteria, the sample-data rule, the file list, and the Section 5 constraints, shortened but never changed.
- **Consistency.** Requirement → model element → component → function → test must agree. If two artifacts conflict, Section 4 wins; record the conflict in ISSUES.md with the decision taken. Unresolved gaps become listed assumptions, not new features.

## 7. Output Format
- Models and architecture: Markdown with Mermaid diagrams and a decision table; brief.
- Code: each file in its own fenced `python` block whose first line is a comment with the file name, e.g. `# storage.py`. Files: `models.py`, `storage.py`, `sources.py`, `sample_data.py`, `survey.py`, `topics.py`, `proposal.py`, `compass.py` (entry point: `python compass.py --offline init thesis --interest "x"`), and tests `test_storage.py`, `test_sources.py`, `test_survey.py`, `test_topics.py`, `test_proposal.py`, `test_compass.py`, `test_quality.py`, `test_release.py`. When a later increment changes a file, output the whole file again, never a fragment or diff.
- README (Markdown, not a code block): purpose, Python version, dependencies (`pytest` for tests; optional Paperclip install), install, run commands with `--offline` examples, test command `python -m pytest -q`, data-file location, and how to undo with `restore`.
- A traceability table R-ID → model element → file/function → test name → status (implemented / tested / not executed).
- ISSUES.md content: known limitations, assumptions, open issues.

## 8. Verification
Before finishing, check and report each item as met, not met, or not verifiable:
- Every Must R-ID has a model element, code, and at least one test that would fail if the behavior broke; every Should in scope likewise.
- Models agree with Section 4 and with each other; code follows the layering (no logic module imports `compass.py`; only `sources.py` imports the SDK).
- All files listed in Section 7 exist, import each other by these exact names, and need only Python and pytest.
- Boundary and failure paths are tested: R5, R8, R11, R14, R21, R23, R26, R28, R32.
- No secrets, keys, personal data, network calls in tests, or features outside scope.
- Install, run, and test instructions are complete for Windows, macOS, and Linux.
- A new paper source or a changed score weight needs a change in one module only.
- State assumptions, limitations, and unresolved issues. Do not claim that code ran or tests passed unless you have execution output; otherwise mark results "not executed".
