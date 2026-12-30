<a href="https://hook3d.app"><img src="assets/hook3d.jpg" width="100%" alt="hook3d. Get the idea, get the video: a person filming on a phone, then the same take fully edited, then the download button."></a>

# hook3d skills

Make a short video by talking to Claude, Claude Code or Codex. You bring the idea and your face. [hook3d](https://hook3d.app) writes the scripts, makes the pictures, cuts the film and hands you the files.

These are eight skills, and the connector they work through.

| Skill | Say something like | What you get |
|---|---|---|
| **make** | "Make me a video about the worst client I ever had" | The whole job, idea to finished film. It stops for your three decisions: the script, the look, the film. |
| **ideas** | "What should I film?" | Five ideas from what really happened to you, or from reels doing far better than usual in your niche. |
| **watch** | "Why did this reel work?" and a link | The reel taken apart second by second, then your version of it. |
| **punch-up** | "Make the hook hit harder" | Three new first lines to pick from, and exact fixes for the lines that drag. |
| **direct** | "Make it feel like a heist film" | A look invented for your script, down to the first picture and the sound. |
| **launch** | "Get it ready to post" | The film, its cover and captions, a pinned comment, and the message for everybody who comments. |
| **sponsor** | Paste the brand's brief | A checklist of what they asked for, checked against your script and your film before they see either. |
| **series** | "That one blew up, what's next?" | What made it travel, and the next five in the order to film them. |

You don't have to name a skill. Say what you want and the right one is picked up.

## Get it

You need a [hook3d](https://hook3d.app) account. Making or changing a video needs a plan, and you hear the price of each step before it is spent.

### Claude

Nothing to install. Add the connector and the skills come with it.

1. Open **Customize**, then **Connectors**, then **+ Add**, then **Add custom connector**.
2. Paste `https://hook3d.app/mcp`, press **Add**, and sign in to hook3d.

This needs a paid Claude plan. On Team and Enterprise, an owner turns on skills from connectors first. New skills can take up to a day to show.

### Claude Code

```
/plugin marketplace add AKCodez/hook3d-skills
/plugin install hook3d@hook3d
```

Then type `/mcp`, pick hook3d and sign in from the browser. Call a skill by name with `/hook3d:make`, or just ask.

If you added hook3d with `claude mcp add` before, you have the skills already. Keep one of the two.

### Codex

```
codex plugin marketplace add AKCodez/hook3d-skills
codex plugin add hook3d@hook3d
codex mcp login hook3d
```

Type `$` to pick a skill by name, like `hook3d:make`, or just ask.

### ChatGPT

The hook3d connector works in ChatGPT on Business, Enterprise and Edu plans. The skills are made for Claude and Codex. [Setup steps](https://hook3d.app/assistants#chatgpt)

## Good to know

- **You decide.** Nothing is approved for you. Each yes is yours, in your words, after you have seen the thing.
- **Price first.** Anything that takes credits tells you how many and waits.
- **It does not post.** You get the files. Posting is up to you.
- **It does not make things up.** Numbers, names and results in a script come from you.
- **Off switch.** Disconnect an assistant, or stop it approving for you, in [Settings](https://hook3d.app/settings?section=assistants).

## What is in here

Each skill is one readable file: [`skills/`](skills). The connector's address is in [`.mcp.json`](.mcp.json). There are no scripts, no hooks and nothing that runs on your computer.

Something wrong, or an idea? Say it in the chat ("tell hook3d...") or [contact us](https://hook3d.app/settings?section=contact). What an assistant can see is in the [privacy policy](https://hook3d.app/privacy#assistants).

[MIT license](LICENSE)
