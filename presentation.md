# FIP Internship Portfolio — Presentation Notes

**Eight deployed capstones + B-track evidence**  
Prepared 4 December 2026

> How to use this document: each `##` section is one slide. “Say this” is a short spoken explanation; “Show this” is the demo path; “Evidence” is the proof to mention. All links were verified before this document was written.

---

## Slide 1 — Portfolio at a glance

**Eight capstones. Eight live apps. One consistent engineering approach.**

| Track | What it demonstrates |
|---|---|
| Beginner capstones | Python services, rule-based logic, React interfaces, testing, deployment |
| B4–B9 | APIs, data handling, statistics, machine learning, LangChain and real-time tools |

**The through-line:** build the deterministic core first, prove it with tests, then give it a clear interface and an honest account of its limits.

**Say this:**

> “I built eight Beginner capstones and completed six B-track projects. The capstones are not mock-ups: each has a Python service, a React client, automated tests, a README and a public Vercel deployment. The common pattern is to keep the logic deterministic and inspectable, then layer a browser interface on top.”

---

## Slide 2 — Shared architecture

**Static React frontend + one Python function per app.**

```text
Browser (React + Vite)
        │  /api/...
        ▼
Vercel rewrite → api/index.py
        │
        ▼
Existing stdlib Python handler
        │
        ├── validated JSON
        ├── local files in /tmp/var on Vercel
        └── security headers + request limits
```

**One important adaptation:** Vercel presents the rewritten path `/api/index` to Python. The browser sends the original API path in `X-Original-Path`; each function restores it before running the existing handler.

**Routing:** filesystem-first, then SPA fallback. This keeps JavaScript and CSS from being swallowed by the catch-all route.

**Storage:** local runs use `var/`; Vercel uses `/tmp`, which is ephemeral. The apps document that limitation, and Study Lantern additionally mirrors confirmed goals in browser storage.

**Say this:**

> “I reused the existing Python HTTP handlers instead of rewriting the backends for a framework. A thin Vercel wrapper restores the original path, redirects runtime storage to `/tmp`, and reuses all the validation and security logic. The frontend is a normal Vite build. The cost is that Vercel storage is ephemeral, so the demos are honest about persistence rather than pretending to be a database.”

---

## Slide 3 — Policy Desk

**Teacher FAQ Retrieval Assistant**  
Live: <https://fip-policy-desk.vercel.app>  
Repo: <https://github.com/fatimamuhammadbashir/teacher-faq-retrieval-assistant>

### Problem

Teachers need fast answers from policy documents, but an answer without a source is not trustworthy.

### What I built

- Search over 12 synthetic school-policy documents.
- Every answer is a verbatim excerpt with document, section, owner, review date and score.
- Explicit refusal when evidence is insufficient.
- Unanswered-question log for content gaps.
- Ask, policy library, policy detail, unanswered log and method pages.

### How it works

A deterministic retrieval engine scores keyword, tag, title and fuzzy signals, then applies a minimum-evidence threshold. If the evidence is too weak, the assistant refuses instead of guessing.

### Key decision

**A refusal is a valid product outcome.** The system never invents a policy answer or hides the evidence behind a summary.

### Show this

1. Ask a clear policy question and open the cited section.
2. Ask an unanswerable question and show the refusal.
3. Open the unanswered log and explain how it guides content review.

### Evidence

- **98 Python tests**
- **37 frontend tests / 11 files**
- Live health, search and deep-link checks passed.

**Say this:**

> “Policy Desk is deliberately conservative. It retrieves a real excerpt and shows the exact source. When the evidence does not clear the threshold, it refuses and logs the gap. That makes the tool useful for a school because a teacher can check the answer rather than trust a black box.”

---

## Slide 4 — Lesson Studio

**Lesson Plan Prompt Workflow**  
Live: <https://fip-lesson-studio.vercel.app>  
Repo: <https://github.com/fatimamuhammadbashir/lesson-plan-prompt-workflow>

### Problem

Lesson planning is slow when teachers must repeatedly turn the same curriculum outcomes into a coherent sequence.

### What I built

- A structured lesson request: subject, class, topic, duration, learner preferences, previous results and approved outcomes.
- A deterministic planner that builds a phased lesson plan.
- Editable plan sections, review decisions and a saved plan library.
- A browser workflow that exposes the plan, rationale and review state.

### How it works

The service validates the request against the curriculum and activity catalogue, then generates phases and activities from fixed rules. The plan is saved as a reviewable record; a teacher can edit or decide on it.

### Key decision

**No paid language model.** The planner is a workflow tool, not a prompt wrapper. Every activity comes from the reviewed catalogue, so the output is reproducible and explainable.

### Show this

1. Create a Year 7 photosynthesis plan.
2. Open the generated phases and show the curriculum links.
3. Edit or review the plan, then reload it from the library.

### Evidence

- **140 Python tests**
- Production frontend build passed
- Live create + reload workflow verified.

**Say this:**

> “Lesson Studio turns a detailed planning request into a structured draft using the curriculum and activity catalogue. It does not pretend to be a teacher. It gives the teacher a complete starting point, shows the rationale, and keeps the final edit and review in human hands.”

---

## Slide 5 — Notice Studio

**Classroom Notice Summarization Pipeline**  
Live: <https://fip-notice-studio.vercel.app>  
Repo: <https://github.com/fatimamuhammadbashir/classroom-notice-summarization-pipeline>

### Problem

School notices bury dates, deadlines and required actions inside long text. A summary that drops a date is worse than no summary.

### What I built

- Paste, upload or sample-notice input.
- Rule-based extractive summary with mandatory dates and instructions preserved.
- Checklist that verifies the summary against the source.
- Teacher editing and review.
- Export and a privacy-safe failure log.
- Responsive Notice Studio browser app.

### How it works

The pipeline splits the notice into sentences, scores them, forces critical temporal and action sentences into the summary, then runs a checklist over the result. The check is part of the product, not an afterthought.

### Key decision

**Preserve critical details before shortening.** The summary is extractive and source-linked, and the checklist makes omissions visible.

### Show this

1. Load the Year 7 museum notice.
2. Summarize and point out the preserved date and action.
3. Review the checklist, edit a line, and export.

### Evidence

- **102 Python tests**
- **42 frontend tests / 10 files**
- Recorded browser QA: 26/26 functional/responsive checks and 0 axe WCAG A/AA violations.

**Say this:**

> “Notice Studio is built around the failure mode that matters: losing a date or a required action. It extracts from the source, forces critical sentences in, and then checks its own summary. The user can see what was kept, what was removed and why.”

---

## Slide 6 — Lesson Foundry

**Study Flashcard Generation Service**  
Live: <https://fip-lesson-foundry.vercel.app>  
Repo: <https://github.com/fatimamuhammadbashir/study-flashcard-generation-service>

### Problem

Flashcards are useful only when the answer is actually supported by the lesson.

### What I built

- Lesson input from text, Markdown or JSON with page references.
- Deterministic definition, cloze, date and list card generation.
- Grounding validation against the full lesson, cited page and quoted excerpt.
- Duplicate detection.
- Teacher approve / reject / edit, with explicit overrides for unsupported edits.
- CSV, Markdown and JSON export.
- Deck library, card workshop, failure log and method page.

### How it works

Every generated or edited card is checked against its source. An unsupported edit is refused unless the teacher explicitly saves it as an override. Overrides are flagged and excluded from the default export.

### Key decision

**The source excerpt is part of the card.** A card without page evidence does not pass. Default export contains approved, grounded cards only.

### Show this

1. Load the Ancient Egypt sample and generate a deck.
2. Open a card, inspect the cited page and grounding checks.
3. Approve a card, export approved CSV, then show the failure ledger.

### Evidence

- **153 Python tests**
- **40 frontend tests / 9 files**
- Live deck generation, approval, reload and export verified.

**Say this:**

> “Lesson Foundry does not generate a card and hope it is right. Every answer must appear in the lesson, on the cited page and in the quoted excerpt. If a teacher edits a card into something the source cannot support, the system refuses it unless they deliberately take responsibility for an override. That override is then visible and excluded from the normal export.”

---

## Slide 7 — Triage Desk

**Education Helpdesk Routing Assistant**  
Live: <https://fip-triage-desk.vercel.app>  
Repo: <https://github.com/fatimamuhammadbashir/education-helpdesk-routing-assistant>

### Problem

School support requests arrive in inconsistent language. Routing them by keyword alone can send a family to the wrong office.

### What I built

- Ticket parsing from JSON, text or Markdown.
- 13 explicit school support categories with prompts, departments and signals.
- Confidence scoring from evidence strength and category separation.
- Auto-route, human review and follow-up decisions.
- Review and override workflow with required reasons.
- Privacy-safe audit events.
- Composers, queue, ticket evidence and event log.

### How it works

Phrase matches weigh more than keywords; negative phrases reduce a category score. A route needs both confidence and a clear margin. Uncertain tickets go to a human queue, not to a guessed department.

### Key decision

**Uncertainty is a feature.** The system is designed to stop and ask rather than force a route.

### Show this

1. Load the uncertain-ticket batch.
2. Open the queue and inspect the score evidence for one ticket.
3. Resolve a review, then show the audit event.

### Evidence

- **182 Python tests**
- **3 frontend API tests**
- Live 4-ticket batch and review queue verified.

**Say this:**

> “Triage Desk is a routing gate, not a classifier that always has to answer. It shows the exact phrases and keywords behind a score. If the lead is narrow, the ticket waits for a person. A reviewer can resolve it or override it, and either way the decision is recorded with a reason.”

---

## Slide 8 — Rubric Lens

**Exam Rubric Interpretation Assistant**  
Live: <https://fip-rubric-lens.vercel.app>  
Repo: <https://github.com/fatimamuhammadbashir/exam-rubric-interpretation-assistant>

### Problem

Rubrics contain the assessment rules, but they are often inconsistent and hard to explain consistently. An AI that silently “fixes” them would hide the problem.

### What I built

- Rubric input from JSON, Markdown or text.
- Criterion, point, weight, level and example extraction.
- Internal mismatch checks: totals, weights, missing examples and level consistency.
- Explanatory drafts written only from rubric language.
- Reviewer checklist.
- Approve / request changes / reject workflow.
- Clear “no final grade” guardrail.

### How it works

The extractor maps the rubric into an inspectable structure. Validation flags compare totals and weights; the reviewer sees every flag and every draft before deciding. Critical mismatches block approval.

### Key decision

**Explanatory, not evaluative.** Rubric Lens never scores student work and never assigns a final grade. `final_grade` remains `null` before and after review.

### Show this

1. Analyze the clean biology rubric.
2. Open a criterion and show its levels and examples.
3. Approve the analysis; point out that no grade is produced.
4. Optionally show the mismatch rubric and the blocked approval.

### Evidence

- **185 Python tests**
- **3 frontend API tests**
- Live analysis and human approval verified with `final_grade: null`.

**Say this:**

> “Rubric Lens is deliberately not an examiner. It reads the rubric, shows its structure, flags inconsistencies and drafts explanation language from the rubric’s own wording. A named human can approve the drafts for explanatory use, but the tool never assigns a grade. That boundary is the point of the project.”

---

## Slide 9 — Wordbank

**Curriculum Vocabulary Companion**  
Live: <https://fip-wordbank.vercel.app>  
Repo: <https://github.com/fatimamuhammadbashir/curriculum-vocabulary-companion>

### Problem

New learners need consistent definitions, but a general search engine may return contradictory or invented explanations.

### What I built

- A reviewed glossary of 12 computing terms.
- Aliases, learning hints, related terms and misconceptions.
- Beginner, intermediate and advanced definitions.
- Worked examples written by the course team.
- Exact and alias lookup with deterministic spelling suggestions.
- Glossaries, term detail and feedback.
- Readability metadata for each definition.
- Local feedback storage without definition text.

### How it works

Lookup is exact/alias based. Unknown terms return a not-found state with suggestions drawn from the reviewed term list. The tool never generates a definition. Each definition carries its reading-level rule and readability measurements.

### Key decision

**The reviewed glossary is the product.** Missing content stays missing; the system does not fill the gap with a model.

### Show this

1. Look up “algorithm” and show the beginner definition, example and provenance.
2. Switch reading level and compare the wording.
3. Browse the glossary and leave feedback; show that definitions are not copied into feedback.

### Evidence

- **194 Python tests**
- **3 frontend API tests**
- Live lookup, glossary and feedback verified.

**Say this:**

> “Wordbank is a vocabulary tool that refuses to invent vocabulary. Every definition and example comes from a reviewed course glossary. If a term is missing or an alias is ambiguous, it says so. The feedback loop is deliberately narrow: a rating, an optional comment and lookup metadata, never the definition text.”

---

## Slide 10 — Study Lantern

**Study Goal Reflection Assistant**  
Live: <https://fip-study-lantern.vercel.app>  
Repo: <https://github.com/fatimamuhammadbashir/study-goal-reflection-assistant>

### Problem

Learners need structured reflection, but a journal entry is sparse and self-reported. It cannot establish ability.

### What I built

- Journal input with available time, session length and self-reported confidence.
- Deterministic focus/barrier cue extraction.
- Realistic weekly goal proposal with workload assumptions.
- User confirmation and editing before saving.
- Reviewed reflective-prompt retrieval.
- Self-reported check-ins.
- Progress summary that withholds trends until two check-ins.
- Named next-action rules.
- A browser local goal store plus a stateless compute endpoint for Vercel reliability.

### How it works

The planner caps the workload by time, buffer, session options and a confidence band. The progress summary reports only what was logged. One check-in is shown as one data point, not a trend. The next action names the rule and the data behind it.

### Key decision

**Do not pretend sparse data reveals ability.** Confidence sizes the plan; it is not an ability score. Success criteria are process goals. The raw journal and selected cue sentences are discarded after confirmation.

### Show this

1. Load the biology sample and propose a goal.
2. Inspect the cues, assumptions and prompts, then confirm.
3. Log one check-in; show that the trend is withheld.
4. Log a second check-in; show the descriptive summary and next action.

### Evidence

- **93 Python tests**
- **25 frontend tests / 6 files**
- Live proposal, confirmation, check-ins and `/api/compute` verified.
- Confirmed goals are stored in the browser’s `localStorage`; server storage remains ephemeral on Vercel.

**Say this:**

> “Study Lantern is the project where the main challenge was restraint. A journal cannot tell you whether someone is capable. So the assistant uses confidence only to make the plan smaller, asks the learner to confirm the goal, and refuses to show a trend from one check-in. The result is a tool that supports reflection without turning a few sentences into a judgement about the learner.”

---

## Slide 11 — B-track projects

**Application and data foundations behind the capstones.**

| Project | Focus | Evidence | Repo |
|---|---|---|---|
| B4 | FastAPI Student Results API with Basic auth | 63 pytest tests | <https://github.com/fatimamuhammadbashir/b4-web-foundations-and-apis> |
| B5 | Data handling and cleaning | 3/3 hashes, 16/16 outputs, 27/27 checks | <https://github.com/fatimamuhammadbashir/b5-data-handling-python> |
| B6 | Statistics, linear algebra and visualisation | Notebook executed; 7 charts; 25/25 spreadsheet checks | <https://github.com/fatimamuhammadbashir/b6-statistics-linear-algebra-visualization> |
| B7 | Machine learning foundations | Notebook executed; 5 charts; model card | <https://github.com/fatimamuhammadbashir/b7-machine-learning-foundations> |
| B8 | LangChain Q&A assistant | 11 offline tests; live OpenAI evidence pending | <https://github.com/fatimamuhammadbashir/B8-LangChain-QA-Assistant> |
| B9 | Real-time information assistant | 66 offline passed, 6 skipped; keyless API tests documented | <https://github.com/fatimamuhammadbashir/B9-Real-Time-Information-Assistant> |

**Say this:**

> “The B-track work supplied the foundations: APIs and validation, data cleaning, statistics and visualisation, machine learning, and LangChain tool use. B4–B9 are repository projects rather than hosted demos. Where live model credentials were unavailable, the evidence is labelled accordingly rather than overstated.”

---

## Slide 12 — Engineering practice

**The same checklist on every capstone:**

- Deterministic core before interface.
- Input validation and safe file paths.
- Automated tests for success, edge cases and failure paths.
- No secrets, `.env`, runtime data or build output in Git.
- Privacy-safe logs where the domain needs them.
- Responsive layouts, keyboard focus, labels and error states.
- README with commands, decisions, test counts and limitations.
- Live smoke test after deployment: health, assets, deep link, real workflow.

**Scale of evidence:**

- **1,147 Python tests** across the eight capstones.
- **153 frontend tests** across the eight capstones.
- Eight public Vercel deployments verified.

**Say this:**

> “I tried to make the evidence as important as the interface. Every capstone has tests for the core rules and the HTTP layer, a production build, and a live check after deployment. I also documented what each app does not do. That is especially important for the tools that touch learning or assessment.”

---

## Slide 13 — Honest limitations and next steps

### Limitations

- Vercel `/tmp` storage is ephemeral; the deployments are demos, not multi-user services.
- Study Lantern keeps goals in the browser on the live demo; a link opened elsewhere will not find that local record.
- Rule-based systems are conservative; unusual wording can produce fewer matches.
- No capstone includes authentication, an LMS integration or a production database.
- B6/B7 FIP submissions and B8/B9 live OpenAI evidence remain open where credentials or submission steps are required.

### Next steps

- Add shared persistence only where multi-user access is genuinely required.
- Add frontend tests to Projects 2 and broaden coverage on 5–7.
- Run the remaining axe-core audits.
- Build a static portfolio index linking all repositories and live demos.
- Keep the privacy and no-secrets rules intact.

**Say this:**

> “The most useful next step is not more surface area. It is stronger evidence and clearer boundaries: durable storage only where it is needed, accessibility audits, and a portfolio page that makes the work easy to navigate. I would keep the deterministic cores and the refusal behaviour rather than replace them with a generative layer.”

---

## Slide 14 — Closing

**What the portfolio demonstrates**

- Turning a brief into a tested, documented product.
- Choosing deterministic methods when they are more honest than a model.
- Designing for uncertainty, review and correction.
- Adapting a local Python app to serverless hosting without hiding the trade-offs.
- Communicating limitations as part of the product.

**Live portfolio**

| # | App | Link |
|---|---|---|
| 1 | Policy Desk | <https://fip-policy-desk.vercel.app> |
| 2 | Lesson Studio | <https://fip-lesson-studio.vercel.app> |
| 3 | Notice Studio | <https://fip-notice-studio.vercel.app> |
| 4 | Lesson Foundry | <https://fip-lesson-foundry.vercel.app> |
| 5 | Triage Desk | <https://fip-triage-desk.vercel.app> |
| 6 | Rubric Lens | <https://fip-rubric-lens.vercel.app> |
| 7 | Wordbank | <https://fip-wordbank.vercel.app> |
| 8 | Study Lantern | <https://fip-study-lantern.vercel.app> |

**Central handoff:** <https://github.com/fatimamuhammadbashir/fip-internship-handoff>

**Say this:**

> “The portfolio is eight working tools, not eight descriptions of tools. Each one has a public link, a repository, tests and a written account of its limits. The consistent theme is making the reasoning visible: cited policy answers, checked summaries, grounded flashcards, explainable routes, rubric flags, reviewed vocabulary and self-report-only reflection.”

---

## Appendix — Link sheet

### Projects 1–4

| Project | Live | Repository |
|---|---|---|
| Policy Desk | <https://fip-policy-desk.vercel.app> | <https://github.com/fatimamuhammadbashir/teacher-faq-retrieval-assistant> |
| Lesson Studio | <https://fip-lesson-studio.vercel.app> | <https://github.com/fatimamuhammadbashir/lesson-plan-prompt-workflow> |
| Notice Studio | <https://fip-notice-studio.vercel.app> | <https://github.com/fatimamuhammadbashir/classroom-notice-summarization-pipeline> |
| Lesson Foundry | <https://fip-lesson-foundry.vercel.app> | <https://github.com/fatimamuhammadbashir/study-flashcard-generation-service> |

### Projects 5–8

| Project | Live | Repository |
|---|---|---|
| Triage Desk | <https://fip-triage-desk.vercel.app> | <https://github.com/fatimamuhammadbashir/education-helpdesk-routing-assistant> |
| Rubric Lens | <https://fip-rubric-lens.vercel.app> | <https://github.com/fatimamuhammadbashir/exam-rubric-interpretation-assistant> |
| Wordbank | <https://fip-wordbank.vercel.app> | <https://github.com/fatimamuhammadbashir/curriculum-vocabulary-companion> |
| Study Lantern | <https://fip-study-lantern.vercel.app> | <https://github.com/fatimamuhammadbashir/study-goal-reflection-assistant> |
