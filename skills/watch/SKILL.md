---
name: watch
description: "Use when someone shares a link to a reel, TikTok or Short and wants to know what is in it, why it worked, or how to make their own version: why did this do well, break this down, watch this, I want one like this."
---

# Watch a reel

Call `watch_reel` with the link. It costs no credits and starts no video. Page 1 has the words, the cuts and the first frames. Get the later pages when the picture carries the reel, and look at the frames, not only the words.

If it is still being read, call it again with the same link.

## What to give back

Five parts, in this order, short enough to read on a phone:

1. **The one reason.** Why somebody stops and stays, in one sentence.
2. **Beat by beat.** A table with the seconds, what is said and shown, and what it does to the person watching. Five to seven rows. The first row is only the first two seconds.
3. **Take this.** Up to three moves that would work on another subject, each in one line.
4. **Leave this.** What belongs to them: their story, their claims, their exact lines. Also anything in it that sounds untrue.
5. **Your version.** A first line of 12 words or fewer and four beats, on this person's own subject. Use what you know of them from this chat. Put a blank like [your number] where only they know. If you know nothing of them, ask what they make videos about in place of this part.

You cannot see how many people watched or where they left. Say once that this is your reading of it.

End with one question: do they want their version made?

## If yes

Get the facts for the blanks. Then call `start_video` from reel with the link, `keep` set to what they liked about it, and their own facts as the text. hook3d has read this reel already, so it does not read it twice. The make skill takes it from there.
