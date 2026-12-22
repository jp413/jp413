# TrueBuild status board

Updated: 2026-12-22, morning. Claude rewrites this at every milestone and sends it to Jason.
Rules for it are in CLAUDE.md ("Status board").

## Where we are

**Your 9 modules** are all in the project (rules, plan, data rules, skills, AI
instructions). Releases are how they reach the app:

| Module | State |
|---|---|
| 01 Core rules | ✅ in use (CLAUDE.md) |
| 02 Implementation plan | ✅ the working plan (docs/IMPLEMENTATION-PLAN.md) |
| 03 Data contracts | ✅ every AI answer is checked against them |
| 04 Takeoff skills + 09 Reading method | 🔨 Release 1 and most of Release 2's measuring on dev (below) |
| 05 Gaps, code issues, scope of work | ⏭ Release 3 |
| 06 Build reels | ⏭ Release 4 |
| 07 Quality check | ⏭ needs 3 past PipeUP projects (D below) |
| 08 Runtime AI prompts | ✅ in place, tested against their skills |

**On dev now** (https://dev.job-costing-truebuild.pages.dev):

| Step | State |
|---|---|
| Drawings in three bins (Plumbing, Electrical, Supporting), sheet names and trades read free | ✅ |
| Scope tab: systems in install order, "Which system first?" | ✅ |
| Measure pipe free: two-line drains, single-line water and gas, labels drawn as lines | ✅ |
| Measure colour picture sheets (Regal), marked "check against the sheet" | ✅ |
| Put in Takeoff: fills the count grid, rounded up to what each material is bought in (cast iron 10 ft, steel 21 ft, copper/PVC 20 ft, PEX 100 ft coils), gas drops added | ✅ |
| Darker text, full project names, react-router security update | ✅ |
| **Electrical takeoff grid**: add Power, Lighting, Feeders, Wire; pick EMT / PVC / rigid / MC; count conduit, fittings, cable and wire by size | 🔨 building now, for your lunch test |
| Drawing check: missing sheets, "see 3/P5.0" references, revisions | ⏭ next |
| Test run on real prints (CFA, Stonecrest, Regal, half-size Stonecrest) | ⏭ next |

## What I'm doing now

1. Electrical takeoff grid on dev before lunch, then the test steps for you (A).
2. Checking the three-bin upload end to end with electrical, plumbing and supporting files.
3. Then the drawing check.

## Needs you

### A. Lunch test: electrical grid and multi-trade drawings (20 minutes)

- **Unlocks:** your go-ahead on electrical takeoff, and what to fix next.
- **Link:** https://dev.job-costing-truebuild.pages.dev
- Steps come with the "it's on dev" message, before lunch.
- **Send back:** screenshots of anything that reads wrong, and what an electrician would miss.

### B. A Claude key for this session (optional, your call)

- **Unlocks:** I can run paid sheet reads on our sample prints myself.
- Walkthrough: `docs/walkthroughs/claude-key-for-claude-code.md`.
- **Send back:** "key ready". Never paste a key in chat; I'll open a secure form.

### C. Accounts and security, Phase 0 (no code, when you can)

- **Unlocks:** a test copy without real customer data, so fake contractors can test on dev.
- First step: be Owner on Supabase, Cloudflare, Google Cloud, Stripe, GitHub and the
  domain, with two-step sign-in on each. Full list: docs/IMPLEMENTATION-PLAN.md, Phase 0.
- **Send back:** which ones you're already Owner on.

### D. Past PipeUP projects (1 now, 3 for the quality check)

- **Unlocks:** the reader is graded against real work (Module 07).
- **Send:** the print PDF plus your final takeoff or order, prices removed, attached
  here in chat. They stay out of the repo.
