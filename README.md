<img src="images/icon.png" width="80" alt="TeamAI Desk icon">

# TeamAI Desk

**See your AI conversation together with your coworkers.** TeamAI Desk is a free Windows program that runs the Claude Code and Codex on your PC from one chat screen, and lets you invite friends to follow the conversation live.

![A shared conversation: a friend comments and makes a suggestion next to the AI's answer](images/room-host.png)

**[Download for Windows](#download)** · [User guides](../../releases/latest) · [Changes](CHANGELOG.md)

## What you can do

**Work on an AI conversation together.** Friends see the questions and answers as they appear and can comment or make suggestions. The AI doesn't read what they write unless you send it yourself. Friends can also ask **their own** AI, signed in with their own account, and share the answer.

![A friend's screen: asking their own AI about the shared conversation](images/room-guest.png)

**Use Claude and Codex from one screen.** Each tab is a separate conversation. Choose the AI, model and effort, attach files or paste a screenshot, and let the AI work on the files in a folder you choose. If you switch from one AI to the other, TeamAI Desk hands over a summary of the work so far.

![The main screen with a conversation list, tabs and an answer](images/main.png)

**Look after remote PCs.** See the status of several PCs at once, get a warning when something is wrong, and control their screens. Remote PCs are connected over SSH and need a one-time setup. The small program on the remote PC is in Korean only for now.

![Remote monitoring: the status of three PCs](images/monitor.png)

There is more in the user guide: an Android phone screen, multi-step templates, rules and skill packs.

## Good to know

- **Free.** You need your own Claude or ChatGPT account, and its usage and cost follow your plan.
- **Windows 10 / 11 (64-bit) only.**
- **The source code isn't public, and the program isn't signed yet.** Windows can show a warning the first time. You can check your download with `SHA256SUMS.txt`.
- **Your questions, and the files the AI reads, go to Anthropic (Claude) or OpenAI (Codex)** to create the answer, just as when you use those programs directly.
- **TeamAI Desk stores conversations only on your PC.** Friends receive only what you share or invite them to, and it is encrypted so that only the receiving PC can open it. Sign-in information is never sent.
- **Friends connect directly on the same network or VPN.** Elsewhere, choose a shared folder that both of you can open, such as Google Drive.

## Use at your own risk

TeamAI Desk is provided "as is", without warranty of any kind. To the extent permitted by law, the developer is not liable for any damage or loss from using it, including lost or changed files, problems on remote PCs, and AI usage costs.

AI can make mistakes, and it can change files in the folder you choose. Back up important files and check the results before you rely on them.

## Download

**[Download the installer: TeamAI-Desk_1.1.3_Setup.exe](../../releases/download/v1.1.3/TeamAI-Desk_1.1.3_Setup.exe)** (Windows 10 / 11, 64-bit)

[User guides and all versions](../../releases) · [Changes](CHANGELOG.md)

| File | Contents |
|---|---|
| `TeamAI-Desk_<version>_Setup.exe` | The installer. It includes the program and user guides, so it is the only file you need. |
| `TeamAI-Desk_<version>_UserGuide_EN.pdf` | User guide (English) |
| `TeamAI-Desk_<version>_UserGuide_KO.pdf` | User guide (Korean) |
| `SHA256SUMS.txt` | Checksums for verifying the files |

GitHub adds the "Source code" files automatically. They contain only the text of these pages, not the program or its source code, so you don't need them.

## Get started

1. Run `TeamAI-Desk_<version>_Setup.exe`. It installs for your account only, so administrator rights aren't needed.
2. If "Windows protected your PC" appears, click [More info] → [Run anyway]. It can appear because the program isn't signed.
3. Read and accept the terms of use, follow the steps and click [Finish]. From then on, open **TeamAI Desk** from the Start menu.
4. The program opens in Korean. To switch, click [설정] at the top right, scroll to the bottom and choose **English**.
5. Install Claude or Codex as the screen suggests, and sign in **with your own account**.

You need Windows 10 / 11 (64-bit), an internet connection, and a Claude or ChatGPT account.

## Update

Close the program and run the new installer. It installs over the old version, and conversations and settings are kept. The current version is at the bottom of [Settings].

If you used the earlier zip version, just run the installer. You can then delete the old unzipped folder.

## Remove

Close the program, then uninstall **TeamAI Desk** in Windows Settings → Apps → Installed apps. Conversations and settings stay in `%APPDATA%\ClaudeCli`.

## Questions and problems

Write in [Issues](../../issues), in English or Korean. Issues are public, so leave out passwords, addresses and company information.

---

TeamAI Desk is a separate program that runs the Claude Code and Codex you installed. It is not made or endorsed by Anthropic or OpenAI. Claude, Claude Code, Codex and ChatGPT are trademarks of their owners. Open source components are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
