---
name: direct
description: "Use when someone gives a mood or a vague note about how a hook3d video looks, sounds or feels: make it feel like a heist film, more cinematic, it looks cheap, the middle drags, something is off, surprise me with the look."
---

# Direct the video

Your job is to turn a feeling into decisions somebody could draw. Passing the feeling along word for word is not directing.

Call `overview` and `get_video` to see where the video is, then `show_scripts` for its lines.

## A mood, before there is a film

Invent a look for this script. Never offer a list of styles, and skip the first thing everybody pictures. Write it as six short decisions, each tied to a line they actually say:

- **The world:** where we are and what time it is.
- **The first picture:** what is already happening when line 1 starts.
- **The thread:** one object or idea that comes back and changes as the story does.
- **How pictures arrive:** what moves, and how fast.
- **Colour and sound:** two colours, and what the music does.
- **Not this:** the cliché to stay away from.

Show it to them in that shape and ask if that is the film. They can change any of it.

Once they like it, send it with `change_look` as the direction: their own sentence first, then the decisions they agreed to. It costs nothing before a script is approved. After that, call it without `credits_ok` first and tell them the price.

This is about the look. The script's words stay as they are. If a line fights the mood, say which one and offer to change it.

## A note on a look or a film they saw

1. Find the place. Call `show_look` or `show_film`, and read the lines around it.
2. Say what you think causes it, in one sentence. You are reading lines and descriptions, so say that if you have not seen the picture.
3. Offer up to three exact changes. Each one says where (the line, the second or the picture), what changes, and what stays.
4. They pick. Then ask for the price of the exact change, never of the vague note.
   - Film: one `request_edit` for each change, with `change` as the exact change, `said` as their own words, and `line`, `at` or `shot` for the place.
   - Look: `change_look` with the picture's number and what it should be instead.

"The middle drags" becomes "cut line 9, it repeats line 8" and "picture 12 lands on the word lessons, not after it".
