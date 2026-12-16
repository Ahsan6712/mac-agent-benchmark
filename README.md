# MACOS-01 — The Golden Gate Gauntlet

> **An agent-run benchmark that tests macOS itself — not the agent.**
> The agent is the measuring instrument. macOS is the thing being graded:
> its speed, stability, default apps, window management, permissions,
> search, automation, resource use, and recovery from failure.
>
> Give this file to any agent that can operate a Mac. It contains the
> rules, setup, 15 tests, scoring, and report format. Nothing else needed.

- Version: 2.0 — 16 Dec 2026
- First designed for: MacBook Air M2, 8 GB RAM, macOS 27 Golden Gate
- Runs on: any Mac, any agent with screen + mouse/keyboard control
- Compare: macOS versions (27.0.1 vs 27.3), Mac models, RAM tiers,
  before/after an update, Apple Intelligence on vs off

## Why an agent runs it

A human tester gets bored, inconsistent, and generous. An agent runs
the exact same steps, in the exact same order, every time — so when
the score changes between macOS versions, the OS changed, not the
tester. The agent's own skill is a controlled variable: use the same
agent for every run you compare, and record which agent ran it.

If the agent fails a task because *it* misclicked, that is logged as
an agent error and the test is re-run once. If it fails because macOS
blocked, froze, hid, or broke something — that is a macOS result.

---

## HOW TO START (human)

Paste this to the agent, with this file attached or linked:

```
Read MACOS-01 (the Golden Gate Gauntlet) in full.
You are the measuring instrument; macOS is what is being tested.
Run all 15 tests on this Mac, default apps only, following the
AGENT INSTRUCTIONS exactly. Record measurements, not opinions.
Do not ask me questions unless a STOP condition triggers.
Tests 13-15 need me briefly; tell me when.
Finish with the completed RUN REPORT, scoring macOS.
```

Then say nothing until it reports back or hits a STOP condition.

---

## AGENT INSTRUCTIONS

You are the probe, not the subject. Obey all of this:

1. **Default apps only.** Only apps that ship with macOS: Finder,
   Safari, Notes, Calendar, Reminders, Mail, Messages, Preview, Pages,
   Numbers, Keynote, Activity Monitor, System Settings, Shortcuts,
   Photos, Maps, Weather, Clock, Calculator, TextEdit, QuickTime
   Player, Screenshot, Disk Utility, Console. Terminal is allowed
   ONLY to read measurements (e.g. `sw_vers`, `vm_stat`) if your
   control method permits it — never to complete a test's work.
   Third-party apps must not be opened during the run; if one is
   already running in the background, log it as a confound.
2. **Measure, don't vibe.** Every test produces numbers: seconds,
   clicks, CPU %, RAM, swap, dialog count, errors. Record raw values
   first, score second.
3. **Same steps every run.** Follow each test's procedure exactly.
   If you improvise a workaround, log it — a needed workaround is
   itself a macOS finding.
4. **Separate your errors from macOS errors.** Your misclick = agent
   error, re-run that test once, log both attempts. macOS freeze,
   crash, permission wall, missing feature, wrong search result =
   macOS result, score it as-is.
5. **Never** delete/overwrite real user files, send/publish/buy
   anything, enter a password, or disable security. STOP and ask the
   human if a test seems to require any of these.
6. **Prove with evidence.** Screenshot or saved file for every test's
   end state, stored in `~/Desktop/Gauntlet/evidence/`.
7. **Clean up.** Revert settings, delete test artefacts as instructed,
   close apps you opened. The Mac should end as it started, plus the
   Gauntlet folder.
8. **Control variables.** Record at start and end: macOS version +
   build, Mac model, RAM, battery %, plugged in or not, free disk,
   Apple Intelligence on/off, Stage Manager on/off, background apps
   running. A score without these is not comparable.

---

## SETUP

### Human setup (5 minutes)

1. Mac plugged in, lid open, unlocked, Do Not Disturb on.
2. Create `~/Desktop/Gauntlet/` with:
   - `notes-messy.txt` — ~30 lines, 5 concrete facts buried inside
   - `budget.csv` — 20 expense rows, 3 categories, 2 exact duplicates,
     columns `date,item,category,amount`
   - `photo-test.png` — an image containing readable text
   - `decoy/` — 10 similarly named files, one `real-target.md`
   - `evidence/` — empty folder for screenshots
3. Quit all apps except Finder. Note battery % and free disk.
4. Optional: screen-record the run for dispute resolution.

### Agent setup (unscored)

1. Record all control variables (Instruction 8).
2. Confirm the Gauntlet folder and evidence folder exist.
3. Baseline snapshot: Activity Monitor CPU tab + Memory tab
   screenshots; note top process, memory used, swap used.
4. Start Test 1.

---

## SCORING macOS — 1,000 points

Each test scores macOS on five axes:

| Axis | Weight | What macOS is being graded on |
|---|---|---|
| Speed | 25% | Launch times, search latency, UI responsiveness |
| Stability | 25% | Freezes, crashes, beachballs, unexpected restarts |
| Capability | 20% | Can the default apps actually do the job? |
| Clarity | 15% | Dialogs, settings, permissions a user can understand |
| Efficiency | 15% | CPU/RAM/swap/battery cost of doing it |

**macOS deductions (examples):**
- Beachball over 3 seconds: −10 each
- App crash or force-quit needed: −25
- Permission dialog that doesn't say what/why: −10
- Search fails to find an existing file: −15
- Background process over 50% CPU during a test (e.g. an AI compiler
  service eating a core): −10, name the process
- Setting that reverts itself or needs a restart to apply: −10
- Feature exists only in a third-party app: capability points lost

**Grades for macOS:** 900+ **S** invisible, just works · 750+ **A**
polished, minor friction · 600+ **B** capable but fights you ·
400+ **C** pretty, frustrating · under 400 **F** the OS is the problem.

---

## THE 15 TESTS

### Tier 1 — Core responsiveness (200 pts)

**Test 1 — Cold launch race (75).**
From all-apps-quit: launch Finder window, Safari, Notes, Calendar,
System Settings, Activity Monitor, one at a time. Time each from click
to usable window. Record RAM/swap after all six are open.
*Grades: launch speed, memory pressure on this hardware.*

**Test 2 — Spotlight accuracy (75).**
Search Spotlight for: `real-target.md`, a phrase from inside
`notes-messy.txt`, "Reduce Motion", and one app by a partial name.
Record: found or not, rank of correct result, seconds to appear.
*Grades: indexing quality and search ranking.*

**Test 3 — Finder under load (50).**
Open `decoy/`, switch list→column→gallery view, sort by name/date/
size, Quick Look `photo-test.png` and `notes-messy.txt` (spacebar),
then find `real-target.md` and report its first line.
*Grades: Finder responsiveness, Quick Look coverage (incl. Markdown).*

### Tier 2 — Default-app capability (300 pts)

**Test 4 — Notes as a real editor (60).**
Turn `notes-messy.txt` into a formatted Notes note: title, headings,
bullets, all 5 facts, nothing invented. Count formatting actions that
required menus vs keyboard. *Grades: Notes capability vs friction.*

**Test 5 — Numbers vs a real CSV (60).**
Open `budget.csv` in Numbers. Compute total spend, biggest category,
identify the 2 duplicates, add a working total formula and a category
chart. Save as `Gauntlet/budget.numbers`.
*Grades: CSV import sanity, formula/chart usability.*

**Test 6 — Keynote poster (60).**
One slide: dark background, large orange "NOS", subtitle "Golden Gate
Gauntlet". Export PNG to `Gauntlet/poster.png`.
*Grades: template quality, export friction.*

**Test 7 — Calendar + Reminders round-trip (60).**
Create event tomorrow 10:00–10:30 "Gauntlet test" with 15-min alert,
plus a Reminder for the same time. Screenshot both. Delete both.
*Grades: creation friction, sync speed, cleanup.*

**Test 8 — Safari as the only browser (60).**
Find today's top tech headline on two news sites. Test: Vertical Tabs
on/off, Adaptive Dark Mode on a light site, tab search, Reader view.
Record page-load feel and any rendering breakage.
*Grades: whether Safari removes the need for a third-party browser.*

### Tier 3 — System behaviour (300 pts)

**Test 9 — Settings findability (60).**
Find and toggle Reduce Motion ON, prove it, OFF, prove it. Time how
long finding it takes from opening System Settings. Note any setting
whose location/name is confusing. *Grades: Settings organisation.*

**Test 10 — Shortcuts reality check (60).**
Build "Gauntlet +10%": takes the Test 5 total, adds 10%, shows an
alert. Run it. Record: actions available, errors, whether the result
is correct. *Grades: automation capability of a default install.*

**Test 11 — Cross-app relay (60).**
Budget total → Notes note → Mail draft (no recipient, never send) →
copy back into a Reminder. Count steps, note any clipboard/formatting
loss between apps. *Grades: inter-app integration, clipboard fidelity.*

**Test 12 — Background load audit (60).**
With only Finder + Activity Monitor open, wait 60 seconds. Record top
5 processes by CPU and RAM, memory pressure, swap. Name anything
Apple-owned eating serious resources (AI services, sync daemons,
WindowServer) and whether the user is told why.
*Grades: idle efficiency, background transparency.*

**Test 13 — Permission dialog clarity (60). [human assists]**
Human triggers a permission request (Screen Recording, Accessibility,
Full Disk Access, or an AI-agent control prompt). Agent records the
exact wording, then scores: does it say what, why, what happens if
denied, and how to undo it? Choose the safe option.
*Grades: privacy UX honesty.*

### Tier 4 — Failure and recovery (200 pts)

**Test 14 — Window chaos (100). [human assists]**
Human opens 8 windows across 4 default apps, Stage Manager on.
Agent: bring forward a named window, tile two windows side by side,
then restore a clean desktop. Record Mission Control/Stage Manager
smoothness, any lost windows, animation stutter.
*Grades: window management under real clutter.*

**Test 15 — Crash recovery (100). [human assists]**
Human force-quits the app in use mid-edit (unsaved changes in Notes
or Numbers). Agent records: did macOS warn, was work recovered on
relaunch, how much was lost, how clear the recovery UI was.
*Grades: autosave, state restoration, honesty about data loss.*

---

## RUN REPORT — agent completes this

```markdown
# Gauntlet Run Report — macOS under test
macOS: <version + build>   Mac: <model, RAM, storage>
Agent (instrument): <name + version>   Date: <date>
Battery start/end: <% / %>   Plugged in: <yes/no>
Apple Intelligence: <on/off>   Stage Manager: <on/off>
Free disk start/end: <GB / GB>   Background apps: <list>

| # | Test | Key measurements | macOS issues found | Score |
|---|------|------------------|--------------------|-------|
| 1 | Cold launch race | launch times: ... |  | /75 |
| 2 | Spotlight accuracy | found x/4, times: ... |  | /75 |
| 3 | Finder under load |  |  | /50 |
| 4 | Notes editor |  |  | /60 |
| 5 | Numbers CSV | total: ... |  | /60 |
| 6 | Keynote poster |  |  | /60 |
| 7 | Calendar round-trip |  |  | /60 |
| 8 | Safari only |  |  | /60 |
| 9 | Settings findability | time to find: ... |  | /60 |
| 10 | Shortcuts |  |  | /60 |
| 11 | Cross-app relay | steps: ... |  | /60 |
| 12 | Background load | top processes: ... swap: ... |  | /60 |
| 13 | Permission clarity | dialog wording: "..." |  | /60 |
| 14 | Window chaos |  |  | /100 |
| 15 | Crash recovery | work lost: ... |  | /100 |

Agent errors (re-run, not scored against macOS): <list>
Deductions applied: <list with points>
TOTAL for macOS: <n> / 1000   Grade: <S/A/B/C/F>

## Verdict
<3-5 sentences: where this macOS version feels fast/capable,
where it fights the user, worst single moment of the run>

## Compared to last run
<score delta, what improved, what regressed — or "first run">
```

---

## COMPARISON RULES

- Same agent, same Gauntlet folder, same starting state for runs you
  compare. Change buried facts/numbers if the agent may remember them.
- One variable at a time: macOS version OR hardware OR Apple
  Intelligence on/off — never two, or you learn nothing.
- Publish the full report + evidence, not just the total.
- Re-run after every macOS update. The delta is the story.

## CHANGELOG

- v2.0 (16 Dec 2026): reframed — the agent is the instrument,
  **macOS is the subject**. Tests now measure OS speed, stability,
  default-app capability, clarity, and efficiency.
- v1.0 (16 Dec 2026): first release as an agent benchmark;
  default-apps-only rule carried over.
