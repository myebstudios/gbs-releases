<p align="center">
  <img src="https://myebstudios.github.io/gerer-build-studio-site/assets/studio-icon.png" width="84" height="84" alt="">
</p>

<h1 align="center">Gérer Build Studio</h1>

<p align="center">A desktop workspace for building your own team of AI Buddies.<br>
Give each Buddy a role and work together in rooms with shared tasks, files, and live previews.</p>

<p align="center">
  <a href="https://myebstudios.github.io/gerer-build-studio-site/">Official website</a> ·
  <a href="https://github.com/myebstudios/gbs-releases/releases">Releases and downloads</a>
</p>

## Download the alpha

The current prerelease is **v0.1.22 (Internal alpha · 2026-12-02)** for **Apple silicon Macs**. Open the release for the DMG installer, ARM64 ZIP archive, and `SHA256SUMS-0.1.22.txt`.

**[View the v0.1.22 release →](https://github.com/myebstudios/gbs-releases/releases/tag/v0.1.22)**

**Windows x64** testers stay on **[v0.1.21](https://github.com/myebstudios/gbs-releases/releases/tag/v0.1.21)**. v0.1.22 has no Windows installer.

> [!IMPORTANT]
> The Apple silicon alpha build is development-signed and unnotarized. macOS Gatekeeper may block it on other Macs.

## What’s new in v0.1.22

- **Permission modes:** Choose **Ask me**, **Trusted** or **Away** from the chip in any chat or room header. Spending and deleting still ask first unless you allow them. Manage everything you've always allowed in **Settings → Permissions**.
- **Shorter approval cards:** One plain sentence with **Allow**, **Deny** and **Always allow** for this chat, this room or everywhere, plus **Undo** for five seconds.
- **Questions and choices from Buddies:** Buddies can ask a short form or show options to pick from, including audio, video and images. Use **Skip** or **None of these** to move on.
- **Thinking selector:** Pick **Quick**, **Balanced**, **Thorough**, **Extra thorough** or **Maximum** next to the model picker. You only see the levels the chosen model supports.
- **On-device voice input:** Click the microphone and talk. Speech is transcribed on your computer after a one-time download (about 75 MB for the default **Fast** model).

See the release notes for the full list of changes and fixes.

## Updating Studio

- **On 0.1.17 or earlier?** Install `v0.1.22` (Apple silicon Mac) manually once to switch to the public update feed.
- **On 0.1.18 or 0.1.19?** Open **Settings → About & Updates → Check now**. Update checks work without a GitHub login; Studio detects the new version and opens the DMG link in your browser for manual installation.
- **On 0.1.20 or later?** Studio downloads new installers for your platform directly inside the app. On a Mac, open the downloaded installer and replace Studio in Applications to finish updating.

## Feedback

Send alpha feedback and bug reports to the Studio team. Include your Studio version, macOS version, and the steps that led to the problem.

This repository hosts published installers and the public update feed. The source code is private.
