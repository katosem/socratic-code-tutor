<p align="center"><img src="assets/banner.png" alt="Socratic Code Tutor. Claude writes the code. You earn every line. A loop meant to add up 1 to 5 has range(1, 5) circled in red, with the question: which number never gets added?"></p>

# Socratic Code Tutor

**Claude writes the code. You earn every line.**

<p>
  <a href="#quick-start">Quick start</a> ·
  <a href="#it-learns-who-you-are">It learns who you are</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#its-wrong-on-purpose">Wrong on purpose</a> ·
  <a href="#commands">Commands</a> ·
  <a href="#make-it-yours">Make it yours</a>
</p>

Learn to code by building something you actually care about, one line at a time. This turns [Claude Code](https://code.claude.com/docs/en/quickstart) into a tutor that won't let you move on until you can explain the line, predict what it does and say what would break it.

- **It's built around you.** Bring your coding journey, and it teaches from there.
- **You guess first.** Then you see the real line.
- **Wrong guess? It runs it.** You work out why it failed.
- **"Makes sense" doesn't count.** Explain it.
- **It makes mistakes on purpose.** Catching them is part of the training.

```text
Tutor   Write how you think this line looks.

You     score = input("Score: ")

Tutor   Let's run yours, then score + 1.
        TypeError: can only concatenate str (not "int") to str
        That didn't do what you wanted. Why not?
```

## Why I made this

I was sick of free courses. I learn best by doing, but the ones I found didn't have me building anything useful, and they didn't help much with how I was thinking.

My foundation was really shaky. I wanted a way to start building anyway, and still understand what every line does. So I made this. It adds as much friction as possible, on purpose, while I build things I actually care about.

I've been using an earlier version for a while. With it I built a Python project I actually use: a calculator that works out the Mr (relative formula mass) of a compound. I understand every line of it and what happens on each pass of the loop. That means I can shape it myself, and I've started to see what's possible with code.

## Quick start

You need [Claude Code](https://code.claude.com/docs/en/quickstart) (with a paid Claude plan or API access) and [Python 3](https://www.python.org/downloads/).

1. **Download it.** Click **Code → Download ZIP** and unzip it, or run:

   ```bash
   git clone https://github.com/katosem/socratic-code-tutor.git
   ```

2. **Open a terminal in the folder that has `CLAUDE.md` in it**, and start Claude Code:

   ```bash
   claude
   ```

3. **Type `setup`** and answer eight short questions. This is where you add your own level, goals and interests.

4. **Start building:**

   ```text
   start. Energy: medium. Time: 45 minutes.
   I want to build a program that takes my 5 test scores and prints the average.
   I know what a variable is and not much else.
   ```

5. **Type `close` when you finish.** It saves your progress for next time.

> [!NOTE]
> It's meant to feel slow. One line can take several messages, so it uses more of your Claude allowance than asking for code would. If you need working code quickly, this isn't the tool for it.

## It learns who you are

Most courses give everyone the same lessons. Here, everyone starts with the same tutor, but **yours becomes different from everyone else's**, because it teaches from your context.

The more it knows about you, the better it can teach you. Tell it how you started, what you've built, what finally clicked and what keeps tripping you up. It uses that to choose where to start, which examples to use and which weak spots to come back to.

**Bring in what you already have:**

1. Put files in the `context` folder: notes, old code, a CV, a course list. PDF or plain text works best. Or just paste your story into the chat.
2. Type `import`.
3. Check the summary it shows you. Nothing is saved to your profile until you say yes.

**Already use another AI?** Ask it this, then import the answer:

```text
Summarise my coding journey for a new tutor, using only what you know about me.
Include how I started, what I've built or tried, which explanations worked for me,
the mistakes I keep making and what I want to build next. Be specific and honest.
Say where you're unsure. Leave out private details. Keep it under 400 words.
```

It keeps learning too. Every session adds what you've proved you understand and the mistakes you've met. Saying you know something isn't enough, though: it will still check.

> [!TIP]
> Useful beats long. "I understand loops but get lost when they're nested" helps more than ten pages of notes. Claude reads whatever you import, so take out anything private first.

## How it works

1. **Plan** what goes in, what comes out and the steps.
2. **Guess** the next line.
3. **See** the real line, with every symbol explained.
4. **Answer** a question about it. If you can't, you stay on that line.
5. **Repeat** until the program works.

At the end you review a "colleague's" code, then get a project quiz to build on your own. It remembers what you know, what's weak and which mistakes you repeat, and brings them back in later sessions.

You choose how strict it is. Rigorous mode even re-checks quizzes you've already passed.

## It's wrong on purpose

From your second session, it sometimes slips a mistake into the code, or into what it tells you about the code. It won't say when. AI gets things wrong in real life too, so you need to be able to catch it.

| If you... | Type |
|---|---|
| think a line is wrong | `flag 4`, then prove it |
| think something it said is wrong | `flag that`, then prove it |
| need a straight answer | `straight`. It owns up and stops for the session |

It's told never to fake how the language works or what you scored, and to correct every deliberate mistake before the session closes. It's still an AI, so it can also be wrong by accident. If you're unsure, run the code.

> [!IMPORTANT]
> Always finish with `close`. If you just shut the window, a mistake may not have been corrected yet.

## Coming back

Type `start` with your energy, your time and one of these:

- **Continuing a project:** what your code does so far, plus the last 3 lines from memory
- **Starting a new one:** a 60–200 word plan with what goes in, what comes out, the steps, and which part you expect to be hardest and why
- **Only got 15 minutes:** just type `start minimum viable` for a quick recall drill

## Commands

| Command | What happens |
|---|---|
| `setup` | Fill in or change your profile |
| `import` | Bring in your coding journey, now or later |
| `start` / `close` | Begin a session / finish and save |
| `hint` | One small hint |
| `simpler` | A different explanation |
| `why?` | The reason behind the rule |
| `example` | Another tiny example |
| `tell me` | Get the answer, then explain it back |
| `skip` | Move on, but it's logged as weak |

<details>
<summary>More commands</summary>

| Command | What happens |
|---|---|
| `flag 4` / `flag that` | Challenge a line / something it said |
| `straight` | No more deliberate mistakes this session |
| `show code` | All your locked code so far |
| `recap` | What you've locked this session |
| `review` | Jump to the code review |
| `regrade` | Re-mark an old quiz. Marks can go up or down |

</details>

## Make it yours

This is a starting point, not a finished product. Mine has extra features I added for the way I learn. Yours can go in a completely different direction: change the rules, add your own tools or remove what you don't need. You can ask Claude Code to help you do it.

`setup` is enough for most people. To change more, edit the text files:

| File | What it's for |
|---|---|
| `06_student-profile.md` | **Your context:** goals, level, coding journey, how you learn |
| `01_PROJECT_INSTRUCTIONS.md` | The teaching rules and the tutor's personality |
| `04_build-protocol.md` | Quiz levels, pass marks and strictness |
| `CLAUDE.md` | How it runs in Claude Code |
| `09_TUTOR-ONLY_curveballs.md` | **Spoilers.** It works better if you don't read this one |

Python is the default. You can pick another language in `setup`, but the rules and examples were written with Python in mind.

<details>
<summary>Keeping your progress private</summary>

Your sessions and code (`state/`, `projects/`, `builds/`, `reviews/`) and anything in `context/` are ignored by Git, so they won't be pushed by accident. To show off a finished project, copy it into its own repo.

Your profile and error registry are **not** ignored, because the blank versions have to ship with the tutor. If you push your own copy, run this **before** `setup`:

```bash
git update-index --skip-worktree 05_error-registry.md 06_student-profile.md
```

</details>

<details>
<summary>Updating without losing your progress</summary>

1. Download the new version into a **new** folder.
2. Copy these across from your old folder: `05_error-registry.md`, `06_student-profile.md`, `context/`, `state/`, `projects/`, `builds/` and `reviews/`.
3. If you changed any of the other files, make those changes again in the new ones.
4. Keep the old folder until you've checked that `start` picks up where you left off.

</details>

<details>
<summary>Using it without Claude Code</summary>

You can run it as a Project on claude.ai, but it's more manual:

1. Paste `01_PROJECT_INSTRUCTIONS.md` into the project instructions.
2. Fill in `06_student-profile.md` by hand.
3. Upload files `02` to `06` and `09` as project knowledge.
4. Start with the "First Ever Session" block in `02_opener-template.md`.

Claude traces your code instead of saving it for you, and you copy the opener from one session to the next yourself.

</details>

## Has it been tested?

Partly. I've used an earlier version to learn Python myself. For this version, I had Claude play a beginner, covering setup, wrong guesses, deliberate mistakes, a project quiz and a code review, and it handled them well. `import` is newer and hasn't been tested yet. Other people will find things that Claude and I can't. That's where you come in.

## Tried it? Tell me

This is an early version and I'd love people to test it. [Open an issue](https://github.com/katosem/socratic-code-tutor/issues) and tell me what you built, where you got stuck, whether it was too strict, and any mistake it never corrected.

## Licence

Copyright (c) 2026 Eric Katono. Open source under the [GNU AGPL v3.0](LICENSE) (AGPL-3.0-only).

Use it, change it and share it. If you share your own version, or run a changed version as an online service, you have to keep the copyright notice and make its source available under this same licence. The code you write while learning with it is yours.
