# GameGit

![Your files stay in the building. GameGit sends them straight from PC to PC on your own network.](building.png)

**Send game projects and big files to each other without putting them on the internet.** When your PCs share a network, at the office or at home, files go straight from one PC to the other. There's no cloud, no upload and no account.

Free, for Windows 10 and 11. Alone, with a few friends, or as a studio.

## [Download GameGit 1.2.8](https://github.com/LelacoDev/GameGit-updates/raw/updates/GameGit-Setup.exe)

## Made to stay inside your building

One PC holds the shared project. Everyone else on your network gets their files directly from that PC.

| | |
|---|---|
| **Straight from PC to PC** | Your files don't pass through a server of ours or anyone else's. If the internet goes down, sharing on your network keeps working. |
| **Closed to the outside** | Connections over the internet are off until the host turns them on. While they're off, the host's PC only accepts connections from private network addresses. |
| **Encrypted inside your network too** | Files are encrypted twice on the way, so someone listening on the Wi-Fi can't read them. |
| **You choose who gets in** | An invite code works once and lasts 24 hours. The host compares a code on both screens before letting a computer in. |
| **Checked before it's accepted** | New work waits on the host's PC until the host approves it, unless they marked the sender as trusted. Programs are refused unless the host allows them, and Windows Security scans the files. |
| **You keep the records** | The host's PC lists who connected and which files were sent or downloaded. We can't see it. |

GameGit also keeps every version of your project. You can switch branches, compare, undo and go back without knowing Git, and all of that works without internet.

![A project's history in GameGit, with branches drawn as a river](river.jpg)

## What can still use the internet

Your files stay on your network, but these parts of GameGit can go online:

- **Updates:** GameGit looks for a new version on GitHub twice a day. Turn it off under **Settings > Updates** and open update files by hand instead.
- **The installer:** it downloads Git, Git LFS or Microsoft WebView2 if one is missing. For a PC without internet, install those three first.
- **What you turn on yourself:** connections over the internet, a project on GitHub, or an AI app. An AI app sends what it reads to the company behind it.
- **Windows:** WebView2, which draws GameGit's window, and Windows Security follow your Windows settings for what they send to Microsoft.

[Privacy](Privacy.txt) has the full list.

## For the person who runs the network

- The host's PC listens on TCP port 47823, or the next free one if that's taken. Its firewall has to let the other PCs in.
- Private IPv4 addresses are accepted: 10.x.x.x, 172.16.x.x to 172.31.x.x and 192.168.x.x. Different parts of a building work if your network lets them reach the host's PC. Guest Wi-Fi often blocks that.
- The host's PC has to be on to share. Point its backup folder at another drive.
- **Try it with a small group first.** GameGit is new. So far it's been used by a small team, and no outside security company has checked it yet.

## Install

1. Open **GameGit-Setup.exe** and press **Install**.
2. Windows may say **Windows protected your PC**, because the installer doesn't have a paid certificate. If you downloaded it from this page, choose **More info**, then **Run anyway**.
3. Got an invite? In GameGit, choose **Add a project**, then **Join with an invite code**.

**Working from different places?** The host picks **Somewhere else** when making an invite code. Files then go through a small server that passes them on scrambled. It can't read them and doesn't store them.

GameGit asks before installing a new version, and refuses anything that isn't signed by its developers. To remove it, use Windows' list of installed apps. Your projects stay.

By installing GameGit you agree to its [license](License.txt).

## Support GameGit

GameGit is free, and its maker pays for it. [Donations](https://ko-fi.com/lelaco) help pay for a security check by someone independent, and for connecting between different places. You get nothing extra for it.

GameGit's code is private. If you check software for security, or think the code should be public, [you can ask](https://github.com/LelacoDev/GameGit-updates/issues). Everyone can read what you write there.

<details><summary>Check your download</summary>

SHA-256 of GameGit-Setup.exe 1.2.8:

`00dd09995ebaf5b674ecc7b9311689e0bcf4cd19e56636235879c410d62239d1`

GameGit.ggup is the update package that GameGit downloads by itself.
</details>
