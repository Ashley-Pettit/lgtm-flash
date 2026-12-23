# lgtm-flash

Every time Claude changes your code, a container ship sails across the screen and drops **L**, **G**, **T** and **M** on its deck. LGTM is short for "looks good to me". It does nothing useful. It's great.

![The whole voyage: the ship sails in, L, G, T and M drop onto its deck, and LOOKS GOOD TO ME appears above them](assets/demo.gif)

## Get started (ask Claude to do it)

You need the [Claude desktop app](https://claude.ai/download) on a Windows PC or Mac, and any paid Claude plan (the free plan doesn't include the **Code** tab).

1. Open the Claude desktop app and go to the **Code** tab.
2. Copy this, paste it in and send it:

   ```
   Install the lgtm-flash mod for me from https://github.com/Ashley-Pettit/lgtm-flash
   Read the README and follow the "Notes for Claude" section.
   ```

3. Claude asks before it runs anything. Approve it to carry on.
4. When it says it's finished, close Claude completely and open it again.
5. Go to the **Code** tab, type `/lgtm` and press Enter. The ship sails past.

Rather not ask Claude? You can [paste one line instead](#install-by-hand).

## Things to try

- `/lgtm` launches the ship any time you like.
- `/lgtm 120` launches it bragging about 120 lines of code.
- Or just ask Claude to change some code. The ship turns up by itself.

---

# The nerdy bit

Everything below is for people who want to do it by hand or know how it works.

## Notes for Claude

If someone asked you to install this for them, do it in this order:

1. Find Claude Code's command. Try `claude`, then `~/.local/bin/claude`. On Windows also look for `claude.exe` in `%APPDATA%\Claude\claude-code`, which is the desktop app's own copy.
2. Run these, one at a time:

   ```
   claude plugin marketplace add https://raw.githubusercontent.com/Ashley-Pettit/lgtm-flash/prod/catalog.json
   claude plugin install lgtm-flash@lgtm-flash
   ```

   If it says the marketplace is already added, run `claude plugin marketplace update lgtm-flash`, then `claude plugin update lgtm-flash@lgtm-flash`.
3. If there's no `claude` command anywhere, point them to the one-line install under [Install by hand](#install-by-hand).
4. Check it's there with `claude plugin list`.
5. Ask them to close Claude completely and open it again, then type `/lgtm` in the **Code** tab to see the ship.

## Install by hand

You paste one line. It works even if you only have the Claude desktop app.

### Windows

1. Press the Start button, type `powershell` and press Enter. A window opens.
2. Copy this line, paste it into that window and press Enter:

   ```
   irm https://raw.githubusercontent.com/Ashley-Pettit/lgtm-flash/prod/install.ps1 | iex
   ```

3. Wait until it says **Done**. Then close Claude and open it again.

### Mac

1. Press Command and Space, type `terminal` and press Enter. A window opens.
2. Copy this line, paste it into that window and press Enter:

   ```
   curl -fsSL https://raw.githubusercontent.com/Ashley-Pettit/lgtm-flash/prod/install.sh | bash
   ```

3. Wait until it says **Done**. Then close Claude and open it again.

### Try it out

In the Claude desktop app, open the Code tab, type `/lgtm` and press Enter. The ship sails past.

Good to know:

- The line gets Claude Code's command-line tool if you don't have it, then adds the mod. It asks no questions and needs no admin password.
- To get a newer version later, paste the same line again.
- The full animated ship plays in the desktop app's Code tab. If you run Claude Code in a terminal you get a simpler version drawn in text characters.
- Already use Claude Code in a terminal? You can type `/plugin install lgtm-flash --marketplace Ashley-Pettit/lgtm-flash` there instead.

## What happens

It sails in fast, and the **L**, **G**, **T** and **M** containers slam onto its moving deck one by one, each with a bounce, a puff of dust and a camera shake. The ship stops, the camera pushes in, and **LOOKS · GOOD · TO · ME** scans in above the containers, each word drawing a glowing line down to its letter.

![Close-up: LOOKS GOOD TO ME connected to the L G T M containers](assets/screenshot-closeup.png)

The whole thing takes about six seconds, then the prompt is yours again. The header reads **+40,000 LINES THAT I DIDN'T READ**.

## Commands

| Command | What it does |
| --- | --- |
| `/lgtm` | Launch the ship any time |
| `/lgtm 120` | Launch it claiming 120 lines in the header |
| `/testship` | Test the ship: it always sails |

It also launches by itself after every Write, Edit, MultiEdit or NotebookEdit that succeeds.

## What it can reach

It watches file edits as they finish, reading only the file name. It never changes or blocks an edit. It makes no network calls, starts no processes, and reads or writes no files of yours.

## Credit

The ship, the glowing containers and the header strip are a tribute to [LGTM (Looks Good to Me)](https://www.youtube.com/watch?v=3TNpOD6bov8), a Claude music video by Degenerative Pixels. Go watch it.

## More mods by Ash

- [villager-hp](https://github.com/Ashley-Pettit/villager-hp): your Claude usage limits as an animated villager health card above the prompt.

## License

MIT

## Checks by the mod catalogue

[![What the scanner says this mod can reach](https://raw.githubusercontent.com/karanb192/awesome-claude-code-mods/main/badges/Ashley-Pettit--lgtm-flash--lgtm-flash-reach.svg)](https://mods.aidojo.si/#Ashley-Pettit--lgtm-flash--lgtm-flash)
[![Validation result](https://raw.githubusercontent.com/karanb192/awesome-claude-code-mods/main/badges/Ashley-Pettit--lgtm-flash--lgtm-flash-validates.svg)](https://mods.aidojo.si/#Ashley-Pettit--lgtm-flash--lgtm-flash)
