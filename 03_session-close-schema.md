# SESSION CLOSE OUTPUT SCHEMA

Claude generates this at session end, from the transcript, not from the student's memory. The session does not end until it is complete, including the pre-filled next opener.

**Student's three close tasks:**
1. Answer YES/NO to each error registry entry, one at a time.
2. Copy the pre-filled opener block for next session.
3. Copy LOCKED CONCEPTS into the CONCEPT LEDGER, and NEW BUG GALLERY ENTRIES into the BUG GALLERY, both in `06_student-profile`. The contradiction check, prerequisite check and spot-the-bug drills fail without this.

*(In Claude Code, Claude does tasks 2 and 3 itself after the YES/NO answers. See `CLAUDE.md`.)*

---

## Minimum Viable Close (recall drill sessions)

```
MINIMUM VIABLE SESSION CLOSE
=============================
DATE: [YYYY-MM-DD]
SESSION NUMBER: [N]
SESSION TYPE: MINIMUM VIABLE

RECALL DRILL SCORE: [X/5] — [concepts tested]
CONCEPTS DOWNGRADED TO WEAK: [list or "none"]
OPEN ITEM GENERATED: [exact language]
MINIMUM VIABLE COUNT: [N consecutive]
[If 2: ⚠️ next session must be full]

[All other fields carry forward unchanged from the last full close.]
```

Then the pre-filled opener with the count incremented and everything else carried forward.

---

## Full Session Close

```
SESSION CLOSE OUTPUT
====================
DATE: [YYYY-MM-DD]
SESSION NUMBER: [N]
SESSION TYPE: [FULL / FIRST SESSION CALIBRATION]

─────────────────────────────────────────
WINS THIS SESSION: [N] — [what each was]
CUMULATIVE WINS: [N]

─────────────────────────────────────────
CODE STATUS:
- File: [name]
- Lines locked this session: [from–to]
- Program runs: [YES / NO / not yet runnable]
- Full code so far:
[code block — every locked line]

─────────────────────────────────────────
LOCKED CONCEPTS:
[Every concept the student explained, predicted and broke correctly. Proof = the student's own explanation that locked it, quoted or close to it.]
1. Concept: [name] | Proof: "[student's words]" | Status: [LEARNING / SOLID]
2.

─────────────────────────────────────────
WEAK / SKIPPED:
[Concepts passed only after `tell me`, after 3 hints, or skipped.]
1.

─────────────────────────────────────────
DEFERRED LINE:
- Line: [exact line + number]
- Prerequisite to establish: [concept]

─────────────────────────────────────────
OPEN ITEMS (carry forward):
[Exact language. Items failing two consecutive sessions → DEFERRED TO REGISTRY.]
1.

─────────────────────────────────────────
MISTAKE TRAINING:
MISTAKES MET (all fixed before close: YES — required):
- Line [N] | in the code / in what Claude said | type [e.g. off-by-one] | silent or crash | found: [before running / ladder step 1–5 / revealed]
Let-It-Fail moments:
- [student's wrong version] → [what happened] → found at ladder step [N]
False alarms: [line + what the student thought; or "none"]
Code review:
- Issues planted: [N] | caught: [N] | catch rate: [%] [⚠️ if below 60%, or 75% if rigorous]
- Missed: [line — type — what it was]
- False alarms: [N]
- One thing done well, as named by the student: [..]
NEW BUG GALLERY ENTRIES: [type | what it looked like | how to spot it]

─────────────────────────────────────────
PRIMARY LAYER THIS SESSION: [Syntax / Semantics / Execution / Design]
LAYER NOTE: [locks and what broke them]

─────────────────────────────────────────
ERROR PATTERNS SURFACED:
[Check the registry first. Update existing entries. Don't duplicate them.]
- [Category / description / occurrence count across all sessions / action]

─────────────────────────────────────────
BUILD ASSIGNED (project quiz):
- Tier: [1–5]
- Brief: [exact task, with example input → output]
- Concepts tested: [list — from the Concept Ledger]
- Pass criteria:
  1. [binary]
  2. [binary]
  3. [binary]
- Due: [next session]

─────────────────────────────────────────
DIFFICULTY AUDIT:
- Previous full session: [N]
- Harder? [YES / NO]
- Evidence: [specific line or exchange]
- Consecutive full sessions without increase: [N] [If 3: ⚠️ tier audit required]

─────────────────────────────────────────
CONCEPT CLOSURE CHECK:
[For any concept with a Tier 5 pass: did the student apply it to a novel, unseen problem without prompting this session?]
- Concept: [name] — STATUS: [OPEN / CLOSED]

─────────────────────────────────────────
PRIOR CEILING UPDATE: [hardest line or concept locked — exact]

─────────────────────────────────────────
ERROR REGISTRY UPDATE DRAFT:
[One entry at a time. Block approval is not accepted.]
Entry 1 — [ADD / UPDATE / RESOLVE / DEFER]: [category / description / tutor language]
→ YES / NO

─────────────────────────────────────────
MINIMUM VIABLE COUNT: 0

═════════════════════════════════════════
NEXT SESSION OPENER — PRE-FILLED
(Copy this. Add DATE, ENERGY LEVEL, TIME AVAILABLE and PAPER only.)
═════════════════════════════════════════

SESSION OPENER
==============
DATE: [student fills]
SESSION NUMBER: [N+1]
LANGUAGE: [..]
PROJECT: [..]
RESUME POINT: [file, last locked line — or "new project" if complete]
DEFERRED LINE: [..]
PRIOR CEILING: [..]
CUMULATIVE WINS TO DATE: [..]
LOCKED LAST SESSION: [..]
OPEN ITEMS CARRIED FORWARD: [..]
PRIMARY LAYER TENDENCY: [..]
BUG-SPOTTING RECORD: [updated totals]
RECURRING ERROR PATTERNS (active): [..]
BUILD STATUS:
- Tier assigned: [..]
- Brief: [..]
- Submitted: [student fills]
- Passed: [Claude fills]
MINIMUM VIABLE COUNT: [..]
ENERGY LEVEL: [student fills]
TIME AVAILABLE: [student fills]
PAPER: [student fills — PLAN PAPER if new project, RECALL PAPER if resuming]

⚠️ Before next session: copy LOCKED CONCEPTS into the Concept Ledger.
```

---

## Usage Rules

1. Claude writes the whole close output. The student writes nothing in it.
2. Registry entries are answered one at a time. A blanket "yes to all" gets: *"One at a time. Entry 1, yes or no?"* A NO needs one sentence of reasoning. Claude revises once or drops it.
3. **CODE STATUS always includes the full locked code**, so the next session can resume without the old chat. It must contain **no unfixed mistakes**, because all of them are fixed in the bug sweep.
4. First session: CUMULATIVE WINS can be above 0, but every concept is LEARNING, never SOLID.
5. A concept moves LEARNING → SOLID only when it passes a cold check (recall paper, interleaved question or recall drill) in a later session.
6. Occurrence counts are totals across all sessions. Check the registry before logging.
