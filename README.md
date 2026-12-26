# NaVy3Pro (NavyBrowser)

**Ultra-Lightweight, Fast, and Minimalist Web Browser for Windows**

NaVy3Pro (NavyBrowser) is a speed-focused web browser engineered for Windows users who want responsive browsing without the heavy memory footprint of mainstream desktop browsers. Built with **Python** and **PyQt6**, and compiled into a standalone native binary (`navy3pro_browser.exe`) using **Nuitka** and **MSVC**, it prioritizes quick startup times, clean UI ergonomics, and predictable resource usage on everyday and lower-spec hardware.

> **Platform Scope:** Windows desktop only (no Android/mobile build in this repository).

---

## Visual Showcase

Replace the image paths below with screenshots uploaded to your repository (for example, inside `assets/` or attached in a GitHub Issue/Release comment so GitHub hosts the URL).

### Main Browser Interface
![NaVy3Pro Main Interface](assets/screenshot-main.png)
*Clean browsing workspace designed to minimize visual clutter and keep focus on web content.*

### Resource & Memory Comparison
![NaVy3Pro Memory Usage](assets/screenshot-memory.png)
*Example Task Manager / performance snapshot comparing startup responsiveness and RAM usage.*

---

## Key Highlights

- **Native Compiled Windows Binary:** Uses Nuitka and MSVC compilation (`navy3pro_browser.exe`) to reduce interpreter overhead compared to raw script execution.
- **Minimalist Desktop Experience:** Strips away bloated background services, promotional panels, and unnecessary telemetry-style distractions.
- **Practical for Constrained Systems:** Tuned for laptops and older PCs where every megabyte of RAM and CPU cycle matters.
- **Iterative Release Workflow:** Structured around clear versioned binaries, changelogs, and community bug reports via GitHub Releases and Discord.

---

## Architecture & Tech Stack

| Layer | Technology | Role |
| :--- | :--- | :--- |
| Application Logic | Python | Core browser behavior and window management |
| UI & Web Rendering | PyQt6 | Desktop windowing and web view integration |
| Compiler Toolchain | Nuitka + MSVC | Ahead-of-time compilation into `navy3pro_browser.exe` |
| Distribution | GitHub Releases | Versioned binaries, checksums/scan links, and changelogs |

---

## Download & Installation

1. Open the **Releases** tab on this repository and download the latest `navy3pro_browser.exe` (or archive).
2. Place it in a dedicated folder (for example, `C:\Apps\NaVy3Pro\`).
3. Launch `navy3pro_browser.exe`.

### Security & Antivirus Notice (False Positives)
Independent Windows binaries compiled with Nuitka are not code-signed with a commercial certificate, so **Windows Security / SmartScreen** or third-party scanners may occasionally flag them on first run.

- Verify the file hash (SHA-256) published on the Release page before running.
- Attach a **VirusTotal** scan link in your Release notes so users can audit detections transparently.
- If needed, review quarantined items and add your installation folder to exclusions only after verifying the source.

---

## Roadmap

- [ ] Tab management refinements and session restore polish
- [ ] Configurable startup behavior and lightweight privacy controls
- [ ] SHA-256 checksums and automated VirusTotal links on every release
- [ ] Improved crash/diagnostic logging for faster bug reproduction

---

## Community, Bug Reports & Support

- **Bug Reports:** Open a GitHub Issue or post in `#bug-reports` on Discord with your Windows version, hardware specs, steps to reproduce, and screenshots.
- **Feature Requests:** Share ideas in `#suggestions` on Discord.
- **Discord Server:** `[Insert Permanent Discord Invite Link]`
