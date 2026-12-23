# Exams

Every exam paper for this course, blank or answered, organized by academic year.
Answered papers keep the writer's name in the filename. Nothing is dated by
guesswork — if the year could not be established, it is in [`undated/`](undated/).
Sub-folders inside a year are folded into the filename: `2023-2024/midterm-*.jpeg`,
`2019-2020/questions-*`.

| Term | Files | What it is |
|------|-------|-----------|
| [2019-2020](2019-2020/) | `exams-2019.pdf`, `midterm-solutions.pdf`, `questions-Q1.1.jfif` … `questions-Q5.txt` | A collected exam set, partial midterm solutions, five loose questions |
| [2020-2021](2020-2021/) | `midterm.pdf`, `midterm-alt.pdf`, `final.pdf`, `makeup.pdf`, `single-course-exam.pdf` + three **answered** papers | The fullest year. Berkcan Altungöz's graded midterm and final, and Mert Karababa's graded final |
| [2021-2022](2021-2022/) | `final.pdf`, `final-alt.pdf` | Two final papers |
| [2023-2024](2023-2024/) | `midterm-*.jpeg` (6), `final-*.jpeg` (1), `makeup-*.jpg` (4), `screenshot.png` | Photographed papers |
| [2025-2026](2025-2026/) | [AlgoFinal2025.pdf](2025-2026/AlgoFinal2025.pdf) | Blank final, 30/12/2025, 4 pages. The instructor cautions that topic distribution and difficulty are not representative of the Fall 2026 final. |
| [2025-2026](2025-2026/) | `final-answered-page-1.jpeg`, `-2.png` | Pages 1-2 of a graded final, *30/12/2025, 115 minutes*. Page 1 "Mario's Chick Rescue Detours" (DP), page 2 "Company Hiring Split" (DP + greedy). The name on the paper is obscured in the photograph |
| [2026-2027](2026-2027/) | `sample-midterm.pdf`, `sample-midterm-form-a.pdf` | Instructor's two sample midterms, released 28/10/2026 as a warm-up, not a guide to difficulty or coverage ([post](../resources/2026-2027-fall/Algo_Sample_Midterm.md)). Also: [released midterm forms A–D with study solutions](2026-2027/cancelled-midterm/README.md). The first sample: local minimum, missing integer, InsertionSort on a reversed block, loop complexities. Form A: MergeSort/InsertionSort, recurrences, Select, QuickSort, RadixSort, lower bounds |
| [2026-2027](2026-2027/) | [final.pdf](2026-2027/final.pdf), [final-solutions.pdf](2026-2027/final-solutions.pdf) | Final, 23/12/2026, 110 minutes: a 4-page blank copy for practice (made from the solutions PDF by removing the solution boxes and tightening the layout) and the 8-page version with solutions and grading notes. Q1 cheapest trip with at most k flights and r coupons (DP on a graph), Q2 minimum-cost beam cutting (interval DP), Q3 maximum-capacity route (modified Dijkstra, with proof), Q4 universal hashing, Q5 shortest common supersequence (DP). Any question could be skipped for 5 points |
| [undated](undated/) | `final-transcribed.md` | A five-question final transcribed to Markdown with LaTeX. Its original filename hinted at 2024 but that is not proof |

Answered papers are one student's attempt, not an official solution key. Read them
that way.

## Midterm

Fall 2026-2027: the online midterm announced for 30 October was **cancelled for
all students** after server and connection issues. A new **paper exam**, with the
same scope and a similar question format, will be held; **date, time and rooms
have not yet been announced**. [Cancellation announcements](../resources/2026-2027-fall/Algo_Midterm_Cancellation.md).
Weight: 15% (25% in Fall 2025).

The latest scope announcement is **Lectures 1–7**, related HW1–HW4 questions,
prerequisite quiz, S0.5, S1–S4 and S5.5 ([28 October study guide](../resources/2026-2027-fall/Algo_Midterm_Study_Guide.md)).
The earlier HW1–HW3 post is a preparation baseline, not the final scope limit.

The **[past midterm forms A–D](2026-2027/cancelled-midterm/README.md)**
and the two sample exams are available for practice. Use the
[worked study solutions and paper-exam plan](2026-2027/cancelled-midterm/solutions.md)
or the [interactive lab review](https://akdenizos.org/lab/cse-301/midterm-review.html).
These solutions are a student study resource, not an official answer key.

- Scope in Fall 2025: weeks 1-6 — asymptotics, recurrences, divide and conquer, quicksort, selection.
- Fall 2025 had no lecture in week 7 (Cumhuriyet Bayramı). Catch up. This is the buffer week before the midterm.

### Preparation
- [ ] Follow the [lab topic order](https://akdenizos.org/lab/cse-301/): learn each idea, work a small example and try the embedded past question
- [ ] Work through Lectures 1–7 and the related HW1–HW4 / section exercises
- [ ] Practice recursion trees without Master theorem, in-place QuickSelect, merge-based pair counting and strong induction
- [ ] Solve an A–D form on paper, then check the study solutions
- [ ] Start on the past midterms below
- [ ] See [prep/](prep/) and the past papers below

### Past midterms

- [2019-2020 midterm solutions](2019-2020/midterm-solutions.pdf)
- [2020-2021 midterm](2020-2021/midterm.pdf) · [alternate](2020-2021/midterm-alt.pdf) · [answered (Altungöz)](2020-2021/midterm-answered-altungoz.pdf)
- 2023-2024 midterm photos: [1](2023-2024/midterm-WhatsApp%20Image%202024-01-06%20at%2013.32.31%20%282%29.jpeg) · [2](2023-2024/midterm-WhatsApp%20Image%202024-01-06%20at%2013.32.31%20%283%29.jpeg) · [3](2023-2024/midterm-WhatsApp%20Image%202024-01-06%20at%2013.32.31.jpeg) · [4](2023-2024/midterm-WhatsApp%20Image%202024-01-06%20at%2013.32.32%20%281%29.jpeg) · [5](2023-2024/midterm-WhatsApp%20Image%202024-01-06%20at%2013.32.32%20%282%29.jpeg) · [6](2023-2024/midterm-WhatsApp%20Image%202024-01-06%20at%2013.32.32.jpeg)
- [Undated midterm practice](../assignments/undated-unattributed/analysis-assignment/AlgorithmsMidtermPractice.pdf) · [Bilkent midterm cheat sheet](../resources/bilkent/Midterm_cheat_sheet.pdf)

## Practice and prep

| Path | What it is |
|------|-----------|
| [`practice/`](practice/) | Practice quizzes, finals and examples with solutions — not real papers. `Example1-4.pdf` are DFS quizzes and assignments (EECS 340); most of the rest (`quiz1`, `quiz2`, `final`, …) are MIT 6.046 quizzes and finals, `midterm.solutions.pdf` is Yale CS 365 |
| [`prep/`](prep/) | Compiled analyses and exam-preparation notes written by previous students: transcribed lectures and papers (`10-11.md`, `bk.md`, `ex.md`, `but.md`, `mu.md`, `final.md`, `analysproof.md`), the final's question structure (`algorithm-Final.txt`), and Bütwork answers (`butwork-README.md`) |
| [`../resources/bilkent/`](../resources/bilkent/) | Bilkent CS473 exams — harder than this course, good stretch practice |

Each lecture file in [`../lectures/`](../lectures/) lists, under `## From past terms`, the
exam questions from this folder that match its topic.

## Adding a paper

File it under the academic year it was sat: `exams/<YYYY>-<YYYY>/`. Use
`midterm.pdf`, `final.pdf`, `makeup.pdf` for blank papers, and
`final-answered-<surname>.pdf` when it is somebody's graded answers.

Exam papers live here regardless of whose they are — they are study material, and
this is where you look when preparing. Only coursework you produced yourself
(assignments, projects, notes) goes under `assignments/<term>-<you>/`.
