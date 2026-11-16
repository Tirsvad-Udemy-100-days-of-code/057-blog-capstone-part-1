# Project Plan

## Metadata
| Key | Value |
| --- | --- |
| ID | PP-001 |
| CrossReference | [BC-001], [SA-001], [MIL-001], [MIL-002], [MIL-003], [MIL-004] |
| Language | en |
| Domain | education |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-11-09 | Deprecated | Jens Tirsvad Nielsen | S01 | Initial version | [5fefc13] |
| 2026-11-09 | Deprecated | Jens Tirsvad Nielsen | AI as stand-in for S01 | Accepted after [RC-003] (autonomous, not independent) | [5fefc13] |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Added the baseline gateway (MIL-004) with its schedule row, scope coverage, dependency, risk and Gantt entries; recorded the move of the end date, the domain and the open pull request #23 in the Planning Assumptions and Open Issues; set the domain to education; reviewed in autonomous mode, not independent | [060416d] |

---

## Purpose

Schedule the three phases (and, since the baseline gateway [MIL-004], a fourth) that deliver the Day 57 "Blog Capstone Project Part 1 - Templating" assignment inside the one-week window set by the Business Case [BC-001].

## Planning Assumptions

- Week 1 starts 2026-11-09; the plan ends by 2026-11-13, per the Business Case constraint (source: [BC-001] Constraints; the date is an assumption, the brief gives none).
- The baseline gateway (MIL-004) starts 2026-11-16 and ends 2026-11-23, one week (source: [BC-001], Constraints). It brings the finished project to the baseline of the framework, a decision of S01. The decision dates of the earlier gateways stay as they were, so the end date of the plan moves from 2026-11-13 to 2026-11-23.
- For MIL-004 S01 has authorised the assistant to commit, push, open the pull request and merge it, and the review is done by an AI stand-in for S01 (source: [BC-001], Constraints and Risks).
- The PO language is English; the domain is IT until [MIL-004] and education since.
- A phase is one to two days; one branch and one pull request per phase (source: the Product Owner's brief, "branch for pull request").
- S01 owns and approves every phase; the AI acts as stand-in reviewer in autonomous mode and the `RC-*` says so (SA-001 communication cadence: per run).

## Gateway Schedule

| Gateway | Document | Window | Decision date | Owner | Stories | Main deliverable | Milestone |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Setup and repository | [MIL-001] | 2026-11-09 to 2026-11-10 | 2026-11-10 | S01 | none (technical tasks) | Project skeleton, environment instructions, described repository | [MIL-001](https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/057-blog-capstone-part-1/milestone/376) |
| Templating app | [MIL-002] | 2026-11-10 to 2026-11-12 | 2026-11-12 | S01 | none (technical tasks) | Flask app and offline pytest suite | [MIL-002](https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/057-blog-capstone-part-1/milestone/377) |
| Documentation and wiki | [MIL-003] | 2026-11-12 to 2026-11-13 | 2026-11-13 | S01 | none (technical tasks) | README and en/da/ms wiki with screenshots | [MIL-003](https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/057-blog-capstone-part-1/milestone/378) |
| Framework baseline | [MIL-004] | 2026-11-16 to 2026-11-23 | 2026-11-23 | S01 | none (technical tasks) | Branch `mil-004-framework-baseline` merged: the adopted framework release, the README, project URL metadata, `.editorconfig`, `.env.example` and review records | [MIL-004](https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/057-blog-capstone-part-1/milestone/578) |

```plantuml
@startgantt
Project starts 2026-11-09
[Setup and repository] starts 2026-11-09 and ends 2026-11-10
[Setup Go/No-Go] happens 2026-11-10
[Templating app] starts 2026-11-10 and ends 2026-11-12
[Templating Go/No-Go] happens 2026-11-12
[Documentation and wiki] starts 2026-11-12 and ends 2026-11-13
[Documentation Go/No-Go] happens 2026-11-13
[Framework baseline] starts 2026-11-16 and ends 2026-11-23
[Baseline Go/No-Go] happens 2026-11-23
@endgantt
```

## Scope Coverage

| Business Case scope item | Gateway |
| --- | --- |
| `pyproject.toml`, `.gitignore`, `constants.py`, `Doxyfile`, folders | [MIL-001] |
| Repository description and topics | [MIL-001] |
| Flask application, templates, static assets | [MIL-002] |
| Tests with pytest, Doxygen comments in the source | [MIL-002] |
| README, wiki in en, da, ms, screenshots | [MIL-003] |
| The baseline: framework release, README, project URL metadata, editor settings, environment template, review records (objective 8) | [MIL-004] |

## Dependencies

```
MIL-001 → MIL-002 → MIL-003 → MIL-004
```

A No-Go on a phase moves every later phase by the time needed to fix it; the end date is then moved only by S01, the Product Owner, instead of being cut silently.

## Plan Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Starter-file link expired or blog API offline (BC risks 1 and 2) | MIL-002 and the screenshots slip | Rebuild templates from the lecture description; keep a JSON fixture; record in Open Issues |
| Docker is not available on the host (BC risk 3) | Screenshots cannot be taken as `gui-testing.md` requires | Check Docker at the start of MIL-003; stop and report instead of using the host desktop |
| Translation effort for two languages (BC risk 4) | MIL-003 slips | English is written first and stays authoritative; translations follow page by page |
| A continuous integration (CI) check fails on the pull request of MIL-004 | The merge is delayed past 2026-11-23 | The failure is fixed on the same branch and the checks run again; after three failed rounds on one cause the work stops and S01 decides (trace: success criterion 8 of [BC-001]) |

## Open Issues

- The one-week window is an assumption; S01 may set another date.
- "Python greater than 3.13" is read as 3.13 or newer.
- No user stories or use cases are modelled: the tasks are the implementation steps of a tutorial assignment and are plain tasks, not goals of a user. S01 can ask for use cases; this plan would then gain a story task before MIL-002.
- The n:Point API address is read from the starter files (task 1 of MIL-002); if it is not there, S01 supplies it.
- Domain: since [MIL-004] the plan, the Business Case and the baseline milestone have the domain `education`. The other documents (Stakeholder Analysis, milestones MIL-001 to MIL-003 and the review records RC-001 to RC-010) keep the domain `it` they were accepted with; they are not changed by the baseline, and a change of their domain would need a new review of each. The project has no Domain Dictionary, no Architecture Decision Record and no Traceability Matrix: the Traceability section of each milestone maps its criteria to the Business Case.
- The git host also has the open pull request #23 (framework submodule URL in lowercase); the baseline delivers the same change in the pull request of MIL-004, and S01 closes #23 after the merge.
- The earlier review record RC-009 checked the wiki; MIL-004 checks it again against the current checklist (including the published wiki, criterion 14) and changes no page.

---

[BC-001]: ./business-case.md
[SA-001]: ./stakeholder-analysis.md
[MIL-001]: ./milestones/mil-001-setup-and-repository.md
[MIL-002]: ./milestones/mil-002-templating-app.md
[MIL-003]: ./milestones/mil-003-documentation-and-wiki.md
[RC-003]: ./sqa/reviews/rc-003-project-plan.md
[5fefc13]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/057-blog-capstone-part-1/commit/5fefc139d1df1e190ba76b4efb57489eaed0c1c4
[MIL-004]: ./milestones/mil-004-framework-baseline.md
[060416d]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/057-blog-capstone-part-1/commit/060416d9a0529bba9a977e7cdf70fb2ddf94b6c6
