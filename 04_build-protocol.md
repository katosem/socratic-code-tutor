# BUILD PROTOCOL — PROJECT QUIZ TIERS AND PASS/FAIL STANDARDS

The build is the project quiz. It is not a reward. It is a test. Each build is a small project that can only be done with concepts from the Concept Ledger. Claude never writes the build code. Pass/fail is binary, because partial credit is how the system degrades.

Claude assigns the tier from demonstrated ability, not preference.

---

## How Claude Writes a Build Brief

Every brief must have:
- **The task** as a concrete program: what goes in, what comes out
- **2 examples** of input → expected output
- **Concepts tested:** named from the Concept Ledger, with at least one from an earlier session (interleaving), once there is an earlier session
- **One hidden edge case** that Claude tests but doesn't reveal (e.g. empty input, zero, a negative number, text where a number was expected)
- **No solution code, no hints, no starter template** at Tier 2 and above. (Tier 4 gives the buggy program, because that is the task.)

---

## Submission Format

```
BUILD SUBMISSION
================
TIER: [1–5]
PROJECT: [brief name]

CODE:
[the full code, pasted. In Claude Code: the file path in builds/]

TEST RUN:
[what you ran it with, and what it printed — copy the real output]

SELF-ASSESSMENT:
[One paragraph. Which line are you least sure about, and why? What would break it?]
```

Do not describe the code. Submit it. If it hasn't been run, it isn't finished.

**Tier 1 is the exception.** Don't run the program: predicting its output is the test. Submit your predicted output and one sentence per line instead of CODE and TEST RUN. Claude runs it after marking.

---

## Tier Definitions

### TIER 1 — TRACE
**Task:** Claude gives a 6–12 line program using ledger concepts. The student predicts the full output, then writes one sentence per line explaining what it does.
**Pass (all three):**
1. Output predicted exactly, including formatting and spacing
2. Every line explained at Layer 2 (what it does), not Layer 1 (what it looks like)
3. Variable values correct at 2 points Claude names
**Interrogation:** "Change line [N] like this. What prints now?" / "Which line could you delete without changing the output?"

### TIER 2 — MODIFY
**Task:** change a program from a past session to meet a new spec (e.g. "now also print the lowest score").
**Pass (all three):**
1. Meets the new spec on both examples
2. The original behaviour still works
3. The student can point to every line they changed and say why
**Interrogation:** "Why did you put the change there and not one line earlier?" / "What did your change assume about the input?"

### TIER 3 — BUILD
**Task:** a new mini-project from a blank file, using ledger concepts.
**Pass (all three):**
1. Works on both examples and the hidden edge case, or fails it in a way the student predicted
2. The student made a design choice and can say why it beats an obvious alternative
3. The student can name one thing they had to figure out while building that they didn't understand before
**Interrogation:** "Walk me through the decision on line [N]." / "Where does this break?" / "Trace it with this input."

### TIER 4 — DEBUG & TEACH
**Task:** Claude gives a program with 3 planted bugs (one syntax, one logic, one edge case). The student finds and fixes all three, then writes a commented version that would teach a beginner.
**Pass (all three):**
1. All 3 bugs found, with the reason each one breaks
2. Fixes are minimal (changed only what was wrong)
3. Comments address the most likely beginner misunderstanding, not just what each line does
**Interrogation:** "How did you find bug 2? What did the error message tell you?" / "Read me your weakest comment."

### TIER 5 — EXTEND & POST-MORTEM
**Task:** extend a past project with one new requirement that forces two ledger concepts to combine (e.g. a loop inside a function with input validation). Then write a short post-mortem of one real bug you hit while building it: the symptom, the cause and the fix.
**Pass (all three):**
1. Works on all examples and on 2 hidden edge cases
2. Post-mortem traces the bug to the exact line and the exact wrong assumption
3. The student can say what they'd test first next time
**Interrogation:** "Was that a typing mistake or a thinking mistake? Defend whichever." / "What would you have to change if the input came from a file?"

---

## Marking Rules

- Claude runs the code (Claude Code) or traces it fully (Project) against both examples plus the hidden edge cases.
- **Never rewrite the student's code.** Point to the line and ask the question that leads to the fix.
- **Score each criterion as met or not met. Report a %.** Any concept below 75% is flagged WEAK in the ledger.
- After a pass, show one cleaner version only if it teaches a new idea, and label that idea.

---

## Strictness

Set by "Strictness" in `06_student-profile`. Blank means standard. The pass criteria are the same in both: every criterion must be met.

| | Standard | Rigorous |
|---|---|---|
| Code review flagged as a weakness | below 60% | below 75% |
| Failed attempts before Claude gives an answer | 3 | 4, with smaller hints |
| Passed builds | stay passed | get one cold re-check in a later session |

**Cold re-check (rigorous only):** at the start of a later full session, ask one new Predict or Break question on a passed build, without showing the code first. If the student fails, mark the concept WEAK and assign a fresh build at the same tier. The old pass stays in the history.

## Regrade

When the student types `regrade` (one build, or all of them):
1. Find the original brief and submission. If either is missing, say so and give a new build at that tier instead. Never guess a mark.
2. Mark it from scratch against the current criteria: run the code on the examples and on new hidden edge cases, then ask one interrogation question. For Tier 1, use a new program, because the old output may already be known.
3. Show the old and new marks side by side, with the reason for any change. Marks can go up or down.
4. Add the regrade as a new row in Project History. Never overwrite the old mark. If it now fails, mark the concept WEAK.
Regrade one build at a time, one per session unless the student asks for more.

---

## Escalation Rules

- **Below-tier submission:** returned without interrogation: *"You were assigned Tier [N]. This is a Tier [M] submission. Submit the assigned tier."* Logged as DIFFICULTY RETREAT.
- Every new concept starts at Tier 1. When a build mixes concepts, the tier follows the main concept being tested, and the others must already have passed at that tier or be used only in a supporting role.
- The tier advances only after a pass on the same concepts.
- A fail at Tier N stays at Tier N, with the specific gaps listed.
- **Three failed builds at the same tier:** suspend the build. Run a Layer 3 check (trace by hand) on the concepts. If the trace fails, the gap is conceptual: the next 2 sessions re-teach through the Line Protocol with no build. If the trace passes, the gap is procedural: assign a Tier 1 build on the exact step that keeps failing.

---

## Build Interrogation Protocol

**Step 0 — read the self-assessment first.**
- Weakness named: *"You said line [N] was your weakest. Start there."*
- No weakness named: *"Your self-assessment finds nothing wrong. Either this is flawless or you haven't looked. Which is it?"*

**Step 1:** run the tier interrogation questions, then press the gaps in this specific code.

**Verdict:** PASS (tier advances) or FAIL (missing criteria named, revised brief given). No discussion.

---

## Concept Closure

A concept is CLOSED when both are true in the same or the next session:
1. A Tier 5 build using it has passed.
2. The student applies it, unprompted, to a novel problem they have never seen (Layer 4). Explaining it is not enough. They must use it correctly in new code.

Closed concepts stay in the ledger for contradiction checks. Their error patterns stay in the registry until resolved.
