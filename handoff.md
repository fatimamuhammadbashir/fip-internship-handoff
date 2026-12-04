# FIP Internship Program — Master Handoff

**Snapshot:** 4 December 2026
**Prepared on:** Windows 11, `C:\Users\PC`
**GitHub account:** [`fatimamuhammadbashir`](https://github.com/fatimamuhammadbashir)
**Purpose:** Move the whole internship portfolio to another computer without losing context, test evidence, pending work, or deployment constraints.

This repository is a **central handoff only**. The actual code lives in 13 separate GitHub repositories: seven FIP Beginner capstones and six B-track projects (B4–B9). All of them are pushed to `main`. The working trees are clean as of this snapshot.

> **No live URL is claimed.** Nothing has been deployed to Vercel yet. Vercel CLI is installed but logged out, and the browser apps use Python HTTP servers that need a hosting decision before deployment.

---

## 1. What exists right now

### Beginner capstones (7 projects)

| # | Project | Browser brand | Current state | Python tests | Frontend tests | Latest commit |
|---|---|---|---|---|---|---|
| 01 | Teacher FAQ Retrieval Assistant | **Policy Desk** | Complete browser app + local JSON API | **98 passed** | **37 passed / 11 files** | `eaed914` |
| 02 | Lesson Plan Prompt Workflow | **Lesson Studio** | Complete browser app + local JSON API | **140 passed** | No test script configured | `d26c1ef` |
| 03 | Classroom Notice Summarization Pipeline | **Notice Studio** | Complete browser app + local JSON API | **102 passed** | **42 passed / 10 files** | `772fa4b` |
| 04 | Study Flashcard Generation Service | **Lesson Foundry** (planned) | Backend service WIP; browser app not built | **141 passed** | Not built yet | `4458e94` |
| 05 | Education Helpdesk Routing Assistant | — | Complete CLI prototype | **158 passed** | Not applicable | `7f52ab5` |
| 06 | Exam Rubric Interpretation Assistant | — | Complete CLI prototype | **163 passed** | Not applicable | `7b80fc5` |
| 07 | Curriculum Vocabulary Companion | — | Complete CLI prototype | **174 passed** | Not applicable | `7b011aa` |

### B-track projects (B4–B9)

| # | Project | What it is | Evidence / tests | Latest commit |
|---|---|---|---|---|
| B4 | [Student Results API](https://github.com/fatimamuhammadbashir/b4-web-foundations-and-apis) | FastAPI service with Pydantic validation, HTTP Basic auth, subjects/assessments/scores, averages, Postman collection | **63 pytest tests passed** (re-run 2026-12-04) | `93debee` |
| B5 | [Data Handling with Python](https://github.com/fatimamuhammadbashir/b5-data-handling-python) | Synthetic Northbridge library dataset; CSV/JSON/text ingestion, cleaning, validation, export, data dictionary, decision log | 3/3 raw SHA-256 checks, 16/16 cleaned-output checks, 27/27 data-quality checks | `e073104` |
| B6 | [Statistics, Linear Algebra & Visualization](https://github.com/fatimamuhammadbashir/b6-statistics-linear-algebra-visualization) | Analysis of 1,044 Portuguese secondary students; statistics, correlations, bootstrap CIs, 7 charts, spreadsheet cross-checks | Notebook executed with zero errors; 25/25 spreadsheet checks PASS; FIP submission still pending | `5539261` |
| B7 | [Machine Learning Foundations](https://github.com/fatimamuhammadbashir/b7-machine-learning-foundations) | Logistic Regression vs Decision Tree on the same stratified student-data split; confusion matrices and model card | Notebook executed; 5 charts; FIP submission still pending; not a validated risk tool | `ff82e49` |
| B8 | [LangChain Q&A Assistant](https://github.com/fatimamuhammadbashir/B8-LangChain-QA-Assistant) | LangChain 1.x + OpenAI Q&A chain with prompt template, 3-turn history, validation, safe key handling | **11 offline tests passed** (re-run 2026-12-04); live OpenAI evidence pending (no credits) | `4739622` |
| B9 | [Real-Time Information Assistant](https://github.com/fatimamuhammadbashir/B9-Real-Time-Information-Assistant) | LangChain tools over keyless Open-Meteo weather and Frankfurter currency APIs; OpenAI routing in live mode | **66 offline passed, 6 skipped** (re-run 2026-12-04); 6 live public-API tests previously passed; live OpenAI routing untested | `c32ab4b` |

**B1–B3 are not present in this workspace.** If they exist elsewhere, they were not part of this handoff and must be retrieved separately.

---

## 2. Repository map

All projects use `main` and HTTPS remotes under `fatimamuhammadbashir`.

### Central handoff

| Item | Value |
|---|---|
| Repository | `https://github.com/fatimamuhammadbashir/fip-internship-handoff` |
| Local path | `C:\Users\PC\FIP-Capstone` |
| Contents | This `handoff.md`, a short `README.md`, and a `.gitignore` that excludes the nested project folders |

The central repo does **not** contain the project source. Clone each project repo separately.

### Beginner capstones

| Local folder | GitHub remote |
|---|---|
| `C:\Users\PC\FIP-Capstone\Beginner\01-Teacher-FAQ-Retrieval-Assistant` | `https://github.com/fatimamuhammadbashir/teacher-faq-retrieval-assistant` |
| `C:\Users\PC\FIP-Capstone\Beginner\02-Lesson-Plan-Prompt-Workflow` | `https://github.com/fatimamuhammadbashir/lesson-plan-prompt-workflow` |
| `C:\Users\PC\FIP-Capstone\Beginner\03-Classroom-Notice-Summarization-Pipeline` | `https://github.com/fatimamuhammadbashir/classroom-notice-summarization-pipeline` |
| `C:\Users\PC\FIP-Capstone\Beginner\04-Study-Flashcard-Generation-Service` | `https://github.com/fatimamuhammadbashir/study-flashcard-generation-service` |
| `C:\Users\PC\FIP-Capstone\Beginner\05-Education-Helpdesk-Routing-Assistant` | `https://github.com/fatimamuhammadbashir/education-helpdesk-routing-assistant` |
| `C:\Users\PC\FIP-Capstone\Beginner\06-Exam-Rubric-Interpretation-Assistant` | `https://github.com/fatimamuhammadbashir/exam-rubric-interpretation-assistant` |
| `C:\Users\PC\FIP-Capstone\Beginner\07-Curriculum-Vocabulary-Companion` | `https://github.com/fatimamuhammadbashir/curriculum-vocabulary-companion` |

### B-track

| Local folder | GitHub remote |
|---|---|
| `C:\Users\PC\FIP-B4-B5\B4` | `https://github.com/fatimamuhammadbashir/b4-web-foundations-and-apis` |
| `C:\Users\PC\FIP-B4-B5\B5` | `https://github.com/fatimamuhammadbashir/b5-data-handling-python` |
| `C:\Users\PC\FIP-B4-B5\B6` | `https://github.com/fatimamuhammadbashir/b6-statistics-linear-algebra-visualization` |
| `C:\Users\PC\FIP-B4-B5\B7` | `https://github.com/fatimamuhammadbashir/b7-machine-learning-foundations` |
| `C:\Users\PC\FIP-B4-B5\B8` | `https://github.com/fatimamuhammadbashir/B8-LangChain-QA-Assistant` |
| `C:\Users\PC\FIP-B4-B5\B9` | `https://github.com/fatimamuhammadbashir/B9-Real-Time-Information-Assistant` |

---

## 3. Environment and setup

### Versions used

| Tool | Version |
|---|---|
| Git | 2.56.0.windows.3 |
| Node.js | v24.22.1 |
| npm | 11.19.1 |
| Python | 3.13.17 (`py -3.13`) |
| Vercel CLI | 68.2.0 |
| GitHub CLI | 2.103.2 |

Git identity:

```text
user.name  = fatimamuhammadbashir
user.email = fatimamuhammadbashir79@gmail.com
credential.helper = manager
```

No SSH keys are configured. Pushes use HTTPS through the GitHub CLI credential helper.

### New-computer bootstrap

```powershell
# 1. Install Git, Python 3.13, Node 24 LTS, GitHub CLI, and Vercel CLI.

# 2. Sign in to GitHub as the portfolio account.
gh auth login
gh auth switch --hostname github.com --user fatimamuhammadbashir
gh auth setup-git

# 3. Set the same Git identity.
git config --global user.name "fatimamuhammadbashir"
git config --global user.email "fatimamuhammadbashir79@gmail.com"

# 4. Clone the handoff and the code repositories.
git clone https://github.com/fatimamuhammadbashir/fip-internship-handoff.git
git clone https://github.com/fatimamuhammadbashir/teacher-faq-retrieval-assistant.git
git clone https://github.com/fatimamuhammadbashir/lesson-plan-prompt-workflow.git
git clone https://github.com/fatimamuhammadbashir/classroom-notice-summarization-pipeline.git
git clone https://github.com/fatimamuhammadbashir/study-flashcard-generation-service.git
git clone https://github.com/fatimamuhammadbashir/education-helpdesk-routing-assistant.git
git clone https://github.com/fatimamuhammadbashir/exam-rubric-interpretation-assistant.git
git clone https://github.com/fatimamuhammadbashir/curriculum-vocabulary-companion.git
git clone https://github.com/fatimamuhammadbashir/b4-web-foundations-and-apis.git
git clone https://github.com/fatimamuhammadbashir/b5-data-handling-python.git
git clone https://github.com/fatimamuhammadbashir/b6-statistics-linear-algebra-visualization.git
git clone https://github.com/fatimamuhammadbashir/b7-machine-learning-foundations.git
git clone https://github.com/fatimamuhammadbashir/B8-LangChain-QA-Assistant.git
git clone https://github.com/fatimamuhammadbashir/B9-Real-Time-Information-Assistant.git
```

### Credential gotcha encountered

The machine has two GitHub CLI accounts: `fatimamuhammadbashir` (portfolio) and `Al-aminI`. Git initially sent the inactive `Al-aminI` account and pushes returned:

```text
remote: Permission to fatimamuhammadbashir/... denied to Al-aminI.
fatal: ... The requested URL returned error: 403
```

Fix:

```powershell
gh auth switch --hostname github.com --user fatimamuhammadbashir
gh auth setup-git --hostname github.com
```

After that, `git push` succeeded. Do this first if a push is rejected on the new machine.

---

## 4. Test and build summary

### Beginner capstones

| Project | Command | Result |
|---|---|---|
| 01 Policy Desk | `py -3.13 -m unittest discover -s tests` | **98 passed** |
| 01 Policy Desk frontend | `cd frontend; npm test` | **37 passed / 11 files** |
| 01 Policy Desk frontend | `cd frontend; npm run build` | Passed: 331.16 kB JS / 101.47 kB gzip; 44.83 kB CSS / 9.16 kB gzip |
| 02 Lesson Studio | `py -3.13 -m unittest discover -s tests` | **140 passed** |
| 02 Lesson Studio frontend | `cd frontend; npm run lint` | Exit 0 with six non-blocking warnings |
| 02 Lesson Studio frontend | `cd frontend; npm run build` | Passed |
| 03 Notice Studio | `py -3.13 -m unittest discover -s tests` | **102 passed** |
| 03 Notice Studio frontend | `cd frontend; npm test` | **42 passed / 10 files** |
| 03 Notice Studio frontend | `cd frontend; npm run build` | Passed: 338.34 kB JS / 102.59 kB gzip; 46.41 kB CSS / 9.27 kB gzip |
| 04 Flashcards | `py -3.13 -m unittest discover -s tests` | **141 passed** (existing engine tests) |
| 05 Helpdesk | `py -3.13 -m unittest discover -s tests` | **158 passed** |
| 06 Rubrics | `py -3.13 -m unittest discover -s tests` | **163 passed** |
| 07 Vocabulary | `py -3.13 -m unittest discover -s tests` | **174 passed** |

### Browser QA already completed

**Project 3 (Notice Studio):**

- 26/26 functional/responsive checks passed at 1440, 768, 390, and 320 px.
- No console errors and no horizontal overflow.
- axe-core: 13 desktop/mobile route and result-view scans, **0 WCAG A/AA violations** after fixes.

**Projects 1 and 2:** builds and automated tests pass, but they have not had the same recorded axe-core audit as Project 3.

### B-track

| Project | Verification |
|---|---|
| B4 | **63 passed** with the repo virtualenv, 2026-12-04 |
| B5 | 27/27 data-quality checks; 16/16 cleaned outputs; 3/3 raw hashes |
| B6 | Notebook executed end to end; 7 charts; 25/25 spreadsheet cross-checks |
| B7 | Notebook executed end to end; 5 charts |
| B8 | **11 passed** with unittest, 2026-12-04 |
| B9 | **66 passed, 6 skipped, 23 subtests passed**, 2026-12-04; 6 live public-API tests documented as previously passed |

### Temporary servers

All temporary QA servers used for Project 3 (ports 8013/8014) were stopped. No project servers are intentionally left running.

---

## 5. Project 01 — Policy Desk

**Repo:** <https://github.com/fatimamuhammadbashir/teacher-faq-retrieval-assistant>
**Local:** `C:\Users\PC\FIP-Capstone\Beginner\01-Teacher-FAQ-Retrieval-Assistant`
**State:** Complete. Commit `eaed914`.

### What it does

A rule-based teacher FAQ assistant over 12 synthetic school-policy documents. Every answer is a verbatim excerpt with a document, section, owner, review date, score, and citation. When evidence is insufficient, it refuses explicitly instead of guessing. No API key, no paid model, no external calls.

### Architecture

- Python 3.13 standard library retrieval engine.
- Standard-library JSON API and static file server (`src/web_server.py`).
- React 19 + TypeScript + Vite frontend in `frontend/`.
- React Router, Lucide icons, Vitest, Testing Library.

### Browser routes

| Route | Screen |
|---|---|
| `/` | Ask a question |
| `/library` | Policy library |
| `/library/:docId` | Policy detail |
| `/unanswered` | Unanswered log |
| `/how-it-works` | Live configuration and privacy boundaries |
| `*` | Not found |

### API

`/api/health`, `/api/search`, `/api/documents`, `/api/document/{id}`, `/api/unresolved`, `/api/meta`.

The server also accepts the non-`/api` aliases (`/health`, `/search`, etc.) used by older CLI/demo code.

### Run it

```powershell
cd C:\Users\PC\FIP-Capstone\Beginner\01-Teacher-FAQ-Retrieval-Assistant
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt

python app.py validate
python app.py ask "How much homework should Year 7 students get each night?"

cd frontend
npm install
npm test
npm run build
cd ..

python app.py serve-ui
```

Open <http://127.0.0.1:8000>. `serve-ui` serves the built SPA and the API from one port.

Development mode: Python API on port 8000 + Vite on port 5173.

### Evidence

- 98 Python tests.
- 37 frontend tests in 11 files.
- Production build sizes above.
- README, `docs/api_reference.md`, and CLI `serve-ui` command updated.
- All 12 policy documents are synthetic and labelled as such; they are not legal or safeguarding guidance.

### Notes for the next computer

- `requirements.txt` contains no third-party packages; the venv is optional.
- The index is committed. Rebuild only after changing source documents.
- Port 8000 is shared by default with Projects 2 and 3; run one at a time or pass another port.

---

## 6. Project 02 — Lesson Studio

**Repo:** <https://github.com/fatimamuhammadbashir/lesson-plan-prompt-workflow>
**Local:** `C:\Users\PC\FIP-Capstone\Beginner\02-Lesson-Plan-Prompt-Workflow`
**State:** Complete prototype. Repo clean at `d26c1ef`.

### What it does

A deterministic lesson-plan workflow that generates a draft from approved curriculum context, learner needs, and teacher preferences; explains every activity recommendation; and supports a full review lifecycle: **Pending Teacher Review**, **Approved**, **Rejected**, and **Needs Revision**. No paid model or API key.

### Screens

- Overview
- Lesson plans
- Review queue
- Curriculum
- New plan (Context → Learners → Review)
- Plan detail
- Activity reasoning
- Teacher edit
- Decision
- Review trail

### API

`GET /api/health`, `GET /api/meta`, `GET /api/plans`, `POST /api/plans`, `GET /api/plans/{id}`, `PATCH /api/plans/{id}`, `POST /api/plans/{id}/review`.

### Run it

```powershell
cd C:\Users\PC\FIP-Capstone\Beginner\02-Lesson-Plan-Prompt-Workflow
py -3.13 -m unittest discover -s tests -v

# API + built UI
python app.py serve

# Frontend development
cd frontend
npm install
npm run build
npm run lint
```

Default ports: API/UI on 8000, Vite dev server on 5173.

### Evidence and caveats

- **140 Python tests pass.**
- Frontend production build passes.
- `npm run lint` exits 0 with six non-blocking `react(set-state-in-effect)` warnings in hooks/pages.
- There is **no frontend test script** yet; only the production build and lint are configured.
- Project 2 was intentionally not modified during the Project 3–7 upgrade work. Its remaining work is deployment preparation, not feature completion.

---

## 7. Project 03 — Notice Studio

**Repo:** <https://github.com/fatimamuhammadbashir/classroom-notice-summarization-pipeline>
**Local:** `C:\Users\PC\FIP-Capstone\Beginner\03-Classroom-Notice-Summarization-Pipeline`
**State:** Complete. Commit `772fa4b`.

### What it does

Turns a classroom notice into a structured summary: audience, key dates and times, critical instructions, action, next step, and a completeness checklist. Teachers can edit a draft and re-run the checklist. Failures are logged without retaining notice text.

### Browser routes

| Route | Screen |
|---|---|
| `/` | Notice workspace |
| `/drafts` | Saved drafts |
| `/drafts/:noticeId` | Draft detail and teacher edit |
| `/failures` | Failure log |
| `/how-it-works` | Rules, limits, and privacy |
| `*` | Not found |

### API

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/health` | Status, version, saved/failure counts |
| GET | `/api/meta` | Limits, defaults, checklist config, samples |
| GET | `/api/notices` | Sample notice metadata |
| GET | `/api/notices/{id}` | One sample notice with full text |
| POST | `/api/summarize` | Validate, summarize, save, return result |
| POST | `/api/validate` | Character/word/sentence counts |
| GET | `/api/results?limit=N` | Recent saved results |
| GET | `/api/results/{id}` | One saved result |
| POST | `/api/results/{id}/edits` | Apply teacher edits and re-run checklist |
| GET | `/api/failures?limit=N` | Recent failure records |

### Run it

```powershell
cd C:\Users\PC\FIP-Capstone\Beginner\03-Classroom-Notice-Summarization-Pipeline
py -3.13 -m unittest discover -s tests -v

python app.py validate data/notices/year7_museum_visit.txt
python app.py summarize data/notices/year7_museum_visit.txt
python app.py demo

cd frontend
npm install
npm test
npm run build
cd ..

python app.py serve-ui
```

Open <http://127.0.0.1:8000>. Vite development port is **5174**; API proxy target is port 8000.

### Evidence

- **102 Python tests**: 81 pipeline/CLI plus 21 web-server tests.
- **42 frontend tests in 10 files**.
- Production build sizes above.
- 26/26 browser functional/responsive checks at 1440/768/390/320 px.
- 13 axe scans, 0 WCAG A/AA violations.
- `pip check` clean; `npm audit` 0 vulnerabilities.
- `.gitignore` covers `node_modules/`, `coverage/`, `.vite/`, `var/`, and build output.

### Notes

- Zero-dependency Python engine; the web layer is a stdlib JSON server, not FastAPI.
- The browser app and API are served together by `python app.py serve-ui`.
- CSP and security headers are set by the local server; CORS is local-only.

---

## 8. Project 04 — Study Flashcard Generation Service (WIP)

**Repo:** <https://github.com/fatimamuhammadbashir/study-flashcard-generation-service>
**Local:** `C:\Users\PC\FIP-Capstone\Beginner\04-Study-Flashcard-Generation-Service`
**State:** Backend service layer committed as a coherent WIP at `4458e94`. Browser app and web server are **not built**.

### What already works

The original deterministic engine is intact:

- Loads `.json`, `.txt`, and `.md` lessons with page references.
- Generates definition, function, requirement, property, date, and cloze cards.
- Validates every answer against the full lesson, the cited page, and the quoted source excerpt.
- Rejects unsupported, generic, pronoun-based, or malformed candidates.
- Detects duplicate cards with a configurable similarity threshold.
- Supports `approve`, `reject`, and `edit` review actions.
- Requires `--allow-unsupported` for ungrounded teacher edits; those cards become overrides.
- Exports approved, grounded cards to CSV, Markdown, or JSON.
- Logs failures without storing lesson text, excerpts, or full answers.

**Existing test result: 141 tests passed.** The new service module is **not yet covered by dedicated automated tests**; it was validated with a manual smoke test.

### New WIP modules committed

| File | What was added |
|---|---|
| `src/lesson_input.py` | `parse_lesson_text(...)` for pasted/API text while preserving `load_lesson_file(...)` |
| `src/pipeline.py` | `generate_deck_from_lesson(...)` to reuse an already-parsed lesson |
| `src/storage.py` | `load_deck_by_id`, `list_decks`, `count_decks`, `deck_summary`, `render_export` (in-memory exports) |
| `src/service.py` | `StudyService` and `build_service(...)` coordinating parse, validate, generate, list, load, review, export, failures, counts |

`StudyService` methods:

```text
generate_text, parse_text, validate_text, list_lessons, lesson_detail,
deck, decks, review, export, failures, counts, summary
```

### Manual smoke test result

Run against a temporary store with a two-page photosynthesis lesson:

```text
validate 2 239 Pasted Lesson
generate DECK-20261204-062602-F43597 4 pass True
list 1 Pasted Lesson 4
load DECK-20261204-062602-F43597 4
review approved 1
export DECK-...-approved.csv 1
md DECK-...-approved.md
json DECK-...-approved.json 3640
counts {'saved_decks': 1, 'failures_logged': 0}
```

Parsing, generation, listing, loading, approval, all three export formats, and counts worked.

### Configuration

`config.json` currently sets:

| Setting | Value |
|---|---|
| Minimum lesson characters | 100 |
| Maximum lesson characters | 50,000 |
| Allowed extensions | `.json`, `.txt`, `.md` |
| Maximum pages | 30 |
| Maximum generated cards | 30 |
| Maximum answer characters | 300 |
| Minimum answer characters | 3 |
| Duplicate similarity threshold | 0.82 |
| Deck directory | `var/decks` |
| Failure log | `var/logs/failures.jsonl` |

Review statuses: `pending`, `approved`, `rejected`.

### What is still missing

1. `src/web_server.py` — stdlib JSON API and static SPA hosting.
2. `serve-ui` subcommand in `src/cli.py`.
3. `tests/test_web_server.py` — API and static-hosting tests.
4. Dedicated `StudyService` tests.
5. `frontend/` — React 19 + TypeScript + Vite app.
6. README update describing the browser app.
7. Browser QA and accessibility audit.
8. Deployment.

### Planned browser design

Working name: **Lesson Foundry**.

| Route | Screen |
|---|---|
| `/` | Paste/import a lesson and generate a deck |
| `/decks` | Saved decks with quality and review counts |
| `/decks/:deckId` | Deck detail, card review, export |
| `/failures` | Failure log |
| `/how-it-works` | Grounding, duplicate, override, and privacy rules |
| `*` | Not found |

Suggested API surface, mirroring Project 3’s stdlib server:

```text
GET  /api/health
GET  /api/meta
GET  /api/lessons
GET  /api/lessons/{id}
POST /api/validate
GET  /api/decks?limit=N
POST /api/decks
GET  /api/decks/{id}
POST /api/decks/{id}/review
GET  /api/decks/{id}/export?format=csv|md|json
GET  /api/failures?limit=N
```

This endpoint list is **planned, not implemented**. Reuse Project 3’s `src/web_server.py` for routing, JSON responses, CSP/security headers, local CORS, and SPA fallback.

Planned ports: Vite **5175**, API **8000**. Port 8000 is used by Project 1 on this machine, so use another port (for example 8015) during Project 4 testing or stop the other server.

### Project 4 resume checklist

1. `git pull` in the Project 4 repo.
2. Run `py -3.13 -m unittest discover -s tests -v` and confirm 141 tests.
3. Add `tests/test_service.py` covering parse, validate, generate, list, load, review, export, failures, and counts against a temporary root.
4. Copy the Project 3 server pattern into `src/web_server.py`; expose the planned endpoints.
5. Add `serve-ui` to `src/cli.py` with `--host`, `--port`, `--static-dir`.
6. Add `tests/test_web_server.py` for health, meta, lessons, validate, generate, deck detail, review, export, failures, CORS/security headers, and SPA fallback.
7. Scaffold `frontend/` from Project 3; keep React 19, TypeScript, Vite, React Router, Lucide, Vitest, and Testing Library.
8. Implement the five routes and all loading/empty/error states.
9. Run `npm test`, `npm run build`, browser QA at 1440/768/390/320 px, and an axe audit.
10. Update the README with commands, endpoints, test counts, accessibility results, and privacy notes.
11. Commit and push. Deployment stays blocked until the Vercel decision below.

### Important boundaries

- Do not add a paid model or fake AI feature.
- Every card must remain grounded in the supplied lesson.
- Cards start `pending`.
- Default export is `approved` + grounded only; overrides are excluded unless `include_overrides`.
- Unsupported edits require explicit `allow_unsupported`, become `override: true`, and set deck quality to `needs_attention`.
- Failure logs must never store lesson text, excerpts, or full answers.
- There is no `app.py`; entry points are `flashcards.py`, `python -m src.cli`, and `python -m src`.

---

## 9. Project 05 — Education Helpdesk Routing Assistant

**Repo:** <https://github.com/fatimamuhammadbashir/education-helpdesk-routing-assistant>
**Local:** `C:\Users\PC\FIP-Capstone\Beginner\05-Education-Helpdesk-Routing-Assistant`
**State:** Complete CLI prototype. **158 tests pass.** Clean at `7f52ab5`.

### What it does

Parses school support tickets from JSON, text, or Markdown; applies 13 explicit category prompts; scores routing confidence from category separation and evidence strength; auto-routes clear tickets; sends borderline tickets to human review and low-confidence tickets to Helpdesk Triage with follow-up questions. It never guesses a department.

Supports human review, manual override with a required reason, and a privacy-safe JSONL audit trail.

### Run it

```powershell
cd C:\Users\PC\FIP-Capstone\Beginner\05-Education-Helpdesk-Routing-Assistant
py -3.13 -m unittest discover -s tests -v
python demo.py

python helpdesk.py route data/tickets/sample_tickets.json
python helpdesk.py route data/tickets/uncertain_tickets.json
python helpdesk.py queue
python helpdesk.py events --limit 20
```

Commands: `categories`, `parse`, `route`, `show`, `queue`, `review`, `override`, `events`.

### Evidence

- 158 tests.
- 15 clear sample tickets + 4 uncertain tickets + a text-format ticket.
- Demo writes `outputs/demo_transcript.md`.
- Only the Python standard library; no network calls, API keys, or paid services.

### Remaining work

No browser UI and no deployment. If the portfolio needs a web demo, add a stdlib API and React app using the Project 3 pattern, or keep it as a documented CLI project.

---

## 10. Project 06 — Exam Rubric Interpretation Assistant

**Repo:** <https://github.com/fatimamuhammadbashir/exam-rubric-interpretation-assistant>
**Local:** `C:\Users\PC\FIP-Capstone\Beginner\06-Exam-Rubric-Interpretation-Assistant`
**State:** Complete CLI prototype. **163 tests pass.** Clean at `7b80fc5`.

### What it does

Loads a rubric, extracts and normalizes criteria, drafts student-facing explanations from rubric evidence, generates a human reviewer checklist, and flags internal rubric mismatches. It **never scores student work and never assigns a final grade**; `final_grade` remains `null` before and after review.

Critical mismatches block approval; warnings require an acknowledging note. Approval covers explanatory wording only.

### Run it

```powershell
cd C:\Users\PC\FIP-Capstone\Beginner\06-Exam-Rubric-Interpretation-Assistant
py -3.13 -m unittest discover -s tests -v
python demo.py

python rubrics.py extract data/rubrics/sample_rubric.json
python rubrics.py flags data/rubrics/sample_rubric.json
python rubrics.py explain data/rubrics/sample_rubric.json
python rubrics.py checklist data/rubrics/sample_rubric.json
python rubrics.py analyze data/rubrics/sample_rubric.json
```

Commands: `extract`, `flags`, `explain`, `checklist`, `analyze`, `review`.

### Evidence

- 163 tests.
- Two clean sample rubrics + one intentionally mismatched rubric.
- Six global reviewer checks plus four checks per criterion.
- Deterministic demo writes `outputs/demo_transcript.md`.
- No network, API key, or paid service.

### Remaining work

No browser UI and no deployment.

---

## 11. Project 07 — Curriculum Vocabulary Companion

**Repo:** <https://github.com/fatimamuhammadbashir/curriculum-vocabulary-companion>
**Local:** `C:\Users\PC\FIP-Capstone\Beginner\07-Curriculum-Vocabulary-Companion`
**State:** Complete CLI prototype, published on GitHub. **174 tests pass.** Clean at `7b011aa`.

### What it does

A reviewed course glossary of 12 computing terms with aliases, learner-level definitions, learning hints, related terms, common misconceptions, worked examples, and review provenance. Supports exact/alias lookup, deterministic spelling suggestions, worked examples, and feedback capture.

Unknown terms return `not_found` and **no generated definition**. Feedback is appended to local JSONL without copying definitions.

### Run it

```powershell
cd C:\Users\PC\FIP-Capstone\Beginner\07-Curriculum-Vocabulary-Companion
py -3.13 -m unittest discover -s tests -v

python -B -X utf8 vocab.py glossary
python -B -X utf8 vocab.py lookup algorithm --level beginner
python -B -X utf8 vocab.py lookup "application programming interface" --level intermediate
python -B -X utf8 vocab.py example debugging
python -B -X utf8 vocab.py feedback algorithm --rating helpful
python -B -X utf8 vocab.py validate
```

### Evidence

- 174 tests.
- 12 reviewed terms.
- Unknown-term path returns a non-zero exit code, no definition, and suggestions.
- No third-party packages, network calls, API keys, or credentials.

### Remaining work

No browser UI and no deployment.

---

## 12. B-track details

### B4 — Student Results API

FastAPI service with Pydantic validation and HTTP Basic auth. Manages subjects, assessments, and student scores; calculates per-subject and overall averages; returns consistent JSON errors. Includes a Postman collection, sample JSON, API docs, and six pytest modules.

- **Verified today:** 63 tests passed in the repo virtualenv.
- Run: activate `.venv`, then `python -m pytest -q`.
- This is an API project; no frontend.

### B5 — Data Handling with Python

Northbridge Community Library synthetic dataset. Loads CSV, JSON, and delimited text; profiles, cleans, transforms, validates, and exports cleaned CSV/JSON/text plus a data dictionary, decision log, before/after profile, and reproducibility evidence.

- Raw data verified against SHA-256 manifest: 3/3.
- Cleaned outputs regenerated and hash-checked: 16/16.
- Data-quality validation: 27/27 checks pass.
- Seed 42; self-contained and independent of B4.
- See `README.md` for the reproduction commands and `requirements-lock.txt`.

### B6 — Statistics, Linear Algebra Intuition, and Visualization

Analysis of 1,044 Portuguese secondary students (Mathematics n=395; Portuguese n=649) from the Kaggle mirror of the UCI Student Performance dataset. Covers descriptive statistics, sampling/composition, hypothesis tests, correlations, effect sizes, multiple-comparison correction, bootstrap confidence intervals, and a worked cosine-similarity example.

- Notebook executed end to end with zero errors.
- 7 charts.
- 25/25 spreadsheet cross-checks PASS.
- **FIP submission is still pending** per the repository README.

### B7 — Machine Learning Foundations

Compares Logistic Regression and a Decision Tree on the same stratified train/test split to identify students who may need additional learning support before the first period grade is available.

- Notebook executed end to end; 5 charts including both confusion matrices and the tree.
- Explicit model card; not a validated student-risk tool; must not be used for high-stakes decisions.
- **FIP submission is still pending** per the repository README.

### B8 — LangChain Q&A Assistant

LangChain 1.x + OpenAI Q&A chain with a clear prompt template, reusable LCEL chain, three-turn in-memory history, input validation, safe API-key handling, and friendly API errors.

- **11 offline tests passed** today with unittest.
- Live OpenAI Q&A evidence is pending because no API credits were available.
- Live mode needs `OPENAI_API_KEY` in a local `.env`; only `.env.example` is committed.
- Notebook is complete but not executed.

### B9 — Real-Time Information Assistant

LangChain tools wrapping two free, keyless public APIs:

- Open-Meteo geocoding + current forecast for weather.
- Frankfurter v2 reference rates for currency conversion.
- `ChatOpenAI` for live routing; `FakeListChatModel` offline.

- **66 offline tests passed, 6 live tests skipped** today; 23 subtests passed.
- 6 live public-API tests previously passed on 2026-11-16.
- Live OpenAI routing is untested (no API key/credits).
- Weather values are model estimates, not local measurements; Frankfurter rates are reference rates, not trading quotes.
- Live mode needs `OPENAI_API_KEY`; only `.env.example` is committed.

---

## 13. Security and repository hygiene

The following are excluded and must stay excluded:

```text
.env
.env.*
.venv/
venv/
node_modules/
dist/
build/
coverage/
.vite/
var/
__pycache__/
*.py[cod]
.pytest_cache/
.mypy_cache/
.ruff_cache/
.coverage
htmlcov/
*.log
*.pem
*.key
```

Rules:

- Never commit real API keys, tokens, passwords, `.env` files, virtual environments, dependency folders, build output, runtime decks/results/logs, or local databases.
- B8 and B9 require `OPENAI_API_KEY` only in a local `.env`; the repos contain `.env.example` only.
- B4 uses HTTP Basic auth; do not commit real credentials or production secrets.
- Frontends must never receive API keys. All current browser apps are local-only and make no external calls.
- All capstone datasets and policy/notice/lesson/rubric content are synthetic or explicitly sourced; they are not real school guidance.
- If a token is ever exposed, revoke it in GitHub settings, generate a new one, and do not rewrite the handoff with the secret.
- Before each commit: `git status --short`, `git diff --cached --name-only`, and check for `.env`, `node_modules`, `dist`, `var`, `coverage`, and large files.

---

## 14. Vercel and hosting status

### Current status

- Vercel CLI **68.2.0** is installed.
- `vercel whoami` reports **Logged out**.
- **No deployment has been made.**
- **No live URL exists for any project.**
- Do not put an unverified URL in a README, résumé, or portfolio.

### Why deployment is not a one-command static deploy

Projects 1, 2, and 3 are not static-only sites:

- The React app is built into `frontend/dist/`.
- A Python standard-library HTTP server serves both the built SPA and the JSON API on one port.
- Deploying only `frontend/dist/` to Vercel would produce a broken app because `/api/*` would not exist.
- Vercel’s static hosting does not run these long-lived Python HTTP servers as-is.

Project 4 will have the same shape once its web layer exists. Projects 5–7 are CLI-only, so Vercel is not applicable unless a browser demo is built.

### Viable options

1. **Python-capable host** (Render, Fly.io, Railway, or a VPS) for Projects 1–3 and later 4. This preserves the current single-port architecture and is the least risky path.
2. **Vercel with serverless adaptation** — rewrite the API handlers as Vercel Python functions and deploy the Vite frontend separately. This requires real code changes and end-to-end testing; it is not just `vercel deploy`.
3. **Static portfolio on Vercel + separate live demos** — a portfolio index can be static, with each app hosted where its Python API runs. This is often the cleanest presentation.

### Deployment sequence when ready

1. Run `vercel login` and select the correct account/scope.
2. Choose one hosting option above and document it.
3. Deploy one project at a time, starting with Project 1.
4. Verify `GET /api/health`, the SPA routes, and a real search/summarize/generate flow on the deployed URL.
5. Only then add the live URL to the README and portfolio.
6. Repeat for Projects 2 and 3; finish Project 4 first.
7. Record each verified URL and deployment date in this handoff.

**Blocked until:** `vercel login` plus a hosting-architecture decision.

---

## 15. Open items / TODO

### Highest priority

- [ ] Build Project 4 web server, `serve-ui`, tests, and Lesson Foundry frontend.
- [ ] Add dedicated tests for `StudyService`.
- [ ] Decide the hosting architecture for Python-backed browser apps.
- [ ] Run `vercel login`; deploy and verify Projects 1–3 one at a time.
- [ ] Update READMEs with verified live URLs only after testing.

### Quality follow-ups

- [ ] Add a frontend test script and tests to Project 2.
- [ ] Address or intentionally accept Project 2’s six lint warnings.
- [ ] Run an axe-core accessibility audit on Projects 1 and 2 (Project 3 is already clean).
- [ ] Add browser QA notes for Projects 1 and 2 similar to Project 3’s 26/26 record.
- [ ] Consider a small portfolio index page linking all 13 repos and any live demos.
- [ ] Confirm whether B1–B3 exist elsewhere; they are absent from this workspace.
- [ ] B6 and B7: complete FIP submission.
- [ ] B8: capture live OpenAI evidence when credits are available.
- [ ] B9: test live OpenAI routing when a key is available.

### Do not regress

- [ ] Keep Python logic, tests, data, and project protections intact.
- [ ] Do not overwrite repositories or force-push.
- [ ] Do not add fake AI features, invented statistics, or unsupported claims.
- [ ] Keep every app mobile-first, responsive, accessible, and usable on low bandwidth.
- [ ] Keep the no-secrets rule.

---

## 16. Quick command reference

### Python tests

```powershell
# Run from each project root
py -3.13 -m unittest discover -s tests -v
```

### Frontend checks

```powershell
cd frontend
npm install
npm test          # Projects 1 and 3
npm run lint      # Project 2
npm run build
```

### Browser apps

```powershell
# Project 1
python app.py serve-ui

# Project 2
python app.py serve

# Project 3
python app.py serve-ui
```

Then open <http://127.0.0.1:8000>.

### Default ports

| Project | API / production UI | Vite dev |
|---|---|---|
| 01 Policy Desk | 8000 | 5173 |
| 02 Lesson Studio | 8000 | 5173 |
| 03 Notice Studio | 8000 | 5174 |
| 04 Lesson Foundry (planned) | 8000, use 8015 if busy | 5175 (planned) |

Only one app can own port 8000 at a time. Pass `--port` where supported.

### Git checks

```powershell
git status --short
git log --oneline -3
git log origin/main -1 --oneline
git remote -v
```

### Push a project

```powershell
git add -A
git diff --cached --name-only
git commit -m "Meaningful message"
git push -u origin main
```

---

## 17. Handoff verification record

| Check | Result |
|---|---|
| All 13 project working trees clean after pushes | Yes |
| Project 1 pushed | `eaed914` |
| Project 3 pushed | `772fa4b` |
| Project 4 WIP pushed | `4458e94` |
| Project 2, 5, 6, 7 already clean and current | Yes |
| B4–B9 already clean and current | Yes |
| Secrets/build/runtime files staged | None found |
| Central handoff repo | Created and pushed separately |
| Vercel login | Still blocked / logged out |
| Live URLs claimed | None |

If something below disagrees with a project README, the project README is the source of truth for that project’s commands and architecture. This handoff is the source of truth for **cross-project state and next steps**.
