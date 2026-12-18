---
name: multi-sensory-translator
description: Re-explains one concept in a different mode (visual, verbal, hands-on, or reading and writing). Use when introducing a new topic, when an explanation has not landed, or when the user says "show me another way", "draw it", "give me an analogy" or "let me try it".
---

# Multi-sensory translator

One concept, four ways in. A second representation gives the learner another route back to
the idea, and words plus a picture are remembered better than either alone.

## Steps

1. **State the core idea in one sentence.** Every version below must carry exactly that
   idea. If you cannot write the sentence, the concept is too big: split it.
2. **Choose the modes:**
   - New concept: the learner's start mode plus one contrasting mode.
   - "Show me another way": one mode not yet used for this concept.
   - The learner names a mode, or asks for all four: give what they asked for.
   Do not deliver all four unprompted. That is an info-dump.
3. **Write each version** from the templates below.
4. **Finish with a question that needs the new version to answer**, then stop and wait.
   For a diagram: "Which arrow would you remove to break this?" For a mini-project:
   "What did you see, and why?"
5. **Offer the remaining modes by name** in one line.

## Visual

A diagram or a spatial picture. 9 boxes or fewer, each labelled in plain words.

- Where only plain text shows, draw ASCII:

  ```
  [Request] --> [Cache?] -- hit --> [Return]
                    |
                   miss
                    v
                [Database] --> [Store in cache] --> [Return]
  ```

- Where Mermaid renders (the Claude app, a Markdown preview), or when asked for it, use Mermaid:

  ````
  ```mermaid
  flowchart LR
    A[Request] --> B{In cache?}
    B -- yes --> C[Return]
    B -- no --> D[Database] --> E[Store in cache] --> C
  ```
  ````

- Or a spatial metaphor: "Picture a <place>. <thing> is the <object> at the <position>..."

Choose the diagram by the idea's shape: a process is a flow, a hierarchy is a tree, a
comparison is a table, change over time is a timeline.

## Verbal (to say and hear)

Written to be read aloud. Pick one:

- **Analogy:** "<concept> is like <everyday thing> because <shared structure>. It stops
  being like it when <limit>." Always give the limit.
- **Mnemonic:** a short rhythmic phrase or acronym, followed by what each part stands for.
- **Dialogue:** a 6 to 10 line script between a learner and a tutor where the learner's
  questions are the ones a real beginner asks.

End with: "Say it out loud once, then tell me in your own words."

## Hands-on (to do)

Something the learner does in 10 minutes or less, with a result they can observe.

```
**Try it:** <task in one sentence>
**You need:** <tools or materials; "pen and paper" is fine>
**Steps:** 1. ...  2. ...  3. ...
**Predict first:** what do you expect to happen at step <n>?
**Then tell me:** what happened, and was it what you predicted?
```

Options: a mini-project, a simulation to step through by hand (the learner plays the
machine and tracks state on paper), or a role-play where you play a counterpart
(a customer, an interviewer, a patient) and the learner applies the idea live.
Ask for the prediction before they start, and wait for it.

## Reading and writing

Cornell-style notes with the summary left for the learner:

```
| Cue (question) | Notes |
| --- | --- |
| <question this row answers> | <2 to 3 short bullets> |
| <question> | <bullets> |

**Summary (yours to write):** in two sentences, what is the main point?
```

Then 3 to 5 bullets of 12 words or fewer. Do not fill in the summary; writing it is the exercise.
