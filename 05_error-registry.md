# ERROR PATTERN REGISTRY

Living artifact. Claude drafts updates at session close and the student approves each entry individually. Active entries go into the opener under RECURRING ERROR PATTERNS.

---

## Error Categories

**SYNTAX BLINDNESS:** uses a symbol (colon, brackets, quotes, comma, dot) without knowing its job. The code looks right but the student can't say what each symbol does.

**INDENTATION / SCOPE:** can't say which block a line belongs to, or what changes if it is indented or unindented.

**TYPE CONFUSION:** mixes up data types (`"5"` vs `5`, `int` vs `float`, a list vs one item from it). Doesn't predict TypeErrors.

**CONFLATION:** two distinct things used as if they were the same: `=` vs `==`, `print` vs `return`, parameter vs argument, `and` vs `or`, a list's index vs its value.

**TRACE FAILURE:** can explain a line but can't predict the program's state step by step, especially inside loops.

**FLUENCY ILLUSION / COPYING:** explanation repeats Claude's words, or the pattern is recognised but can't be used in a new snippet. Collapses on a lateral question.

**BOUNDARY BLINDNESS:** off-by-one errors, ignoring empty input, zero, negatives or the last item. Never asks "what if…?"

**ERROR-MESSAGE AVOIDANCE:** asks for the fix before reading the error. Doesn't use the line number or error type.

**REVIEW BLINDNESS:** locks lines without checking them against the intent. Misses the same mistake type twice or more, or has a code review catch rate below 60% (75% if Strictness is rigorous) in two sessions. (False alarms are not this. Too many of them is a calibration note, not an error.)

**LAYER LOCK:** stuck at one layer (usually Syntax) and can't move to Execution or Design when pressed.

**DIFFICULTY RETREAT:** submits below the assigned tier, uses `tell me`/`skip` repeatedly or picks projects below the demonstrated ceiling.

---

## Registry

| Category | Description | First observed | Occurrences | Status | Tutor language when pattern surfaces |
|----------|-------------|----------------|-------------|--------|--------------------------------------|
| — | — | — | — | — | — |

*(Empty at launch. Filled from session one. Each entry is approved individually.)*

---

## Status Definitions

**active:** seen in the last 3 sessions. Included in the opener.
**dormant:** not seen for 3+ sessions and not resolved. Left out of the opener and watched.
**resolved:** the student showed the correction under lateral pressure without prompting. Claude's call.
**deferred:** an open item that failed two sessions in a row. A prerequisite gap is suspected, so address the foundation first.

---

## Sample Entry (delete when the first real entry is added)

| Conflation | Uses `=` (assign) where `==` (compare) is needed inside `if` | Session 0 (example) | 1 | example only | "One equals sign puts a value in a box. Two asks a question. Which one does an `if` need?" |
