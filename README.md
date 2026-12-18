<p align="center">
  <img src="images/doki-icon.svg" width="96" alt="Doki's app icon: a red fox">
</p>

<h1 align="center">Doki</h1>

<p align="center"><b>A desktop pet for Mac that tells you when Claude Code, Codex or Cursor is done,<br>and sums up the messages you missed.</b></p>

<p align="center">
  <a href="https://www.meetdoki.app/?utm_source=github"><b>meetdoki.app</b></a> ·
  <a href="https://www.meetdoki.app/download">Download for Mac</a> ·
  <a href="https://www.meetdoki.app/faq">FAQ</a> ·
  <a href="https://www.meetdoki.app/changelog">Changelog</a> ·
  <a href="https://x.com/meetdoki">@meetdoki</a>
</p>

<p align="center">
  <img src="images/og.png" width="720" alt="Doki, a little pet for your Mac that keeps you posted">
</p>

> This repository is Doki's home on GitHub: what it is, pictures, links and press material. Doki is not open source, so there is no code here. To get the app, go to [meetdoki.app](https://www.meetdoki.app/?utm_source=github).

## Launch film

<a href="https://x.com/meetdoki/status/2129221039653892153"><img src="video/doki-launch-film-cover.jpg" width="720" alt="Doki's launch film: Doki runs over and tells you when Claude is done"></a>

Watch it [on X](https://x.com/meetdoki/status/2129221039653892153) or download [`video/doki-launch-film.mp4`](video/doki-launch-film.mp4) (1 min, 720p).

## What Doki does

- **Agent alerts.** When a Claude Code, Codex, Cursor or Gemini CLI session finishes or needs your OK, the pet walks over with the project's name and one line on what changed, like *"shop finished: coupon codes work at checkout now"*. Click it to jump back to that Terminal or editor window.
- **Permission prompts first.** When Claude asks for permission or asks you a question, that alert goes to the front of the queue.
- **Notification summaries.** One short sentence sums up what's waiting in WhatsApp, Mail, Slack and any other app that shows a banner.
- **Away mode.** Step away and Doki saves everything up, then gives you one catch-up when you're back.
- **Read aloud.** Alerts can be spoken in your Mac's own voice.
- **Still a pet.** It naps, chases your mouse, taps along as you type, eats a fish when you plug in the charger and gets sad on low battery.

## Screenshots

<p>
  <img src="images/screenshots/1-claude-finished.png" width="49%" alt="Claude finished: the pet brings the news">
  <img src="images/screenshots/2-waiting-on-you.png" width="49%" alt="Waiting on you: a permission prompt jumps the queue">
</p>
<p>
  <img src="images/screenshots/3-clear-digest.png" width="49%" alt="A clear digest of the notifications you missed">
  <img src="images/screenshots/4-nine-pets.png" width="49%" alt="Choose your pet">
</p>
<p>
  <img src="images/screenshots/5-focus-mode.png" width="49%" alt="Focus mode">
  <img src="images/screenshots/6-private-by-design.png" width="49%" alt="Private by design">
</p>

## Meet the pets

| | Pet | Personality |
|---|---|---|
| <img src="images/pets/kiki.webp" width="64" alt="Doki the fox"> | **Doki the fox** (free) | The messenger. Runs over the second Claude is done. |
| <img src="images/pets/mango.webp" width="64" alt="Mango the bunny"> | **Mango the bunny** | The softie. Hops over with its ears trailing behind. |
| <img src="images/pets/bubu.webp" width="64" alt="Bubu the panda"> | **Bubu the panda** | The calm one. Sums up your whole afternoon in one go. |
| <img src="images/pets/boba.webp" width="64" alt="Boba the koala"> | **Boba the koala** | The barista. Brings you the news with a little wave. |
| <img src="images/pets/luma.webp" width="64" alt="Luma the owl"> | **Luma the owl** | The librarian. Waits until you're back, then tells you all of it. |
| <img src="images/pets/momo.webp" width="64" alt="Momo the bunny"> | **Momo the bunny** | The cheerleader. Gets hyped when you type fast. |
| <img src="images/pets/zippy.webp" width="64" alt="Zippy the pixel critter"> | **Zippy the pixel critter** | The tinkerer. Antennae light up when news comes in. |
| <img src="images/pets/zuzu.webp" width="64" alt="Zuzu the hedgehog"> | **Zuzu the hedgehog** | The live wire. Sparks fly off its quills at good news. |
| <img src="images/pets/pesto.webp" width="64" alt="Pesto the cat"> | **Pesto the cat** | The gardener. A blossom opens on its sprout at good news. |
| <img src="images/pets/nuggie.webp" width="64" alt="Nuggie the dino"> | **Nuggie the dino** | The little terror. Its eggshell hops off when it cheers. |

More about each one: [meetdoki.app/pets](https://www.meetdoki.app/pets)

## How it connects to Claude Code

Choose **Connect Claude Code…** in Doki's menu bar menu. Doki adds one small hook to `~/.claude/settings.json` for the Stop, Notification, UserPromptSubmit and SessionEnd events, and removes it again when you disconnect. The hook only talks to Doki on your own Mac (`127.0.0.1`) with a secret token and gives up after two seconds, so it can't slow Claude down.

## Privacy

No account, no tracking, no analytics in the app. Notification text stays in memory and is never saved. Summaries are written on your Mac by Apple Intelligence: no API key, nothing sent anywhere. Details: [meetdoki.app/privacy](https://www.meetdoki.app/privacy)

## Price and requirements

- **Free** with Doki the fox. Agent alerts are free for your first week after you connect an agent.
- **$6.99 once** keeps agent alerts on and unlocks all ten pets. No subscription, free updates, one license key per Mac.
- macOS 13 or later, Apple silicon and Intel. Summaries need macOS 26 with Apple Intelligence; without it, Doki shows the first sentence of each notification.
- A Mac App Store version is coming soon.

## Guides

- [How to get notified when Claude Code finishes on a Mac](https://www.meetdoki.app/claude-code-notifications)
- [Claude Code hooks explained: events, settings and five examples](https://www.meetdoki.app/claude-code-hooks)
- [Claude Code notification tools compared](https://www.meetdoki.app/claude-code-notification-tools)
- [How to run multiple Claude Code sessions in parallel](https://www.meetdoki.app/multiple-claude-code-sessions)
- [How to get a summary of missed notifications on Mac](https://www.meetdoki.app/mac-notification-summaries)
- [How to keep your Mac awake](https://www.meetdoki.app/keep-mac-awake)

## Stickers

Doki and friends as sticker packs: [sticker.ly/user/meetdoki](https://sticker.ly/user/meetdoki)

<p>
  <img src="images/stickers/zippy-kiki-ship-it.gif" width="160" alt="Zippy and Doki: ship it">
  <img src="images/stickers/kiki-pesto-works-on-my-machine.gif" width="160" alt="Doki and Pesto: works on my machine">
  <img src="images/stickers/luma-nuggie-its-a-feature.gif" width="160" alt="Luma and Nuggie: it's a feature">
  <img src="images/stickers/luma-zippy-3am-deploy.gif" width="160" alt="Luma and Zippy: 3am deploy">
</p>

All sticker GIFs are in [`images/stickers`](images/stickers).

## Find Doki on

- Website: [meetdoki.app](https://www.meetdoki.app/?utm_source=github)
- X: [@meetdoki](https://x.com/meetdoki)
- Product Hunt: [producthunt.com/products/doki](https://www.producthunt.com/products/doki)
- MacBase: [macbase.app](https://macbase.app/apps/doki-a-little-pet-for-your-mac-that-kee)
- DevHunt: [devhunt.org/tool/doki](https://devhunt.org/tool/doki)
- dopeApps: [dopeapps.org/apps/doki](https://dopeapps.org/apps/doki)

## Press kit

Everything in [`images/`](images) may be used to write about Doki: the app icon (`doki-icon.svg`), the social card (`og.png`), screenshots, pet portraits and stickers, plus the launch film in [`video/`](video). Please link to [meetdoki.app](https://www.meetdoki.app).

## About

Doki is made by Anjali Singh ([@anjalisinggh12](https://x.com/anjalisinggh12)) in India.

Questions, bugs or ideas: **support@meetdoki.app**, or open an [issue](https://github.com/Anjalisinggh/MeetDoki/issues) here.

---

© 2026 Doki. All rights reserved. See [LICENSE](LICENSE).
