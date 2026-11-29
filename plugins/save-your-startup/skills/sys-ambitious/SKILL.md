---
name: sys:ambitious
description: >
  Push a piece of work past the version you would settle for. Reads the deck,
  plan, prompt, spec, build or meeting prep in front of you, offers one to
  three bigger versions through ten named lenses (HELL YES, LAST MEETING, THE
  BAR, TALENTS, ONE SHOT, FOREVER, ZENITH, MINT, SESAME STREET, YEAR 3000),
  then carries out the ones you pick and has an outside judge (a fresh agent,
  a test or a real person) check the result. Built on Felix Rieseberg's four types of ambition (Speed,
  Altitude, Depth, Range), plus two axes for whether the work keeps paying and
  whether it is the right game. Use it when someone asks to make work more
  ambitious, bolder, deeper or bigger, to raise the bar, to 10X a plan, or asks
  "am I thinking too small?" or "what would the best in the world do here?"
argument-hint: "[the work to push, a path to it, or nothing to use what we just made]"
---

# Ambitious

**Companion skill, not from the book.** The four types of ambition and the outside-judge rule come from Felix Rieseberg, "How to be more ambitious: A tutorial for humans with models" (13 October 2026): https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/. This skill adds two axes (Duration and Direction), ten named lenses you can say out loud, and a rule that every proposal has to replace or kill something, or hand the work to an owner other than the user. The quotes it relies on are in `references/sources.md`; the lenses are in `references/lenses.md`.

> "Some people manage to pilot the astounding capabilities and seem to be flying" (Felix Rieseberg)

## Why This Matters

Speed is the familiar one. Felix calls it "The same work in less time, the bread and butter for AI's economic value," and then skips it: "Well established and requires little creativity in how you approach AI, so I'll skip this one." The people who seem to be flying are doing something else. They ask for the outcome instead of the task (Altitude), they work the way a field-leading expert would (Depth), and they borrow from fields the task doesn't seem to need (Range).

Felix's own example of Altitude: "At the beginning of last year, I still asked Claude to fix individual crashes for me. Eventually I asked Claude to simply keep our apps crash-free."

The small version usually works. It ships, nobody complains, and nobody asks for the bigger one. This skill makes the bigger version cheap to look at: a few proposals, two lines each, and you decide.

## The Key Insight

> Ambition that only adds work is a longer to-do list.

A bigger version earns its place by replacing something, killing something, or handing the work to an owner other than the user: an agent, a teammate, a vendor. "Also do X" fails that test, and so does "also do X, and you own it." "Do X instead of the weekly status deck, and the reporting agent owns it" passes.

## AI-Era Callout

Two of Felix's warnings shape every phase below.

1. **Don't let the model grade its own work.** "Do _not_ ask the model to judge itself." He expects that to change as models improve, but as of October 2026 he asks for outside validation: "Ideally that's a tool the model can run to get feedback immediately." Every lens in this skill ends with an outside judge: a fresh agent that sees only what the audience sees, a test that runs, or a real person.
2. **Do the job, don't play the part.** Felix: "Don't ask the model to _write_ like a short seller, ask it to _do_ what a short seller _does_ to research their position." When a lens sends in a crew, each member does the actual work, with real sources and real tools. A transcript full of characters is the failure mode.

Felix also notes these approaches need a model with a computer, software it can install, and access to the relevant data. If the work needs data or tools you don't have here, say what is missing instead of pretending.

## The Six Axes

| Axis | The question | Lenses |
|---|---|---|
| Speed | Same work, less time? | (the default; no lens) |
| Altitude | Am I asking for the outcome, or just the task? | HELL YES, LAST MEETING |
| Depth | Would a field-leading expert sign this? | THE BAR, ONE SHOT |
| Range | What would another field bring? | SESAME STREET, YEAR 3000 |
| Duration | Does it keep paying after today? | FOREVER, MINT |
| Direction | Is it the right game, for the right reason? | TALENTS, ZENITH |

The first four are Felix's. Duration and Direction are this skill's additions.

## How This Works

Five phases. Take them in order and stop where the user tells you to.

### Phase 1: Find the Work

- **An argument or a path.** Read the actual thing: the deck, the file, the plan, the prompt. Don't work from a summary when the source is in reach.
- **Nothing given.** Use the most recent deliverable in this conversation. If there isn't one, ask one question: "What are you working on, and what would done look like?"
- **Work already made** (a draft, a deck, code, a plan): you will propose bigger versions of it.
- **Work not started** (a task or a prompt): if the user wants it done, do it as asked first, then offer. If they want the bigger ask before anyone starts ("push this prompt before I run it"), offer first. That second case is Felix's Depth move: "I want a deeper version of this task, not a bigger one."

"The ask" is the work the user wants done. A request for more ambition is not the ask; it is the reason this skill is running. Never shrink or delay the ask, and never quietly swap it for a bigger one. The plain version always stays on the table.

If the work is a lookup, a typo fix or a status check, do it if that was the ask, say in one line that a lens won't pay here, and stop. Kind over nice: not everything deserves ambition, and saying so is part of the job.

### Phase 2: Pick the Lenses

Read `references/lenses.md`. Pick the one to three lenses that fit this work, using the "Reach for it when" column. Two good proposals beat three padded ones. Never run all ten.

Rules of thumb:
- A deck or any ask: HELL YES. A meeting: LAST MEETING.
- A prompt, a spec or anything with a quality bar: THE BAR. A job you're about to hand to an agent to run on its own: ONE SHOT, before it starts.
- Something the user will do again: FOREVER. Something just finished: MINT.
- A message or a name that has to spread: SESAME STREET. Stuck or merely incremental: YEAR 3000.
- Hedging, or a bold ask not made: TALENTS. Generic work anyone could have done: ZENITH.

Don't reach for FOREVER and MINT by habit. They fit almost anything, which makes them easy to propose and easy to ignore. Pick the lens that fits this piece of work, even when it's an unusual one.

TALENTS and ZENITH read the user's own goals and values. Use what they have written down (a goals file, CLAUDE.md, a memo they point to) or what they have said in this conversation. If there's nothing, propose the lens anyway and ask for the goal or value when the lens runs, not before the offer. Never assume a faith, a goal or a value the user hasn't named.

### Phase 3: Offer

Show the proposals, two lines each, then ask which to run.

```
I have 2 proposals to make this more ambitious:

1. HELL YES: Rebuild the board deck around the one decision you need ("approve the
   second hire by March 1"), with the five toughest objections answered on slides 3 to 7.
   Replaces the 14-slide update; the update becomes a one-page appendix.
2. FOREVER: Turn this month's metrics pull into a scheduled job that drafts the deck.
   Kills the two hours of copy-paste each month; the reporting agent owns it, you approve.

Which should I run: 1, 2, both, or neither?
```

Line one says what changes, tagged with the lens. Line two says what it replaces or kills, or who (other than the user) owns it from here. If a proposal puts something real at risk (a client, cash, a relationship), line two says that too. Cut any proposal that only adds work. Be concrete: a number, a name, a date, a file. "Make it bolder" is not a proposal.

Then wait. "Neither" is a fine answer; drop it and don't offer again in this conversation unless asked. If the user already said "just do the best one", or that they won't be around to answer, run your top pick without asking and say in one line which lens you chose and why.

### Phase 4: Run the Lens

Run each chosen lens from `references/lenses.md` in full, one at a time:

1. Work every numbered demand and produce its output. Don't summarize a demand you skipped; say you skipped it and why.
2. When a lens says "show me the rewrite" (THE BAR) or "ask in one message" (ONE SHOT), stop and do exactly that before going further, unless the user is away (step 6).
3. Do the real work. If the lens sends in a short seller, hunt the weakest claim with sources. If it asks for the raw data, open the raw data.
4. Change the actual deliverable. A memo about how the deck could be better is not a better deck.
5. Never invent a fact to make it bigger. When a lens wants a story with a real person, a customer quote or a number the user didn't give, leave a marked placeholder and ask for it. An invented testimonial in a launch email is worse than none.
6. If the user is away, answer any question a lens would ask them with your own default, mark it as a default, and keep going. ONE SHOT run this way still produces its brief, with every default marked for the user to confirm.

### Phase 5: Judge and Land

**The outside judge.** Run the lens's judge, and don't skip it.
- **A fresh agent:** if you can start a subagent, give it only what the lens says (the slide titles and the audience's priorities, the pre-read and the attendee list) and nothing about your intent. Report its verdict word for word, then fix what it found. Judge the fixed version once more with a new fresh agent. Stop after two rounds and say what is still open.
- **Something that runs:** a test, a render, a benchmark, the numbers themselves.
- **A real person, or a result that comes later:** you can't get this verdict in the session. Name the person and the exact question, or write down the result that would kill the idea. Never write the verdict yourself.
- If you can't start a subagent, say so, and give the user the judge's prompt to run in a fresh session.

**Land it.** End with the lens's landing move: one action this week, with an owner and a date. If the lens produces a reusable artifact (ONE SHOT's brief, THE BAR's rewritten prompt, MINT's queue), save it as a file and say where it lives: in `deliverables/` if that folder exists, the current directory if not.

## Ground Rules

- **Do the ask first.** The ask is the work the user wants done, not the request for ambition. Deliver it as asked; this skill offers a bigger version beside it, never instead of it.
- **One to three proposals.** Each replaces or kills something, or hands the work to an owner other than the user.
- **Name the downside.** A bigger version that risks a client, cash or a relationship says so, and says where to hold back.
- **The user picks.** Offer, then wait, unless they've already told you to go ahead.
- **Outside judge, every time.** The model that made the work doesn't get the last word on it.
- **Do the job, don't play the part.**
- **Bigger, never made up.** Stories, quotes and numbers come from the user or a source; gaps become placeholders.
- **Nothing confidential leaves.** Never put client names, numbers or private details into a web search or an outside tool; search the general question instead. When a lens mints or shares something, strip those details, or ask first.
- **Plain punctuation.** No em or en dashes in anything you write for the user. Many readers now take them as a sign the text was machine-written.
- **Stop when it stops paying.** If a lens turns up nothing worth doing, say so plainly.

## Getting Started

Give me the work: paste it, point me at the file, or say "what we just made." If there's nothing yet, I'll ask one question: what are you working on, and what would done look like?

## Output

By the end, you will have:

- **One to three proposals**, two lines each, every one replacing, killing or handing off something
- **The upgraded work itself** for each lens you chose, not a memo about it
- **The outside judge's verdict**, word for word, and what changed because of it; when the judge is a person or a later result, the exact question to ask or the result that would kill the idea
- **One move this week**, with an owner and a date
- **A reusable file** when the lens makes one (a brief, a prompt, a mint queue)

## Credits

The four types of ambition (Speed, Altitude, Depth, Range), the crew (and the stakes line behind HELL YES: "The deck needs to be amazing, otherwise aliens will blow up Earth."), the "unreasonable goals" example, the expert questions behind THE BAR and the outside-judge rule come from Felix Rieseberg, "How to be more ambitious: A tutorial for humans with models," 13 October 2026: https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/. The nouns-to-verbs move in HELL YES is one Felix credits to Tom Kelley and Jonathan Littman, *The Art of Innovation*. The Duration and Direction axes, the ten lenses and the offer format are Rick Manelius's: his own ten prompts, rewritten with Claude on 12 November 2026 and run as an end-of-task check on his work since then.
