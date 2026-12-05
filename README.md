# PHOSPHOR

A small always-on-top widget for Windows that shows what's coming up from your email: calendar invites, starred mail and iCloud reminders. It beeps and flashes before each event.

![PHOSPHOR showing upcoming events, a reminder 11 minutes before a meeting, and a task being checked off](screenshot.png)

## Download

**[Download Phosphor.exe](https://github.com/othniel-Anthony/phosphor-releases/releases/latest/download/Phosphor.exe)** for Windows. It runs as it is: no installer needed to try it.

The app isn't code-signed, so Windows may show *"Windows protected your PC"* the first time. Click **More info**, then **Run anyway**.

## Sign in

You can add as many accounts as you like.

- **iCloud:** click **Sign in to iCloud** and use your Apple ID with your normal password, then the 6-digit code Apple shows on your iPhone or Mac. PHOSPHOR reads iCloud Calendar and Reminders.
- **Gmail:** your address and a Google *app password*. The sign-in window links to the page where you make one; Google only offers app passwords once 2-Step Verification is on.
- **Other email:** any mailbox that allows IMAP sign-in with a password or app password. Leave *Mail server* blank to let PHOSPHOR work it out, or type it in (for example `imap.example.com`).

## Using it

- **Events:** calendar invites in your inboxes, plus iCloud Calendar, for the next 14 days. 15 minutes before each one it beeps and the title bar flashes. Under **⚙ > Reminders** you choose which email accounts do that; the others' events still show, quietly.
- **Tasks:** your starred (flagged) emails and iCloud reminders. Click a task's `[ ]` box to check it off: the star comes off the email, or the reminder is marked completed.
- **Move and resize:** drag the widget to move it; drag either bottom corner to resize. It remembers both.
- **Settings:** the **⚙** button at the top right opens the menu: refresh, add or sign out of accounts, Reminders, themes (Retro green, Retro red, Windows 11, Material You), start with Windows, and the version you have.

## Install

Click **⚙** and choose **Install on this PC...** It installs for your Windows user only (no admin rights needed), adds a Start menu shortcut, and can start whenever you sign in to Windows.

## Updates

Each time PHOSPHOR starts, it checks this page for a newer version and asks before updating. The download is checked against GitHub's checksum before it replaces anything, and your accounts and settings carry over.

## Privacy

- Passwords are kept in Windows Credential Manager on your PC, never in a file.
- PHOSPHOR talks only to your mail servers, Apple (for iCloud) and GitHub (to check for updates). There's no PHOSPHOR account, server or tracking.
- It never deletes or sends email, and reading doesn't mark anything as read. Checking off a task only removes its star.

## Uninstall

**Settings > Apps > Installed apps > PHOSPHOR > Uninstall.** This also removes the accounts and passwords it saved and its settings. Your email itself isn't touched.

---

The source code is private; this repository only hosts the downloads.
