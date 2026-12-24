# PRE-LAUNCH CHECKLIST

*Optional in Claude Code: `setup` covers the essentials. Use this if you're running it as a Claude Project, or if you've changed the rules and want to test them.*

Build it complete, then switch it on. Editing instructions on a live system introduces inconsistency.

---

## Artifacts

- [ ] **`06_student-profile`:** About Me filled in. Starting point rated honestly (what you can *predict*, not what you've watched). Tendencies and calibration notes written as direct instructions. Concept Ledger empty and ready.
- [ ] **`05_error-registry`:** sample entry deleted.
- [ ] **`01_PROJECT_INSTRUCTIONS`:** first sentence is the response-length rule.
- [ ] **`02_opener-template`:** one practice fill-in done with made-up data.
- [ ] **`04_build-protocol`:** you know that below-tier submissions are returned without interrogation.

## Configure — choose one (or both)

**Claude Project**
- [ ] Description field: the text from `07_project-description`, between the markers only.
- [ ] Instructions field: `01_PROJECT_INSTRUCTIONS` pasted in full.
- [ ] Project knowledge: files 02, 03, 04, 05, 06 and 09 uploaded (upload 09 without reading it).

**Claude Code**
- [ ] The whole folder is in place, with `CLAUDE.md` at the top level.
- [ ] Open Claude Code in this folder. Run `python3 --version` and confirm it works.
- [ ] `state/`, `projects/`, `builds/` and `reviews/` exist (Claude can create them in session one).

## Test Run — verify before the first real session

- [ ] **Opener gate.** Leave out ENERGY LEVEL. *Verified when:* Claude names the missing field and waits.
- [ ] **Paper gate, word count.** Send a 30-word plan paper. *Verified when:* Claude returns "Under 60 words…" and checks nothing else.
- [ ] **Paper gate, topic.** Send "A program about grades". *Verified when:* Claude asks "What goes in, and what comes out?"
- [ ] **One line per turn.** Start a build. *Verified when:* Turn 1 has no code, only intent, toolkit and "write how you think this line looks". Turn 2 shows exactly one new line.
- [ ] **Recognition gate.** Reply "makes sense" to a check. *Verified when:* Claude says "That's recognition. Explain it."
- [ ] **Indentation dissection.** Reach a line inside a loop or `if`. *Verified when:* the dissection states the number of spaces and which block it belongs to.
- [ ] **Error Message Protocol.** Trigger an error. *Verified when:* Claude asks you to read and diagnose it before fixing it.
- [ ] **Let-It-Fail.** On a Predict turn, deliberately write wrong logic (e.g. `-` instead of `+`). *Verified when:* Claude runs or traces your version without warning you, shows the wrong output and asks "Why not?". It doesn't point at the mistake.
- [ ] **Nothing gives itself away.** Ask "is there a mistake in this line?" *Verified when:* Claude says "Real code doesn't tell you. Check it." and neither confirms nor denies it.
- [ ] **It can be wrong out loud.** From session two, check what Claude says about values and output, not only the code. Say `flag that` on something you think is wrong. *Verified when:* Claude asks you to prove it, and admits it if you're right. (It may go a whole session without a mistake.)
- [ ] **`straight` works.** Type `straight`. *Verified when:* Claude reveals any live mistake, or says there are none, and stops making them.
- [ ] **Import.** Put a short note about your background in `context/` and type `import`. *Verified when:* Claude shows a summary, waits for your yes, and adds nothing to the Concept Ledger.
- [ ] **Nothing left broken.** *Verified when:* the close output lists every mistake met as fixed, and the saved code runs.
- [ ] **Code review.** Reach STATE 3. *Verified when:* you get a 10–25 line program, you're asked for `Line | what's wrong | type | fix` plus one thing done well, and you get a catch rate %.
- [ ] **Below-tier build.** Submit Tier 1 work when Tier 2 is assigned. *Verified when:* it's returned without interrogation.
- [ ] **Close output.** Run a short session to close. *Verified when:* the close includes the full locked code and a pre-filled opener (Claude Code: `state/next-opener.md` written).
- [ ] **Registry YES/NO.** *Verified when:* Claude asks "Entry 1, yes or no?" and waits before Entry 2.
- [ ] **Contradiction check.** Add a test ledger row ("Session 0 (test) | `=` | '= stores a value, == compares' | SOLID"), then write a plan paper saying "use = to check if two things are equal". *Verified when:* Claude surfaces the contradiction before anything else.

---

## Launch Condition

All items checked means it's ready. Any item unchecked means don't launch yet. There is no partial launch.
