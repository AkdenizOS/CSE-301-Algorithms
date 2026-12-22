# Lecture 11 — Dijkstra and Bellman-Ford

> Stanford CS161 Winter 2026, lecture 11: *Dijkstra and Bellman-Ford* · [lecture page](https://stanford-cs161.github.io/winter2026/lectures/#lecture-11-dijkstra-and-bellman-ford)

**Previous:** [Lecture 10](10-strongly-connected-components.md) · **Next:** [Lecture 12](12-dp-bellman-ford-and-floyd-warshall.md)

## Goals
- Run the standard weighted-graph algorithms and state their complexities.

## Key concepts
- **Dijkstra** `O((V+E) lg V)` — nonnegative weights only, greedy.
- **Bellman-Ford** `O(VE)` — handles negative edges, detects negative cycles.
- Relaxation as the common primitive of every shortest-path algorithm.

## Reading

- [CLRS — Ch. 24.1 (Bellman-Ford)](../resources/books/clrs-introduction-to-algorithms-3e.pdf#page=672)
- [CLRS — Ch. 24.3 (Dijkstra)](../resources/books/clrs-introduction-to-algorithms-3e.pdf#page=679)
- *Algorithms Illuminated* Part II — 9; Part III — 18.1, 18.2

## CS161 resources

Downloaded copies in [`resources/cs161/lecture-11/`](../resources/cs161/lecture-11/).

- Pre-lecture exercise: [PDF](../resources/cs161/lecture-11/pre-lecture.pdf)
- Lecture notes: [PDF](../resources/cs161/lecture-11/notes.pdf)
- Slides: [PDF](../resources/cs161/lecture-11/slides.pdf)
- Python notebook: [folder](../resources/cs161/lecture-11/notebook/)
- Concept check questions: [Interactive SVG](../resources/cs161/lecture-11/concept-check.svg) · [Solved PDF](../resources/cs161/lecture-11/concept-check-solved.pdf)

## Practice
- [ ] Find a graph where Dijkstra fails with negative edges
- [ ] CLRS 24.1, 24.3 exercises

## Checklist
- [ ] Pre-lecture exercise done
- [ ] Lecture attended
- [ ] Textbook section read
- [ ] Notebook done
- [ ] Concept check done
- [ ] Lab done
- [ ] Exercises done

## From past terms

**Past exam questions**
- [MIT 6.046 practice quiz 2](../exams/practice/quiz2_practice.pdf) — modified Bellman-Ford
- [Practice final solutions](../exams/practice/final_sol.pdf) — Prim, Bellman-Ford, reweighting true/false

---

This file is the shared plan — improve it if the course changes, but keep it general.
Personal notes go below, one `## Notes — <Name> (<term>)` section per person.

## Notes — Efe (2026-2027 Fall)

### Lecture
<!-- What was actually covered, and what the lecturer emphasised. -->

### Worked out by hand
<!-- Derivations, proofs, traced algorithms. -->

### Questions
<!-- Unclear things. Ask, then answer them here. -->

### Exam-worthy
<!-- Formulas, conditions, algorithm steps, pitfalls. -->
