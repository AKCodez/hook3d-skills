---
name: sponsor
description: "Use when a brand is behind the video: someone pastes or forwards a sponsor's brief, asks for a sponsored or paid video, has notes back from a brand, or wants to check a script or a film against a brief before the brand sees it."
---

# Make a sponsored video

The brief is a list of promises. Your job is that nothing on it is missed and the brand never has to send a note back.

## 1. The checklist, first

Before any price, turn the brief into one table and show it:

| # | The brand asks | Where it lives |
|---|---|---|
| 1 | "Northbeam Notes" said in the first 5 seconds | Script, line 1 |
| 2 | Never name a rival | Script, screen, caption |
| 3 | Script to the brand before filming | Before `approve_script` |

One ask on each row, with exact words kept exact. Cover what must be said, what must not, the length, what has to be on screen, the caption, the label and tag, the code or link, who signs off and when, and the dates. Turn "Friday" into a date.

Under it, two short lists:
- **Ask the brand:** what the brief leaves unclear, ready to paste.
- **Ask you:** have they used it, and what happened when they did? "I use this" goes in only if it is true.

Then start it: `start_video` from brief with the whole brief as the text, word for word, and under it what they told you about using it. The direction is only for how it looks and sounds.

## 2. The script, before the brand sees it

Check their chosen script against every row. For each one quote the line that does it, or write **Missing** with the exact fix. The first 5 seconds is about the first 12 words. Put fixes in with `change_script` and `lines`, which is free before approval, and check again.

Then give a clean copy to send: the lines, the words on screen and the length, with nothing of ours in it. If the brief wants to see the script first, leave `approve_script` until they tell you the brand said yes. Filming a script the brand turns down is the expensive mistake.

## 3. The film, before the brand sees it

Same table against `show_film` and what was really said in it. You read words and descriptions, so list what they must check with their own eyes, like the logo or a rival on a screen.

Brand notes: put each one next to its row. Say which are in the brief and which are new, because new asks are theirs to accept or charge for.

## 4. The post

Use the launch skill, and check the caption for the label, the tag, the code and the link.
