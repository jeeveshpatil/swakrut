# Swakrut (स्वकृत): Built it? Explain it.

> **Status: idea stage.** This repository holds the plan and sketches only. As the event rules require, the prototype will be built on **5 December 2026** during **Build with Gemini: Pune Metro Edition** (GDG Pune), and the live Cloud Run URL will be added here then.

**Challenge theme:** Education

Swakrut turns a student's own project into a short viva that only the real builder can pass. It works in English, Hindi or Marathi, and it gives the examiner the evidence on one page.

## The problem

Every final-year engineering, diploma, BCA and MCA student submits a project, and the viva is supposed to show they built it. That check is breaking:

- Readymade projects are sold with a list of likely viva questions and mock vivas, so a student can memorise answers to generic questions ([SiliconIndia](https://www.siliconindia.com/shownews/general/firms-sell-readymade-projects-to-engg-students-nid-65929-cid-1.html), [Covai Post](https://www.covaipost.com/?p=69860)).
- AICTE has asked students to upload final-year projects to curb bought projects ([Deccan Chronicle](https://www.deccanchronicle.com/140816/education/article/tech-students-must-upload-projects-online)). An upload records the project but doesn't show who built it.
- AI tools can now produce a working project and its report in an afternoon.
- Examiners get a few minutes per student and can't read every repository and report.

## Who it's for

- **Students** who built their project and want to show it, especially those who explain best in Marathi or Hindi.
- **Project guides and external examiners** who run dozens of vivas a term.
- Later: placement cells, internship recruiters and hackathon organisers.

## What we'll build on 5 Dec (MVP)

1. **Start:** the student pastes a public GitHub repo URL, uploads the project report (PDF), optionally adds a photo, and picks English, हिंदी or मराठी.
2. **Evidence map:** our server fetches the repo's files and commit history and computes plain facts (commit dates, authors, fork or not). Gemini reads the code, commits, report and photo together and returns a summary, report claims linked to code, anything "worth a second look", and 5 questions tied to specific files and commits.
3. **Viva:** the student answers each question by voice (browser speech-to-text) or text.
4. **Viva Pack:** Gemini marks each answer 0 to 2 against the evidence, with feedback in the student's language, and suggests 3 follow-up questions for the examiner. One printable page.

Swakrut never calls anyone a cheat. It shows how much evidence there is, and the examiner decides.

## How Gemini is used

| Step | Input | What Gemini does | Output |
| --- | --- | --- | --- |
| Evidence map | Repo facts (README, file tree, selected files, commit messages and dates), report PDF, optional photo, chosen language | Links report claims to code, finds mismatches, picks 5 decision points worth asking about | JSON (response schema): summary, claim links, notes, 5 questions with a hidden "a good answer mentions" note |
| Marking | Questions, hidden notes, evidence summary, the student's answers (code-mixed is fine) | Judges first-hand understanding of *this* code | JSON: score and feedback per answer, evidence level, 3 follow-up questions |

Rule-based facts (commit spread, authors, forks) are computed by the server, not by Gemini.

## Planned architecture

```mermaid
flowchart LR
  S[Student browser] -->|repo URL, PDF, photo, language| API[Cloud Run: Node server]
  API -->|REST + read-only token| GH[GitHub API]
  API -->|repo facts + PDF + photo| GEM[Gemini Flash]
  GEM -->|evidence map JSON| API
  API -->|summary + 5 questions| S
  S -->|answers: text or speech-to-text| API
  API -->|questions + hidden notes + answers| GEM
  GEM -->|scores, feedback, follow-ups| API
  API -->|Viva Pack| S
  SM[Secret Manager] -.->|GEMINI_API_KEY, GITHUB_TOKEN| API
```

- **Frontend:** one HTML page, plain JavaScript and CSS, served by the same server.
- **Backend:** Node.js 20+ on Google Cloud Run (`asia-south1`). Fixed tasks only: the browser sends data, never prompts.
- **Keys:** `GEMINI_API_KEY` and `GITHUB_TOKEN` stored in Secret Manager. They never go in this repo.
- **No database** in the MVP.

## Build plan for 5 Dec

| Time | Goal |
| --- | --- |
| 10:30–11:00 | Server and page skeleton, first Cloud Run deploy |
| 11:00–11:30 | GitHub facts + evidence map from Gemini |
| 11:30–12:00 | Viva and marking. Full journey works end to end |
| 12:00–12:30 | Viva Pack, error states, labelled sample mode |
| 12:30 | Feature freeze, final deploy, rehearsal |
| before 14:00 | Submission |

Built with Google Antigravity and Google AI Studio, the Gemini API and Google Cloud Run.

## Not in the hackathon build

Accounts, a database, an examiner dashboard, live coding tasks, video evidence, plagiarism-database comparison, proctoring.

## Principles

- Evidence levels, never verdicts. The examiner decides.
- Public repos only. Uploads and answers are not stored.
- Answers in Marathi, Hindi or English are marked on content, not on fluency.

## Participant

Individual entry by **Jeevesh Patil** ([@jeeveshpatil](https://github.com/jeeveshpatil)).

## More

- [`docs/plan.md`](docs/plan.md): screens, data each step returns, test set, demo script
- [`docs/research.md`](docs/research.md): interview notes with students and examiners
- [`docs/sketches.md`](docs/sketches.md): screen sketches
