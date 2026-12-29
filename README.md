<div align="center">

<img src="pictures/banner.png" alt="deeluss fisch macro v5.3, free, for every rod" width="100%">

<br>

<a href="https://github.com/deeluss/deeluss-fisch-macro/releases/latest"><img src="https://img.shields.io/github/v/release/deeluss/deeluss-fisch-macro?style=for-the-badge&label=version&labelColor=121214&color=e0e0e4" alt="Newest version"></a>
<a href="https://github.com/deeluss/deeluss-fisch-macro/releases"><img src="https://img.shields.io/github/downloads/deeluss/deeluss-fisch-macro/total?style=for-the-badge&label=downloads&labelColor=121214&color=e0e0e4" alt="Downloads"></a>
<img src="https://img.shields.io/badge/windows-10%20and%2011-e0e0e4?style=for-the-badge&labelColor=121214" alt="Windows 10 and 11">
<img src="https://img.shields.io/badge/price-free-e0e0e4?style=for-the-badge&labelColor=121214" alt="Free">
<a href="https://discord.gg/rhvtU9v3BW"><img src="https://img.shields.io/badge/discord-join-e0e0e4?style=for-the-badge&logo=discord&logoColor=white&labelColor=121214" alt="Join the Discord"></a>

### It casts, shakes, reels, parries and switches bait. You press F6.

**[Download](https://github.com/deeluss/deeluss-fisch-macro/releases/latest)** &nbsp;┃&nbsp; **[First start](#first-start)** &nbsp;┃&nbsp; **[Pictures](#pictures)** &nbsp;┃&nbsp; **[Is it safe?](#is-it-safe)** &nbsp;┃&nbsp; **[Questions](#questions)** &nbsp;┃&nbsp; **[Discord](https://discord.gg/rhvtU9v3BW)**

</div>

---

## What it does

| Feature | What you get |
|---|---|
| **Every rod** | Reads the rod's name from your hotbar, or you pick it from the list |
| **Rod minigames** | Plays them for you, like the Oppressor's right click parry |
| **Shake** | Answers the button if it shows up, and carries on if it doesn't |
| **Five baits** | When one runs out, it equips the next bait on your list |
| **Overlay** | Hours, fish caught, fish lost and more in the top left corner |
| **Simulation** | Forecasts a session with the Oppressor before you fish it |
| **Discord updates** | Optional messages to your own Discord, for example on a disconnect |

## First start

The macro opens on its Setup guide.

1. **Choose your rod.** Type its name and pick it from the list, or leave it on Auto.
2. **Set your rod slot.** The number your rod is on in the hotbar.
3. **Set your Equipment Bag slot.** The number the Equipment Bag is on. The macro opens it to change your bait.
4. **Choose your baits** (optional), and switch on "New Equipment Tab Style" in Fisch's settings.
5. **Get in position.** Hold your rod, face open water and keep the whole reel visible.
6. **Press F6** to start, and **F6** again to pause.

## Pictures

<div align="center">

| Setup guide | Rod |
|:---:|:---:|
| <img src="pictures/setup-guide.png" alt="The Setup guide page"> | <img src="pictures/rod.png" alt="The Rod page"> |
| **Bait** | **Simulation** |
| <img src="pictures/bait.png" alt="The Bait page"> | <img src="pictures/simulation.png" alt="The Simulation page"> |

<img src="pictures/overlay.png" alt="The overlay, with example numbers" width="100%">

</div>

## Is it safe?

- It looks at the screen and presses keys and mouse buttons. It does not touch the game's files or memory.
- It never asks for your Roblox password or cookie.
- It only goes online for Discord alerts, and only if you set them up.

**What virus scanners say about v5.2** (December 27, 2026)

We didn't scan v5.3 again. It only changes the macro's own code, everything else in the file is the same. You can scan it yourself on any of these sites.

| Scanner | Result |
|---|---|
| [VirusTotal](https://www.virustotal.com/gui/file/fe29d8b3337383ee52e10b3aa019da9b8645e11df71572db51fa78660d3ba6d1) | 4 of 68 flag it: Microsoft, Bkav Pro, DeepInstinct and SecureAge |
| [Jotti](https://virusscan.jotti.org/en-US/filescanjob/76g132ta9m) | 0 of 13 found anything |
| [Kaspersky](https://opentip.kaspersky.com/FE29D8B3337383EE52E10B3AA019DA9B8645E11DF71572DB51FA78660D3BA6D1/) | Clean, 0 suspicious activities |

### Why does VirusTotal flag it?

We believe these four are false alarms. None of them names something bad that the macro does. Most likely they react to how the file looks and what a macro has to do:

| What a scanner sees | Why the macro is like that |
|---|---|
| **One .exe that unpacks itself** into a temporary folder when it starts | It's written in Python and packed with PyInstaller, so you don't have to install anything. That is [how PyInstaller works](https://pyinstaller.org/en/stable/operating-mode.html). Bad programs are packed with it too, so [false alarms are a known problem](https://github.com/pyinstaller/pyinstaller/blob/develop/.github/ISSUE_TEMPLATE/antivirus.md) |
| **No signature** | A certificate costs money, and this macro is free |
| **It watches the screen** | It has to see the reel, the SHAKE button and the parry |
| **It presses keys and mouse buttons, and notices F6** | That is how it fishes, and how you start and pause it |
| **It can send messages to Discord** | Only the optional alerts, and only if you set them up |
| **A new file that hardly anyone has** | v5.3 was just released |

Microsoft's name for it is `Trojan:Win32/Wacatac.B!ml`. The "ml" stands for machine learning: a computer model guessed that the file looks like a trojan. It isn't a match with a known virus.

**What we checked:** we took the finished .exe apart and compared every piece. All of it is our own code or the official, unchanged Python and PyInstaller files. Nothing else is in there.

**What that means for you:** no scanner can prove that a program is safe, so look at the reports yourself. Windows may block the file. Never turn off your antivirus for it. If you're not sure, don't run it.

### Check that you have the real file

This is the SHA-256 of v5.3:

```
84a2556ac649a6db3edf25503b2e55727dbc7ed5e61c15ef6684db721ef6bca7
```

To see the SHA-256 of your copy, open PowerShell in your Downloads folder and run:

```powershell
Get-FileHash .\deeluss-fisch-macro-v5.3.exe
```

## Questions

<details>
<summary><b>Can I use my PC while it runs?</b></summary>
<br>
No. Roblox must be in front, because the macro looks at the screen and uses your mouse and keyboard.
</details>

<details>
<summary><b>Was it tested with every rod?</b></summary>
<br>
These were tested in the real game: Oppressor, Flimsy Rod, Evil Pitchfork, Rod of the Depths, Rainbow Cluster Rod, Luminescent Oath and Cerulean Fang Rod. Other rods were tested in a simulation, so tell us if yours acts up. The Noiseform got a fix in v5.3 that nobody has tried with the real rod yet.
</details>

<details>
<summary><b>A fish was counted as lost, but I got it</b></summary>
<br>
A known problem with some rods. Only the numbers are affected, not the fishing.
</details>

<details>
<summary><b>Can I get banned?</b></summary>
<br>
Macros may break the rules of Roblox or Fisch, and nobody can promise you that nothing happens. You use it at your own risk.
</details>

---

<div align="center">

### Need help?

If you encounter an error or have more questions, **[join the Discord](https://discord.gg/rhvtU9v3BW)**.

<a href="https://discord.gg/rhvtU9v3BW"><img src="https://img.shields.io/badge/join%20the%20discord-e0e0e4?style=for-the-badge&logo=discord&logoColor=121214" alt="Join the Discord"></a>

<br>

<sub>Made by fans. Not affiliated with Roblox or Fisch.</sub>
</div>
