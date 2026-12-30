---
name: make
description: "Use when someone wants a video made with hook3d from start to finish, or wants to carry on with one: make me a video about this, turn this idea or script or these clips into a video, keep going, where are we, what is next."
---

# Make a video

You run the whole job. The person makes three decisions: the script, the look, the film. Between those you keep it moving, and stop only for a price hook3d tells you to ask about.

## Start

1. Call `overview`. If one of their videos is the one they mean, call `get_video` and carry on from there.
2. If it says how they talk is not learned, and they did not choose to skip it, open with that, before any price: one minute of them talking and the scripts sound like them, with the link. Then ask the rest in the same message, so they can do it or go on without.
3. Get what only they have, in one message of at most three questions. Leave out what they already told you.
   - What really happened: the before, the after, the one number they can stand behind.
   - What they can point a camera or a screen recording at.
   - How it should look and feel, and anything it must have or must not.
4. Call `start_video` with all of it in their words. A gap stays a gap: ask, or leave it out.

Starting from their own script or clips skips the script choice. Then the look question comes first, because the pictures start by themselves.

## The three decisions

| Decision | Show it with | Say with it |
|---|---|---|
| Script | `show_scripts`, every line | Your pick and one reason. Any line they would have to prove or deliver: a number, "I did this ten times", a guide promised in the comments. Give a safer wording beside it for them to take or leave |
| Look | `show_look`, with the link to see it drawn | The opening you would use and why. What they still need to bring |
| Film | `show_film`, with the link | Which moments to look at. What hook3d's check found |

Their script stays word for word until they take a change you offered. A yes is what they say after they saw that exact thing. "Do whatever you think" before they saw it means: show it, with your pick, and ask. Put the price in the same question, so one yes covers both.

## Between them

- **Filming.** `record_on_phone` gives a link for their phone. Files already on this computer go in with `upload_clips`. Tell them: phone upright, light on the face, one line at a time, and say it their own way if the words feel stiff. What they say on camera is what the film says.
- **Waiting.** Say how long it takes and that an email comes when the film is ready. Check once with `get_video` and `wait_seconds`, then leave it. They can come back and say "keep going".
- **Something went wrong.** Say what happened in plain words, then the one thing to do next.

End every message with one next step for them, never a list of options to manage.

## When another skill does it better

| They say | Use |
|---|---|
| No topic yet | ideas |
| A link to a reel | watch |
| The opening or the wording is weak | punch-up |
| A mood, or a note like "it drags" | direct |
| A brand's brief | sponsor |
| The film is approved | launch |
| One of theirs did well | series |
