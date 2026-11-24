# Adaptive Knowledge Tutor

![Adaptive Knowledge Tutor: a Claude plugin that asks before it tells](assets/social-preview.png)

A Claude plugin that teaches any topic in small steps: it asks before it tells, tests
instead of summarising, and schedules what to revisit.

## Why

Most self-study is re-reading, highlighting and watching. It feels productive because the
material becomes familiar, but familiarity is not the same as being able to recall or use
it. The methods that work better tend to feel harder while you are doing them, which is
why people drift away from them when studying alone. A tutor's job is to keep you on them.

**What adapting to the learner buys you**

- **No time spent on what you already know.** The syllabus is built from the gap between
  your baseline and your goal, not from chapter one.
- **Effort goes where you are weakest.** Every answer updates a record of weak spots, and
  quizzes, practice sets and flashcards all draw from it first.
- **Mistakes are caught while they are small.** You answer before each explanation, so a
  wrong idea shows up in minutes instead of surviving to the exam.
- **The right level of difficulty.** Questions move from fill-in-the-blank to scenarios as
  you get them right, and hints come one at a time when you are stuck.
- **It carries on between sessions.** Progress is saved, so a review on Day 7 starts from
  what you missed on Day 1.

**What each method is based on**

| Method | The finding | Where to read more |
| --- | --- | --- |
| Retrieval practice (quizzing) | Recalling something strengthens memory more than studying it again | Roediger & Karpicke (2006); rated high utility in Dunlosky et al. (2013) |
| Spaced repetition | The same study time spread over days beats the same time in one sitting | Cepeda et al. (2006); also high utility in Dunlosky et al. (2013) |
| Interleaving | Mixing problem types improves choosing the right method, most clearly shown in maths | Rohrer & Taylor (2007) |
| Explaining it back | Explaining a step in your own words exposes and repairs gaps | Chi et al. (1994) on self-explanation |
| Words plus pictures | People learn better from words and a relevant picture than from words alone | Paivio's dual coding; Mayer's multimedia principle |
| One-to-one tutoring | Tutored learners outperform classroom learners | Bloom (1984) reported a two standard deviation effect from a small set of studies; VanLehn (2011) reviewed more and found about 0.79 |

**What this plugin does not claim**

- **It does not match teaching to a "learning style".** Reviews have found little evidence
  that doing so improves learning (Pashler et al., 2008). Your preferred format decides
  where an explanation starts; the benefit comes from pairing it with a second one.
- **The "Feynman technique" is a popular name, not a studied intervention.** The research
  behind it is the work on self-explanation and learning by teaching.
- **The plugin itself has not been evaluated.** The methods have evidence behind them; this
  particular packaging of them has not been tested on learners.
- **It can be wrong.** Check facts that matter against a source you trust.

**References**

- Bloom, B. S. (1984). The 2 sigma problem. *Educational Researcher*.
- Cepeda, N. J., Pashler, H., Vul, E., Wixted, J. T., & Rohrer, D. (2006). Distributed practice in verbal recall tasks: A review and quantitative synthesis. *Psychological Bulletin*, 132(3), 354–380. [doi:10.1037/0033-2909.132.3.354](https://doi.org/10.1037/0033-2909.132.3.354)
- Chi, M. T. H., de Leeuw, N., Chiu, M.-H., & LaVancher, C. (1994). Eliciting self-explanations improves understanding. *Cognitive Science*, 18, 439–477.
- Dunlosky, J., Rawson, K. A., Marsh, E. J., Nathan, M. J., & Willingham, D. T. (2013). Improving students' learning with effective learning techniques. *Psychological Science in the Public Interest*. [doi:10.1177/1529100612453266](https://doi.org/10.1177/1529100612453266)
- Mayer, R. E. The multimedia principle, in *The Cambridge Handbook of Multimedia Learning*. Builds on Paivio's dual-coding theory (Paivio, 1986).
- Pashler, H., McDaniel, M., Rohrer, D., & Bjork, R. (2008). Learning styles: Concepts and evidence. *Psychological Science in the Public Interest*. [doi:10.1111/j.1539-6053.2009.01038.x](https://doi.org/10.1111/j.1539-6053.2009.01038.x)
- Roediger, H. L., & Karpicke, J. D. (2006). Test-enhanced learning: Taking memory tests improves long-term retention. *Psychological Science*, 17(3), 249–255. [doi:10.1111/j.1467-9280.2006.01693.x](https://doi.org/10.1111/j.1467-9280.2006.01693.x)
- Rohrer, D., & Taylor, K. (2007). The shuffling of mathematics problems improves learning. *Instructional Science*, 35, 481–498. [doi:10.1007/s11251-007-9015-8](https://doi.org/10.1007/s11251-007-9015-8)
- VanLehn, K. (2011). The relative effectiveness of human tutoring, intelligent tutoring systems, and other tutoring systems. *Educational Psychologist*, 46(4), 197–221.

## What is in it

```
adaptive-tutor/
├── .claude-plugin/
│   ├── plugin.json
│   ├── icon.png
│   └── marketplace.json                       # lets people install it with /plugin
├── commands/
│   ├── learn.md
│   ├── quiz.md
│   ├── visualize.md
│   └── review.md
├── skills/
│   ├── tutor-core/SKILL.md                    # shared rules: onboarding, micro-lessons, routing
│   ├── active-recall-quizzer/SKILL.md
│   ├── feynman-elaborator/SKILL.md
│   ├── spaced-repetition-planner/SKILL.md
│   ├── interleaved-practice-engine/SKILL.md
│   └── multi-sensory-translator/SKILL.md
└── README.md
```

## Install (Claude Code)

From your terminal:

```bash
claude plugin marketplace add howardpanton/adaptive-tutor
claude plugin install adaptive-tutor@howardpanton-plugins
```

Or, inside a session on Claude Code 2.1.275 or later, in one step:

```
/plugin install adaptive-tutor --marketplace howardpanton/adaptive-tutor
```

Start a new session and the commands and skills are there. To remove it:
`claude plugin uninstall adaptive-tutor@howardpanton-plugins`.

**Try it without installing.** Clone the repo and load it for one session:

```bash
git clone https://github.com/howardpanton/adaptive-tutor.git
claude --plugin-dir ./adaptive-tutor
```

## Check it works

In the session:

| Try | Expect |
| --- | --- |
| `/adaptive-tutor:learn SQL joins` | Three questions and nothing else |
| Answer them | A learner record and a 4 to 8 lesson syllabus, then a question |
| Confirm the syllabus | Lesson 1 opens with "Think first" and waits |
| `/adaptive-tutor:quiz` | One question, no answer shown |
| Answer wrongly on purpose | "Not yet", the specific gap, a follow-up question |
| `/adaptive-tutor:visualize` | An ASCII diagram and a question about it |
| "I still don't get it" | It asks you to explain it back (Feynman) |
| "Give me mixed practice" | Six unlabelled problems, one at a time |
| `/adaptive-tutor:review` | Weak spots, four dated reviews, cards; saved to `tutor/<topic>.md` |

The short forms (`/learn`, `/quiz`, `/visualize`) work when nothing else uses the name.
`/review` may be taken by another command, so use `/adaptive-tutor:review`.

## Stop the input box showing answers

Claude Code predicts your next message and shows it as greyed-out text in the input box.
During a lesson that prediction is often the answer to the question you were just asked,
which defeats the point of being asked. This is a Claude Code feature called prompt
suggestions. The plugin cannot turn it off for you, so pick one of these.

**For tutor sessions only (recommended).** Add an alias to `~/.zshrc` or `~/.bashrc`:

```bash
alias claude-tutor='CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION=false claude'
```

If you are loading the plugin from a clone instead of installing it, add
`--plugin-dir /path/to/adaptive-tutor` to the end of the alias.

Open a new terminal, then run `claude-tutor` whenever you want to study. Your normal
`claude` sessions keep their suggestions.

**For one session, without an alias:**

```bash
CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION=false claude
```

**For every session.** Run `/config` inside Claude Code and turn off **Prompt suggestions**,
or add this to `~/.claude/settings.json`:

```json
{ "promptSuggestionEnabled": false }
```

To turn them back on, switch the same toggle on in `/config`, or remove that line.

If grey text still appears after a question, check you started the session with
`claude-tutor` and not plain `claude`.

## Examples

The exchanges below are illustrations of the intended behaviour, shortened. Your wording
will differ.

### Learn something from zero

```
You:   /adaptive-tutor:learn how mortgages work
Tutor: 1. What do you already know about mortgages?
       2. What do you want to be able to do, and by when?
       3. How do you like to start: a picture, a talk-through, something to try, or notes?
You:   Nothing really. I want to compare two offers next month. Something to try.
Tutor: (learner record, then a 5-lesson syllabus) Does this match what you want?
You:   Yes
Tutor: Lesson 1: Interest is the price of borrowing.
       Think first: you borrow £100 for a year at 5%. What do you owe at the end?
```

### Fill a gap in something you half know

Say what you already know in the first answer and the syllabus skips it.

```
You:   /adaptive-tutor:learn TypeScript generics
You:   I use Array<T> and Promise<T> daily but can't write my own constrained generic.
       Goal: read library type definitions by Friday. Notes to read.
Tutor: (a 4-lesson syllabus that starts at constraints, not at "what is a type parameter")
```

### Prepare for an interview or exam

Give the date. The review schedule is compressed so the last review lands two days before it.

```
You:   /adaptive-tutor:learn system design basics for an interview on 4 December
...
You:   /adaptive-tutor:review 4 December
```

For interview practice, ask for a role-play:

```
You:   /adaptive-tutor:visualize load balancing hands-on
Tutor: I'll play the interviewer. "Our checkout service falls over on Black Friday.
       Walk me through what you'd look at first." Predict first: what do you think I am
       listening for?
```

### Study from your own material

Start Claude in the folder that holds your notes, a textbook chapter or a codebase.

```
You:   /adaptive-tutor:learn the auth flow in this repo, using src/auth/ as the source
You:   /adaptive-tutor:quiz 5
```

Questions then come from your material instead of general knowledge.

### Get unstuck on one concept

```
You:   I still don't get recursion
Tutor: Explain recursion to a curious 12-year-old in 3 to 5 sentences. No technical
       words unless you say what they mean.
You:   It's when a function calls itself until it basically stops.
Tutor: What works: a function calling itself is right.
       Gap: "basically stops". What makes it stop? What would happen without that?
```

Or ask for a different way in:

```
You:   show me another way
You:   /adaptive-tutor:visualize recursion verbal        (an analogy, with where it breaks)
You:   /adaptive-tutor:visualize recursion notes         (Cornell notes; you write the summary)
You:   /adaptive-tutor:visualize recursion all           (all four modes)
```

### Practise telling similar things apart

After two or more lessons, ask for mixed practice. Problems come unlabelled and you say
which idea applies before solving.

```
You:   give me mixed practice on the tenses we've covered
Tutor: Problem 1 of 6: "Ayer ____ (llover) todo el día."
       1. Which tense applies here, and what tells you?
       2. Fill it in.
```

This suits anything where the hard part is choosing: verb tenses, statistical tests,
integration techniques, design patterns, chess endgames.

### Come back for a scheduled review

Start Claude in the same folder as before, so it finds `tutor/<topic-slug>.md`.

```
You:   it's my Day 3 review of SQL joins
Tutor: (reads the saved record, then asks the cards one at a time, weakest first)
```

### Things you can say without a command

| Say | What happens |
| --- | --- |
| "teach me X" | Same as `/learn X` |
| "test me" / "quiz me on lesson 2" | A retrieval question, then grading |
| "I don't know" | One hint, not the answer |
| "let me explain it back" | Feynman feedback on your explanation |
| "draw it" / "give me an analogy" / "let me try it" | The concept in that mode |
| "give me the long version" | A full explanation, this once |
| "make me flashcards" | Cards in Anki-ready format |
| "skip to lesson 4" | Moves on; the skipped lessons stay unticked |

## Notes

- Progress is saved to `tutor/<topic-slug>.md` in whatever folder you start Claude in.
  Start it from the same folder to resume.
- The "preferred format" question sets where explanations start. Every explanation still
  pairs two modes, because that pairing, not style-matching, is what the evidence supports.
