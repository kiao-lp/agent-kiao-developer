---
name: kiao-documentation
description: Place, revise or review architecture and development documents and ADRs in the KIAO monorepo.
---

# KIAO development documentation

- This corpus covers technical reference and agent guidance. Human manuals have their own entry points. Base documentation and resource links resolve within the standalone distribution.

- **Global** covers work on the repository or an assembly as a whole. **Container** covers one independently deployable application or service. Indexes can group topics by zone, component or functional set. Put container documentation under that container's entry point.

- Share every nonconfidential rule, design or guide useful to work in at least two containers through the skill selected for that intervention. Package the authoritative text and required references with the skill. Keep other material in its context of origin. Classify passages individually in mixed documents.

- Give each rule one working reference. Use a short `SKILL.md` with task triggers and link detailed files selectively. Keep indexes as entry points.

## Principles, global constraints and decisions

Use `code-adjacent-architecture` for the three registers and extended MADR 4.0.0. Link register indexes from the owning architecture or design index. Give each global constraint a short statement and link to its working references. Keep each ADR in its context of origin. Link from **Decision Outcome** to the working reference or to the global constraint the accepted choice establishes. Keep replaced decisions and succession links. Apply the ADR threshold when recording a new choice.
