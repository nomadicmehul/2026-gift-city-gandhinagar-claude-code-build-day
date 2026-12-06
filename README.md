<!-- event:start — generated from event.json by .github/scripts/event_info.py; change it with an “[event]” issue -->

<p align="center"><img src="event/poster.png" alt="Gift-city Gandhinagar | Claude Code Build Day poster" width="760"></p>

# Gift-city Gandhinagar | Claude Code Build Day

**Build Day** at **Gift-city Gandhinagar | Claude Code Build Day** · 📅 Sun, 6 Dec 2026 · 📍 GIFT City, Gandhinagar, Gujarat, India

🎤 Mehul Patel (Claude Ambassador)

**[🌐 Event Page](https://luma.com/claude-2oo6)** · **[🔗 Claude Community Events](https://luma.com/claudecommunity)** · **[🔗 Venue partner: smartSense](https://www.smartsensesolutions.com/)**

`Claude Code` `Claude Fable 5.2` `Claude Code Skills` `Claude Code Sandbox` `AI Agents` `Build Day` `Community`

<!-- event:end -->

<!-- Everything below the event section is hand-written: it's never overwritten by the event-info workflow. -->

## The build challenge

A new model is out, and this room is where we find out what it can do. Use what's new in Fable 5.2 before habits form around the old models, and push it hard.

We don't tell you what to build. You decide. Pick one of three tracks, each testing a different kind of power in the model:

| Track | The invitation | What it tests |
| --- | --- | --- |
| ✨ **Delight** | Build something surprising, or beautiful, or fun. The bar: you couldn't have made it this good, this fast, before. | Creativity, taste, and how far the model runs with a loose brief. |
| 🚀 **Breakthrough** | Build something you couldn't build before. Bring a problem the previous model couldn't handle and see how far the new one gets. | Reasoning, long context and agentic depth. The comparison to what came before is the point. |
| 🛠️ **Everyday** | Build something that solves a real problem in your life. | Reliability, tool use, and fit into real workflows. |

## Working demos

Not sure what to build? These five prompts are the working demos from the opening talk, each with a screenshot of the result. Pick one as your starting point, remix it, or use them for ideas. Paste a prompt into Claude Code in your team folder and see how far Fable 5.2 gets.

### 1. Invent a brand-new board game

<a href="docs/images/demos/1-board-game.jpg"><img src="docs/images/demos/1-board-game.jpg" alt="Lumen, a two-player board game of light and shadow, with the computer's reasoning panel" width="760"></a>

```text
Invent a brand-new board game, then build it with no libraries and no
internet. The game should be truly original, not a twist on chess or
checkers: quick to learn, fair to both sides, and deep enough to stay
interesting. Teach the rules inside the app with a short illustrated
walkthrough. Let me play against a computer opponent that thinks ahead
with real game-tree search and plays well, with a difficulty setting, a
hint button for me, and a "Why this move?" button that shows what it was
weighing.
```

### 2. A tiny computer built from scratch

<a href="docs/images/demos/2-tiny-computer.jpg"><img src="docs/images/demos/2-tiny-computer.jpg" alt="TINY-16, a homemade CPU emulator running Snake, with registers, memory and the assembly source" width="760"></a>

```text
Build a tiny computer from scratch, with no libraries. Invent your own
small CPU and instruction set, write an assembler for it, then write a
little playable game in that assembly language, like Snake or Pong. Run
the game on an emulator of your CPU and show everything working live: the
game screen, the registers, memory lighting up as it's read and written,
and the line of code running now. Add an editor where I can change the
program, reassemble it and run it, with pause, step and speed controls.
```

### 3. A tiny living village

<a href="docs/images/demos/3-living-village.jpg"><img src="docs/images/demos/3-living-village.jpg" alt="Hollowmere, a village seen from above, with the rumor mill, a villager's opinions and her diary" width="760"></a>

```text
Build a tiny living village, with no libraries and no image files. Twelve
villagers go about their days with needs, jobs, memories and opinions of
each other. They meet, trade, fall out, make up, and pass on rumors that
change as they spread, so stories emerge on their own. Draw the village
from above in a cozy style with a day and night cycle. Let me click any
villager to see how they feel about everyone else and read their diary,
written from what really happened to them, not from canned lines.
```

### 4. A solar system with real gravity

<a href="docs/images/demos/4-solar-system.jpg"><img src="docs/images/demos/4-solar-system.jpg" alt="Orrery, a solar system simulator with orbit trails and live orbital periods; Earth's year measures 365.27 days" width="760"></a>

```text
Build a solar system simulator with no libraries and no internet. Use
real gravity: every planet pulls on every other with its real mass, and
each planet starts where it actually is on today's date. Add a date
picker, a speed control from one day to one year per second, zoom and
pan, and glowing, labeled planets with orbit trails. Show a live readout
of how many days each planet takes to go around the Sun. Earth's should
come out at about 365.
```

### 5. A virtual wind tunnel with real 2D airflow

<a href="docs/images/demos/5-wind-tunnel.jpg"><img src="docs/images/demos/5-wind-tunnel.jpg" alt="Aerolab, a wind tunnel with vortices shedding behind a cylinder and a live drag readout" width="760"></a>

```text
Build a virtual wind tunnel with no libraries. Simulate real 2D airflow,
not a canned animation, fast enough to run smoothly in the browser. Air
flows in from the left. I can draw any shape into the flow with my mouse
and erase it again, and there are presets like a cylinder, a wing and a
row of buildings. Color the air by speed or by swirl, add smoke trails,
and show a live drag readout. Behind the cylinder, vortices should peel
off left and right in a steady rhythm.
```

## Before you arrive

1. Bring your laptop and charger.
2. Install [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) and sign in. Check it works: run `claude` in a terminal and make sure it answers, or start a test session in the Code tab of the Claude desktop app.
3. *(Optional)* Set up **secondSense** if you want a personal Coach report and a Build Day card after the event. It takes about 10 minutes: **[Build Day setup guide](docs/build-day-setup.md)**. Read [what it collects](docs/build-day-setup.md#what-gets-collected) before you connect. You can take part fully without it.

## On the day

You get your team name at check-in. Everyone on the team works in a folder with the same name:

```bash
mkdir buildday-yourteam
cd buildday-yourteam
claude
```

Don't paste API keys or passwords into Claude Code. Keep them in environment variables or a `.env` file.

## Export your Claude Code sessions

Judges read your Claude Code sessions for the final evaluation. They show how you worked with Claude, not just what you ended up with. **Every team member** exports their own sessions and commits them to your project repo before code freeze.

1. **Reopen a session you used for the project.** From your team folder:

   ```bash
   cd buildday-yourteam
   claude --resume
   ```

   Pick a session from the list. `claude --continue` reopens the most recent one. In VS Code, use **Session history** at the top of the Claude Code panel.

2. **Export it.** Type `/export` and choose to copy it to the clipboard. Paste it into a new file in your repo named `claude-sessions/<your-name>-1.txt`.

3. **Repeat for each session** you used, numbering the files: `-2.txt`, `-3.txt`, and so on.

4. **Check for secrets.** An export is the plain text of the whole conversation. Search your files and delete any API keys, tokens or passwords before you commit:

   ```bash
   grep -n -i -E "api[_-]?key|token|secret|password|sk-ant" claude-sessions/*
   ```

5. **Commit and push:**

   ```bash
   git add claude-sessions
   git commit -m "Add Claude Code sessions"
   git push
   ```

6. **Link the folder in the submission form**, under *Link to your Claude Code sessions*.

Using the Code tab in the Claude desktop app? Try `/export` there too. If it isn't available, come to the help desk.

<details>
<summary>Optional: add the full session transcripts</summary>

Claude Code also saves every session as a `.jsonl` file in `~/.claude/projects/` (on Windows, `%USERPROFILE%\.claude\projects\`). The folder is named after your project's full path, with every character that isn't a letter or a digit turned into `-`, so it ends in `-buildday-yourteam`.

These files have more detail than `/export`, including every tool call. They also include the full contents of any file Claude read, such as a `.env` file. Only commit them after you've checked them for secrets.

```bash
cp ~/.claude/projects/*-buildday-yourteam/*.jsonl claude-sessions/
```

</details>

## Submit your build

Submissions go through a GitHub issue form. Each submission becomes an issue that the organisers review.

**➡️ [Open the Build submission form](https://github.com/nomadicmehul/2026-gift-city-gandhinagar-claude-code-build-day-gift-city/issues/new?template=build-submission.yml)**

- **One submission per team.** One person submits and names their teammates under *Anything else*.
- **Include your Claude Code sessions** in a `claude-sessions/` folder in your repo, and link it in the form. See [Export your Claude Code sessions](#export-your-claude-code-sessions).
- **Submit before code freeze.** The organisers announce it at least 10 minutes before the deadline.
- **Have a link ready:** a GitHub repo, App Store link or website, plus screenshots or a video. No screenshots? Share a live URL we can try.
- You need a GitHub account to open an issue.
- ⚠️ This repository is **public**, so everything in the form, including your LinkedIn or X profile, is visible to anyone.

Need to change something after submitting? Edit your issue. Don't open a second one.

## Questions?

**[Connect with the host](https://nomadicmehul.dev/connect.html)**, or come to the help desk during the event.
