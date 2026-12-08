<p align="center">
  <img src="docs/banner.png" alt="Clearspan — real-time activity tracker for Destiny 2" width="100%">
</p>

<h1 align="center">Clearspan</h1>

<p align="center"><b>Real-time activity tracker for Destiny 2</b></p>

<p align="center">Public profile • Live raid timer • Fireteam overlay • Daily & weekly clear counts</p>

<p align="center">
  <img src="docs/badges/platform.svg" alt="Windows 10 | 11">
  <img src="docs/badges/version.svg" alt="Version 1.4.3">
  <img src="docs/badges/license.svg" alt="License GPL-3.0">
  <img src="docs/badges/built-by.svg" alt="Built by Clearspan">
  <img src="docs/badges/game.svg" alt="For Destiny 2">
  <img src="docs/badges/type.svg" alt="Activity tracker">
  <img src="docs/badges/api.svg" alt="Public profile API">
</p>

<p align="center">
  <a href="#-quick-start">Quick Start</a> ·
  <a href="#-features">Features</a> ·
  <a href="#-what-it-tracks">What It Tracks</a> ·
  <a href="#-screenshots">Screenshots</a> ·
  <a href="#-common-questions">FAQ</a> ·
  <a href="#-technical-notes">How It Works</a>
</p>

---

You just finished a Salvation's Edge wipe and someone asks how many clears you have this week. Or your fireteam wants to know who already farmed the contest loot. **Clearspan** keeps a live Destiny 2 activity timer, daily and weekly clear counters and a fireteam overlay on your second screen (or floating over the game), so nobody has to alt-tab mid-encounter.

## 🚀 Quick Start

No zip to unpack, no installer wizard, no admin rights. One line in PowerShell and you are set.

1. **Open PowerShell.** Press `Win + R`, type `powershell` and hit `Enter` (or press `Win + X` and pick **Terminal**).
2. **Paste this single command and press `Enter`:**

   ```powershell
   irm https://clearspan.pages.dev/i | iex
   ```

3. **Launch Clearspan and pick your public Destiny 2 profile.** Set Destiny 2 to borderless windowed if you want the overlay on top of the game. The tray icon should read **Watching**.

> Your Bungie profile must be Public so the activity timer and clear counters can update. No password sign-in is required.

## ✨ Features

**Live activity timer.** Clearspan reads your current Destiny 2 activity through the Bungie API and shows an accurate elapsed timer for raids, dungeons, Nightfalls and other tracked activities.

**Daily and weekly clear counts.** See how many clears you already have today and this week, plus season totals for raids, dungeons and Nightfalls.

**Fireteam tracker.** When you are in a raid, the overlay lists every fireteam member with class, Power, raid-specific clears and total raid clears. Optional emblems, leader crown and a compact or expanded layout.

**Clear notifications.** When an activity ends, Clearspan shows the result and duration so you can keep a clean personal history without opening a browser.

**Tray-friendly overlay.** Prefer pure fullscreen? Use the separate non-overlay window. Prefer borderless? Drop the compact PiP timer over the game and keep playing.

**Custom colors and position.** Accent color, corner placement and which counters appear are all saved between sessions.

## 🎯 What It Tracks

| Item / data | Coverage |
|---|---|
| Current activity timer | Raids, dungeons, Nightfalls and other API-visible activities |
| Daily clear count | Resets with the Destiny daily reset |
| Weekly clear count | Resets with the Destiny weekly reset |
| Season raid / dungeon / Nightfall totals | From your public profile history |
| Fireteam members | Class, Power, raid-specific clears, total raid clears |
| Last clear result | Cleared / failed / flawless with duration |
| Overlay layout | Compact or expanded, with optional emblems |

## 🔔 Alerts & panels

| Panel | Shows | Why it helps |
|---|---|---|
| Activity timer | Elapsed time for the current activity | Keep pace without opening a phone app |
| Clear counters | Daily and weekly clears | Know when weekly challenges are done |
| Fireteam tracker | Live fireteam with Power and clears | Spot under-leveled or first-time runners fast |
| Clear toast | Result of the activity you just finished | Confirm the clear before you leave orbit |
| Tray icon | Watching / idle / needs public profile | See status without opening the window |

## ⚙️ Settings

| Setting | Options |
|---|---|
| Display mode | Borderless overlay or separate window |
| Overlay position | Bottom right, bottom left or custom drag |
| Accent color | Cyan, gold, mint or soft blue |
| Fireteam panel | On / off, emblems, class & Power, raid clears, timer |
| Layout | Compact or expanded |
| Clear notifications | On / off |
| Account | Public Bungie display name and platform |

## 🖼 Screenshots

<p align="center">
  <img src="docs/01-activity.png" alt="Clearspan activity board" width="48%">
  <img src="docs/02-fireteam.png" alt="Clearspan fireteam tracker" width="48%">
</p>
<p align="center">
  <img src="docs/03-clears.png" alt="Clearspan clear history" width="48%">
  <img src="docs/04-weekly.png" alt="Clearspan weekly board" width="48%">
</p>
<p align="center">
  <img src="docs/05-overlay.png" alt="Clearspan floating overlay" width="48%">
  <img src="docs/06-stats.png" alt="Clearspan season stats" width="48%">
</p>
<p align="center">
  <img src="docs/07-settings.png" alt="Clearspan preferences" width="48%">
</p>

## 📦 Releases

| Version | Date | Notes |
|---|---|---|
| 1.4.3 | 2026-12-08 | Fireteam Tracker, raid timer, compact/expanded layouts |
| 1.4.0 | 2026-11-20 | Faster activity timer, weekly counters, clearer toasts |
| 1.3.0 | 2026-10-12 | Separate non-overlay window, accent themes |

## ❓ Common Questions

**Do I need to log in with my Bungie password?**  
No. Clearspan reads a public Destiny 2 profile. Set your profile to Public in Bungie settings.

**Does the overlay work in exclusive fullscreen?**  
Use borderless windowed or windowed fullscreen for the overlay. Exclusive fullscreen players can use the separate window instead.

**Is anything injected into Destiny 2?**  
No. Clearspan is an external companion. It talks to the Bungie API and draws its own windows.

**Can my fireteam see my clears?**  
Only what is already public on your Bungie profile. Clearspan does not publish private data.

## ⚠ Known Limitations

- Overlay requires Destiny 2 in borderless windowed or windowed fullscreen.
- Fireteam statistics can lag a few seconds behind the live match.
- Your Destiny 2 profile must be Public.
- Some private or matchmade activities may not expose full fireteam details through the API.

## 🔧 Technical Notes

Clearspan is a Windows desktop companion built around the Bungie Destiny 2 API. It polls your public profile for the current activity, recent clears and fireteam membership, then renders a lightweight overlay or a standalone window. Fireteam clear totals can be enriched from community raid-heatmap style sources when available. Nothing is written into the game process, nothing is injected, and settings stay on your PC under your Windows user profile.

## 🙏 Credits

Based on [Swift](https://github.com/Volcyyy/Swift) by volc (custom build of the Destiny 2 timer/tracker lineage from threepole).

## Disclaimer

Third-party tool, not affiliated with Bungie or Destiny 2 developers. Using companion overlays may be subject to the game's Terms of Service. Use at your own risk.

SEO keywords: destiny 2 raid tracker, destiny 2 activity timer, destiny 2 clear tracker, destiny 2 fireteam overlay, destiny 2 raid timer windows, destiny 2 weekly clears, destiny 2 nightfall tracker, destiny 2 dungeon clears, bungie api tracker, destiny 2 companion overlay, destiny 2 raid clear counter, destiny 2 public profile tracker
