# GameGit

![Send files across the building or across the country. In the same building they go from PC to PC and never online. In different places they're encrypted all the way, through a meeting point that can't read them.](sharing.png)

**Send game projects and big files to your team, wherever they are.** In the same building, files go from PC to PC and never touch the internet. In different places, they travel encrypted through a small server that can't read them. There's no cloud storage to pay for and no account.

Free, for Windows 10 and 11. Alone, with a few friends, or as a studio.

## [Download GameGit 1.2.8](https://github.com/LelacoDev/GameGit-updates/raw/updates/GameGit-Setup.exe)

## Two ways to share

One of your PCs holds the shared project, and everyone gets their files from it.

| | In the same building | In different places |
|---|---|---|
| **How files travel** | Straight from PC to PC on your own network | Through the meeting point, a small server that connects your PCs |
| **Do they go online?** | **Never** | Yes, encrypted twice. The meeting point has no key and doesn't store your files |
| **Without internet** | Keeps working | Needs internet on both sides |
| **To set it up** | Send an invite code | Pick **Somewhere else** when you make the code. Nothing changes on your router |
| **Good for** | Offices, studios, schools, and work that has to stay inside | Remote teams, and friends in another city |

**You can use both for one project.** Connections over the internet are off until the host turns them on. If files must never go online, leave them off. Once they're on, PCs in the same building can end up using the meeting point too, still encrypted.

## Safe either way

| | |
|---|---|
| **You choose who gets in** | An invite code works once and lasts 24 hours. The host compares a code on both screens before letting a computer in. |
| **Encrypted twice** | On your own Wi-Fi as well as over the internet. Each PC has its own key for every project, kept in its security chip if it has one. |
| **Closed to strangers** | Your PC never opens a door to the internet. Without an invite or a ticket from an earlier visit, a stranger gets no answer. |
| **Checked before it's accepted** | New work waits on the host's PC until the host approves it, unless they marked the sender as trusted. Programs are refused unless the host allows them, and Windows Security scans the files. |
| **You keep the records** | The host's PC lists who connected and which files were sent or downloaded. We can't see it. |

## Every version, kept

You can switch branches, compare, undo and go back without knowing Git, and all of that works without internet.

![A project's history in GameGit, with branches drawn as a river](river.jpg)

## What can still use the internet

If you only share inside your building, your files stay on your network. These parts of GameGit can still go online:

- **Updates:** GameGit looks for a new version on GitHub twice a day. Turn it off under **Settings > Updates** and open update files by hand instead.
- **The installer:** it downloads Git, Git LFS or Microsoft WebView2 if one is missing. For a PC without internet, install those three first.
- **What you turn on yourself:** connections over the internet, a project on GitHub, or an AI app. The meeting point sees both internet addresses, when you connect and how much you send, and doesn't save them. An AI app sends what it reads to the company behind it.
- **Windows:** WebView2, which draws GameGit's window, and Windows Security follow your Windows settings for what they send to Microsoft.

[Privacy](Privacy.txt) has the full list.

## For the person who runs the network

- The host's PC listens on TCP port 47823, or the next free one if that's taken. Its firewall has to let the other PCs in.
- Private IPv4 addresses are accepted: 10.x.x.x, 172.16.x.x to 172.31.x.x and 192.168.x.x. Different parts of a building work if your network lets them reach the host's PC. Guest Wi-Fi often blocks that.
- Between different places, both PCs only connect outward, over HTTPS. No port has to be opened to the internet. All teams share the free server's daily limit.
- The host's PC has to be on to share. Point its backup folder at another drive.
- **Try it with a small group first.** GameGit is new. So far it's been used by a small team, and no outside security company has checked it yet.

## Install

1. Open **GameGit-Setup.exe** and press **Install**.
2. Windows may say **Windows protected your PC**, because the installer doesn't have a paid certificate. If you downloaded it from this page, choose **More info**, then **Run anyway**.
3. Got an invite? In GameGit, choose **Add a project**, then **Join with an invite code**.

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
