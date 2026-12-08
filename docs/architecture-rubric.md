# Architecture grading rubric

Kind: reference

Reference: the grading rubric of tehas-standard std4, copied from
[repository.md](https://github.com/tehas-app/tehas-standard/blob/2026-12-08/std4/repository.md)
section 6, at the stamp `2026-12-08`. Take it again when a later stamp
changes the section. The grades are in
[architecture.md](architecture.md), section 10.

Each rule is graded on four bands, at adoption, before each release, and
when the owner asks:

| Band | Score | Means |
| --- | --- | --- |
| `absent` | 0 | the code breaks the rule widely, and nothing measures it |
| `partial` | 0.25 | the rule holds in some modules only, or its breaks are not all listed |
| `mostly` | 0.75 | the rule holds in most modules, and every break is listed with its count or reason |
| `met` | 1 | the rule holds, or holds to a written floor, and CI checks it where it can |

How far a rule holds and whether its breaks are listed both count: listing
alone does not lift a band, and widespread breaks are `partial` even when
listed.

The grade is the bands, not a sum. Two pass lines:

- **Adopting:** every rule at `partial` or better, the architecture test in
  CI, the knowledge map written.
- **Conformant:** every MUST rule at `met`, R5 at `mostly` or better.

The judged bands are scored by a reviewer who sees only the code at that
commit and the rubric, not the session that wrote it. A person confirms
the grade. Each band names its evidence: a count, a file and line, a test.

**Release gates.** A part's first release and a major are not tagged below
conformant unless the owner says so and the departure is written. A minor
may be tagged at any grade, but no band may fall below the last grade's.
