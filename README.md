# Get Unblocked

Twelve skills for getting unstuck on an everyday problem: work, a project, a
decision, a habit, a relationship.

The AI is a thinking partner. You do the thinking. It listens, says back what it
heard, helps you pick one way to work on the problem, and makes sure you leave
with one step.

## Start here

Use the `unblock` skill. It asks what's in the way, says it back, and sends you
to one of the other eleven.

## The skills

| Skill | Folder | Use it when |
|---|---|---|
| Unblock | `unblock` | You're stuck and don't know which of these you need |
| Find the words for it | `find-the-words` | Something feels off and you can't say what |
| Five-minute pushes | `push-for-five` | You're stuck, or don't know where to start |
| Find what puts you off | `find-the-hard-part` | You keep avoiding something worth doing |
| What is this really for? | `ask-what-its-for` | You're torn between options, or unsure it's worth it |
| Try a small, safe test | `try-a-small-test` | You're drawn to something but afraid of it |
| Set it up so it runs itself | `set-it-up-once` | The same chore keeps eating your attention |
| Build it up in small steps | `build-it-up` | You punish yourself for slips |
| When this, then that | `tie-it-to-a-cue` | You keep forgetting what you decided to do |
| See it from the learner's side | `see-the-learners-side` | You're explaining something and it isn't landing |
| Practise the real thing | `practise-for-real` | You practise but don't get better at the real thing |
| Test your plan | `test-the-plan` | You have a plan and want to know if it will hold |

## The same in every skill

**House rules**

- Plain words, spoken to "you."
- One question at a time. The AI says back what it heard before moving on.
- No advice. Ideas are offered as things you can take or leave.
- Your own problem only. Nothing anyone else said in a Get Unblocked room.
- You can stop at any time.
- This is not therapy. If someone is in danger, the skill stops and points to
  real help. The crisis numbers in the skills are for the United States.

**One ending.** Every session ends with a step card:

- **Step:** one thing you will do.
- **By when:**
- **What could stop me:**
- **Who I'll tell:**

Then one question: "Who could help with this?" The skills do not replace other
people.

## Install

From a shell:

```
claude plugin marketplace add sachnelson/get-unblocked
claude plugin install get-unblocked@get-unblocked
```

That follows `main`. To stay on a commit that has been reviewed, pin the
marketplace to it when you add it. This needs Claude Code v2.1.324 or later.

```
claude plugin marketplace add sachnelson/get-unblocked#d7f236801d7d11591a924842456ae8c22c47b3e9
claude plugin install get-unblocked@get-unblocked
```

To try it for one session without installing:

```
claude --plugin-dir ./get-unblocked
```

## Where the methods come from

The Center for Applied Rationality (CFAR) originated eleven of these methods,
and their names, such as TAPs, CoZE and Murphyjitsu. The skills are a
plain-language version of techniques from the CFAR Handbook, published on
LessWrong. They are not CFAR's text, and CFAR did not make or endorse them. Each
skill file names and links its source. "Find the words for it" is a shortened
version of Focusing, developed by Eugene Gendlin.

## Licence

Apache License 2.0. See `LICENSE` and `NOTICE`. The licence covers the wording in
this repository, not the methods it draws on.

## Known limits

- **Crisis numbers.** They cover the United States only.
- **Review.** The safety wording has not been reviewed by a mental health
  professional.
- **Permission.** CFAR has not been asked whether it is happy for adaptations of
  the CFAR Handbook to be published. No licence for the Handbook could be found.
