# Plan

Plans in plain words only. No code is written before 5 December 2026.

## Screens

1. **Start:** repo URL, GitHub username, report PDF (max 4 MB), optional photo, language (English / हिंदी / मराठी), "Read my project".
2. **Evidence map:** two-line summary; timeline facts (commit count, first and last commit date, authors, fork or not); report claims linked to files; "Worth a second look"; "Start my viva".
3. **Viva:** one question at a time, tagged with its file or commit; read-aloud; mic with a live transcript; text box; progress 1–5.
4. **Viva Pack:** evidence level (Claimed, Evidence read, Explained); each question with answer, score and feedback; 3 follow-up questions for the examiner; timeline facts; Print.

## What each step returns (agreed field names)

**Evidence map:**
- `summary`: two sentences on what the project does
- `components`: a short list of main parts
- `claims`: each with the report claim, the file that implements it, or "not found in code"
- `notes`: things worth a second look, in kind wording
- `questions`: 5 items, each with `text` (in the chosen language), `refersTo` (a file, commit or report page) and a hidden `goodAnswer` note kept on the server
- `sessionId`: links the questions to the marking step

**Marking:**
- `results`: per question, a `score` (0, 1 or 2) and one line of `feedback`
- `level`: Claimed, Evidence read or Explained
- `followUps`: 3 questions for the examiner
- `overall`: one sentence on what would make the explanation stronger

## Question rules

- Every question names something concrete: a file, a function, a commit message or a report page.
- At least one "why" (a trade-off), one "what broke" (from the commits), and one about a mismatch if there is one.
- No yes/no questions, no definitions, nothing a generic FAQ bank would include.
- Never the words "fake", "fraud" or "cheating".

## Test set (pick before 5 Dec)

1. My own repo, built on the day
2. One public MIT-licensed project repo I didn't write
3. A private or missing repo (must show a clear error)

## Demo (3 minutes, presented solo)

1. Hook: "Did this team really build it?"
2. My own repo + report, in Marathi: timeline shows every commit from today
3. A question naming a real commit, answered by voice in Marathi
4. Contrast: a repo I didn't write scores low; follow-ups appear
5. The Viva Pack, printed
6. Pilot plan and metrics

## Fallbacks

- Gemini slow or unreachable: show the last real result, labelled "Sample, recorded at HH:MM"
- Mic blocked: type the answer
- GitHub rate limit: use the read-only token; cache each repo for 10 minutes
