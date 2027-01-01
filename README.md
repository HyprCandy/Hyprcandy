<div align="right">

**[📖 Wiki](Wiki/Home.md)**

</div>

# HyprCandy

Connect: [Discord Server](https://discord.gg/6rjN8DfyDn) / [Reddit](https://www.reddit.com/u/I-miruka/s/TOeCgRpby6) / [YouTube channel](https://youtube.com/@i.miruka?si=_kfocBTJ0ROm4JCD)

[🍬 Features](#hyprcandy-features) [🍬 Installation](#installation) [🍬 Screenshots](#screenshots) [📖 Wiki](Wiki/Home.md)

[HyprCandy](hyprcandy.vercel.app) is a stylish and functional Hyprland configuration cohesively themed through [matugen](https://github.com/InioX/matugen.git), [wallust](https://codeberg.org/explosion-mental/wallust.git) and [pywal](https://github.com/eylles/pywal16.git) with extra quality of life features.

---

## HyprCandy Features

| Feature | 🍬 HyprCandy |
|---|:---:|
| **System-wide theming** | Matugen+ Pywal + Wallust✅ |
| **Bar** | HyprCandy-bar with modular auto-hide in tri-island mode plus extensive configuation options |
| **Lockscreen** | Candylock: has notifications support, media-player, system-monitor(includes battery on mobile devices) & weather  |
| **Dock** | hyprcandy-dock: icon drag-to-rearrange + switcheroo-control for dGPU app launch + minize-wndow + trash |
| **App-launcher** | hyprcandy-launcher: package-handling + favorites & groups support + clipboard + icons + [SearXNG](https://github.com/searxng/searxng.git) websearch + agentic workspace|
| **HC Workspace** | Currently only Openrouter integration with local models integration planned + system files navigation including from external storage devices |
| **Control center** | system-wide customization + SSH support + user acc handling |
| **System monitor widget** |  ✅ |
| **Media player widget** |  ✅ |
| **Desktop icons** | icon drag-to-rearrange + target workspace dispatch + icon drag-to-rearrange support + all icons can be hidden |
| **Weather widget** | ✅ |
| **Quickshell overview** | (scrolling / dwindle / master / monocle) |
| **Live GTK4 & QT color reloads** on wallpaper change | ✅ |
| **SDDM based custom greeter** | ✅ |
| **Wallpaper picker** | Wallhaven + Bing integration✅ |
| **DE-Updates** | Authorized backend update - preserves user settings |

### 🍬 HyprCandy highlights
<!-- 
- **Advanced bars, panels & widgets** — richer panes launched from the advanced bar. 
-->
- **Dock & App-launcher**:
  - ****App-launcher [SearXNG](https://github.com/searxng/searxng.git) web-search**** preventing tracking and profiling plus a powerful coding workspaces. T
  - ****App-launcher workspace**** - agentic HyprCandy workspace (still evolving)
  - ****Switcheroo control****: Integrated for program launch on the discrete GPU on hybrid graphics devices.
  - ****Native package handling****: find programs directly in the app launcher `Packages` tab for installation, uninstall or updates as well as native `AppImages` setup support. 
  - both have advanced right-click popups handling various actions like specified workspace launches and the dock also supports app minimization (to hidden special workspace)
- **Workspace overview** in Quickshell that supports all window layouts including the new Hyprland scrolling
- **Live reloads** — bar, dock, panels, GTK4 & QT6 apps recolor without needing a relaunch when the wallpaper changes with matugen, wallust and pywal16 integration
- **Background sync** — your login screen always matches your desktop wallpaper and lock-screen
- **Candylock** — custom advanced lock-screen that supports notifications, live backgrounds, media-playback, weather and a system-monitor
- **Sartmenu Bluetooth** - with native file sharing support

---

## Installation

Download the latest **HyprCandy** ISO image directly from the mirror (`dl.hyprcandy.dpdns.org`):

### Download via CLI (`curl`)

```bash
# Download the latest ISO and checksum files
curl -fLO https://dl.hyprcandy.dpdns.org/cachyos-hyprcandy-latest.iso
curl -fLO https://dl.hyprcandy.dpdns.org/cachyos-hyprcandy-latest.iso.sha256

# Optional: SHA1 checksum & package list
curl -fLO https://dl.hyprcandy.dpdns.org/cachyos-hyprcandy-latest.iso.sha1
curl -fLO https://dl.hyprcandy.dpdns.org/cachyos-hyprcandy-latest.pkgs.txt
```

### Verify Checksum

```bash
sha256sum -c cachyos-hyprcandy-latest.iso.sha256
# Optional (if downloaded):
sha1sum -c cachyos-hyprcandy-latest.iso.sha1
```

### Direct Links

| File | Link |
|---|---|
| **ISO Image** | [cachyos-hyprcandy-latest.iso](https://dl.hyprcandy.dpdns.org/cachyos-hyprcandy-latest.iso) |
| **SHA256 Checksum** | [cachyos-hyprcandy-latest.iso.sha256](https://dl.hyprcandy.dpdns.org/cachyos-hyprcandy-latest.iso.sha256) |
| **SHA1 Checksum** | [cachyos-hyprcandy-latest.iso.sha1](https://dl.hyprcandy.dpdns.org/cachyos-hyprcandy-latest.iso.sha1) |
| **Package List** | [cachyos-hyprcandy-latest.pkgs.txt](https://dl.hyprcandy.dpdns.org/cachyos-hyprcandy-latest.pkgs.txt) |

Flash the ISO to a USB drive (e.g., Ventoy, Fedora Media Writer, or `dd`), boot from it, and run the installer. For a full walkthrough of the desktop, shortcuts, and settings, see the **[HyprCandy Wiki](Wiki/Home.md)**.


---

## Screenshots
***HyprCandy Latest***
<table>
  <tr>
    <th>SearXNG powered web-search</th>
    <th>HyprCandy workspace</th>
  </tr>
  <tr>
    <td><img width="683" alt="image" src="https://github.com/user-attachments/assets/0b8bef88-1b04-4329-b022-bb75f03a4c0f" /></td>
    <td><img width="683" alt="image" src="https://github.com/user-attachments/assets/eed8e257-5ec8-4701-8130-d27ac34daf8b" /></td>
  </tr>
  <tr>
    <th>Synched SDDM HC greeter</th>
    <th>Control-Center: GitHub accounts, SSH, VPN and more</th>
  </tr>
  <tr>
    <td><img width="638" alt="image" src="https://github.com/user-attachments/assets/3591abc0-906b-4a54-a98e-68c7ba0d3446" /></td>
    <td><img width="638" alt="image" src="https://github.com/user-attachments/assets/c31ce18f-2f55-4c47-b2cb-34bb14930601" /></td>
  </tr>
  <tr>
    <th>Window controls bar | Clean shell</th>
    <th>HC+ lock-screen</th>
  </tr>
  <tr>
    <td><img width="683" alt="image" src="https://github.com/user-attachments/assets/3153e057-d3e7-4c5c-8844-ffa4e87d0a68" /></td>
    <td><img width="683" alt="image" src="https://github.com/user-attachments/assets/59286717-1984-4067-9487-93d79525cb5d" /></td>
  </tr>
  <tr>
    <th>Walpaper picker</th>
    <th>Workspace overview</th>
  </tr>
  <tr>
     <td><img width="638" alt="image" src="https://github.com/user-attachments/assets/1327c8f6-0253-4639-aec6-3227a00c189d" /></td>
     <td><img width="638" alt="image" src="https://github.com/user-attachments/assets/47e5e6a3-3668-4a60-82ac-089c947f0820" /></td>
  </tr>
</table>

---

<!-- 
## 🎬 Video Showcase

<!-- 
  HOW TO ADD VIDEOS TO GITHUB MARKDOWN
  ─────────────────────────────────────
  GitHub supports .mp4 and .mov files uploaded directly via Issues/PRs.
  The resulting URL can then be used in any markdown file in the repo.

  STEPS:
  1. Open any Issue or Pull Request in your repo (you can create a throwaway
     draft PR or use an existing issue — the upload works even if you never submit).
  2. In the comment box, drag-and-drop your .mp4 file (max 10 MB for free accounts,
     100 MB for GitHub Pro — use a compressed clip for README showcases).
  3. Wait for the upload to finish. GitHub will insert a line like:
       https://github.com/user-attachments/assets/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
  4. Copy that URL and use it below with the video tag, like this:

  <video src="https://github.com/user-attachments/assets/YOUR-UUID-HERE" 
         width="1366" controls autoplay muted loop>
  </video>

  TIP — keep clips short and under 10 MB for best compatibility:
    ffmpeg -i input.mp4 -vf scale=1366:-2 -cfs v 0 -t 30 -an output.mp4
-->

## Support
➡ ❣️ If you use the free version and like my project, your [support](https://ko-fi.com/ianmking) is also appreciated ⬅
You can also grab bits and bops from the [main repo](https://github.com/HyprCandy/Hyprcandy.git) and help spread the word of this cohesive Hyprland setup 🙂.

---
