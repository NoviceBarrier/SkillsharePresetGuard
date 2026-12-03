# SkillsharePresetGuard

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0f766e?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-0284c7?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-db2777?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-d97706?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-b45309?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
</div>

<div align="center">
 <a href="https://github.com/NoviceBarrier/SkillsharePresetGuard/releases/latest"><img src="https://img.shields.io/github/v/release/NoviceBarrier/SkillsharePresetGuard?style=flat-square&label=Release&color=blue" alt="Latest Release"></a>
 <a href="https://github.com/NoviceBarrier/SkillsharePresetGuard/blob/main/LICENSE"><img src="https://img.shields.io/github/license/NoviceBarrier/SkillsharePresetGuard?style=flat-square&label=License&color=green" alt="License"></a>
 <a href="https://github.com/NoviceBarrier/SkillsharePresetGuard"><img src="https://img.shields.io/github/stars/NoviceBarrier/SkillsharePresetGuard?style=flat-square&label=Stars&color=orange" alt="Stars"></a>
</div>

SkillsharePresetGuard is a lightweight desktop utility that lets you back up, sync, and restore your Skillshare playback presets across multiple Windows machines. Whether you’re juggling several learning devices or simply want a safety net against accidental loss, this tool keeps your settings in a single, encrypted cloud‑backed vault.

---

## Why Your Presets Matter

Skillshare’s playback presets (volume levels, subtitles, playback speed, etc.) are stored locally and can be lost if you reinstall or migrate devices. With SkillsharePresetGuard you:

- **Encrypt** the entire preset bundle before upload, so only you can decrypt it.
- **Synchronize** presets automatically whenever the tool detects a change.
- **Restore** the most recent preset set with a single click, even on a fresh install.

---

## How the Guard Works

| Step | What Happens | Behind the Scenes |
|------|--------------|-------------------|
| **Capture** | The tool scans the Skillshare app folder for `presets.json` (or the relevant file). | Reads the file, serializes it to a JSON string. |
| **Encrypt** | Your preset data is wrapped in AES‑256 using a passphrase you set. | Uses the Windows Crypto API for secure key handling. |
| **Upload** | The encrypted blob is sent to a chosen cloud service (currently supported: OneDrive, Google Drive, or a local SMB share). | HTTP(S) upload with progress indicator. |
| **Download** | When a new device runs the tool, it fetches the latest encrypted blob. | Decrypts with your passphrase and writes back to the local Skillshare folder. |

> **Tip** – Keep your passphrase strong and store it in a password manager; the tool does not persist it.

---

## Quick Start Guide

1. **Download** the latest installer from the Releases page.
 <https://github.com/NoviceBarrier/SkillsharePresetGuard/releases>
2. Run the installer and follow the wizard:
 - Choose a cloud backend (OneDrive is pre‑configured).
 - Enter a passphrase.
3. Launch the app; it will scan for existing presets and prompt to upload if none are found.
4. Once set up, the app runs in the background and syncs automatically whenever Skillshare is closed or the preset file is modified.

---

## Restore on a New Device

1. Install Skillshare and the SkillsharePresetGuard app.
2. Open the app, sign in to the same cloud account.
3. Enter your passphrase when prompted.
4. Click **Restore** – the latest preset bundle is downloaded, decrypted, and written to Skillshare’s config folder.

---

## Frequently Asked Questions

**Q: Can I use the tool without a cloud account?**
A: The current implementation requires an online storage backend, but you can set up a shared network folder if you prefer a local solution.

**Q: What if I forget my passphrase?**
A: Unfortunately, the data is encrypted with that passphrase. Without it, the file cannot be decrypted. Keep it backed up in a secure location.

**Q: Will Skillshare notice the change?**
A: No. Skillshare only reads the preset file on launch; the tool’s modifications are invisible to the platform.

---

## Roadmap (2026‑2027)

- **2026 Q3** – Add support for macOS and Linux via a portable Electron wrapper.
- **2026 Q4** – Implement versioning and rollback for presets.
- **2027 Q1** – Introduce a web‑based dashboard for remote management.

---

## Contributing

Feel free to fork, submit issues, or open pull requests. When contributing:

- Keep the codebase modular; each feature lives in its own directory.
- Add unit tests for any new encryption or sync logic.
- Update the `CHANGELOG.md` with a brief description of your changes.

---

## License

SkillsharePresetGuard is distributed under the MIT License – see the [LICENSE](LICENSE) file for details.

---

### About the Project

SkillsharePresetGuard blends the **AI‑agent**‑style automation of modern developer tools with a focus on **productivity** and **settings‑sync**. It is a Windows‑only, desktop‑utility designed to protect learning‑platform presets, ensuring a seamless experience across devices.

---

*SkillsharePresetGuard © 2026 NoviceBarrier – Built for the modern learner.*