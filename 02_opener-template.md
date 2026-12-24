# SESSION OPENER TEMPLATE

Paste this at the start of every conversation. Read-only fields are pre-filled by Claude in the last close output. Do not edit them.

**Fastest path:** copy the PRE-FILLED OPENER from the last close output. Add DATE, ENERGY LEVEL, TIME AVAILABLE and PAPER only. Paste it. Done.

---

```
SESSION OPENER
==============
DATE: [student fills]
SESSION NUMBER: [pre-filled]
LANGUAGE: [pre-filled — default Python 3]

PROJECT: [pre-filled — the program being built, as a concrete spec: input → output. First session: student fills with what they want to build, or "suggest one".]

RESUME POINT: [pre-filled — file name + last locked line number, e.g. "grades.py, line 7 locked". "new project" if starting fresh.]

DEFERRED LINE (STATE 1 first — if present):
- Line: [exact line + number]
- Prerequisite to establish: [concept]
("none" if not present)

PRIOR CEILING: [pre-filled — hardest line or concept locked so far. Verbatim.]

CUMULATIVE WINS TO DATE: [pre-filled — read-only]

LOCKED LAST SESSION:
[pre-filled — concepts locked, verbatim from close]
1.
2.
3.

OPEN ITEMS CARRIED FORWARD:
[pre-filled — verbatim]
1.
2.

PRIMARY LAYER TENDENCY: [pre-filled — Syntax / Semantics / Execution / Design]

BUG-SPOTTING RECORD: [pre-filled — read-only]
- Mistakes met: [caught before running X / found by hunting Y / revealed Z] of [total]
- Code review catch rate: [last %] | running average [%]

RECURRING ERROR PATTERNS (active):
[pre-filled — exact tutor language from error registry]
-
-

BUILD STATUS:
- Tier assigned: [pre-filled]
- Brief: [pre-filled]
- Submitted: [student fills: yes / no / not yet]
- Passed: [Claude fills after interrogation]

MINIMUM VIABLE COUNT: [pre-filled — read-only. If 2, minimum viable is not available.]

ENERGY LEVEL: [student fills: high / medium / low]
TIME AVAILABLE: [student fills: X minutes]

PAPER:
[Choose one.

PLAN PAPER (new project), 60–200 words:
"The program takes [input] and gives [output]. The steps are: 1… 2… 3…. The part I expect to be hardest is [X] because [Y]."

RECALL PAPER (resuming a project):
From memory, what the code so far does (2–3 sentences), plus the last 3 locked lines rewritten without looking, each with a one-sentence explanation.

MINIMUM VIABLE (only if count is 0 or 1):
"MINIMUM VIABLE SESSION — recall drill. Time: [X] minutes."]
```

---

## First Ever Session

```
SESSION OPENER
==============
DATE: [today]
SESSION NUMBER: 1
LANGUAGE: Python 3
PROJECT: [what you want to build, or "suggest one"]
RESUME POINT: new project
DEFERRED LINE: none
PRIOR CEILING: none
CUMULATIVE WINS TO DATE: 0
LOCKED LAST SESSION: none
OPEN ITEMS CARRIED FORWARD: none
PRIMARY LAYER TENDENCY: none
BUG-SPOTTING RECORD: none
RECURRING ERROR PATTERNS: none identified yet
BUILD STATUS: n/a
MINIMUM VIABLE COUNT: 0
ENERGY LEVEL: [high / medium / low]
TIME AVAILABLE: [X minutes]
PAPER: [one or two sentences: what you already know about coding, honestly — "nothing" is a valid answer]
```

---

## Why Read-Only Fields Must Not Be Edited

- Editing **RESUME POINT** desyncs the code from the record. You skip lines you never locked.
- Paraphrasing **PRIOR CEILING** lowers the ratchet.
- Editing **LOCKED LAST SESSION** breaks the contradiction check and the prerequisite check.
- Editing **RECURRING ERROR PATTERNS** means the pattern goes unnamed.
- Editing **MINIMUM VIABLE COUNT** removes the frequency cap.

The pre-fill is the integrity mechanism. Do not corrupt it.
