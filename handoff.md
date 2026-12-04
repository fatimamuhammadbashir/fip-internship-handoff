# FIP Internship Program — Master Handoff

**Snapshot:** 4 December 2026
**Prepared on:** Windows 11, `C:\Users\PC`
**GitHub account:** [`fatimamuhammadbashir`](https://github.com/fatimamuhammadbashir)
**Purpose:** Move the whole internship portfolio to another computer without losing context, test evidence, pending work, or deployment constraints.

This repository is a **central handoff only**. The actual code lives in 14 separate GitHub repositories: eight FIP Beginner capstones and six B-track projects (B4-B9). All of them are pushed to `main`. The working trees are clean as of this snapshot.

> **Live deployment verified on 4 December 2026.** All eight Beginner capstones are deployed to Vercel and each was checked end-to-end:
>
> - Policy Desk - <https://fip-policy-desk.vercel.app>
> - Lesson Studio - <https://fip-lesson-studio.vercel.app>
> - Notice Studio - <https://fip-notice-studio.vercel.app>
> - Lesson Foundry - <https://fip-lesson-foundry.vercel.app>
> - Triage Desk - <https://fip-triage-desk.vercel.app>
> - Rubric Lens - <https://fip-rubric-lens.vercel.app>
> - Wordbank - <https://fip-wordbank.vercel.app>
> - Study Lantern - <https://fip-study-lantern.vercel.app>
>
> Vercel functions use ephemeral `/tmp` storage, so records created on the live demos may reset when a function instance recycles. Run the local browser server for persistent data.

---

## 1. What exists right now

### Beginner capstones (7 projects)

| # | Project | Browser brand | Current state | Python tests | Frontend tests | Latest commit |
|---|---|---|---|---|---|---|
| 01 | Teacher FAQ Retrieval Assistant | **Policy Desk** | Complete browser app + Vercel deployment | **98 passed** | **37 passed / 11 files** | `0739085` |
| 02 | Lesson Plan Prompt Workflow | **Lesson Studio** | Complete browser app + Vercel deployment | **140 passed** | No test script configured | `4fadb67` |
| 03 | Classroom Notice Summarization Pipeline | **Notice Studio** | Complete browser app + Vercel deployment | **102 passed** | **42 passed / 10 files** | `d65b728` |
| 04 | Study Flashcard Generation Service | **Lesson Foundry** | Complete browser app + Vercel deployment | **153 passed** | **40 passed / 9 files** | `d59b9f7` |
| 05 | Education Helpdesk Routing Assistant | **Triage Desk** | Complete browser app + Vercel deployment | **182 passed** | **3 passed / 1 file** | `c3b9ae8` |
| 06 | Exam Rubric Interpretation Assistant | **Rubric Lens** | Complete browser app + Vercel deployment | **185 passed** | **3 passed / 1 file** | `68a06a5` |
| 07 | Curriculum Vocabulary Companion | **Wordbank** | Complete browser app + Vercel deployment | **194 passed** | **3 passed / 1 file** | `11a51a9` |
| 08 | Study Goal Reflection Assistant | **Study Lantern** | Complete browser app + Vercel deployment | **93 passed** | **25 passed / 6 files** | `3f171f2` |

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
| `C:\Users\PC\FIP-Capstone\Beginner\08-Study-Goal-Reflection-Assistant` | `https://github.com/fatimamuhammadbashir/study-goal-reflection-assistant` |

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
git clone https://github.com/fatimamuhammadbashir/study-goal-reflection-assistant.git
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
| 04 Lesson Foundry | `py -3.13 -m unittest discover -s tests` | **153 passed** |
| 04 Lesson Foundry frontend | `cd frontend; npm test` | **40 passed / 9 files** |
| 05 Triage Desk | `py -3.13 -m unittest discover -s tests` | **182 passed** |
| 05 Triage Desk frontend | `cd frontend; npm test` | **3 passed / 1 file** |
| 06 Rubric Lens | `py -3.13 -m unittest discover -s tests` | **185 passed** |
| 06 Rubric Lens frontend | `cd frontend; npm test` | **3 passed / 1 file** |
| 04 Lesson Foundry frontend | `cd frontend; npm run build` | Passed: 339.99 kB JS / 102.93 kB gzip; 37.37 kB CSS / 7.89 kB gzip |
| 05 Triage Desk frontend | `cd frontend; npm run build` | Passed |
| 06 Rubric Lens frontend | `cd frontend; npm run build` | Passed |
| 07 Wordbank | `py -3.13 -m unittest discover -s tests` | **194 passed** |
| 07 Wordbank frontend | `cd frontend; npm test` | **3 passed / 1 file** |
| 07 Wordbank frontend | `cd frontend; npm run build` | Passed |
| 08 Study Lantern | `py -3.13 -m unittest discover -s tests` | **93 passed** |
| 08 Study Lantern frontend | `cd frontend; npm test` | **25 passed / 6 files** |
| 08 Study Lantern frontend | `cd frontend; npm run build` | Passed: 337.80 kB JS / 101.46 kB gzip; 45.77 kB CSS / 9.07 kB gzip |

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
**State:** Complete. Commit `0739085`.
**Live:** <https://fip-policy-desk.vercel.app>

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
**State:** Complete prototype. Repo clean at `4fadb67`.
**Live:** <https://fip-lesson-studio.vercel.app>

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
**State:** Complete. Commit `d65b728`.
**Live:** <https://fip-notice-studio.vercel.app>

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

## 8. Project 04 - Study Flashcard Generation Service (Lesson Foundry)

**Repo:** <https://github.com/fatimamuhammadbashir/study-flashcard-generation-service>
**Local:** `C:\Users\PC\FIP-Capstone\Beginner\04-Study-Flashcard-Generation-Service`
**State:** Complete browser app, CLI, JSON API and deployment. **153 Python tests + 40 frontend tests pass.** Clean at `d59b9f7`.
**Live:** <https://fip-lesson-foundry.vercel.app>

### What it does

The deterministic flashcard engine is unchanged: it parses `.json`, `.txt` and `.md` lessons, generates definition, cloze, date and list cards, validates every answer against the full lesson, the cited page and the quoted excerpt, removes duplicates, supports approve/reject/edit review, records unsupported edits as explicit overrides, exports approved grounded cards, and writes privacy-safe failure events.

The browser app adds:

- A lesson workshop with paste, file upload, sample lessons and a validation preview.
- Saved decks with quality and review counts.
- Per-card review with grounding evidence, review history and an explicit override path.
- CSV, Markdown and JSON export controls.
- A failure-log view that shows causes, pages and rules without lesson text.
- A method page covering grounding, duplicates, overrides and export rules.

### Routes

`/`, `/decks`, `/decks/:deckId`, `/failures`, `/how-it-works`, 404.

### Local run

```powershell
cd C:\Users\PC\FIP-Capstone\Beginner\04-Study-Flashcard-Generation-Service
py -3.13 -m unittest discover -s tests -v
cd frontend
npm install
npm test
npm run build
cd ..
python app.py serve-ui
```

Vite development port is **5175**. Production storage defaults to `var/` locally and `/tmp/var` on Vercel.

### Deployment notes

Static Vite build plus `api/index.py`. Vercel rewrites `/api/*` to the function and presents `/api/index` to Python, so the browser sends `X-Original-Path` and the wrapper restores it before the existing handler runs. Routes use filesystem-first handling so JavaScript and CSS are not swallowed by the SPA fallback.

### Important boundaries

- Every card remains grounded in the supplied lesson.
- Cards start `pending`; nothing is auto-approved.
- Default export is approved + grounded only; overrides are opt-in.
- Failure logs never store lesson text, excerpts or full answers.

---

## 9. Project 05 - Education Helpdesk Routing Assistant (Triage Desk)

**Repo:** <https://github.com/fatimamuhammadbashir/education-helpdesk-routing-assistant>
**Local:** `C:\Users\PC\FIP-Capstone\Beginner\05-Education-Helpdesk-Routing-Assistant`
**State:** Complete browser app, CLI, JSON API and deployment. **182 Python tests pass.** Clean at `c3b9ae8`.
**Live:** <https://fip-triage-desk.vercel.app>

### What it does

Parses school support tickets from JSON, text or Markdown; applies 13 explicit category prompts; scores confidence from category separation and evidence strength; auto-routes clear tickets; sends borderline tickets to human review and low-confidence tickets to Helpdesk Triage with follow-up questions. It never guesses a department.

The browser app adds a ticket composer, sample rail, review queue, per-ticket evidence and score inspection, review resolution, reasoned overrides, and a privacy-safe audit-event view.

### Routes

`/`, `/queue`, `/tickets/:ticketId`, `/events`, `/how-it-works`, 404.

### Local run

```powershell
cd C:\Users\PC\FIP-Capstone\Beginner\05-Education-Helpdesk-Routing-Assistant
py -3.13 -m unittest discover -s tests -v
cd frontend
npm install
npm run build
cd ..
python helpdesk.py serve-ui
```

Vite development port is **5176**. Runtime storage defaults to `var/` locally and `/tmp/var` on Vercel.

### Boundaries

- Categories and weights are fixed configuration, not a generative model.
- Uncertain tickets stay in the review queue until a person resolves them.
- Overrides require a written reason and remain in the audit history.
- Event logs store identifiers and outcomes, never request text.

---

## 10. Project 06 - Exam Rubric Interpretation Assistant (Rubric Lens)

**Repo:** <https://github.com/fatimamuhammadbashir/exam-rubric-interpretation-assistant>
**Local:** `C:\Users\PC\FIP-Capstone\Beginner\06-Exam-Rubric-Interpretation-Assistant`
**State:** Complete browser app, CLI, JSON API and deployment. **185 Python tests pass.** Clean at `68a06a5`.
**Live:** <https://fip-rubric-lens.vercel.app>

### What it does

Loads a rubric, extracts and normalizes criteria, draft student-facing explanations from rubric evidence, generates a human reviewer checklist, and flags internal rubric mismatches. It **never scores student work and never assigns a final grade**; `final_grade` remains `null` before and after review.

The browser app adds sample loading, full criterion and level inspection, mismatch evidence, explanatory-draft review, the reviewer checklist, and approve / request-changes / reject decisions. Critical mismatches block approval; warnings need an acknowledging note.

### Routes

`/`, `/analyses`, `/analyses/:analysisId`, `/how-it-works`, 404.

### Local run

```powershell
cd C:\Users\PC\FIP-Capstone\Beginner\06-Exam-Rubric-Interpretation-Assistant
py -3.13 -m unittest discover -s tests -v
cd frontend
npm install
npm run build
cd ..
python rubrics.py serve-ui
```

Vite development port is **5177**. Runtime storage defaults to `var/` locally and `/tmp/var` on Vercel.

### Boundaries

- Explanatory drafts only; no student score and no final grade.
- A named human reviewer must approve drafts before explanatory use.
- Critical mismatch flags block approval.
- The assistant cannot approve its own output.

---

## 11. Project 07 - Curriculum Vocabulary Companion (Wordbank)

**Repo:** <https://github.com/fatimamuhammadbashir/curriculum-vocabulary-companion>
**Local:** `C:\Users\PC\FIP-Capstone\Beginner\07-Curriculum-Vocabulary-Companion`
**State:** Complete browser app, CLI, JSON API and deployment. **194 Python tests pass.** Clean at `11a51a9`.
**Live:** <https://fip-wordbank.vercel.app>

### What it does

A reviewed course glossary of 12 computing terms with aliases, learner-level definitions, learning hints, related terms, common misconceptions, worked examples and review provenance. Supports exact/alias lookup, deterministic spelling suggestions, worked examples and feedback capture.

The browser app adds a lookup workspace, full glossary browsing with level filtering and search, a term page with every reviewed definition, worked examples, related terms and provenance, a feedback form, and a content/privacy method page.

### Routes

`/`, `/glossary`, `/terms/:termId`, `/how-it-works`, 404.

### Local run

```powershell
cd C:\Users\PC\FIP-Capstone\Beginner\07-Curriculum-Vocabulary-Companion
py -3.13 -m unittest discover -s tests -v
cd frontend
npm install
npm run build
cd ..
python vocab.py serve-ui
```

Vite development port is **5178**. Feedback storage defaults to `var/` locally and `/tmp/var/feedback` on Vercel.

### Boundaries

- Definitions and examples come only from the reviewed glossary.
- Unknown or ambiguous terms are returned honestly, with suggestions where available.
- Feedback never copies definition text.
- There is no generated definition and no external model in the lookup path.

---

## 12. Project 08 - Study Goal Reflection Assistant (Study Lantern)

**Repo:** <https://github.com/fatimamuhammadbashir/study-goal-reflection-assistant>
**Local:** `C:\Users\PC\FIP-Capstone\Beginner\08-Study-Goal-Reflection-Assistant`
**State:** Complete browser app, CLI, JSON API, demo and deployment. **93 Python tests + 25 frontend tests pass.** Clean at `3f171f2`.
**Live:** <https://fip-study-lantern.vercel.app>

### What it does

Turns a short self-reported study journal into a bounded, confirmable weekly goal. It extracts literal focus and barrier cues, proposes a workload from reported time and confidence, retrieves reviewed reflective prompts, and waits for confirmation. Confirmed goals accept self-reported check-ins and produce a progress summary plus one rule-based next action.

### The central guardrail

A journal cannot establish ability. Study Lantern therefore:

- labels all confidence and check-in data as self-reported;
- uses confidence only to cap the number of proposed sessions;
- requires confirmation before a goal is saved;
- withholds averages and trend language until at least two check-ins;
- uses process success criteria, never grades or mastery claims;
- never calls an external model or predicts a result.

### Routes

`/`, `/goals`, `/goals/:goalId`, `/how-it-works`, 404.

### Run and test

```powershell
cd C:\Users\PC\FIP-Capstone\Beginner\08-Study-Goal-Reflection-Assistant
py -3.13 -m unittest discover -s tests -v
py -3.13 demo.py
cd frontend
npm install
npm test
npm run build
cd ..
py -3.13 app.py serve-ui
```

Vite development port is **5179**. Runtime server storage defaults to `var/goals/`.

### Deployment note

The Vercel function filesystem is ephemeral, so the browser keeps confirmed goals in `localStorage` and calls the stateless `/api/compute` endpoint to recompute summaries, next actions and prompts. A goal link is therefore local to the browser that created it. The local server and CLI still use the durable JSON goal store.

### Verification

- Python: **93 passed**.
- Frontend: **25 passed / 6 files**.
- Production build passed.
- Live: `/api/health`, JS/CSS assets, proposal → confirmation → one check-in → second check-in and `/api/compute` all returned the expected results.
- Saved goals do not contain the raw journal or selected cue sentences.

---
## 13. B-track details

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

## 14. Security and repository hygiene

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
- Frontends must never receive API keys. All current browser apps run locally or on Vercel and make no external calls.
- All capstone datasets and policy/notice/lesson/rubric content are synthetic or explicitly sourced; they are not real school guidance.
- If a token is ever exposed, revoke it in GitHub settings, generate a new one, and do not rewrite the handoff with the secret.
- Before each commit: `git status --short`, `git diff --cached --name-only`, and check for `.env`, `node_modules`, `dist`, `var`, `coverage`, and large files.

---

## 15. Vercel deployment status (verified)

### Account and projects

Vercel account: `fatimamuhammadbashir79-7749`
Team: `fatima-fdbd`
All seven projects are deployed to production and were verified on 4 December 2026.

| # | Project | Live URL | Vercel project |
|---|---|---|---|
| 01 | Policy Desk | <https://fip-policy-desk.vercel.app> | `fip-policy-desk` |
| 02 | Lesson Studio | <https://fip-lesson-studio.vercel.app> | `fip-lesson-studio` |
| 03 | Notice Studio | <https://fip-notice-studio.vercel.app> | `fip-notice-studio` |
| 04 | Lesson Foundry | <https://fip-lesson-foundry.vercel.app> | `fip-lesson-foundry` |
| 05 | Triage Desk | <https://fip-triage-desk.vercel.app> | `fip-triage-desk` |
| 06 | Rubric Lens | <https://fip-rubric-lens.vercel.app> | `fip-rubric-lens` |
| 07 | Wordbank | <https://fip-wordbank.vercel.app> | `fip-wordbank` |
| 08 | Study Lantern | <https://fip-study-lantern.vercel.app> | `fip-study-lantern` |

### Architecture

Each app is a static Vite build in `frontend/dist` plus one Python function at `api/index.py`:

- The function imports the project's existing service and web handler.
- Runtime storage is redirected to `/tmp/var` because the deployed filesystem is read-only.
- `vercel.json` sets `framework: "vite"`, the frontend build/install commands, `outputDirectory`, and filesystem-first routes.
- `/api/(.*)` rewrites to `/api/index`; the SPA fallback runs only after filesystem checks, so assets load correctly.
- Flask/FastAPI were not introduced. The Python standard library remains the only backend dependency.

### Critical routing fix

Vercel gives the Python function the rewritten path `/api/index`, not the original API path. The browser client sends the original path in `X-Original-Path`; each `api/index.py` wrapper validates it starts with `/api/`, restores `self.path`, then delegates to the existing handler. Query strings and dynamic deck/ticket/analysis/term IDs work live.

### Deployment protection

Vercel Authentication (SSO) was disabled on all seven projects so the links are publicly accessible. Protection bypass secrets may still exist on the projects; they are not stored in any repository.

### Storage caveat

Vercel functions use ephemeral `/tmp` storage. Records created on the live demos (decks, plans, summaries, tickets, analyses, feedback) can disappear when a function instance recycles. The apps work end-to-end while an instance is warm, but they are not durable multi-user services. For persistent local data, run the browser server locally.

### Verification performed

For every project:

- `/api/health` returned HTTP 200 with the expected service name.
- The built JavaScript and CSS returned HTTP 200 with the correct content type.
- A client-side deep link returned the SPA HTML.
- At least one real workflow was run end-to-end through the live API.

Workflow checks:

- Policy Desk: search returned resolved results from the document index.
- Lesson Studio: created and reloaded a lesson plan.
- Notice Studio: summarized and reloaded a notice result.
- Lesson Foundry: generated a 7-card deck, loaded it, approved a card, and exported approved CSV.
- Triage Desk: created a 4-ticket batch, saw the review queue and audit records.
- Rubric Lens: analyzed the clean biology rubric and approved it with `final_grade: null`.
- Wordbank: looked up `algorithm`, loaded the 12-term glossary and stored feedback.

### Redeploy

```powershell
cd <project folder>
vercel deploy --prod --yes --project <project-name>
```

---

## 16. Open items / TODO

### Completed

- [x] Build Project 4 web server, `serve-ui`, tests and the Lesson Foundry frontend.
- [x] Add dedicated web-server tests for Project 4.
- [x] Build browser apps for Projects 5, 6 and 7.
- [x] Decide the hosting architecture: static Vite + Vercel Python function per app.
- [x] Deploy and verify all eight Beginner capstones.
- [x] Add verified live URLs to project READMEs and this handoff.
- [x] Keep runtime data, `.env`, `node_modules`, `dist`, `var/` and build output out of Git.

### Quality follow-ups

- [ ] Add a frontend test script and tests to Project 2.
- [x] Add frontend API tests to Projects 5, 6 and 7.
- [ ] Run axe-core audits on Projects 1, 2, 4, 5, 6 and 7 (Project 3 already has a clean record).
- [ ] Add recorded browser QA notes for Projects 1, 2, 4, 5, 6 and 7 similar to Project 3's 26/26 record.
- [ ] Consider a small static portfolio index linking all 14 repos and the eight live demos.
- [ ] Confirm whether B1-B3 exist elsewhere; they are absent from this workspace.
- [ ] B6 and B7: complete FIP submission.
- [ ] B8: capture live OpenAI evidence when credits are available.
- [ ] B9: test live OpenAI routing when a key is available.

### Do not regress

- [ ] Keep Python logic, tests, data and project protections intact.
- [ ] Do not overwrite repositories or force-push.
- [ ] Do not add fake AI features, invented statistics or unsupported claims.
- [ ] Keep every app mobile-first, responsive, accessible and usable on low bandwidth.
- [ ] Keep the no-secrets rule.

---

## 17. Quick command reference

### Python tests

```powershell
# Run from each project root
py -3.13 -m unittest discover -s tests -v
```

### Frontend checks

```powershell
cd frontend
npm install
npm test          # Projects 1, 3, 4, 5, 6 and 7
npm run build     # All seven
```

Project 2 has lint but no frontend test script. Projects 5, 6 and 7 are type-checked and production-built; their Python suites cover the backend.

### Browser apps

```powershell
# Project 1
python app.py serve-ui

# Project 2
python app.py serve

# Project 3
python app.py serve-ui

# Project 4
python app.py serve-ui

# Project 5
python helpdesk.py serve-ui

# Project 6
python rubrics.py serve-ui

# Project 7
python vocab.py serve-ui

# Project 8
python app.py serve-ui
```

Then open <http://127.0.0.1:8000>.

### Default ports

| Project | API / production UI | Vite dev |
|---|---|---|
| 01 Policy Desk | 8000 | 5173 |
| 02 Lesson Studio | 8000 | 5173 |
| 03 Notice Studio | 8000 | 5174 |
| 04 Lesson Foundry | 8000 | 5175 |
| 05 Triage Desk | 8000 | 5176 |
| 06 Rubric Lens | 8000 | 5177 |
| 07 Wordbank | 8000 | 5178 |
| 08 Study Lantern | 8000 | 5179 |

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

## 18. Handoff verification record

| Check | Result |
|---|---|
| All 14 project working trees clean after pushes | Yes |
| Project 1 pushed | `0739085` |
| Project 2 pushed | `4fadb67` |
| Project 3 pushed | `d65b728` |
| Project 4 complete | `d59b9f7` |
| Project 5 complete | `c3b9ae8` |
| Project 6 complete | `68a06a5` |
| Project 7 complete | `11a51a9` |
| Project 8 complete | `3f171f2` |
| B4-B9 already clean and current | Yes |
| Secrets/build/runtime files staged | None found |
| Central handoff repo | Updated separately |
| Vercel login | Complete as `fatimamuhammadbashir79-7749` |
| Live URLs verified | Eight of eight |
| Live workflow checks | Eight of eight |

If something below disagrees with a project README, the project README is the source of truth for that project's commands and architecture. This handoff is the source of truth for **cross-project state and next steps**.
