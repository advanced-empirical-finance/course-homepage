# AEF 2027: open tasks

Updated 23 December 2026. **S** = Stefan, **C** = Claude. Quarto skips this file (leading underscore), so it never appears on the course homepage. Finished tasks are deleted; the decisions behind them stay in the linked issues and PRs.

## Absalon

Access works since 16 November 2026 (token on eumel, renewed 19 November). Since 30 November 2026, the 2027 course is built in the sandbox course *prepare-aef-2027* (97661) and copied into the real course once KU has created it. Done in the sandbox:

- old 2026 content removed; one slim front page, *Course overview*, that points to the course homepage; navigation reduced to Home, Announcements, Assignments, Discussions, Files, the reading list and People;
- the three assignments (copied from 2026 to keep their FeedbackFruits links, pass/fail): released at 11:00 on 25 February, 8 April and 6 May, due at 16:00 on 4 March, 22 April and 18 May, each with its PDF text (hidden folder, locked until release);
- the group set *Teams*: self sign-up, at most 3 members, empty groups Team 1 to Team 45;
- the folder `data` with `crsp_monthly.parquet` and the two VOLARE files;
- the discussion *Exercise 1: aggregate trading volume*;
- the Leganto reading list, built and published by S on 30 November 2026 (three sections: From portfolio choice to pricing, Machine learning and the SDF, High-frequency data; RIS files in `~/data/absalon/` on eumel).
- FeedbackFruits, set up by S on 30 November 2026 from a rubric template and an activity template (`~/data/absalon/feedbackfruits/` on eumel): submission per team via *Teams* (PDF, `.qmd`, `.bib` if used), every student reviews two other teams' reports from two days after the deadline for seven days, then rates the reviews received; criteria in four categories (requirements, research, writing, code and reproducibility) plus an overall assessment.
- the surveys for the headline numbers (`aef27-ma1-headline`, `aef27-ma2-headline`, `aef27-ma3-headline` in live-poll), linked in each assignment;
- the welcome announcement, scheduled for Monday 25 January 2027, 09:00 (start of the dry run): Start here, the data, team sign-up, the discussion board.
- the Absalon guard (14 December 2026): Claude on eumel reads the discussion board every morning at 07:47 (January to May); on lecture days with open questions, and on any day with a problem (licensed data, solutions during an assignment), S gets one push notification with drafted replies; nothing is posted without S's OK.
- the final assignment texts after S's read (1 December 2026): no GAI declaration, the headline numbers explained with a link to each survey; uploaded over the drafts.

Open:

- [ ] **C:** once KU has created the 2027 course (not visible to S yet on 23 December 2026; after showing S the list): copy everything from the sandbox, set the course id for the trading game scripts (`CANVAS_COURSE_ID`) and for the Absalon guard (`COURSE_ID` in `~/claude-home/absalon-guard/guard.py` on eumel), check that the FeedbackFruits activities and the group set came along, and copy the Leganto list ("Select existing list", "Copy list").

## Data

The SPY dataset on Hugging Face (voigtstefan/sp500) has a new version since 26 November 2026: rebuilt with lobsteR (fixed signed volume, midpoint volume, halts, early closes) and extended to 23 November 2026; lectures 16 and 17 and exercise 11 use it (course-repository#87, course-homepage#142).

- [ ] **C:** once LOBSTER delivers complete files for the days that stop early or are empty (see *Waiting for others*), rebuild those days and publish a new version.

## Lectures

- [ ] **C:** render lectures 10 and 15 on eumel and commit their PDFs: since 23 December 2026, lecture 10 reads the anomaly returns and lecture 15 the factor library with its trading costs through tidyfinance.
- [ ] **C:** lecture 15: the slides on the construction premium still read private files (Scheuch & Voigt, 2026); replace them once the paper is public, so that students can render the deck.

## Lecture notes from transcripts

Instead of video recordings: a transcript of each lecture, curated into a post that reads like a blog, with the slides where they were shown and, later, photos of the whiteboard.

Since 24 November 2026: Whisper (large-v3-turbo) runs on eumel, the live decks log every slide change (press "r" when the recording starts; course-repository#85), and Claude on eumel turns the transcript into a blog-style post with the slides (tested on a 2026 recording and a test session; details in `~/claude-home/aef-transcribe`).

Ready since 25 November 2026: the skill `lecture-notes` runs the whole workflow after a lecture (transcribe overnight, write the post, delete the audio), and `publish_notes.sh` opens a homepage pull request with the post and the link in the lecture plan's Notes column. Nothing to do before the semester.

## Exercises

Thirteen pages, numbered 0 to 12, since 30 November 2026 (exercise 11 split into order books and price impact, and realized volatility) (plan in course-homepage#74). Reviewed by S: pages 0–7 on 20 November, 3 and 4 again on 30 November, 8 to 10 on 1 December 2026; the high-frequency pages before the split.

Since 23 December 2026, exercise 7 and lecture 10 download the anomaly returns with tidyfinance 1.1.0 (October 2026 release of Open Source Asset Pricing) into `data/anomalies_osap_monthly.parquet`, which exercises 9 and 10 read too. The other machine learning lectures still read the original file, `data/osap_long_short_returns.parquet` (same returns, in percent).

## Assignments

The three assignment texts are drafted (27 November 2026): `mandatory-assignments/texts/assignment-{1,2,3}.qmd` in the course repository, rendered to PDF there and shared on Absalon at release; the folder is not on GitHub (course-repository#88). Dates: 25 Feb – 4 Mar, 8–22 Apr, 6–18 May, deadlines at 16:00.

- [ ] **C:** after each deadline, extract the teams' decisions from the reports with an LLM and sort them into categories, for the discussion.

## Trading game and conference

- [ ] **C:** run the dry run by the runbook `docs/runbook-dry-run.md` in voigtstefan/aef-sim: end the shadow semester on 22 January, start the dry run on 25 January (teams from the Absalon group set, tokens by Absalon message, twice a day), reset on 13–15 February.
- [ ] **S:** switch on the public address of the live dashboard (Funnel command in the runbook, step 3.5).

## Live polls and live slides

- Poll page tested on KU Wi-Fi on 2 December 2026 from a laptop, a phone and an iPad: all answers arrived. Keep the address `eumel.tail81c88a.ts.net` unchanged; a new domain is blocked by KU's filter for up to 48 hours. If it changes, test again before the next lecture.
- Live slides: S opens them in the browser at `http://eumel:8444/` (Tailscale only, not public), not from a downloaded file, because the polls and sliders don't run from a file. **C** renders them with `live-slides` (all decks) or `live-slides 5` (one lecture) after every change.

## Waiting for others

- LOBSTER (Ruihong): answer to S's email of 26 November 2026 about the days that stop early or are empty (78 SPY days from 2019 on, 7 empty days, 4 days with a crossed book in 2026; list in `~/data/lobster/lobster_problem_days.csv` on eumel).
