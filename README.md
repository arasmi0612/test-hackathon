# BriefMirror

Hackathon app · MNG304 Topic 10 · challenge **M2 · The brief nobody understood** (Topic 07 · Entrepreneurial planning)

**Live link:** https://arasmi0612.github.io/test-hackathon/

## Who it is for
Brand managers, often juniors who write the first draft of a campaign brief, and the agency staff who receive it.

## The problem
Brand managers think their briefs are clear, agencies don't: **80% of marketers think they write good briefs, only 10% of agencies agree**, and respondents estimate that **a third of the marketing budget is wasted because of poor briefs** (IPA BetterBriefs, 1,700+ marketers and agency staff, 70+ countries, 2021).

<!-- Our research quote (word for word): "…" — first name, job -->

## What the app does
- **Main feature: the Mirror.** The brand writes the brief and sends one link. The agency reads it, then does a **60-second blind check** (one question per screen, taps only): main goal, how success is measured, target, audience, priority ranking, what failure looks like, and how sure they are. The Mirror leads with **"N things your agency is sure about, and wrong"**, then shows brand vs agency side by side, the clarity rating gap (brand vs agency, 1–10), an **Alignment Score** and the **budget exposed to rework** (illustrative range: budget × share of answers not aligned × 10–33%). "Agreed" only unlocks when every critical answer matches. The brand fixes the flagged fields and re-sends until both sides agree, *before* work starts.
- **Second feature: the brief builder.** Goals → Plan → Control, with a live SMART check, a Brief Clarity Score, the questions the agency will ask, and a "Ready to send" status that only turns green when the critical checks pass.
- **Brief X-ray:** paste an existing brief or Slack message; vague words are flagged, usable numbers and dates are detected and can fill in a new brief.
- **Demo mode** fills in a vague example brief and simulated agency answers, so the whole flow can be tried on one phone.

## Course theory inside the app
| Model | Where the user sees it | What it changes |
|---|---|---|
| **Planning: goals → plan → control** | The three steps are labelled 1 Goals, 2 Plan, 3 Control. The Mirror is labelled "Control: alignment check"; check-in dates are "Control: scheduled reviews" (calendar export). | Each stage feeds the Brief Clarity Score (40 / 30 / 30). Control asks for a data source, a failure definition and future check-in dates. The Mirror is the control loop: compare plan with what the agency understood, correct, re-send. |
| **SMART goals** | Live S-M-A-R-T meter on the Goals step and in the X-ray, with specific warnings ("No number: how will you measure 'love'?"). | 40% of the Clarity Score. In the Mirror, a goal the agency recognised but that scores below SMART 4/5 counts only as "Same goal, but vague" (half a match), so a vague goal can never be "Agreed". |
| **Value Proposition Canvas, with the agency as the customer of the brief** | Plan step: the agency's jobs, pains and gains turn green or red. Agency side: the agency taps its pains and gains. | Missing items become "questions the agency will ask" and lower the score. The agency's pains link straight to the field that fixes them. |

## Built with
Claude Code (Anthropic) for the code · plain HTML, CSS and JavaScript in one `index.html` · GitHub Pages for hosting · night-skyline photo by Shur Shu on Unsplash (Unsplash License), embedded in the file.

No backend, no login, no API keys. Briefs and answers travel inside the link (URL hash) and are saved in the browser (localStorage).

## Team
Aras (builder) · [first name] (product lead) · [first name] (researcher) · [first name] (tester and video lead)

All data in this app is invented example data. "Lumo" is a fictional brand, and "Ieva" is a persona.
