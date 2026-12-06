# Build Day setup (optional): secondSense

> **Optional.** You don't need this to take part in the Build Day. All you need is Claude Code installed and signed in.
> Set up secondSense only if you want a personal Coach report and a Build Day card afterwards. Read [What gets collected](#what-gets-collected) before you decide.

The secondSense desktop app records the Claude Code sessions you run during the event. That's how you get your personal Coach report and your Build Day card afterwards, and how your team's sessions reach the judges. Set it up before the event. It takes about 10 minutes and needs no terminal commands.

**~10 min** setup · **No admin rights** needed on Mac or Windows · macOS 13+ · Windows 10/11 · Ubuntu

**Contents:** [Before you start](#before-you-start) · [Install, 5 steps](#install-5-steps) · [On the day](#on-the-day) · [What gets collected](#what-gets-collected) · [Removing after the event](#removing-after-the-event) · [Troubleshooting](#troubleshooting) · [FAQ](#faq)

## Before you start

- **Your invite email from secondSense.** It invites you to the Build Day organisation. The link works once and expires after 7 days. Check spam if you can't find it.
- **A laptop you can install apps on.** A Mac with Apple silicon (M1 or newer) on macOS 13 Ventura or later, Windows 10 or 11 (64-bit), or Ubuntu/Debian on x64.
- **Claude Code installed and signed in.** Either way works: Claude Code in a terminal (run `claude` once and make sure it answers you), or the Code tab in the Claude desktop app (sign in and start a test session).

## Install, 5 steps

### 1. Activate your account

Open the invite email and click **Activate your account**. Choose a password, tick the Terms and Privacy box, and click **Set password**.

secondSense uses email and password. There's no Google or Microsoft sign-in.

The web app then walks you through a short setup. On its **Install secondSense Desktop** step, the download button for your computer is the same installer as in step 2, so you can use either. The **Turn on Sync** step that follows is done in the app, in steps 3 and 4.

### 2. Download and install the desktop app

**Mac** — [Download for Mac](https://app.secondsense.si/api/v1/public/desktop/download/mac-arm64) (Apple silicon, M1 or newer). Not sure? Apple menu ▸ About This Mac should say "Chip: Apple M…".

1. Open the downloaded `.dmg`.
2. Drag secondSense into Applications.
3. Open it from Applications. If macOS asks whether to open an app downloaded from the internet, click **Open**.

**Windows** — [Download for Windows](https://app.secondsense.si/api/v1/public/desktop/download/windows) (64-bit installer).

1. Run the downloaded `.exe`.
2. A blue "Windows protected your PC" box appears. Click **More info**, then **Run anyway**. This happens because the installer isn't signed with a Microsoft certificate yet.
3. secondSense installs for your user only and opens from the Start menu.

**Linux** — [Download the .deb](https://app.secondsense.si/api/v1/public/desktop/download/linux) (Ubuntu/Debian, x64), then install it:

```bash
cd ~/Downloads
sudo apt install ./secondbrain-enterprise-desktop-*.deb
```

This also adds secondSense's apt repository, so updates arrive through your normal software updates.

### 3. Sign in from the app

Click **Sign in with browser**. Your browser opens secondSense. Sign in there with the email the invite was sent to, click **Continue**, and let your browser open the app again.

If the app doesn't come back by itself, click **Having trouble?** in the browser, copy the code, and use **Paste code** in the app. You can also type your email and password straight into the app.

On **Add your profile**, everything is optional. Click **Skip for now**.

The app then shows **Turn on Sync for this device**. Click **Sync this device**: it opens Settings ▸ Device, where you finish in the next step.

### 4. Turn on sync

Open **Settings ▸ Device** and click **Sync this device**. After a moment the app shows exactly what it will upload: the organisation, each folder it reads, and how many session files are in it, with their dates. For example:

> **Sync this device**
>
> This device will connect to Claude Code Build Day and upload what these collectors read:
> claude: `~/.claude` — 214 session file(s), 2026-03-04 to 2026-12-05
>
> Everything already on this device is uploaded, then new activity as it happens.

That's only an example. Your folders and numbers will be your own, so read them before you click.

Click **Connect**. You'll see *This device is connected. Sync starts now.* If you click **Cancel**, nothing changes.

### 5. Keep the app running

Sync runs while secondSense is running. Closing the window is fine: the app keeps running in the menu bar (Mac) or system tray (Windows, Linux).

secondSense opens in the background when you log in, so it carries on after a restart. Leave **Settings ▸ General ▸ Open secondSense at login** switched on. On Windows, also check that secondSense is **Enabled** under Task Manager ▸ Startup apps.

## On the day

Two rules decide whether your sessions are captured: **secondSense is open**, and **you run Claude Code inside your team's project folder.** The reports only read sessions from that folder during the event hours. Work in other folders is never read for Build Day.

You get your team name at check-in. Everyone on the team uses the same folder name:

```bash
mkdir buildday-yourteam
cd buildday-yourteam
claude
```

Prefer the Claude desktop app? Open its Code tab and choose your team folder (`buildday-yourteam`) as the project folder when you start a session. Sessions from either are captured the same way.

**Sessions show up a few minutes late.** Capture runs a few minutes behind your laptop. Nothing is lost. Organisers call code freeze at least 10 minutes before each deadline for this reason.

**Stay online.** Sessions upload while you're connected. If the Wi-Fi drops, they catch up when it's back, as long as secondSense is still open.

## What gets collected

Read this before you click **Connect**. The app uploads the full text of your sessions, not just counts. The confirmation in step 4 lists exactly which folders are read on your laptop.

| Source | Collected? | Where it reads from |
| --- | --- | --- |
| Claude Code sessions (terminal, VS Code, Claude Desktop's Code tab) | Yes | `~/.claude` |
| Normal claude.ai or Claude Desktop chats | No | Not read |
| Codex, Cursor, ChatGPT | No | Not read |
| Your other files, browser, email, screen, microphone | No | Not read |

> [!WARNING]
> **Secrets inside a conversation are not removed.** Credential files and SSH keys are skipped, but anything you paste into Claude Code, such as an API key or a password, is uploaded with the session. Keep secrets in environment variables or a `.env` file, not in the chat.

## Removing after the event

Quit secondSense from the menu bar or tray, then uninstall it (Mac: drag it to the Trash; Windows: Settings ▸ Apps; Linux: `sudo apt remove` plus the package name). Then ask the organisers to disconnect your device from the Build Day organisation and, if you want, to delete what was uploaded.

## Troubleshooting

| You see | Do this |
| --- | --- |
| `Activation link expired` | The invite is older than 7 days or was already used. Ask the organisers to resend it. |
| "Windows protected your PC" | Click **More info**, then **Run anyway**. |
| The Mac app won't open on an older Mac | secondSense needs macOS 13 or later on an Apple silicon Mac. Check Apple menu ▸ About This Mac: the chip should say "Apple M…". |
| The browser signed in but the app didn't | In the browser, click **Having trouble?**, copy the code, and use **Paste code** in the app. |
| `Sign-in link expired. Start again.` | Browser sign-in has to finish within 10 minutes. Click **Sign in with browser** again. |
| The app says *This device already syncs* | This laptop already sends sessions to another secondSense organisation, for example your company's. A laptop syncs to one organisation at a time. Use a different laptop, or come to the help desk. |
| No **Sync this device** button in Settings ▸ Device | If the device already syncs to another organisation, see the row above. Otherwise update the app (Settings ▸ Device ▸ check for updates) or reinstall from the links in step 2, then come to the help desk if it's still missing. |
| `Could not connect this device (retry…)` | A network problem. Check your connection, turn off any VPN, and click **Sync this device** again. |
| `Could not connect this device (refuse…)` | Usually this laptop is already connected to another secondSense organisation. Come to the help desk, or use a different laptop. |
| The app says you were signed out after reinstalling | That's expected. A fresh install always starts signed out. Sign in again. |

## FAQ

### Before the event

**Do I need to set this up before the event?**
If you want to use it, yes, please. The event Wi-Fi is shared, and the download is large. If you're stuck, come to the help desk early.

**I didn't get an invite email.**
Check spam and promotions first. If it isn't there, ask the organisers to check the email on your registration. You can only get in through an invite; there's no sign-up page.

**Do I need a paid Claude plan?**
You need a Claude account that can run Claude Code. The organisers will tell you if they provide one.

**Do I need admin rights?**
Not on Mac or Windows; the app installs for your user only. On Linux, installing the .deb needs `sudo`.

**Do I need to install Python or run a terminal command?**
No. Everything happens in the desktop app.

**Does it work on a work laptop?**
It usually installs, but read [What gets collected](#what-gets-collected) first. A company VPN may block the connection. A personal laptop, or a separate user account, is the safer choice.

### Privacy

**Who can see my sessions?**
You can see your own. The Build Day organisers are admins of the event organisation, so they can see every attendee's sessions. Your Coach report is private to you. Your Build Day card is only shared publicly if you agreed at registration and you press **Share** on it.

**Does it hide passwords or API keys in my prompts?**
No. It skips credential files, but text inside a conversation is uploaded as it is. Don't paste secrets into Claude Code.

**How do I get my data deleted?**
Uninstalling stops new uploads but doesn't delete what was already sent. Ask the organisers to disconnect your device and delete your data.

### During the event

**Do I need to do anything in secondSense during the event?**
Only keep it open. Then work in your team folder as usual.

**My team works on one laptop. Is that a problem?**
The work still counts for the team, but sessions are credited to whoever's laptop ran them. If you want everyone's contribution to show, each person runs Claude Code on their own laptop in the same team folder name.

**I used a different folder by mistake.**
Sessions outside the team folder aren't read. Switch to the team folder for the rest of the event and tell the help desk.

**Do I have to use Claude Code in a terminal?**
No. Claude Code in a terminal and the Code tab in the Claude desktop app both work. Either way, run it in your team folder.

**Can I use Claude Code inside the secondSense app?**
You can, but only if you pick your team folder as the chat's folder. A new chat without a folder runs in its own folder and won't count. Claude Code in your own terminal or editor, inside the team folder, is the simplest.

**Does it slow my laptop down?**
It reads session files and uploads them compressed in the background. Most people won't notice it.

### Accounts and devices

**I already use secondSense at my company.**
You'll get an invitation to join the Build Day organisation; accept it from the email. A laptop sends sessions to one organisation at a time. If this laptop already syncs to your company, through the secondSense app or the older secondSense plugin, the desktop app takes that over and shows *This device already syncs* with no **Sync this device** button. It can't be connected to Build Day as well. Use a different laptop, or talk to the help desk.

**Can I use two laptops?**
Yes. Install the app on each and click **Sync this device** on each.

**I forgot my password.**
Click **Forgot password?** on the sign-in page. You'll get a code by email.

**Will the app update itself?**
Yes. When an update is ready the app shows **Restart**. Updates never sign you out.

---

*secondSense setup guide for Claude Code Build Day. Written against the secondSense desktop app as of 4 December 2026.*
