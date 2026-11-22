# Adaptive Knowledge Tutor

A Claude plugin that teaches any topic in small steps: it asks before it tells, tests
instead of summarising, and schedules what to revisit.

```
adaptive-tutor/
├── .claude-plugin/
│   └── plugin.json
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

## Install and test (Claude Code)

```bash
claude plugin validate ~/Sites/adaptive-tutor     # check the manifest and frontmatter
claude --plugin-dir ~/Sites/adaptive-tutor        # load it for one session
```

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

To keep it installed, add this folder to a plugin marketplace and install it with `/plugin`.

## Notes

- Progress is saved to `tutor/<topic-slug>.md` in whatever folder you start Claude in.
  Start it from the same folder to resume.
- The "preferred format" question sets where explanations start. Every explanation still
  pairs two modes, because that pairing, not style-matching, is what the evidence supports.
