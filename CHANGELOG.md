# SiteBlocker for Mac: Changelog

All notable changes to SiteBlocker, the free website blocker for macOS. Downloads are on the [Releases page](https://github.com/newsyoga/siteblocker/releases).

## 1.5.0 (2026-12-20)

**Password on Start, one-click updates.**

- **Start focusing asks for a password**: set one so Fokus sticks, or choose **Start without password**. Your last password is filled in for you, and every password box has an eye button to show what you type.
- **Turning Fokus off also removes the password**, so the next Start asks again.
- **Forgot your password?** Every password box has a **Forgot password?** link: email support@productify.online and we'll help you unlock Fokus.
- **A clear "Fokus is on" message** after Start: blocking can take up to 15 minutes to reach every site, and you should quit your browser completely (⌘Q) and open it again.
- **Automatic update check**: Fokus checks for new versions every day and updates with one click (only installs updates signed by Productify).
- **Adult content is selected by default** the first time you open Fokus (you can untick it).
- **Anonymous usage count**: Fokus sends one anonymous "still in use" signal a day (app and macOS version, via TelemetryDeck) so we know how many people use it. Never your sites, apps or settings. Turn it off in About.
- Upgrading keeps your blocked sites, apps and settings. Click **Update helper** once.

## 1.4.1 (2026-12-17)

**Fokus is now notarized by Apple.**

- Signed with an Apple Developer ID and notarized by Apple, so macOS opens it straight away: no more "Apple could not verify Fokus" warning and no trip to Privacy & Security → Open Anyway.
- No other changes from 1.4.0. Upgrading keeps all your settings. Click **Update helper** once (with your password if you set one).

## 1.4.0 (2026-12-12)

**SiteBlocker for Mac is now Fokus**, a focus app for doing your best work. Website: https://productify.online/fokus/

- New name, icon and colours. The download is now `Fokus.dmg` (the old `SiteBlocker.dmg` link still works and gives the same app).
- First screen asks **What pulls you out of focus?** and adds two new groups: **News** (Google News, CNN, BBC, NYTimes, Times of India, Hacker News…) and **Games** (Chess.com, Roblox, Steam, Epic Games, Poki, CrazyGames…).
- **Start focusing** starts blocking; the dashboard says **Focus mode is on**.
- Adult content stays available as an optional card, off unless you tick it.
- Upgrading keeps all your blocked sites, apps, free time, settings and password. When Fokus first opens, it quits the old SiteBlocker app and moves it to the Trash. Click **Update helper** once (with your password if you set one).

## 1.3.0 (2026-12-11)

**Block apps too.**

- New **Apps** card on the first screen and a **Blocked apps** page: tick games, chat and streaming apps (Steam, Discord, WhatsApp, Messages, Music, TV…). While blocking is on, SiteBlocker closes them whenever they open.
- Lists your own apps and macOS's built-in apps, with icons and a search box; **Choose an app…** adds apps from anywhere.
- Apps are matched by their identity, not their name, so renaming or moving an app doesn't get around the block; an app's helper processes are closed too.
- Same rules as websites: blocking an app needs no password, unblocking one does, and pause, free time and Turn off apply to apps.
- **Recently closed** shows which apps SiteBlocker closed and when.
- Finder, the Dock, System Settings and SiteBlocker itself can never be blocked, so you can't lock yourself out.
- You can now start blocking with only apps chosen.
- Fix: right after an update the app could briefly think the helper had stopped and offer a reinstall that the password lock refused. It now checks again first, and **Restart helper** restarts the helper without replacing its files, so it works while locked.

## 1.2.0 (2026-12-10)

First public release.

- Block any website system-wide, in every browser and app on your Mac.
- Ready-made groups for **social media** and **video streaming**, with per-site choice and your own additions.
- **Adult content filter** with over 1 million domains (all subdomains blocked) and family-safe encrypted DNS.
- **Password lock** with protected files and a growing wait after wrong attempts.
- **Weekly free time**: breaks such as 1 hour on Saturday and Sunday, whenever you choose or at a set time.
- Pause for 15 minutes, 1 hour or 4 hours; turn blocking off and on.
- Blocks take effect within seconds; open browser connections to newly blocked sites are cut.
- Menu bar app with status, quick add, pause and free time.
- Blocking starts at boot and keeps running when the app is closed.
- Universal app for Apple Silicon and Intel, macOS 13 Ventura or newer.
