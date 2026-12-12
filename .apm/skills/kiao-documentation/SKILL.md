---
name: kiao-documentation
description: Place, revise or review architecture and development documents and ADRs in the KIAO monorepo.
---

# KIAO development documentation

- **Global** covers work on the repository or an assembly as a whole. **Container** covers one independently deployable application or service. Indexes can group topics by zone, component or functional set. Put container documentation under that container's entry point.
- Share every nonconfidential rule, design or guide useful to work in at least two containers through the skill selected for that intervention. Package the authoritative text and required references with the skill. Keep other material in its context of origin. Classify passages individually in mixed documents.
- This corpus covers technical reference and agent guidance. Human manuals have their own entry points. Base documentation and resource links resolve within the standalone distribution.
- Give each rule one working reference. Use a short `SKILL.md` with task triggers and link detailed files selectively. Keep indexes as entry points.

## Decisions

Use `kiao-adr` for MADR and catalogue conventions. Keep the decision record in its context of origin. Preserve the choice and rationale, link from **Decision Outcome** to the working reference, and keep that link one-way. Publish rules from current decisions. Preserve replaced decisions and their succession links in the catalogue. Create a successor when an existing choice changes.
