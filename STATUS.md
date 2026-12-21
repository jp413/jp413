# TrueBuild status board

Updated: 2026-12-21 (Scope tab on dev). Claude rewrites this at every milestone and sends it to Jason.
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
| Measure each system from the PDF's own lines (free on vector sets like CFA): feet by size, elbows, tees + branch sizes, hangers by code | 🔨 next |
| Words on scanned sheets (Regal): PaddleOCR vs one cheap Claude look | 🔨 after that |
| Takeoff fills from each system read: pipe size, fittings, supports, by phase (Slab / Rough-in / Trim-out) | 🔨 after that |
| Drawing check: missing sheets, "see 3/P5.0" references, revisions | ⏭ after the new flow |

## What I'm doing now

1. **Measuring each system from the drawing's own lines**, starting with sanitary &
   vent on the CFA set: one main trunk, a branch to each opening, feet of each size,
   elbows, tees and their branch sizes, cleanouts, and hangers by code (above slab
   only). I'll show you the counts before anything goes into Takeoff.
2. **Scanned sheets (Regal):** the free reader (PaddleOCR) against one cheap Claude look.
3. **Takeoff fills as each system is measured**, split into Slab / Rough-in / Trim-out.
   Every line is a suggestion you confirm or change.

Tested before dev: CFA, Stonecrest (plumbing + electrical), Regal scans and the Murphy
file, on a phone-size screen, with a real upload. Full test suite: 1209 passed.

## Needs you

Each item: what it unlocks, the link, the steps, and what to send back.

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
