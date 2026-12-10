# BriefMirror

Hackathon app · MNG304 Topic 10 · challenge **M2 · The brief nobody understood** (Topic 07 · Entrepreneurial planning)

**Live link:** https://arasmi0612.github.io/test-hackathon/

## Who it is for
Brand managers, often juniors who write the first draft of a campaign brief, and the agency staff who receive it.

## The problem
Brand managers think their briefs are clear, agencies don't: **80% of marketers think they write good briefs, only 10% of agencies agree**, and respondents estimate that **a third of the marketing budget is wasted because of poor briefs** (IPA BetterBriefs, 1,700+ marketers and agency staff, 70+ countries, 2021).

<!-- Our research quote (word for word): "…" — first name, job -->

## What the app does
- **Main feature: the Mirror.** The brand writes the brief and sends one link. The agency reads it, then answers a **blind quiz** (main goal, KPI, target, deadline, audience, budget, plus how sure they are). The Mirror puts brand and agency answers side by side and shows an **Alignment Score** and the **€ at risk** (estimate: budget × share of mismatches × ⅓). "Agreed" only unlocks at 100%. The brand fixes the brief and re-sends until both sides agree, *before* work starts.
- **Second feature: the brief builder.** Goals → Plan → Control, with a live SMART check, a Brief Clarity Score, the questions the agency will ask, and a "Ready to send" status that only turns green when the critical checks pass.
- **Demo mode** fills in a bad example brief and simulated agency answers, so the whole flow can be tried on one phone.

## Course theory inside the app
| Model | Where the user sees it | What it changes |
|---|---|---|
| **Planning: goals → plan → control** | The three steps are labelled 1 Goals, 2 Plan, 3 Control. The Mirror is labelled "Control: alignment check"; check-in dates are "Control: scheduled reviews" (calendar export). | Each stage feeds the Brief Clarity Score (40 / 30 / 30). The Mirror is the control loop: compare plan with reality, correct, re-send. |
| **SMART goals** | Live S-M-A-R-T meter and specific warnings on the Goals step ("No number: how will you measure 'love'?", "'This year' is not a deadline"). | 40% of the Clarity Score. In the Mirror, the goal only counts as a match if it scores SMART 4/5 or more, so a vague goal can never be "Agreed". |
| **Value Proposition Canvas, with the agency as the customer of the brief** | Plan step: jobs, pains and gains turn green or red. Agency side: the agency states its job, pains and gains. | Missing items become the "questions the agency will ask" and lower the score. The agency's pains and gains appear on the Mirror for the brand to fix. |

## Built with
Claude Code (Anthropic) for the code · plain HTML, CSS and JavaScript in one `index.html` · GitHub Pages for hosting · night-skyline photo by Shur Shu on Unsplash (Unsplash License), embedded in the file.

No backend, no login, no API keys. Briefs and answers travel inside the link (URL hash) and are saved in the browser (localStorage).

## Team
Aras (builder) · [first name] (product lead) · [first name] (researcher) · [first name] (tester and video lead)

All data in this app is invented example data. "Lumo" is a fictional brand, and "Ieva" is a persona.
