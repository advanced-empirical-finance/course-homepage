# AEF 2027: open tasks

Updated 30 November 2026. **S** = Stefan, **C** = Claude. Quarto skips this file (leading underscore), so it never appears on the course homepage. Finished tasks are deleted; the decisions behind them stay in the linked issues and PRs.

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

Open:

- [ ] **C:** after S's final read of the assignment texts, upload the final PDFs over the drafts (new file ids: update the links in the assignment descriptions).
- [ ] **C:** once KU has created the 2027 course (after showing S the list): copy everything from the sandbox, set the course id for the trading game scripts (`CANVAS_COURSE_ID`), check that the FeedbackFruits activities and the group set came along, and copy the Leganto list ("Select existing list", "Copy list").

## Data

The SPY dataset on Hugging Face (voigtstefan/sp500) has a new version since 26 November 2026: rebuilt with lobsteR (fixed signed volume, midpoint volume, halts, early closes) and extended to 23 November 2026; lectures 16 and 17 and exercise 11 use it (course-repository#87, course-homepage#142).

- [ ] **C:** once LOBSTER delivers complete files for the days that stop early or are empty (see *Waiting for others*), rebuild those days and publish a new version.
- [ ] **S:** exercise 11, SPY against ES: keep the days whose data end early (correlation 0.96, as now) or drop all ten such March days (0.97)? ES has 60.5% on 23 March 2026 while SPY looks normal that day; worth a look in VOLARE.

## Lectures

- [ ] **C:** lecture 15: read the factor library and its trading costs with tidyfinance's Hugging Face download once they are released there (before the semester), instead of the private paper files, so that students can render the deck.

## Lecture notes from transcripts

Instead of video recordings: a transcript of each lecture, curated into a post that reads like a blog, with the slides where they were shown and, later, photos of the whiteboard.

Since 24 November 2026: Whisper (large-v3-turbo) runs on eumel, the live decks log every slide change (press "r" when the recording starts; course-repository#85), and Claude on eumel turns the transcript into a blog-style post with the slides (tested on a 2026 recording and a test session; details in `~/claude-home/aef-transcribe`).

Ready since 25 November 2026: the skill `lecture-notes` runs the whole workflow after a lecture (transcribe overnight, write the post, delete the audio), and `publish_notes.sh` opens a homepage pull request with the post and the link in the lecture plan's Notes column. Nothing to do before the semester.

## Exercises

Twelve pages, numbered 0 to 11, since 23 November 2026 (plan in course-homepage#74).

- [ ] **S:** review the new and split exercise pages 3, 4, 8, 9 and 10 (pages 0–7 reviewed on 20 November 2026).
- [ ] **C:** exercise 7 and lecture 10 read the anomaly returns with tidyfinance's `download_data()` once it returns the October 2026 release of Open Source Asset Pricing (see *Waiting for others*). tidyfinance 1.0.1 fixed the Python download, but its data are another vintage (returns in decimals, snake_case names, 1/N Sharpe ratio 2.03 instead of 2.05 in 1973–2023), so the course environment stays on 1.0.0 until then (S, 27 November 2026).

## Assignments

The three assignment texts are drafted (27 November 2026): `mandatory-assignments/texts/assignment-{1,2,3}.qmd` in the course repository, rendered to PDF there and shared on Absalon at release; the folder is not on GitHub (course-repository#88). Dates: 25 Feb – 4 Mar, 8–22 Apr, 6–18 May, deadlines at 16:00.

- [ ] **S:** final read of the three texts.
- [ ] **C:** after each deadline, extract the teams' decisions from the reports with an LLM and sort them into categories, for the discussion.

## Trading game and conference

- [ ] **C:** run the dry run by the runbook `docs/runbook-dry-run.md` in voigtstefan/aef-sim: end the shadow semester on 22 January, start the dry run on 25 January (teams from the Absalon group set, tokens by Absalon message, twice a day), reset on 13–15 February.
- [ ] **S:** switch on the public address of the live dashboard (Funnel command in the runbook, step 3.5).

## Live polls and live slides

- [ ] **S + C:** in the week before lecture 1, open a poll page on KU Wi-Fi, from a laptop and a phone. KU IT (16 November 2026): new domains are blocked for up to 48 hours and then released if harmless; eumel's address works from KU now. Keep the address unchanged, or it is blocked again for up to 48 hours.
- Live slides: S opens them in the browser at `http://eumel:8444/` (Tailscale only, not public), not from a downloaded file, because the polls and sliders don't run from a file. **C** renders them with `live-slides` (all decks) or `live-slides 5` (one lecture) after every change.

## Waiting for others

- KU administration (Sara Holm-Meier): the exam dates are removed from kurser.ku.dk (30 November 2026); the 75 hours of the old exam are to move to the workload category "Projektarbejde", once S has answered her.
- LOBSTER (Ruihong): answer to S's email of 26 November 2026 about the days that stop early or are empty (78 SPY days from 2019 on, 7 empty days, 4 days with a crossed book in 2026; list in `~/data/lobster/lobster_problem_days.csv` on eumel).
- tidyfinance: r-tidyfinance#353 and py-tidyfinance#90, the Open Source Asset Pricing releases from Hugging Face.
