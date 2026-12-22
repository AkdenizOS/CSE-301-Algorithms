# Lecture 17 — Stable Matchings and Gale-Shapley

> Stanford CS161 Winter 2026, lecture 17: *Stable Matchings and Gale-Shapley* · [lecture page](https://stanford-cs161.github.io/winter2026/lectures/#lecture-17-stable-matchings-and-gale-shapley)

**Previous:** [Lecture 16](16-max-flow-and-ford-fulkerson.md) · **Next:** [Lecture 18](18-whats-next.md)

## Goals
- Run Gale-Shapley and prove it terminates with a stable matching.

## Key concepts
- Two sides with preference lists; a matching is **stable** if no pair prefers each other to their partners.
- **Gale-Shapley**: free proposers propose in preference order; receivers keep the best offer so far.
- Terminates in at most `n²` proposals; the result is stable and proposer-optimal.

## Reading

- [Kleinberg & Tardos — 1.1 (stable matching)](../resources/books/kleinberg-tardos-algorithm-design.pdf#page=27)
- [Lecture notes by Tim Roughgarden](../resources/cs161/lecture-17/reading-roughgarden-stable-matching.pdf)

## CS161 resources

Downloaded copies in [`resources/cs161/lecture-17/`](../resources/cs161/lecture-17/).

- Lecture notes: [PDF](../resources/cs161/lecture-17/notes.pdf)
- Slides: [PDF](../resources/cs161/lecture-17/slides.pdf)
- Concept check questions: [Interactive SVG](../resources/cs161/lecture-17/concept-check.svg) · [Solved PDF](../resources/cs161/lecture-17/concept-check-solved.pdf)

## Practice
- [ ] Run Gale-Shapley on a 4×4 instance from both sides and compare
- [ ] Prove no proposer is rejected by every receiver

## Checklist
- [ ] Pre-lecture exercise done
- [ ] Lecture attended
- [ ] Textbook section read
- [ ] Notebook done
- [ ] Concept check done
- [ ] Lab done
- [ ] Exercises done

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
