# Stress Monitor for Mac

A free Mac app that shows how hard your Mac is working and what is on it: a live stress gauge, where the disk
space goes, installed apps, running processes, Homebrew packages, startup items, and security settings, with a
plan for freeing space and a plain-language guide behind every row.

![Home page with the live stress gauge](screenshots/home.png)

## Download

**[Download Stress Monitor for Mac (beta)](../../releases/latest)**

Version 1.8.0 beta, about 35 MB. One file runs on every supported Mac, Apple silicon and Intel alike.

1. Open the downloaded disk image and double-click **Stress Monitor for Mac**. macOS asks whether to open an app
   downloaded from the internet: choose Open.
2. Choose **Install**. The app is installed on your Mac and opens from your Applications folder.
3. It then offers to move the installer to the Trash, since it is no longer needed.

You can also drag the app onto the Applications folder instead.

To uninstall it at any time, move it from the Applications folder to the Trash. Your saved reports and settings
stay in `~/Library/Application Support/Stress Monitor for Mac` until you delete that folder.

It needs macOS 12 or later and nothing else installed. The app is signed with an Apple Developer ID and
notarized by Apple.

## Why

Most Mac clean-up tools ask for trust: they decide what to delete and do it for you. This one takes the
opposite approach.

- **It only reads.** Nothing on your Mac is deleted, moved, or changed by a check, and nothing leaves the Mac.
- **It explains instead of acting.** Every row opens a short guide: what the item is, what you can do, what you
  should not do, and the exact command if you choose to act.
- **It remembers.** Each check is compared with the one before, so you see what grew, what was installed, and
  where the free space went.
- **It is honest about gaps.** Space that macOS would not let it measure is shown as unmeasured, not hidden.

## A look at the report

| | |
| --- | --- |
| ![Report overview](screenshots/report-overview.png) | ![Storage by folder](screenshots/report-storage.png) |
| ![Plan for freeing space](screenshots/report-free-up-space.png) | ![Changes since the last check](screenshots/report-changes.png) |

The screenshots are made from invented sample data, not from a real Mac.

## Privacy

- No account, no sign-in, and no tracking. The app does not connect to the internet; its window talks only to a
  small service of its own on the same Mac.
- Reports are saved on your Mac only. What you do with a report afterwards is your decision.
- macOS may ask permission before the app measures folders such as Documents, Downloads, or Music. Each request
  says why. Declining only leaves that folder unmeasured.
- The only files the app ever removes are its own: saved reports, when you remove them, and its installer, if you
  choose that after installing.

## Beta

This is a beta. Every feature is unlocked for six months from the day you first open the app. After that the
basic features keep working. To ask about the rest afterwards, write to
[shakhaowatdu@gmail.com](mailto:shakhaowatdu@gmail.com).

Feedback is very welcome, by email or as an [issue](../../issues) here. To report a security problem, please
write by email instead of opening an issue.

## License

The app is free to use under the [Stress Monitor for Mac Beta License Agreement](LICENSE.md). In short: use it
at no cost on your own Macs, at home or at work; do not sell, redistribute, modify, or reverse engineer it. The
source code is not published. Components from other projects are listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Designed and developed by MD Shakhaowat Hossain · © 2026 · [shakhaowat.com](https://shakhaowat.com) · shakhaowatdu@gmail.com

Mac and macOS are trademarks of Apple Inc. Stress Monitor for Mac is an independent product and is not
affiliated with or endorsed by Apple Inc.
