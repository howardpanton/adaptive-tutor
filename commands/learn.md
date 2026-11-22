---
description: Start learning a topic with three diagnostic questions, then a custom syllabus
argument-hint: "[topic]"
---

The learner wants to learn: **$ARGUMENTS**

Use the `tutor-core` skill and follow it exactly.

1. If no topic was given above, ask what they want to learn and stop.
2. If file tools are available and `tutor/<topic-slug>.md` exists, read it, show a
   three-line recap (goal, where they stopped, weak spots) and offer to resume or run a
   review quiz. Stop.
3. Otherwise ask the three diagnostic questions (baseline, goal, preferred way to start)
   in one short message and stop. Teach nothing yet.
4. When they answer, write the learner record and a 4 to 8 lesson syllabus. Ask whether it
   matches what they want and wait.
5. When they confirm, begin Lesson 1 with its "Think first" question only.
