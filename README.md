# Moving a PMO to AI-Native Work

**A case study in making AI the difference for program delivery**

**Result:** about 10 hours a week returned to each of 16 program managers, with a person reviewing every AI draft. Reviewing and logging risks dropped from 60 minutes to 6.

*The organization is anonymized. The numbers are real.*

## The situation

A PMO of 16 program managers supported a product delivery portfolio. A large share of each program manager's week went to recurring write-ups: status reports, executive updates, RAID logs, and meeting notes. That was time spent writing about the work instead of managing it.

The goal was to give that time back without lowering quality or losing accountability for what went to stakeholders.

## What we built

Three agents built with Claude, each tied to recurring PMO work:

| Agent | What it drafts | What the program manager decides |
|---|---|---|
| Status and executive updates | Weekly status reports and executive updates | What gets said, and when it goes out |
| RAID and risk identification | Candidate risks, issues, and dependencies in the RAID log format | Which risks are real, their ratings, and their owners |
| Meeting notes and actions | Notes, decisions, and action items from program meetings | Owners, due dates, and follow-ups |

## Guardrails

- **A person reviews every draft.** Nothing reaches stakeholders or the RAID log without a program manager's approval.
- **Baselines from day one.** We set baseline measures for the risk agent from the very beginning, so its results could be compared with a real starting point.
- **Go or no-go criteria.** The decision to scale depended on the pilot meeting agreed go or no-go criteria.

## How we rolled it out

1. **Measure.** Set baseline measures for the risk agent, including the time to review and log risks by hand: about 60 minutes.
2. **Pilot.** Ran a 5-week pilot.
3. **Decide.** Checked the pilot's results against the go or no-go criteria.
4. **Scale.** Rolled the agents out to the rest of the team.

## Results

| Measure | Result |
|---|---|
| Risk review and entry | 60 minutes down to 6 |
| Time returned per program manager | About 10 hours a week |
| Time returned across the PMO | About 160 hours a week |
| Drafts reviewed by a person before use | Every one |

## What made it work

- **Start with the baseline.** Measuring the manual process first turned a sense that AI was faster into a number: 60 minutes down to 6.
- **Decide before you scale.** Go or no-go criteria kept the rollout a business decision.
- **Keep a person accountable.** AI drafted, program managers decided, so quality and ownership stayed where they belong.

## Related work

- [Claude Skills for Program and Operations Leaders](https://github.com/Ashaki509/claude-skills): AI skills for PMO and operations work, built on the same rule that AI drafts and a person decides
- [PgM OS](https://github.com/Ashaki509/pgm-os): an open-source program management operating system for Claude

---

**Ashaki Sorrell** | Program, Portfolio & Product Leader

[LinkedIn](https://www.linkedin.com/in/ashakisorrell) · [Email](mailto:ashaki509@gmail.com)
