# v3PORTFOLIO — PRD v1.0
Status: discovery baseline; feature implementation requires approval.

## Vision
An AI-workspace-inspired personal portfolio reflecting Semester 3 learning and AI-assisted development. Audience: recruiters, founders, developers and peers. Preserve conventional navigation independent of the assistant. Support future semesters without redesigning the shell.

## Modules
- M01 Brand: custom wordmark, dark mode with blue accents; exact name, palette and typography pending.
- M02 Utility dock: home, personal analytics, future vision, professional contact, virtual non-alcoholic café.
- M03 Primary navigation: expandable Projects, Experiences, Learnings, Skills, About Me (last category proposed).
- M04 Contextual navigation: subpages within categories.
- M05 Workspace: distinct category layouts with reusable subpage templates.
- M06 Conversational interface: suggested questions and replies; actual AI optional.

## Requirements and proposed priorities
| ID | Requirement | Priority |
|---|---|---|
| FR-001 | Responsive shell | P0 |
| FR-002 | Dark theme with blue accents | P0 |
| FR-003 | Brand identity | P0 |
| FR-004 | Expandable categories | P0 |
| FR-005 | Contextual navigation | P0 |
| FR-006 | Home workspace | P0 |
| FR-007 | Project gallery and case studies | P0 |
| FR-008 | Experience timeline | P0 |
| FR-009 | Learning journal | P0 |
| FR-010 | Skills workspace | P0 |
| FR-011 | About and résumé | P0 |
| FR-012 | Professional contact | P0 |
| FR-013 | Scripted assistant | P1 |
| FR-014 | Interactive skill tree | P1 |
| FR-015 | Personal analytics | P1 |
| FR-016 | Future vision | P1 |
| FR-017 | Page transitions | P1 |
| FR-018 | Detailed Semester 3 recap | P1 |
| FR-019 | Virtual café | P2 |
| FR-020 | LLM integration | P2 |
| FR-021 | Conversational navigation | P2 |

## Content architecture (proposed)
Projects: overview, full-stack, AI and automation, research, previous projects. Experiences: leadership, clubs, competitions, achievements, professional experience. Learnings: semesters 1–3, AI-assisted learning, reflections. Skills: languages, frameworks, core CS, tools, interpersonal skills. About: introduction, interests, journey, résumé.

Case studies record problem, contribution, architecture, concepts, AI assistance, validation, challenges and outcome. Verify claims before publishing. Analytics use verified portfolio facts; visitor tracking is optional and deferred.

## Quality and release criteria
Visitors can understand the owner quickly and reach projects, résumé and contact without AI. Responsive desktop/mobile navigation, keyboard access, readable contrast, reduced-motion support, no broken links or build failures. No secrets or unapproved personal data published. Assistant must not invent achievements; future LLM requires server-side secrets, rate limits and cost controls. Core site works without AI. Exact acceptance tests belong to approved feature specs.

## Architecture
Proposed Next.js, TypeScript, Tailwind, Motion, Lucide, structured JSON/MDX; state management deferred until needed. Optional server route for LLM. GitHub and Vercel confirmed. See DECISIONS.md.
