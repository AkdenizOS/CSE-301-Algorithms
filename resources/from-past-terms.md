# From past terms

Slides, labs, exam questions and code from earlier years, by CS161 lecture.

## Lecture 2 — Asymptotics, Worst-Case Analysis, and MergeSort

**Slides (2025-2026 Fall)**
- [Intro.pdf](2025-2026-fall/slides/Intro.pdf) — course advice and syllabus
- [lecture01.pdf](2025-2026-fall/slides/lecture01.pdf) — introduction to analysis of algorithms
- [lecture02.pdf](2025-2026-fall/slides/lecture02.pdf) — asymptotic notation

**Labs (2025-2026 Fall)**
- [Pre-lab week 1](2025-2026-fall/labs/pre-lab/week-01) — insertion sort exercise ("The Shifting Sands of Time") with Java solutions
- [Group 2, week 1](2025-2026-fall/labs/group-2/week-01) — "The Chronomancer's Tapestry of Fate", an insertion-sort problem, with solution

**Past exam questions**
- [2019-2020 Q1.1](../exams/2019-2020/questions-Q1.1.jfif), [Q1.2](../exams/2019-2020/questions-Q1.2.jfif) — O / Θ / o proofs for pairs of functions
- [Bilkent CS473 — asymptotic analysis](bilkent/Asymptotic%20Analysis_cs473.final_1.pdf)
- [Undated midterm practice](../assignments/undated-unattributed/analysis-assignment/AlgorithmsMidtermPractice.pdf) — Q1: insertion sort on a pairwise-swapped array

**Exercises and code**
- [Analysis assignment](../assignments/undated-unattributed/analysis-assignment) — theoretical vs. measured complexity of three algorithms, with graphs
- [Sifted insertion (take-home 3)](../exercises/practice/take-home-exam/3/SiftedInsertion.java)
- [Java insertion sort](../code/java/lecture-examples/algorithm-analysis/InsertionSort) · [Python insertion sort](../code/python/reference/sorting/insertion-sort) · [Python week 1 coursework](../code/python/coursework/week01)

**Slides (2025-2026 Fall)**
- [lecture04.pdf](2025-2026-fall/slides/lecture04.pdf) — the divide-and-conquer design paradigm

**Labs (2025-2026 Fall)**
- [Pre-lab week 2 — merge sort exercise](2025-2026-fall/labs/pre-lab/week-02-Merge%20Sort%20Exercise.pdf) ("The Cosmic Echo Problem")
- [Pre-lab week 3 — divide and conquer exercise](2025-2026-fall/labs/pre-lab/week-03-Divide%20and%20Conquer%20Exercise.pdf) (maximum subarray, "Peak Profitability")
- [Group 2, week 2](2025-2026-fall/labs/group-2/week-02) — count of range sums via merge sort
- [Group 3, week 2](2025-2026-fall/labs/group-3-week-02) — skyline problem, divide and conquer
- [Group 4, week 4](2025-2026-fall/labs/group-4-week-04) — "Special Fractal Grid", recursive quadrant fill

**Past exam questions**
- [2019-2020 Q5](../exams/2019-2020/questions-Q5.txt) — find the first missing number

**Exercises and code**
- [Bank Office Problem](../exercises/algorithm-analysis/version-1/BankOfficeProblem) — search a circularly shifted sorted array ([version 2](../exercises/algorithm-analysis/version-2/BankOfficeProblem))
- [Missing Patient Problem](../exercises/algorithm-analysis/version-1/MissingPatientProblem) ([version 2](../exercises/algorithm-analysis/version-2/MissingPatientProblem), [take-home 1 solution](../exercises/practice/take-home-exam/1), [Fall 2022 take-home statement](../exercises/problem-statements/CSE301TakeHome1.pdf))
- [Majority element](../exercises/practice/majority-element) — divide and conquer vs. Boyer-Moore; a past student's [majority-element assignment](../assignments/undated-unattributed/submissions/other-students/CSE301_Assignment_20190808035.pdf)
- [Java merge sort](../code/java/lecture-examples/algorithm-analysis/MergeSort) · [other D&C (binary search, power)](../code/java/lecture-examples/algorithm-analysis/OtherDivideAndConquerAlgorithms) · [Python divide and conquer](../code/python/reference/divide-and-conquer) · [Python merge sort](../code/python/reference/sorting/merge) · [Python week 2 coursework](../code/python/coursework/week02)

## Lecture 3 — Solving Recurrences and the Master Theorem

**Slides (2025-2026 Fall)**
- [lecture03.pdf](2025-2026-fall/slides/lecture03.pdf) — solving recurrences

**Past exam questions**
- [2019-2020 Q2](../exams/2019-2020/questions-Q2.jfif) — `T(n) = T(√n) + 1` solved by iteration
- [Bilkent CS473 — recurrence relations](bilkent/Recurrence%20Relations_cs473.final_2.pdf) · [asymptotics and recurrences (make-up)](bilkent/asymptotic_recurrence_cs473.makeup_1.pdf)

## Lecture 4 — Median and Selection

**Slides (2025-2026 Fall)**
- [lecture07.pdf](2025-2026-fall/slides/lecture07.pdf) — medians and order statistics

**Labs (2025-2026 Fall)**
- [Group 2, week 3](2025-2026-fall/labs/group-2/week-03) — top-k frequent elements with quickselect

**Past exam questions**
- [2019-2020 Q3](../exams/2019-2020/questions-Q3.txt) — Select as the quicksort pivot · [Q4](../exams/2019-2020/questions-Q4.txt) — the k numbers closest to the median in `O(n)`
- [CPS 130 homework 8 solutions](../exercises/problem-statements/H8-solution.pdf) — CLRS 9.3 exercises
- [Bilkent CS473 — selection algorithms](bilkent/Selection%20Algorithms_cs473.final_4.pdf) · [sorting, selection and decision trees](bilkent/Sorting%20&%20Selection_decisiontreesMidterm_Derleme.pdf.pdf)

**Code**
- [SelectionLinearTime.java](../code/java/lecture-examples/algorithm-analysis/Selection/SelectionLinearTime.java) · [select_small.py](../code/python/reference/divide-and-conquer/select_small.py)

## Lecture 5 — Randomized Algorithms and QuickSort

**Slides (2025-2026 Fall)**
- [lecture05.pdf](2025-2026-fall/slides/lecture05.pdf) — quicksort

**Past exam questions**
- [Undated final, Q1(a)](../exams/undated/final-transcribed.md) — insertion, merge and Hoare quicksort when all elements are equal

**Exercises and code**
- [Hungarian Folk Dance](../exercises/algorithm-analysis/version-1/HungarianFolkDance) — the quicksort danced in the video ([version 2](../exercises/algorithm-analysis/version-2/HungarianFolkDance), [take-home 2](../exercises/practice/take-home-exam/2/Hungarian.java), [coursework](../code/java/coursework/hungarian-quicksort))
- [Java quicksort (Hoare, Lomuto)](../code/java/lecture-examples/algorithm-analysis/QuickSort) · [Python quicksort](../code/python/reference/sorting/quick)

**Slides (2025-2026 Fall)**
- [lecture06a.pdf](2025-2026-fall/slides/lecture06a.pdf) — analysis of quicksort
- [lecture06b.pdf](2025-2026-fall/slides/lecture06b.pdf) — randomized quicksort

**Past exam questions**
- [Undated final, Q1(b)](../exams/undated/final-transcribed.md) — best, worst and average case of a randomized SlowSort
- [2019-2020 Q3](../exams/2019-2020/questions-Q3.txt) — worst-case `O(n lg n)` quicksort with a median pivot

**Code**
- [RandomizedHoareQuickSort.java](../code/java/lecture-examples/algorithm-analysis/QuickSort/RandomizedHoareQuickSort.java) · [RandomizedLomutoQuickSort.java](../code/java/lecture-examples/algorithm-analysis/QuickSort/RandomizedLomutoQuickSort.java)

## Lecture 6 — BucketSort and Lower Bounds for Sorting

**Slides (2025-2026 Fall)**
- [lecture08.pdf](2025-2026-fall/slides/excluded-from-2025-final/lecture08.pdf) (heapsort) and [lecture09.pdf](2025-2026-fall/slides/excluded-from-2025-final/lecture09.pdf) (sorting in linear time) sit between weeks 6 and 9 in the 2025-2026 numbering; they were excluded from that term's final

## Lecture 9 — Graphs, BFS and DFS

**Past exam questions**
- [MIT 6.046 practice quiz 2](../exams/practice/quiz2_practice.pdf) — Problem 1: static graph representation

**Past exam questions**
- [EECS 340 DFS quiz](../exams/practice/Example1.pdf) (cross edges) · [second DFS quiz](../exams/practice/Example4.pdf) (back edges)
- [DFS run questions](../exams/practice/Example2.pdf) — tree edges, descendants, topological order
- [EECS 340 assignment 7](../exams/practice/Example3.pdf) — DFS on a team-ranking graph

## Lecture 11 — Dijkstra and Bellman-Ford

**Past exam questions**
- [MIT 6.046 practice quiz 2](../exams/practice/quiz2_practice.pdf) — modified Bellman-Ford
- [Practice final solutions](../exams/practice/final_sol.pdf) — Prim, Bellman-Ford, reweighting true/false

## Lecture 12 — Dynamic Programming: Bellman-Ford and Floyd-Warshall

**Slides (2025-2026 Fall)**
- [lecture10new.pdf](2025-2026-fall/slides/lecture10new.pdf) — dynamic programming (matrix chain, LCS, optimal BST)

**Labs (2025-2026 Fall)**
- [Pre-lab week 5 — Fibonacci with memoization](2025-2026-fall/labs/pre-lab/week-05-fib.java)
- [Group 1, week 5 — integer break](2025-2026-fall/labs/group-1-week-05-problem-integer-break.txt) · [Group 2, week 5 — triangle minimum path sum](2025-2026-fall/labs/group-2/week-05-triangle%20sorusu.txt)
- [In-class exercises](2025-2026-fall/exercises) — unique paths, matrix multiply, min coin

**Past exam questions**
- [2025-2026 final, page 1](../exams/2025-2026/final-answered-page-1.jpeg) — "Mario's Chick Rescue Detours" (DP)
- [Undated final, Q2-Q4](../exams/undated/final-transcribed.md) — longest palindromic subsequence, coin change, two-container knapsack
- [Final analysis](../exams/prep/final.md) and [final + make-up transcription](../exams/prep/analysproof.md) — the thief with 1/3/5 kg items; [make-up analysis](../exams/prep/mu.md) — the coffee-stop traveller
- [Final exam structure](../exams/prep/algorithm-Final.txt) — DP 50, greedy 30, amortized analysis 20
- [CLRS Part IV summary](../exams/prep/bk.md) — rod cutting, matrix chain

**Exercises and code**
- [Thief problem (reference homework 3)](../assignments/undated-unattributed/reference-homeworks/Assignment%203/ALGORITHMS%20HW%203.pdf), solved in [HW3_Assignment.java](../assignments/undated-unattributed/reference-homeworks/Assignment%201/HW3_Assignment.java)
- [Rod-cutting lab (2019 student)](../assignments/undated-unattributed/submissions/other-students/Lab05_20190808008.java) · [rod cutting and LCS timing](../assignments/undated-unattributed/submissions/individual/Assignment05_20200808019.java)
- [Fibonacci practice](../exercises/practice/dynamic-programming/fib)
- [Java DP (top-down and bottom-up)](../code/java/lecture-examples/algorithm-analysis/DynamicProgramming) · [RodCuttingRecursive.java](../code/java/coursework/2024/RodCuttingRecursive.java) · [Python DP](../code/python/reference/dynamic-programming)

## Lecture 13 — More Dynamic Programming: LCS, Knapsack, Independent Set

**Slides (2025-2026 Fall)**
- [dp_examples.pdf](2025-2026-fall/slides/dp_examples.pdf) — subset sum and other DP problems

**Past exam questions**
- [2025-2026 final, page 2](../exams/2025-2026/final-answered-page-2.png) — "Company Hiring Split" (DP + greedy)
- [2023 make-up / final analysis](../exams/prep/but.md) — two-truck knapsack, minimum edit distance
- [Bütwork answers](../exams/prep/butwork-README.md) — edit distance, matrix chain; [statement](../exercises/problem-statements/Algorithms_Butwork.pdf), [Medetkan Kutlu's submission](../assignments/undated-unattributed/submissions/cse301/Butowork_Medetkan_Kutlu_20170808068.pdf)
- [Other DP problems (slides transcribed)](../exams/prep/ex.md) · [practice DP photo](../exams/practice/dynamic-programming-practice.jpg)
- Bilkent CS473: [DP final](bilkent/Dynamic%20Programming_cs473.final_3.pdf) · [DP midweek 4](bilkent/dynamic_prog_cs473.mwe4_2.pdf.pdf) · [DP midweek 3](bilkent/dynamic_programming_Midweek%20Exam%20III%20.pdf) · [DP and greedy examples](bilkent/Dynamic%20Programming_%20Greedy_examples.pdf)

**Exercises and code**
- [Optimal Binary Search Tree](../exercises/algorithm-analysis/version-1/OptimalBinarySearchTree)
- [Complete Binary Tree Min Path](../exercises/algorithm-analysis/version-1/CompleteBinaryTreeMinPath) ([version 2](../exercises/algorithm-analysis/version-2/Complete-BT-FindMinPath), [reference homework 2](../assignments/undated-unattributed/reference-homeworks/Assignment%202))
- [Crazy Eights](../exercises/crazy-eight) — DP case study with MIT 6.006 lectures 18-21
- [LCS practice](../exercises/practice/dynamic-programming/lcs) · [max subarray](../exercises/practice/dynamic-programming/max-sub-array) · [lab 5 (LCS timing)](../exercises/practice/lab5)
- [LongestCommonSubsequence.java](../code/java/coursework/2024/LongestCommonSubsequence.java) · [recursive](../code/java/coursework/2024/LongestCommonSubsequenceRecursive.java)

## Lecture 14 — Greedy Algorithms

**Slides (2025-2026 Fall)**
- [lecture11.pdf](2025-2026-fall/slides/lecture11.pdf) — greedy algorithms (activity selection, knapsack, Huffman)

**Labs and contest (2025-2026 Fall)**
- [Group 2, week 6](2025-2026-fall/labs/group-2/week-06) — "The Ascending Signal", increasing triplet, greedy
- [Biweekly contest Q3](2025-2026-fall/biweekly-contest/q3.md) — maximum score after binary swaps

**Past exam questions**
- [Undated final, Q5](../exams/undated/final-transcribed.md) — job scheduling with deadlines, greedy choice proof
- [2025-2026 final, page 2](../exams/2025-2026/final-answered-page-2.png) — "Company Hiring Split" (DP + greedy)
- [Lectures 10-11 transcribed](../exams/prep/10-11.md) — activity selection, greedy choice property
- [Practice final solutions](../exams/practice/prac_final_sol.pdf) — weighted activity selection counter-example
- [Bilkent CS473 — greedy questions](bilkent/greedy_questions.pdf.pdf)

**Exercises and code**
- [Job sequencing with deadlines](../assignments/undated-unattributed/analysis-assignment/deadline.pdf) · [JobSequencingQuickSort.java](../code/java/coursework/2024/JobSequencingQuickSort.java)
- [Activity selection (Python)](../exercises/practice/greedy/activity.py)
- [Java greedy](../code/java/lecture-examples/algorithm-analysis/GreedyAlgorithms) · [with Huffman](../code/java/algorithms/src/Algorithms/GreedyAlgorithms)

## Lecture 15 — Minimum Spanning Trees

**Past exam questions**
- [Practice final solutions](../exams/practice/final_sol.pdf) — Prim, Bellman-Ford, reweighting true/false
