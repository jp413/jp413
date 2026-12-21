# TrueBuild status board

Updated: 2026-12-21 (pipe measuring and Put in Takeoff on dev). Claude rewrites this at every milestone and sends it to Jason.
Rules for it are in CLAUDE.md ("Status board").

## Where we are

**Module 09 (Blueprint Reading Method) → Release 1: drawings in, sheets indexed, scale checked.**

| Step | State |
|---|---|
| Upload drawings in three bins, each sheet saved as soon as it's read | ✅ on dev |
| Plain reason when a sheet fails, no false "stuck" | ✅ on dev |
| Free sheet names and trades, stray-sheet warning | ✅ on dev |
| Dev server keeps reading with the laptop closed | ✅ done by Jason |
| Reading method (your Claude's Module 09, improved), schedule vs plan tag counts | ✅ on dev |
| Says when a sheet's words are drawn as lines or scanned | ✅ on dev |
| Open-source scorecard (grading ourselves against others) | ✅ done; 5 ideas added to the plan |
| Scale check starts by itself on every plan sheet | replaced by the Scope tab (nothing is read until a system is picked) |
| CFA set: right names, plan sheets checked, page never stalls | ✅ on dev |
| Takeoff requests go to hello@truebuild.tech with the drawings listed | ✅ on dev |
| **Scope tab** (first in Scope · Takeoff · RFQs · Orders · Build): drawings by trade, free summary of systems / schedule / scope notes, "Which system first?", only that system read, "What's next?" | ✅ on dev |
| **Scope, thought through** (Jason, 2026-12-21): systems in install order, each with its main trunk and the openings it serves ("5 water closets, 2 urinals…"); contractor changes counts, takes off, adds (hose bibb); valves kept apart as "on the pipe"; delete a wrong upload | ✅ on dev |
| **Measure each system for free** from the drawing's own lines (two-line pipe, like CFA's DWV plan): feet by size, wyes / tees / elbows with branch sizes, cleanouts, hangers from your specs' support table or the code; under slab gets no hangers | ✅ on dev |
| **"Put in Takeoff"**: fills the system's count grid in the right phase (under slab → Slab, above → Rough-in); drains go in as the code wants (combos and long sweeps, not sanitary tees); only empty cells, your counts stay yours; what doesn't fit is listed | ✅ on dev |
| Measure single-line pipe (Stonecrest, CFA water P103) | 🔨 next |
| Words on scanned sheets (Regal): PaddleOCR vs one cheap Claude look | 🔨 after that |
| Drawing check: missing sheets, "see 3/P5.0" references, revisions | ⏭ after the new flow |

## What I'm doing now

1. **Single-line pipe** next: Stonecrest and the CFA water plan draw pipe as one line
   with a size label ("3/4\" CW"). Those read as "not measured yet" today, never as a guess.
2. **Scanned sheets (Regal):** the free reader (PaddleOCR) against one cheap Claude look.

What the CFA DWV plan (P101) measured, for free in about 2 seconds: 175 ft of 4",
127 ft of 3", 44 ft of 2", 6 ft of 1-1/2"; 16 wyes (8 of them 4"x3"), 7 tees,
11 elbows and 15 45s with their sizes; 7 cleanouts; 2 places where pipe crosses pipe
flagged for you to check. Scale used: 1/4" = 1'-0", and 100% of the pipe drawn lands
on real pipe sizes, which is how we know the ruler is right.

Tested before asking: full test suite 1222 passed; the app run locally in a browser
with a real CFA upload, measure, and Put in Takeoff. No Claude reads were run (no key,
and measuring doesn't need one).

## Needs you

Each item: what it unlocks, the link, the steps, and what to send back.

### E. Measure CFA's sanitary on dev (5 minutes, when you like)

1. Go to https://dev.job-costing-truebuild.pages.dev and sign in.
2. Open the CFA project, open a phase, and tap **Scope**.
3. If the CFA file says "added before this look existed", tap its trash button,
   choose **Delete**, and add the file again.
4. On **Sanitary & vent**, tap **Measure this system**. Wait a few seconds.
5. Check the feet and fittings against what you'd count, then tap **Put in Takeoff**.
6. **Send back:** a screenshot of the card, and any number that looks wrong to you.

### A. Try the Scope tab on dev (5 minutes, when you like)

1. Go to https://dev.job-costing-truebuild.pages.dev and sign in.
2. Open a project and tap **Scope** (first in the row above Takeoff).
3. Drawings added before today say "added before this look existed". Tap the trash
   button on the CFA file, choose **Delete**, then add the file again.
4. **Send back:** a screenshot of the systems list, and anything that reads wrong.

### B. How the CFA read ended on dev (2 minutes)

1. Go to https://dev.job-costing-truebuild.pages.dev and sign in.
2. Open the CFA project and scroll to **Drawings**.
3. **Send back:** a screenshot, even if some sheets still say "Reading…".

### C. A Claude key for this session (skipped for now, your call)

- **Unlocks:** I can run test reads on our sample prints myself, instead of asking
  you to upload them. Spend stays inside the dev workspace's limit.
- Walkthrough: `docs/walkthroughs/claude-key-for-claude-code.md`.
- **Send back:** "key ready". Never paste the key in chat; I'll open a secure form.

### D. One past PipeUP project (when you can)

- **Unlocks:** a worked example the reader is graded against.
- **Send:** the print PDF plus your final scope or takeoff, with prices removed,
  attached here in chat. It stays out of the repo.
