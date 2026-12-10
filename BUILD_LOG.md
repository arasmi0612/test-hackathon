# Build log: BriefMirror (MNG304 hackathon, M2 "The brief nobody understood")

Team: Aras (builder) · Nedas (builder/tester) · Emilija (video lead) · Vakaris (product lead) · Smilte (researcher) · Vytė (video/product lead)

Live: https://arasmi0612.github.io/test-hackathon/

## First prompt (copied exactly, sent to Claude Code at 09:04)

```text
You are my build partner for the MNG304 hackathon at ISM University (today 8:40–12:40). I'm the BUILDER, a business student, not a programmer: you write all the code, I test it. Work fast — the clock is the main constraint.

## First
Clone my GitHub repo arasmi0612/[repo-name] into this folder. Then give me the short plan below and wait for my OK.

## Our challenge: M2 · "The brief nobody understood" (Topic 07 · Entrepreneurial Planning)
Problem: every campaign starts from a brief (a short document saying what the campaign must achieve). Brand managers think their briefs are clear; agencies don't. Work is redone, deadlines slip, money is wasted.
Question: How might we help a team agree, BEFORE work starts, what a campaign must achieve and how its success will be measured?
Evidence: 80% of marketers think they write good briefs; only 10% of agencies agree. Respondents estimate a third of the marketing budget is wasted because of poor briefs (IPA BetterBriefs, 1,700+ marketers and agency staff, 70+ countries, 2021).
Gen Z angle: juniors often write the first draft of a brief, or receive it at the agency.

## Theory that MUST be built into the app (visible, and changing the output)
1. Planning: goals → plan → control. The app's steps follow exactly this order and are labelled that way.
2. SMART goals. Each campaign goal is checked live against Specific, Measurable, Achievable, Relevant, Time-bound. Show a SMART score and specific warnings (e.g. "No number — how will you measure 'awareness'?", "No deadline").
3. Value Proposition Canvas, with the AGENCY as the customer of the brief: what jobs the agency must do with the brief, its pains (missing info, vague goals) and its gains (clear KPI, budget, audience). Missing items become warnings.

The final output depends on the theory: a "Brief Clarity Score" plus a clean one-page agreed brief (goal, KPIs and how they're measured, audience, budget, deadline, check-in dates), and a list of open questions the agency would ask. The brief can only be marked "Ready to send" when the critical checks pass.

## Suggested app (adjust if you see something simpler)
Name idea: "BriefCheck". One main task: turn a vague draft brief into a brief both sides agree on.
- Start screen: the problem + the 80% vs 10% stat, "Start a brief" button, and a "Load example" with a deliberately bad brief (e.g. "Make Gen Z love our brand this year").
- Step 1 GOALS: goal fields with a live SMART meter and warnings.
- Step 2 PLAN: audience, message, channels, budget, deadline, plus an "Agency view" panel (VPC jobs / pains / gains) that lights up what's missing.
- Step 3 CONTROL: KPIs, how/where measured, target number, check-in dates.
- Result: Brief Clarity Score, the one-page brief, the open agency questions, and copy/print.
The example brief should show the score improving as it's fixed.

## Team (for README and build log)
[Name] – product lead, [Name] – researcher, [Name] – tester + video lead, Aras – builder.
Research quote: "[quote]" — [name, job].

## Tech rules
- One single index.html (HTML + CSS + JS) with no build step, no backend and no frameworks. Edit it directly in this folder.
- localStorage + fake example data. NO API keys, no paid services, no real personal data.
- Mobile-first, clean and professional on a phone.
- Simple beats feature-rich.

## How we work
1. Plan in under 10 lines, then wait for my OK, then build v1 (working core) in ~30 min.
2. After every working version: commit with a clear message and push. After the first push, turn on GitHub Pages from main and give me the live link.
3. I'll put the time in my messages. Remind me if 30 min pass without a commit.
4. When something breaks, fix one thing at a time. After two failed fixes, roll back to the last working version.
5. Feature freeze at ~12:00: only bug fixes and polish.

## Keep a running build log (output it at the end, ready to paste)
First prompt · three biggest changes (what + why) · AI errors and fixes · course theory used + where it appears in the app + how it changes the output · AI-use declaration.

## From ~12:15
README.md in the repo (problem, user, theory and where it shows, how to use, live link, AI note) · final build log · pre-submit checklist (link works logged out on phone, repo public, no keys) · at ~12:30 a final commit and push named "Final version" · a 2–3 min video script (problem → stat + quote → demo of fixing the bad example brief → where SMART / VPC / goals→plan→control show → result).
```

## Three biggest changes (what + why)
1. **v1 BriefCheck (08:40–09:15).** Goals → Plan → Control wizard with a live SMART meter, an Agency view (VPC) and a Brief Clarity Score that gates "Ready to send". *Why:* get a working core live fast and put the theory directly into the scoring.
2. **Pivot to BriefMirror (09:20).** Instead of only scoring the brand's own brief, the app now *measures* whether the agency understood it. The brand sends a link, the agency reads the brief and takes a blind quiz (goal, KPI, target, deadline, audience, budget, plus confidence 1–5) and gives VPC feedback. The Mirror then shows brand vs agency side by side with an Alignment Score and "€ at risk". "Agreed" only unlocks at 100%. Demo mode simulates the agency so the demo works on one phone. *Why:* the problem is a gap between two sides (80% vs 10%), so the app should show that gap, not just one side's self-assessment.
3. **Fits into the team's real workflow (09:55).** "Share to Slack / Teams" opens a preview styled like a chat message (#campaign-[brand], Alignment Score, € at risk, ✅/❌ status, link) with a Copy button for chat-formatted text. "Add check-ins to calendar" downloads an .ics file with the check-in dates as events (KPI and target in the description), labelled "Control: scheduled reviews". "Email to agency" opens a prefilled email with the agency link. No API, no webhook. *Why:* brand and agency teams already live in Slack/Teams, email and calendars. Putting the alignment result and the review dates there makes the Control step actually happen after the app is closed.

## Other updates
- **Redesign + dark mode (~10:15).** The team brought in a restyled version (`index3..html`: new cards, step pills, animations, dark-mode toggle; app logic unchanged). The restyle was made by a teammate with **Lovable**. Claude then replaced its Slack-like colours (aubergine/gold/green, Lato font, similar logo mark) with BriefMirror's own navy/blue palette and a system font, so the app doesn't look like another company's product (the font was later switched to Outfit, see design polish).
- **Real user + "why it works" (~10:20).** Added a "Who it's for" card (persona: junior brand manager writing the first brief, the Gen Z angle from the challenge) with a slot for our research quote. Added a one-line "Why it works" under each theory label (SMART, VPC, Control, scheduled reviews, Mirror), so the app explains *why* the theory makes the solution work instead of just naming it.

- **Photo hero start screen (~11:00).** On the team's request (inspired by a landing-page design shot), the start screen became a full-width hero: night-skyline photo ("Illuminated skyscrapers in Chicago at night" by Shur Shu, Unsplash License, compressed to ~220 KB, later embedded inside index.html to keep the single-file rule), big headline "Briefs, understood.", glass cards that show the product itself (Brand meant vs Agency heard, 17% aligned, €11k at risk) and a stats strip (80% / 10% / ⅓). "How it works" shrank to 3 short cards. *Why:* the old start screen was crowded and judges decide in seconds; the hero explains the app at a glance.

- **Design polish (~11:24, design only, no logic changed):** Outfit font (Google Fonts, system-font fallback), every emoji icon replaced with consistent line SVG icons (check, x, alert, send), and a sliding sun/moon switch instead of the "Dark/Light" emoji button. ✅/❌ kept only in the copied Slack/Teams text. Demo, the real agency link flow and dark mode retested.
- **Night-blue background (~11:28, design only):** the white page background became a night blue that continues the skyline photo; cards stay white for readability, and the bottom bar and notes were restyled to match. Dark mode is unchanged.
- **Merged teammate's v3 (~11:40).** v3 added the "sure about, and wrong" Mirror hero, a one-question-per-screen agency check, priority ranking, failure definition, a 1–10 clarity rating gap, an illustrative € range and the Brief X-ray. v3 was built on an older copy, so Claude ported back: the link-cleaning security fix (v3 let crafted links run code in 3 places, confirmed in testing), the date checks, removal of a real company name ("Norstat"), the "Demo shortcut" fix, and the design pass (Outfit, SVG icons, sun/moon switch, night-blue background). Retested demo, the real two-link flow, malicious links, phone size and dark mode.

## AI errors and fixes
- **Phone fix (~11:42):** the merged v3 used a regex lookbehind and `.at()`, which older iPhones (before iOS 16.4) can't run, so the app didn't start on a teammate's phone. Replaced both with compatible code.
- **Facts check (~11:50):** three hero figures from v3 (88% / 65% / "3 → 5 rework rounds") could not be found in the BetterBriefs sources, so we replaced them with verified figures from the same 2021 study: 83% of agency staff call the typical brief "unfocused", 79% "unclear", and 3 in 5 marketers admit using the creative process to clarify strategy.
- **Full audit against the hackathon rules (~11:20).** Claude found and fixed:
  - **Security:** data from share links went into the page unchecked, so a crafted link could run code. All link data is now cleaned and type-checked on arrival (also makes old or partial links safe).
  - **Confusing Mirror row:** when the agency picked exactly the brand's goal but the goal wasn't SMART, it showed identical text as "Mismatch". It now says "Too vague" and explains why (after the v3 merge: "Same goal, but vague", counted as half a match).
  - **Wrong button:** "Demo shortcut" could appear on a real agency result if that phone had run the demo before. Fixed: it now follows the result, not the phone.
  - **Dates:** check-ins and delivery dates in the past, and delivery after the goal deadline, were not flagged. Now warned and scored.
  - **Rules:** example data is now labelled as examples (hero, demo brief, simulated agency answers); a real research company's name was removed from the example; the ⅓ figure is shown as "estimated" (as in the evidence); "€ at risk" is labelled an estimate.
  - **Missing from the brief:** the "Ready to send" status (only green when critical checks pass) was lost in the pivot. Restored; a brief that isn't ready can still be sent as a draft.
  - **Single file:** the hero photo was a separate file; it is now embedded in index.html.
- The redesign hid the score badge's label on phones (it showed only a number) and cut off SMART letter labels ("MEASURABL") → restored "Clarity" and resized the labels and header so nothing wraps or clips.
- Saving crashed the app in the preview window, where browser storage is blocked → saving now fails quietly (this also protects phones in private browsing).
- The first automatic check of the live site never ran (a `?` in the URL broke the shell command) → fixed the command and confirmed the live page by hand.
- On a phone, the SMART meter sat below the form → moved it above the inputs so it's visible while typing.
- The Mirror's fix texts used wording from the demo example (e.g. 'Replace "this year"…'), which was wrong for real briefs → all fix texts are now generic and split into "missing from the brief" vs "agency read it differently".
- When no budget was stated, the unknown € at risk ("?") showed in green → it now shows as an orange warning.
- Labels wrapped on small screens ("Time-bound", "Agency understood · sure 4/5") → shortened them and made the text smaller.

## Course theory used, where it shows, how it changes the output
| Theory | Where the user sees it | How it changes the output |
|---|---|---|
| **Planning: Goals → Plan → Control** | Brand steps are labelled 1 Goals, 2 Plan, 3 Control (theory tag "Planning: goals → plan → control"). The Mirror is labelled "Control: alignment check"; the calendar export is "Control: scheduled reviews". | Each stage feeds the Brief Clarity Score (40 Goals / 30 Plan / 30 Control). Control requires a data source, a failure definition and future check-in dates. The Mirror is the control loop: compare what the agency understood with the plan, fix the flagged field, re-send (round 2, 3…) until every critical answer matches. |
| **SMART goals** | Live S-M-A-R-T meter with specific warnings on the Goals step and in the Brief X-ray. | SMART = 40% of Clarity. In the Mirror, a goal the agency recognised but that scores below SMART 4/5 is shown as "Same goal, but vague" and counts only half, so a vague goal can never be "Agreed". |
| **Value Proposition Canvas (agency = customer of the brief)** | Plan step "Agency view" (jobs / pains / gains turn green or red); the agency taps its pains and gains at the end of the 60-second check. | Missing items become the "questions the agency will ask" and lower the score; the agency's pains appear on the Mirror and link straight to the field that fixes them. |

**Alignment Score** = 6 critical answers (goal, KPI, target, audience, top priority, failure; "vague" = half) plus the priority-ranking agreement.
**Budget exposed to rework (illustrative range)** = budget × (critical answers not aligned ÷ 6) × 10–33%. The 33% upper bound is the IPA BetterBriefs (2021) estimate that about a third of marketing budget is wasted on poor briefs.

## AI-use declaration
- **Tools:** Claude Code (Anthropic) wrote the HTML/CSS/JS from our prompts; a teammate made the restyle and v3 with **Lovable**; Claude merged them in.
- **What for:** writing and fixing the code, a rules audit, checking statistics against sources, testing.
- **What we checked:** every version on phones (demo mode and the real two-phone link flow), every button, dark mode, that no keys or personal data are in the repo, and that every statistic is in the IPA BetterBriefs sources.
- **What we changed:** we chose the problem, the theory and the concept, decided the pivot to BriefMirror, asked for generic fix texts and the orange "?" warning, chose the photo look and night-blue design, and removed figures we could not verify.
- All example data ("Lumo" oat drink, persona "Ieva") is fictional. No personal data, no API keys, no backend.
