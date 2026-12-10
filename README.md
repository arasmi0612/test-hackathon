# BriefMirror

Hackathon app · MNG304 Topic 10 · challenge **M2 · The brief nobody understood** (Topic 07 · Entrepreneurial planning)

**Live link:** https://arasmi0612.github.io/test-hackathon/

## Who it is for
Brand managers, often juniors who write the first draft of a campaign brief, and the agency staff who receive it.

## The problem
Brand managers think their briefs are clear, agencies don't: **80% of marketers think they write good briefs, only 10% of agencies agree**, and respondents estimate that **a third of the marketing budget is wasted because of poor briefs** (IPA BetterBriefs, 1,700+ marketers and agency staff, 70+ countries, 2021).

<!-- Our research quote (word for word): "…" — first name, job -->

## What the app does
**Main task: find out whether the agency understood your brief, before any work or money starts.**

1. **Write the brief** in three steps (Goals → Plan → Control). A live SMART check, a **Brief Clarity Score** and the questions the agency will ask show what is missing. "Ready to send" only turns green when the critical checks pass.
2. **Keep a private answer key.** Rate your own brief (1–10), rank what matters most, and say what failure would look like. The agency never sees this.
3. **Send one link.** The agency reads the brief, then does a **60-second blind check** with the brief hidden: one question per screen, taps only (main goal, KPI, target, audience, priority ranking, failure, how sure they are). It sends a link back.
4. **The Mirror** compares the two sides. It leads with **"N things your agency is sure about, and wrong"**, then shows brand vs agency side by side, the clarity gap (your rating vs theirs), an **Alignment Score** and the **budget exposed to rework** (illustrative range: budget × share of answers not aligned × 10–33%).
5. **Fix and re-send.** A fix list with "Go →" buttons jumps to the exact field to change. Each round shows the improvement since round 1. **"Agreed"** only unlocks when every critical answer matches.

**Also in the app**
- **Brief X-ray:** paste an existing brief or Slack message; vague words are flagged, usable numbers and dates are detected and can start a new brief.
- **Fits the team's workflow:** email the brief to the agency, share the result to Slack / Teams, and add the agreed check-ins to the calendar (.ics).
- **Demo mode:** a vague example brief plus simulated agency answers, so the whole flow works on one phone.
- Works on any phone, no login, light and dark mode.

## Course theory inside the app
| Model | Where the user sees it | What it changes |
|---|---|---|
| **Planning: goals → plan → control** | The three steps are labelled 1 Goals, 2 Plan, 3 Control. The Mirror is labelled "Control: alignment check"; check-in dates are "Control: scheduled reviews" (calendar export). | Each stage feeds the Brief Clarity Score (40 / 30 / 30). Control asks for a data source, a failure definition and future check-in dates. The Mirror is the control loop: compare plan with what the agency understood, correct, re-send. |
| **SMART goals** | Live S-M-A-R-T meter on the Goals step and in the X-ray, with specific warnings ("No number: how will you measure 'love'?"). | 40% of the Clarity Score. In the Mirror, a goal the agency recognised but that scores below SMART 4/5 counts only as "Same goal, but vague" (half a match), so a vague goal can never be "Agreed". |
| **Value Proposition Canvas, with the agency as the customer of the brief** | Plan step: the agency's jobs, pains and gains turn green or red. Agency side: the agency taps its pains and gains. | Missing items become "questions the agency will ask" and lower the score. The agency's pains link straight to the field that fixes them. |

## Built with
Claude Code (Anthropic) for the code · Lovable for a teammate's restyle and v3 · plain HTML, CSS and JavaScript in one `index.html` · Outfit font (Google Fonts, free) · GitHub Pages for hosting · night-skyline photo by Shur Shu on Unsplash (Unsplash License), embedded in the file.

No backend, no login, no API keys. Briefs and answers travel inside the link (URL hash) and are saved in the browser (localStorage).

## Team
Aras (builder) · Nedas (builder/tester) · Emilija (video lead) · Vakaris (product lead) · Smilte (researcher) · Vytė (video/product lead)

All data in this app is invented example data. "Lumo" is a fictional brand, and "Ieva" is a persona.
