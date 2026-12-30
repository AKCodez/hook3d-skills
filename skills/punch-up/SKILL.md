---
name: punch-up
description: "Use when a hook3d script or its first line feels weak, stiff, slow or generic: make the hook hit harder, punch this up, it sounds like AI, I would never say it like that, the opening is boring."
---

# Punch up a script

Call `show_scripts` and work on the script they mean.

- **Not approved yet:** exact new words are free.
- **Approved:** the pictures are drawn again, which costs credits. Say so before you offer anything.
- **Already filmed:** new words need a new take of that line. Say that too.

## The first line

Offer three, each a different move, and put yours first. Good moves: the result before the explanation, what it costs to not know, two things that should not both be true, the exact moment it happened.

Each one must pass all of these:

- 12 words or fewer, said in one breath.
- A stranger gets it with no context.
- The most surprising true thing is in the first five words.
- You can picture something the second it starts.
- It opens a question the rest of the script answers.
- The script already backs it up. No new facts.

Show the old line, then the three with a few words on what each one does. **Change nothing yet.** They pick, or mix.

## The rest of it

Under the three, list up to three other lines that drag, each with its exact replacement. Look for lines nobody would say out loud, two lines making one point, and words that could be cut with nothing lost. Name any claim they may not be able to prove, with a version that is safe to say.

Keep their facts, their way of talking, what the script asks people to do, and a sponsor's required words exactly as they are.

## Putting it in

Once they pick, send all of it in one `change_script` call with `lines` and the script's newest id. Then show the whole script again, because its id has changed. If the title on screen repeats the old first line, say so: `change_script` with `ask` can change it, and tells you its price first.

Finish by asking whether this is the one, with the price of approving it.
