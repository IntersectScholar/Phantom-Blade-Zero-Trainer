# Phantom‑Blade‑Zero‑Trainer
**Windows 10 / 11 only** – Unlimited health, resources & instant level‑ups for *Phantom Blade Zero*

---

## 📜 About this Trainer

`Phantom‑Blade‑Zero‑Trainer` is a lightweight, memory‑modifying utility that gives you **god‑mode health**, **infinite resources**, and **instant level‑up** capabilities in the single‑player Windows version of **Phantom Blade Zero**. No DLL injection, no anti‑cheat bypass – just clean, user‑mode reads/writes that work on any clean install of the game.

> **⚠️** This trainer is intended for **single‑player** use only. Using it in multiplayer or online environments is strictly prohibited and may result in bans.

---

## 🚀 Features

| Feature | Description |
|--------|-------------|
| **Unlimited Health** | Stay alive forever – the health value is locked at the maximum. |
| **Infinite Resources** | Gold, crystals, and crafting materials are set to an arbitrarily high value (you can edit the amount in the UI). |
| **Instant Level‑Up** | Press a button and the player’s experience is set to the next level threshold. |
| **One‑Click Toggle** | Enable/disable each cheat independently without restarting the game. |
| **Live Memory Viewer** | See the raw values being modified in real time. |
| **Zero‑Impact** | No file modifications; the trainer works entirely in RAM. |
| **Auto‑Detect Game Process** | Detects `PhantomBladeZero.exe` automatically and attaches when the game launches. |

---

## 📦 Download & Installation

| Platform | Action |
|----------|--------|
| **Windows (10/11)** | <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Installer-blue?style=for-the-badge&logo=windows" alt="Download Installer"></a> |
| **Portable ZIP** | <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Portable%20ZIP-green?style=for-the-badge&logo=windows" alt="Download ZIP"></a> |

*Both links point to the same release page – choose the installer for a guided setup or the ZIP for a portable version.*

---

## 🛠️ How to Use

1. **Run the trainer** – double‑click `PhantomBladeZeroTrainer.exe` (or the portable `Trainer.exe`).
2. **Start Phantom Blade Zero** – the trainer will automatically attach once the process appears.
3. **Toggle cheats** – use the on‑screen checkboxes or hotkeys (default: `F1`‑Health, `F2`‑Resources, `F3`‑Level‑Up).
4. **Adjust values** – for resources you can type a custom amount in the input field next to the checkbox.
5. **Enjoy** – the changes persist until you close the game or disable the cheat.

> **Tip:** Keep the trainer window open while playing; closing it will instantly revert all cheats.

---

## ⚙️ Technical Details

- **Language:** C# (.NET 6)
- **Memory Access:** `ReadProcessMemory` / `WriteProcessMemory` via Windows API
- **Offsets:** Dynamically resolved on first attach; compatible with the latest Steam/Origin builds (as of v1.2.0).
- **Safety:** No kernel drivers, no code injection – the trainer only reads/writes known static addresses.

---

## 📢 FAQ

**Q: Does this work on Windows 7?**
A: No. The trainer relies on APIs that are only guaranteed on Windows 10 and later.

**Q: My game crashes after enabling a cheat.**
A: Make sure you’re running the latest version of the game (v1.4.2 or newer). If the problem persists, open an issue with a crash dump.

**Q: Can I use this with mods installed?**
A: Generally yes, but mods that alter core gameplay data structures may shift memory offsets, breaking the trainer.

**Q: Is this detectable by anti‑cheat?**
A: The game’s single‑player mode does not ship with any anti‑cheat. The trainer works entirely in user space.

---

## 🤝 Contributing

Contributions are welcome! If you spot a bug, have a feature request, or want to add support for future game patches, please:

1. Fork the repo.
2. Create a feature/bug‑fix branch.
3. Submit a pull request with a clear description of your changes.

Please follow the existing coding style and include updated offsets in `Offsets.cs` if the game updates.

---

## 📜 License

This project is released under the **MIT License** – you are free to use, modify, and distribute it, provided you retain the original copyright notice.

---

## 📞 Support

- **Issues:** Open a GitHub issue for bugs or questions.
- **Discord:** Join the **Phantom Blade Zero Hackers** server (invite link in the repo Wiki).

Happy hacking, and may your blade never dull!

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```