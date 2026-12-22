# TrueBuild status board

Updated: 2026-12-22, before lunch. Claude rewrites this at every milestone and sends it to Jason.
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
| 05 Gaps, code issues, scope of work | 🔨 Scope of work (preview + PDF) on dev; the AI code check is not built |
| 06 Build reels | ⏭ needs new database tables (E below) |
| 07 Quality check | 🔨 "Check this takeoff" on dev; grading against past projects needs D below |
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
| **Electrical takeoff grid**: Power, Lighting, Feeders, Data, Fire alarm, Wire; EMT / PVC / rigid / IMC / flex / MC / surface raceway; conduit 1/2"–4", wire #14–500 kcmil in 10 colours | ✅ |
| **Devices & boxes** and **Light fixtures** counted by item (boxes with rings and covers, devices with plates, fixtures with whips) | ✅ |
| Scope tab: electrical cards open Takeoff; panel schedules and light fixture schedules read from the drawings' words; "Put fixtures in Takeoff" | ✅ |
| **Drawing check**: sheets referenced but not uploaded, sheets the index lists, revisions | ✅ |
| **Scope of work**: phases, systems, big numbers, notes, open items, blank cost boxes; PDF download | ✅ |
| **Check this takeoff**: missing hangers, fittings, connectors, straps, ground wire, cleanouts, valves; "Add it" fills the count | ✅ |
| **Waste allowance**: company % by kind, per-system override; Takeoff, RFQs, purchase plans, orders and budgets use the order amount | ✅ |
| PEX hung every 32 in, not copper's spacing | ✅ |
| **Panel schedules drawn as lines** read free from the picture (Stonecrest E4.0: all 5 panels, every breaker right); "Put breakers in Takeoff" | ✅ |
| Plumbing fixture schedule read when its words come one per line; two views of the same rooms count once | ✅ |
| Pipe with no size label shown on its card and in "Not added", never dropped; sized from the fixture it feeds; vents measured | ✅ |
| Picture sheets: crossings aren't fittings, sizes make sense, warning when enlarged plans repeat rooms | ✅ |
| Fixes from a full run of the lunch test as a new contractor; electrical sizes smallest first | ✅ |
| Picture sets: sheet number, title and printed scale read free; Measure works without a paid read | ✅ |
| Waste labels like 3"S read; existing pipe marked (E) shown on the card, never counted | ✅ |
| Picture sheets: pipe inside enlarged-plan areas left out of the overall plan; view scales read on small scans | ✅ |
| Count grid checked on phone; "bought" compared with the order amount | ✅ |
| Graded against real estimates (numbers kept privately, not in the repo) | 🔨 water on picture sheets is the biggest gap left |

## What I'm doing now

1. Measuring diagonal and dashed water pipe on picture sheets.

## Needs you

### A. Lunch test (30 minutes)

- **Unlocks:** your go-ahead on electrical takeoff and today's tools, and what to fix next.
- **Link:** https://dev.job-costing-truebuild.pages.dev
1. Sign in. Create a project named "TEST lunch – delete me".
2. Drop a plumbing PDF in **Plumbing**, an electrical PDF in **Electrical**, an architectural or mechanical PDF in **Supporting**. Under the bins, read the drawing check.
3. Tap **Scope**: plumbing systems in install order, electrical cards with "Count … in Takeoff".
4. **Takeoff → Add a system → Electrical**: add Power (EMT), Lighting (MC cable), Wire & conductors, Devices & boxes, Light fixtures. Tap each one's Count button, type a few counts, save.
5. Tap **Check this takeoff** and try "Add it" on one finding.
6. **Settings → Preferences → Takeoff**: set the waste allowance; back in Takeoff each line shows counted vs order.
7. **Scope → Scope of work**: show it, then Download PDF.
8. **Send back:** screenshots of anything wrong, and what an electrician would miss. Then delete the TEST project.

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

### E. Build reels need new database tables (Module 06, when you're ready)

- **Unlocks:** field video reels per install stage (Release 4).
- The reels, shots and media usage need new tables, and database changes need your OK and João's or Gabriel's review before they run on dev.
- **Send back:** "yes, plan the reels tables", and I'll write them up for review first.

