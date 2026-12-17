# SIE Compass

A FINRA SIE exam prep app in a single `index.html` file. It has no build step and needs no account. Progress is saved in the browser's `localStorage`. You can export or import it from the Analytics page.

The only server piece is optional: `api/tutor.mjs`, a Vercel function that powers the AI tutor. Without it, everything else works offline.

## What's inside

- **32 lessons** in 13 modules, weighted to the official SIE content outline: Capital Markets 16%, Products & Risk 44%, Trading & Accounts 31%, Regulatory Framework 9%. The reading covers every topic on a 393-item checklist built from the FINRA outline. It includes dedicated lessons on margin and short sales, on retirement plans and investment taxes, and on arbitration and FINRA discipline.
- **705 original practice questions.** Each answer choice has its own rationale, and correct answers are spread evenly across A–D. They include 40 EXCEPT/NOT questions and 40 short case scenarios written in the style of the real exam.
- **Five full-length mock exams** of 80 questions each, like the real SIE: 75 scored questions in the official domain split, plus 5 unscored pretest questions mixed in at random and revealed only in the review. The scored questions never repeat between forms. Unlimited randomized forms work the same way. Mocks 4 and 5 are **sealed**: their questions are kept out of every quiz, lesson and drill until you take them, so they give a clean score. Each mock report says how many questions were new to you and your score on those. Mocks have a question map, flags, answer strike-out, and keyboard shortcuts. They auto-save, so you can pause and resume them.
- **Projected score** based on your first answer to recent questions in each domain, weighted like the exam, plus your last two mocks. It shows a likely range against the 70 needed to pass. Repeat answers and lessons you've only opened don't raise it.
- **AI study tutor** (the Ask button). It answers in its own words, takes follow-up questions and explains any practice question ("Ask the tutor why"). Each answer is grounded in course excerpts the page retrieves from its own lessons and glossary, so it follows the site's audited 2026 rules. It also gets a summary of your progress: weak chapters, recent misses with the wrong choice you picked, review queue and test date. The conversation is saved on the device. Without an API key, or offline, the built-in offline assistant answers instead.
- **Study memory.** Every answer feeds a per-chapter mastery estimate, with recent answers weighted most. The home and review pages show your weakest chapters with one-tap drills. **Smart mix**, the default for quizzes, brings weak chapters, due misses and chapters you've asked the tutor about back more often, while keeping at least half of each set outside the review queue.
- **Spaced review of misses.** A missed question leaves the review queue only after you answer it correctly on two different days.
- **Seen tracking.** The app tracks which questions you've answered, and the quiz builder can draw only from questions you haven't seen.
- **Chapter quizzes** that draw a fresh sample from each chapter's question pool on every attempt.
- **Spaced-repetition flashcards and a glossary**, both built from 257 terms.
- **Other tools:** formulas, calculators, a study planner with a test-date countdown, analytics, an offline study assistant, and read-aloud.
- **Rule watch:** the 2026 FINRA and tax-law changes, with a dedicated practice drill.

## Rule audit (November 30, 2026)

| Topic | Current rule | Source |
|---|---|---|
| SIE format | 75 scored + 5 pretest = 80 questions, 105 minutes, 70 to pass | FINRA SIE page |
| Gift limit (Rule 3220) | $300 per person per year, effective March 30, 2026 | Regulatory Notice 26-05 |
| Day trading | Pattern day trader rules and the $25,000 minimum replaced by intraday margin standards, effective June 4, 2026 | Regulatory Notice 26-10 |
| Retake waits | 15 days (1st/2nd failure) and 60 days (3rd+ within 2 years), from January 19, 2027 | Regulatory Notice 26-18 |
| Outside activities | Rules 3270/3280 apply until new Rule 3290 takes effect on October 25, 2027 | Regulatory Notice 26-20 |
| 2026 limits | IRA $7,500 (+$1,100 catch-up); 529 K-12 up to $20,000 per year; ABLE onset before age 46 | IRS / SECURE 2.0 / 2025 tax law |

Recheck these against FINRA's site before each exam season.

## Editing content

All content lives in `index.html`, in the `<script>` block:

- `modules` / `lessonDepth` / `lessonLabs` hold the lessons.
- `lessonDepth` holds each lesson's long-form sections. `lessonAdditions` appends extra sections to existing lessons (and adds 3 minutes per section).
- `glossaryData` holds the glossary entries. Flashcards are generated from it.
- `questions` holds the 75-question official-weight bank used by the diagnostic. Keep its 12/33/23/7 domain split.
- `extraBank`, `chapterPoolQuestions` and `expansionQuestions` hold the practice bank. `gapQuestions` (ids starting with `w`) back the expanded reading; they are kept out of the fixed mock forms so those forms never change. `examStyleQuestions` (EXCEPT/NOT ids starting with `e`, scenario ids starting with `s`) are excluded the same way (`isGapId`), and `pickPretest()` draws each mock's 5 unscored pretest items from them, domain mix set by `PRETEST_NEED`. `C(id, lessonId, topic, difficulty, stem, choices, correct, reasons, takeaway)` tags a question to a chapter.
- `balanceAnswerKey()` shuffles where the correct answer appears, so you can write questions with the answer in any position. If you change answer positions in a way that would break saved answers, bump `BANK_VERSION`.
- `RULE_UPDATES` holds the "What changed" cards on the home page.
- `FORM_IDS` builds the fixed mock forms. The last `SEALED_FORMS` forms come first from questions outside every lesson quiz, and `practicePool()` hides them until the form is taken. Use `practicePool()`, not `practiceQuestions`, for anything a student practices from.
- `readinessModel()` computes the projected score; `markMissed()` and `markReviewCorrect()` run the review schedule.

## Turning on the AI tutor

1. Create an API key in the Claude Console (console.anthropic.com → API keys). Setting a monthly spend limit there is a good idea.
2. In Vercel, open the project → **Settings → Environment Variables** and add:
   - `ANTHROPIC_API_KEY`: the key (required).
   - `TUTOR_PASSCODE`: any phrase (recommended). The site asks for it once per device, so people who find the URL can't spend your credit.
   - `TUTOR_MODEL`: optional model override. The default is `claude-opus-5-5`.
3. Redeploy (Deployments → ⋯ → Redeploy) so the function picks up the variables.

The Ask panel's badge switches from "Offline mode" to "AI tutor" once it works. The function streams answers, caps input sizes, rate-limits each IP and rejects cross-site requests. Questions and the progress summary are sent to Anthropic; nothing else leaves the browser.

Developer notes: `skillMap()` assigns every question to a chapter, `learnerModel()` / `weakSpots()` compute mastery, `smartPick()` does the weighted sampling, and `learnerProfileText()` / `tutorExcerpts()` build what the tutor sees. Quiz results now store `pick` (the original index of a wrong choice).

