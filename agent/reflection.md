# Reflection — CareerCompass: File-Driven Job-Hunting Agent

## Student Submission Form

| Field | Value |
|---|---|
| **Student Name** | Areeb Dastgeer |
| **Roll Number** | 22F-3099 |
| **Section** | AI-8B |
| **University** | FAST University |
| **Email** | areebdastgeer.link@gmail.com |
| **Job posters in input_jobs/** | 2 |
| **Resume files in input_resumes/** | 1 |
| **KB files in input_kb/** | 2 |

### Agent Features Implemented
- Directory-based document ingestion: **Yes** (TXT + PDF)
- Job description parsing and skill extraction: **Yes**
- Resume profiling: **Yes**
- Skill-gap report with percentage score: **Yes**
- Resume tailoring and quality evaluation: **Yes**
- Knowledge-base-driven interview preparation: **Yes**
- Application tracker (CSV, 10 fields): **Yes**
- Deadline reminders with urgency classification: **Yes**

### Unique Features Added
- Context-aware cover letter builder (adapts to each job poster)
- LinkedIn cold-outreach message generator
- Multi-criteria resume quality scorer (0–100, seven dimensions)
- PDF document parsing via pypdf with silent fallback
- Between-run state persistence using JSON memory file
- Streamlit web dashboard: 7 tabs, bar charts, download links
- Priority-colour-coded reminder cards (🔴🟠🟡🔵🟢)

### AI Tool Usage
Antigravity AI assisted with early scaffolding and code review. Final implementation, all testing, and design choices were the author's own.

### Testing Evidence
- CLI run (`python app.py`) completed all 9 steps without error
- All 10 expected output files present and non-empty after execution
- Streamlit dashboard verified on all 7 tabs with live data
- Edge behaviour confirmed: empty-folder guard, auto-directory creation

### Declaration
I affirm that I personally designed, implemented, and tested this agent and have a complete working knowledge of its code.

**Signature:** Areeb Dastgeer | **Date:** 2026-04-28

---


## What Was Built

The **CareerCompass Agent** is a purely file-driven pipeline built on the **GAME framework**:

| GAME Component | Implementation Detail |
|---|---|
| **Goal** | Give students a complete, automated command centre for managing job applications |
| **Actions** | Ingesting documents, mining keywords, writing reports, maintaining the tracker, issuing reminders |
| **Memory** | `tracker/memory.json` (persistent cross-run state), `tracker/applications.csv` (tabular application log) |
| **Environment** | Host filesystem, Python standard library, and a small set of optional third-party packages |

---

## Core Features Implemented

### 1. Folder-Based Document Loading (TXT + PDF)
The agent walks each input directory and reads every `.txt` or `.pdf` file it finds. Standard text files are decoded using Python’s built-in file I/O; PDFs are handled by the `pypdf` library, with a human-readable fallback printed if the library is not installed.

### 2. Skill Token Matching
A hand-curated vocabulary of 50+ technical and soft-skill terms is compared against each document using case-insensitive search. The approach is deliberately simple, trading semantic nuance for speed and zero external dependencies.

### 3. Gap Analysis Between JD and Resume
Every skill token found in the job description is cross-checked against those identified in the resume, producing three outputs: a matched set, a missing set, and a percentage score that gives the candidate an instant readiness signal.

### 4. Resume Improvement Engine
The system generates one concrete suggestion per required JD skill. Separately, a 100-point quality rubric evaluates seven dimensions—skill count, GitHub presence, project section, education, certifications, word count, and contact information—and returns a score with per-criterion feedback.

### 5. Interview Practice Set
A skill-specific technical question (two variants) is generated for every JD keyword. A curated bank of behavioural and HR questions is appended, followed by questions derived from the user’s own knowledge-base notes, effectively converting study material into exam-style prompts.

### 6. Cover Letter and Recruiter Message
Both documents are assembled by extracting the company name and role title directly from the job poster, then populating purpose-built templates. A visible reminder is included to personalise them before sending.

### 7. CSV Application Tracker
A ten-field CSV file records each application’s company, role, source platform, current status, key dates (applied, interview, follow-up) and the next recommended action. Five pre-seeded rows cover every possible status value so the tracker is useful from the first run.

### 8. Date-Driven Urgency Reminders
The reminder module loads the tracker, subtracts each deadline from today’s date, and classifies the result into one of five urgency bands: 🔴 Overdue / 🟠 Today / 🟡 Tomorrow / 🔵 This Week / 🟢 Upcoming. Each band is printed as a distinct block.

### 9. Streamlit Web Dashboard
A seven-tab visual interface surfaces all agent outputs interactively:
- KPI cards and application-status bar chart on the overview tab
- Progress-bar skill-gap view with tag-style skill chips
- Circular gauge for resume quality score with improvement checklist
- Searchable, skill-filterable interview question bank
- Inline-editable tracker table with live status totals
- Urgency-grouped reminder cards with colour coding

### 10. Session-Persistent Memory
After every run the agent serialises its key outputs—run timestamp, discovered skills, match score, quality score—to `tracker/memory.json`, giving the next run access to prior results for comparison or continuity.

---

## Design Decisions

- **No external API required** — All analysis is driven by keyword matching and rule-based scoring, so the agent works immediately in any environment without credentials or internet access.
- **Soft dependencies** — Heavy libraries (`pypdf`, `pandas`, `matplotlib`) are imported only where needed; the command-line pipeline functions fully if they are missing.
- **Batteries-included sample inputs** — The repository ships with pre-written job posters, a sample resume, and knowledge-base notes so that a first run always produces a complete, illustrative output.
- **UI treated as core deliverable** — The Streamlit dashboard received the same design attention as the agent logic itself, resulting in an interface that communicates results clearly rather than just displaying raw text.

---

## Testing

### CLI Test
```bash
python app.py
```
**Result:** All 9 steps completed. 7 output files created in `outputs/`, 3 files in `tracker/`.

### File Count Verification
```
outputs/job_analysis_report.txt        ✓
outputs/skill_gap_report.txt           ✓
outputs/tailored_resume_suggestions.txt ✓
outputs/interview_questions.txt         ✓
outputs/cover_letter.txt               ✓
outputs/linkedin_message.txt           ✓
outputs/final_agent_report.txt         ✓
tracker/applications.csv               ✓
tracker/reminders.txt                  ✓
tracker/memory.json                    ✓
```

### Dashboard Test
```bash
streamlit run dashboard.py
```
All 7 tabs loaded and rendered correctly; download buttons exported accurate data; reminder cards displayed with correct urgency colours.

---

## What Could Be Improved

1. **Generative AI backend** — Connecting to an LLM (e.g., Gemini Flash or GPT-4o) would transform template-based outputs into genuinely personalised, context-aware advice.
2. **Semantic skill recognition** — Swapping substring matching for sentence-embedding similarity would correctly match equivalent terms such as “ML” and “machine learning” without hand-coding every alias.
3. **Live JD scraping** — Automatically pulling job postings from platforms such as LinkedIn or Rozee.pk would remove the manual copy-paste step entirely.
4. **Active reminder delivery** — Sending deadline alerts via email or a messaging bot would make the urgency system useful even when the agent has not been explicitly run.
5. **Resume-to-job pairing** — Allowing the user to maintain multiple resume versions and select the best match for each individual application.
6. **Multi-user support** — Adding authentication and per-user data scoping would allow the dashboard to be deployed as a shared service.
