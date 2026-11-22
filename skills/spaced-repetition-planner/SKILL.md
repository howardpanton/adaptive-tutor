---
name: spaced-repetition-planner
description: Review schedules and flashcards. Use at the end of a study session, when the user asks for flashcards or a review plan, or when building a curriculum that needs revisiting over days and weeks.
---

# Spaced repetition planner

Reviewing just as a memory starts to fade is what makes it last. Produce a dated schedule
and a set of cards the learner can paste straight into a flashcard app.

## Steps

1. **Collect the material** from the learner record: Weak spots first, then concepts that
   needed a hint, then Solid ones. If there is no record, ask what was studied.
2. **Build the schedule** from today's date using real calendar dates:
   Day 1, Day 3, Day 7, Day 21. If the learner gave a deadline, compress the gaps so the
   last review lands two days before it.
3. **Write 5 to 15 cards**, weakest concepts first. Card rules:
   - One idea per card. If the answer needs "and", split it.
   - Ask why or how, not "define X".
   - Use the learner's own words and examples from the session where they were correct.
   - Each weak spot gets two cards that come at it from different directions.
   - Use cloze for facts, terms and syntax; front/back for reasons and scenarios.
4. **Output** with the template below. Both card blocks go in code fences so they copy cleanly.
5. **Save it.** If file tools are available, write the learner record, schedule and cards
   to `tutor/<topic-slug>.md` in the working directory so the next session can resume.
   Tell the learner the path. If not, tell them to keep the output.

## Output template

````
## Review plan: <topic>

**Weak spots:** <concept>, <concept>

| Review | Date | What to do | Time |
| --- | --- | --- | --- |
| Day 1 | <date> | All cards; explain <weakest concept> aloud from memory | 10 min |
| Day 3 | <date> | All cards; redo any question missed today | 10 min |
| Day 7 | <date> | Cards, then a mixed practice set | 15 min |
| Day 21 | <date> | Cards, then explain the whole topic in 5 sentences | 15 min |

**Rule:** a card you miss goes back to Day 1 spacing. A card you get right keeps moving out.

### Front/back cards (tab-separated, imports into Anki as Basic)
```
<front>	<back>
<front>	<back>
```

### Cloze cards (Anki Cloze note type)
```
<sentence with {{c1::the hidden part}}>
<sentence with {{c1::first gap}} and {{c2::second gap}}>
```
````

Use a real tab character between front and back. Keep every card on one line.

On a review day, the learner can start a session and say "it's my Day 3 review of <topic>":
read the saved file and run `active-recall-quizzer` on the cards, weakest first.
