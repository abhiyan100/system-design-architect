---
description: Research industry-standard architecture for this project and write a reusable, decision-driven SYSTEMDESIGN.md.
argument-hint: [project description or path — optional; inferred from the repo if omitted]
---

Invoke the **system-design** skill to research and write a `SYSTEMDESIGN.md` for this project.

Context: $ARGUMENTS

Follow the skill's workflow exactly:
1. Profile the project (archetype + scale + constraints) and confirm with me.
2. Decompose into the 5–9 critical aspects that actually matter for this archetype — confirm.
3. Research each aspect via the system-design-researcher agent (web + GitHub + context7), in parallel.
4. Decide each aspect with tradeoffs + citations.
5. Write `SYSTEMDESIGN.md` from the template.
6. Update the archetype cache at `~/.claude/system-design/archetypes/` so it's reusable next time.

Do not write the doc from memory — research is the point.
