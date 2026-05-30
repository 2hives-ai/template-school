# School

A starter project for a primary or secondary school. Six lanes covering curriculum, students, parents, admin, facilities, pastoral care.

## What's in this template

| Directory | What lives here | Agent role |
|---|---|---|
| `curriculum/` | Scope and sequence, unit plans, assessment, moderation | Curriculum coordinator |
| `student-services/` | Enrolments, attendance, learning support, behaviour | Student services |
| `parent-engagement/` | Newsletter, P&C, parent-teacher comms, school-community events | Parent engagement |
| `administration/` | Timetable, staffing, payroll, compliance, board reporting | School administrator |
| `facilities/` | Buildings, grounds, IT, equipment, cleaning, maintenance | Facilities manager |
| `pastoral-care/` | Wellbeing, chaplaincy, student safeguarding, mental health referrals | Pastoral care |

## Tier-based provisioning

- **Tier 1:** all 6 auto-start.
- **Basic:** `curriculum/` + `student-services/` for the academic core; or `administration/` + `parent-engagement/` for an admin-leaning role.

## Jurisdictional notes

- Defaults assume Australian curriculum (ACARA) + state regulator (NESA / VRQA / etc.) + ACECQA where relevant.
- **Child safety:** every staff member with student contact must hold a current WWCC equivalent. The agent tracks records but the principal is the responsible person under the relevant child-safety standards.

## Suggested first steps

1. `student-services/` — current enrolment register, attendance state.
2. `curriculum/` — current term's scope and sequence.
3. `administration/` — staff roster, timetable, compliance calendar.
4. `parent-engagement/` — communications calendar.
5. `pastoral-care/` — wellbeing programs + referral protocols.
6. `facilities/` — asset register + maintenance schedule.

## Privacy + child safety

- **Student data is sensitive.** Never store full names + DOB + diagnosis in the same file without considering whether that's necessary. Use student IDs in the repo and keep the ID→name mapping in your existing SIS, not here.
- **Mandatory reporting:** the agent does NOT make mandatory reports — the principal does. The agent logs the decision + action taken.
- **Child safe organisations:** keep your child-safe policies + training records in `pastoral-care/`.

## Customising

- Add lanes: `sports/`, `arts/`, `boarding/`, `outdoor-education/`, `early-years/`, `senior-school/`.
- Rewrite agent READMEs for your school's actual structure (single-stream, parallel-stream, vertical, K-12, etc.).
