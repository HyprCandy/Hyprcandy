[Home](Home.md) › **Updates**

# Updates

The **Updates** bar module and popup manage both **OS packages** (official repositories, AUR, Flatpak, Cargo, agent Python dependencies) and **HyprCandy+ dotfiles** in one unified view.

---

## Bar Indicator

- **Up to date:** Solid package icon.
- **Updates available:** Highlighted icon with a small download badge.
- **Scanning:** Spinning icon while checking in the background (skipped automatically while offline or while a game is running).
- **Left-click:** Opens the Updates popup.

---

## Updates Popup

The popup displays a single merged header:

- **`Up To Date`** — shown when neither OS nor HC+ updates are pending. A subtle re-run arrow (`↻`) lets you trigger a manual sync at any time.
- **`Updates Available`** — displays whichever details apply:
  - OS package counts (`Official`, `AUR`, `Flatpak`).
  - HC+ commit summary when dotfiles have changed.
- **`Update` button** — runs everything available inside a single floating terminal window:
  - **Both OS + HC+ available:** Runs the OS upgrade first, then immediately continues into the HC+ sync in the same terminal.
  - **OS only:** Runs the OS upgrade, closes the popup, and rescans.
  - **HC+ only:** Syncs HC+ dotfiles, refreshes the web proxy setup if opted in, recolors the desktop from your current wallpaper, shows the update notification, closes the popup, and rescans.
- **Single authorization prompt:** Elevated operations use `pkexec` (polkit). User-owned tools (`paru`/`yay`, `cargo`, `uv`, user Flatpaks) target your user account instead of root.
- **Reload safety:** The updater terminal runs detached, so a Quickshell reload triggered by updated files never interrupts the active update.

### Package Database Sync

If a fresh system has no pacman sync database yet, a **`Sync missing package db`** button appears inside the popup. While another pacman transaction or sync is active, the update button temporarily shows **`Syncing …`** until it clears.

### Optional: Clear Pacman Cache

The bottom section provides a one-click **`Clear Cache`** button (optional) that frees disk space by clearing cached packages. It is disabled while an update or database sync is already running.

---

**← Prev:** [Navigation & Keybinds](Navigation-and-Keybinds.md) · **Next →** [Bar](Bar/README.md)
