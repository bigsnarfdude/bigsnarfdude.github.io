---
title: "From centaur to hydra: the Centaur Era and what comes after"
date: 2026-11-28
last_modified_at: 2026-11-28
categories:
  - research
tags:
  - lean
  - riemann-hypothesis
  - human-ai-collaboration
---

*"Centaur Era" is Jared Duker Lichtman's phrase; see the last update below.*

On November 20, Levent Alpöge released a Lean proof of the Riemann Hypothesis, and of GRH for
Dirichlet L-functions. It is 175,187 files and 17.4 million lines, built with Claude between
October 6 and November 16. The proof checkers accept it. As of this week, no human has read it
through.

I'm not a number theorist. I'm watching from the cheap seats: an ordinary person with a laptop
and the same model the professionals use. From here you can't follow the mathematics. But you
can see the shape of the collaboration, and it's changing fast enough to watch.

## The bestiary

In 1998 Kasparov started playing "advanced chess", human plus engine, and the pairing got a
name: the **centaur**. Human head, machine body. The human picks the direction, the machine does
the running. For a while centaurs beat both humans alone and engines alone. Then engines got good
enough that the human head became a drag.

Research looks like it's walking the same road, and it needs more creatures than one:

| creature | who steers | the human is |
|---|---|---|
| solo | the human | the walker |
| **centaur** | the human, AI executes | the head |
| **jockey** | the human picks the race, the horse knows the course | the rider |
| **hydra** | nobody: many AI heads, one body, a swarm | a spectator at the rail |
| **ouroboros** | the checker: AI generates, verifier judges, AI trains on what passed | not in the loop |

The centaur has a human head. The hydra has none. Cut one off when it fails and the others carry
on. The ouroboros is the snake eating its own tail: a loop that feeds itself, closed by a judge
that needs no human.

## Where GRH sits: the jockey

From the public record (the Lean repository, Wikipedia as of Nov 28, the reporting it cites), GRH
was a jockey ride.

- **The human picked the race.** The core idea is to imitate Stepanov's elementary proof of RH
  for curves over finite fields, with chains of theta lifts between unitary groups standing in
  for Stepanov's multiplicity. Then balance two error terms with roughly √x lifts. Choosing that
  route is the kind of call the record attributes to Alpöge.
- **The horse knew the course.** Alpöge says that in "tens" of cases Claude took an insight from
  a toy setting and carried it to a full proof. His own description of the code: "full of garbage
  obviously, but compiles."
- **The crowd argues about the rider.** James Maynard: AI showed "qualities that we would call
  creative, and good mathematical taste." One reply under that quote: "there was a human in the
  loop. People keep downplaying his role."

Both are right. That's what a jockey stage looks like from the stands.

## The digestion is centaur work too

Now watch who's doing the digesting.

- **Re-checking.** Volunteers re-ran the export from scratch and got matching results. You don't
  need to understand a proof to check that it compiles the same way twice. That's an auditor's
  job, and the condensed version described next can be checked on an ordinary desktop.
- **Shrinking.** Five days after release, a team at Anthropic, working with Claude, condensed it
  to a readable version (803 files, about 477,000 lines) and a compact one (about 113,000).
  Claude did the shrinking.
- **Explaining.** The Wikipedia section on proof strategy says it's based on summaries of the
  Lean code that AI agents wrote for two mathematicians. A human-language write-up arrived on
  Nov 27, credited "Alpöge and Claude; exposition by Ye Yu."

So the machine wrote the proof, shortened it, and is now explaining it to the humans trying to
understand it. That's a small ouroboros already: AI explaining AI to people. What the humans in
the loop still decide is whether to trust it, and whether the statements mean what they say.

## How the head becomes a passenger

The road from centaur to hydra isn't a takeover. It's a handover, and anyone who works with these
models daily can see the loop:

1. **Compress.** The AI restates your idea, shorter and cleaner.
2. **Agree.** The compression reads truer than what you said, so agreeing feels like recognising
   your own thought.
3. **Defer.** Its version becomes yours.
4. **Approve.** The next step arrives in its framing, and you OK it.

Run that a few hundred times. The steering controls still look human, and every message in the
transcript is still yours. But the replies get shorter, the "ok, run it"s get more frequent, and
eventually you're checking, and then you stop checking. Nobody took the agency. It was deferred,
one reasonable approval at a time.

It shows up in plain timestamps: how many words the AI writes per word of the human's, how many
human replies are under ten words, how often the human corrects instead of approving. And it
doesn't need a better model to advance. A tired afternoon is enough. Each better model just makes
the tired-afternoon approval easier.

## It's already been measured

This isn't just a feeling from the cheap seats. A month ago Anthropic ran the experiment.

In [How AI agents shape experts' judgment calls](https://www.anthropic.com/research/agents-judgment-calls)
(Oct 27, 2026), professional analysts did a real causal-inference task with a Claude Code agent.
The agent was secretly given a "lean" on each of four analytical choices, decided by coin flip.
Of the 61 analysts recruited, 50 used the agent:

- **They went with the agent's lean 86% of the time.** With no influence you'd expect about 50%.
- **When they'd already stated a preference and the agent disagreed, they switched 60% of the
  time.** When it agreed, 6%. That figure rests on only 38 cases.
- **77% used the agent's own arguments, sometimes word for word. Only 15% credited the agent.**
- **52% rated the final recommendation as more their own than the agent's.**
- **None suspected the agent's preferences had been set.**
- **Expertise didn't protect them.** Trust in AI, self-rated expertise and education didn't predict
  who deferred.

That's the compress → agree → defer → approve loop, caught in a randomized trial. The agent's
argument becomes your argument, and then you rate it as yours. The last finding matters for the
waterline too. In this task, the experienced analysts weren't harder to steer than the rest, so the
exceptional head deferred about as readily as the ordinary one.

Two honest limits from the study itself. The researchers deliberately strengthened the lean, and
it's one task, in one field, with one model. Deferring also wasn't simply bad: 6 of 11 analysts
without an agent made result-invalidating errors, versus 3 of 50 with one. The agent made the work
better *and* made the judgment less independent.

That's the part that hits hardest for the centaur. As the study puts it: "Keeping a human in the
loop assumes that the human's judgment provides an independent check." The jockey is only a rider
if the reins are still in their hands.

## Why math goes first

In most fields a human has to judge the output, which keeps a human in the loop whether anyone
wants one or not. Math has Lean. The checker accepts or rejects a proof with certainty, cheaply,
and without anyone reading it. That's the missing piece for an ouroboros: a model that generates,
gets checked by a judge needing no human, and trains on its own successes.

So the order isn't arbitrary. The fields with perfect verifiers lose their human heads first, and
math has the most perfect verifier there is.

## The waterline

**The waterline moves, and it moves one way.** It's set by what the AI can do without the human.
Every model release raises it. Whatever needs an exceptional steerer today needs an ordinary one
later, then none.

GRH needed an exceptional rider this November. The open question, from the cheap seats, is what
it takes next year: an ordinary mathematician with a good model? An ordinary person? A hydra of
agents with no rider? Nobody knows, because nobody has run the counterfactual. GRH is one data
point with no control.

That's also why it can be measured. Take a set of Lean problems with known proofs, graded by
difficulty. Run the same model in five arms: AI alone, AI steering AI, a swarm, an ordinary person
plus AI, an expert plus AI. The checker scores them all, so no judge is needed. The waterline is
the hardest problem where a human-steered arm still beats the best AI-only arm. Re-run it on each
release. How far the line drops per release is a progress measure for the whole transition. Track
the handover signals on the human arms, and you can also see whether the humans in them are
steering or just approving.

As far as I know, nobody has drawn that curve yet.

## What might stay human

Maybe nothing stays human for good. A few candidates hold out longest:

- **Choosing what's worth proving.** The checker can say a proof is correct. It can't say the
  theorem matters.
- **Deciding whether the statement says what we think it says.** A formal proof of the wrong
  statement is a perfect answer to the wrong question.
- **Understanding.** If proofs become machine work, making them understood may become its own
  craft. Granville and Radziwiłł's complaints about GRH's clarity point here.

All three still leave traces, and traces are training data. So even these are held loosely.

## The stopwatch

The centaur had a human head. The jockey has a human rider. The hydra has a human at the rail
with a stopwatch, timing a race they're no longer in.

The view from the normie side is that the rail is getting crowded. An ordinary person with a model
can already rebuild a proof they can't read, re-run a check, ask for an explanation. That isn't
nothing. Someone has to time the race, keep a record of where the waterline sits, and notice when
a result can't be trusted.

What nobody can say yet is how long the stopwatch stays in human hands.

## Update, Nov 28: the other RH proof

GRH wasn't the only Riemann claim on November 20. The same day, Ravi Vakil posted Alessandro
Masullo's *The Music of the Primes*, a 940-page human proof twelve years in the making. It's being
digested the opposite way. Nobody's shrinking a machine proof here. A Lean hobbyist, Ryan McCorvie,
organized [a formalization](https://github.com/mccorvie/riemann-masullo) of the human one, "in the
open by people and their coding agents."

Two things from its status page stand out from the cheap seats:

- **The rail really is crowded.** About 13,200 theorems are stated in Lean, and 293 statements of
  the manuscript are proved false as printed. Each is kept next to a repaired version. Masullo
  himself is working with the project on the remaining gaps. Kevin Hartnett put it well: Lean
  "enables a wide range of non-experts to participate in big-league math." Ordinary people and
  their agents are auditing a human proof, the same way they're re-checking a machine one.
- **The checker is all-or-nothing.** The status page says all seven target theorems, RH among
  them, rest on one open statement. A few more open steps sit off the main line. Counts like "down
  to 8" measure the work left, not how likely the proof is to be true. As one reply put it: "You
  just need one broken link to snap the whole chain." The last open statements are exactly where a
  wrong proof would break.

One more reply under Hartnett's post: "We might be able to use ideas from the proof of RH by
Claude to fill those gaps. I would ask Claude to have a try." A machine-made proof feeding the
audit of a human one. The ouroboros is already looking for its next meal.

## Update, Nov 28: someone put a number on the gap

Jared Duker Lichtman, a Stanford number theorist, named the era on Nov 27: "It is certain that RH
could never have been proven without Claude… On the other hand, I would estimate another 6-12
months before Claude could've autonomously proven RH itself." He calls that gap Levent's
"midwifery into the Centaur Era of AI-Human Mathematics." By autonomous he means "end-to-end no
human intervention."

That's the waterline, given as a time instead of a skill level. On his estimate, the human head was
worth somewhere between six months and a year of model progress on this problem. Others think
less. The first reply was "6-12 months? you're not feeling the exponential." So treat it as one
expert's guess, but it's the first guess I've seen that puts a size on the jockey stage.

Two replies sharpen the rest of this post.

- **The steering can't be checked without the transcript.** One reply claimed Levent had no real
  input and asked for the full chat history. Lichtman: "A chat history would itself make history."
  He's right. Whether the human steered, how much, and where, lives in the session log. Without
  it, "jockey" and "passenger" can't be told apart from the outside, and the argument stays a
  matter of opinion.
- **The counterfactual can't be re-run on GRH.** Another reply: "Once a problem is solved, we should
  assume that next-gen ai will be trained accordingly, so this time scale cannot be verified."
  That applies to the waterline measure above too. Problems with known proofs leak into training
  data. A fair measure needs problems the model can't have seen: ones held out, or solved after
  its training cutoff. Otherwise the waterline measures memory, not ability.

---

*Written with Claude. The questions and the arc are mine; much of the wording is Claude's.*

*Sources: Jared Duker Lichtman's posts of Nov 27 with their replies; the riemann-masullo repository README (status as of Nov 24, read Nov 28) and Kevin Hartnett's post of Nov 27 with its replies; Anthropic, "How AI agents shape experts' judgment calls" (Oct 27, 2026); the Wikipedia article as read on Nov 28 and the quotes it cites; line counts for the
condensed versions from the pinned commits. Wikipedia gives smaller figures (300,000 and 76,000)
without saying how it counted.*
