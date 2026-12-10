# Build log: BriefMirror (MNG304 hackathon, M2 "The brief nobody understood")

Live: https://arasmi0612.github.io/test-hackathon/

## First prompt
Build partner brief for Claude: the challenge (M2, Topic 07 Entrepreneurial Planning), the IPA BetterBriefs evidence (80% vs 10%, a third of budget wasted), required theory (Goals → Plan → Control, SMART, Value Proposition Canvas with the agency as customer), output (Brief Clarity Score, one-page brief, open agency questions, "Ready to send" gate), and tech rules (single index.html, no backend, no keys, mobile-first). Suggested app: "BriefCheck".

## Three biggest changes (what + why)
1. **v1 BriefCheck (08:40–09:15).** Goals → Plan → Control wizard with a live SMART meter, an Agency view (VPC) and a Brief Clarity Score that gates "Ready to send". *Why:* get a working core live fast and put the theory directly into the scoring.
2. **Pivot to BriefMirror (09:20).** Instead of only scoring the brand's own brief, the app now *measures* whether the agency understood it. The brand sends a link, the agency reads the brief and takes a blind quiz (goal, KPI, target, deadline, audience, budget, plus confidence 1–5) and gives VPC feedback. The Mirror then shows brand vs agency side by side with an Alignment Score and "€ at risk". "Agreed" only unlocks at 100%. Demo mode simulates the agency so the demo works on one phone. *Why:* the problem is a gap between two sides (80% vs 10%), so the app should show that gap, not just one side's self-assessment.
3. **Fits into the team's real workflow (09:55).** "Share to Slack / Teams" opens a preview styled like a chat message (#campaign-[brand], Alignment Score, € at risk, ✅/❌ status, link) with a Copy button for chat-formatted text. "Add check-ins to calendar" downloads an .ics file with the check-in dates as events (KPI and target in the description), labelled "Control: scheduled reviews". "Email to agency" opens a prefilled email with the agency link. No API, no webhook. *Why:* brand and agency teams already live in Slack/Teams, email and calendars. Putting the alignment result and the review dates there makes the Control step actually happen after the app is closed.

## Other updates
- **Redesign + dark mode (~10:15).** The team brought in a restyled version (`index3..html`: new cards, step pills, animations, dark-mode toggle; app logic unchanged). **[TODO: name the tool/person that made this redesign, e.g. Lovable, for the AI-use declaration.]** Claude then replaced its Slack-like colours (aubergine/gold/green, Lato font, similar logo mark) with BriefMirror's own navy/blue palette and a system font, so the app doesn't look like another company's product and needs no font download.
- **Real user + "why it works" (~10:20).** Added a "Who it's for" card (persona: junior brand manager writing the first brief, the Gen Z angle from the challenge) with a slot for our research quote. Added a one-line "Why it works" under each theory label (SMART, VPC, Control, scheduled reviews, Mirror), so the app explains *why* the theory makes the solution work instead of just naming it.

- **Photo hero start screen (~11:00).** On the team's request (inspired by a landing-page design shot), the start screen became a full-width hero: night-skyline photo ("Illuminated skyscrapers in Chicago at night" by Shur Shu, Unsplash License, compressed to ~220 KB and stored in the repo), big headline "Briefs, understood.", glass cards that show the product itself (Brand meant vs Agency heard, 17% aligned, €11k at risk) and a stats strip (80% / 10% / ⅓). "How it works" shrank to 3 short cards. *Why:* the old start screen was crowded and judges decide in seconds; the hero explains the app at a glance.

## AI errors and fixes
- **Merged teammate's v3 (~11:55).** v3 added the "sure about, and wrong" Mirror hero, a one-question-per-screen agency check, priority ranking, failure definition, a 1–10 clarity rating gap, an illustrative € range and the Brief X-ray. v3 was built on an older copy, so Claude ported back: the link-cleaning security fix (v3 let crafted links run code in 3 places, confirmed in testing), the date checks, removal of a real company name ("Norstat"), the "Demo shortcut" fix, and the design pass (Outfit, SVG icons, sun/moon switch, night-blue background). Retested demo, the real two-link flow, malicious links, phone size and dark mode.
- **Phone fix (~11:42):** the merged v3 used a regex lookbehind and `.at()`, which older iPhones (before iOS 16.4) can't run, so the app didn't start on a teammate's phone. Replaced both with compatible code.
- **Facts check (~11:50):** three hero figures from v3 (88% / 65% / "3 → 5 rework rounds") could not be found in the BetterBriefs sources, so we replaced them with verified figures from the same 2021 study: 83% of agency staff call the typical brief "unfocused", 79% "unclear", and 3 in 5 marketers admit using the creative process to clarify strategy.
- **Night-blue background (~11:45, design only):** the white page background became a night blue that continues the skyline photo; cards stay white for readability, and the bottom bar and notes were restyled to match. Dark mode is unchanged.
- **Design polish (~11:35, design only, no logic changed):** Outfit font (Google Fonts, system-font fallback), every emoji icon replaced with consistent line SVG icons (check, x, alert, send), and a sliding sun/moon switch instead of the "Dark/Light" emoji button. ✅/❌ kept only in the copied Slack/Teams text. Demo, the real agency link flow and dark mode retested.
- **Full audit against the hackathon rules (~11:20).** Claude found and fixed:
  - **Security:** data from share links went into the page unchecked, so a crafted link could run code. All link data is now cleaned and type-checked on arrival (also makes old or partial links safe).
  - **Confusing Mirror row:** when the agency picked exactly the brand's goal but the goal wasn't SMART, it showed identical text as "Mismatch". It now says "Too vague" and explains why.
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
| Theory | Where in the app | How it changes the output |
|---|---|---|
| **Planning: Goals → Plan → Control** | Brand steps are labelled 1 Goals, 2 Plan, 3 Control; the Mirror is labelled "Control: alignment check" | Each stage feeds the Brief Clarity Score (40 Goals / 30 Plan / 30 Control). The Mirror is the control loop: compare, fix, re-send (round 2, 3…) until 100%. "Control: scheduled reviews" exports the check-in dates to the calendar |
| **SMART goals** | Live S/M/A/R/T meter and specific warnings on the Goals step | SMART score = 40% of Clarity. In the Mirror, the goal only counts as a match if it scores SMART 4/5 or more, so a vague goal can never be "Agreed" |
| **Value Proposition Canvas (agency = customer)** | Plan step "Agency view preview" (jobs / pains / gains light up); agency side panel "Value Proposition Canvas — agency as customer" (job, pains, gains) | Missing items become red warnings and generate the "questions the agency will ask". The agency's pains and gains appear on the Mirror for the brand to fix |

**€ at risk** = budget × (mismatches ÷ 6 checks) × 0.33, based on the IPA BetterBriefs estimate that about a third of marketing budget is wasted on poor briefs.

## AI-use declaration
The code (HTML/CSS/JS) was written by Claude (Anthropic, Claude Code) from our prompts. The team chose the problem, the theory and the app concept, decided on the pivot, and tested every version on phones. All example data ("Lumo" oat drink) is fictional. No personal data, no API keys, no backend.
