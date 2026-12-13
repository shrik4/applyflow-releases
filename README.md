<div align="center">

<img src="docs/assets/app-icon.png" alt="ApplyFlow Icon" width="92" height="92"/>

# ApplyFlow

**Upload your resume once. Auto-apply across LinkedIn on Windows Desktop and Android Mobile.**
<sub>Made by Shrikar</sub>

Bring your own **Google Gemini**, **OpenAI (ChatGPT)**, or **Groq** API key. ApplyFlow reads your resume, auto-fills search keywords & applicant details, drives a real browser (Chrome/Edge/Brave/Firefox on Windows or Built-in WebView on Android), attaches your resume, answers screening questions & dropdowns, catches validation errors live with AI, and notifies you automatically when new updates drop.

[![Build & Release](https://img.shields.io/github/actions/workflow/status/shrik4/job-workspace-by-shrikar/build-apk.yml?branch=main&label=CI%20Build&style=flat-square&logo=github)](https://github.com/shrik4/job-workspace-by-shrikar/actions)
[![Latest Release](https://img.shields.io/github/v/release/shrik4/applyflow-releases?label=Release&style=flat-square&color=10b981)](https://github.com/shrik4/applyflow-releases/releases)
[![Desktop](https://img.shields.io/badge/Desktop-Windows%20.exe-0078D4?style=flat-square&logo=windows)](https://github.com/shrik4/applyflow-releases/releases/latest/download/ApplyFlow-Windows.exe)
[![Mobile](https://img.shields.io/badge/Mobile-Android%20.apk-3DDC84?style=flat-square&logo=android&logoColor=white)](https://github.com/shrik4/applyflow-releases/releases/latest/download/ApplyFlow-debug.apk)
[![License: MIT](https://img.shields.io/badge/License-MIT-fbbf24?style=flat-square)](LICENSE)

<br/>

<a href="https://github.com/shrik4/applyflow-releases/releases/latest/download/ApplyFlow-Windows.exe">
  <img src="docs/assets/btn-windows.svg" alt="Download for Windows (.exe)" height="54"/>
</a>
&nbsp;&nbsp;
<a href="https://github.com/shrik4/applyflow-releases/releases/latest/download/ApplyFlow-debug.apk">
  <img src="docs/assets/btn-android.svg" alt="Download for Android (.apk)" height="54"/>
</a>
&nbsp;&nbsp;
<a href="https://github.com/shrik4/applyflow-releases/releases">
  <img src="docs/assets/btn-releases.svg" alt="View All Releases" height="54"/>
</a>

</div>

---

## Desktop App (Windows `.exe` + Multi-Browser Automation)

<div align="center">

<img src="docs/assets/desktop-hero.png" alt="ApplyFlow Desktop Dashboard" width="900"/>

<p>
  <strong>ApplyFlow for Windows</strong> — Double-click <code>ApplyFlow-Windows.exe</code> to open the dashboard window, preserve your LinkedIn session across runs, and automate Chrome, Edge, Brave, or Firefox with on-demand Playwright CDP error fixing.<br/>
  <a href="https://github.com/shrik4/applyflow-releases/releases/latest/download/ApplyFlow-Windows.exe"><strong>Download ApplyFlow-Windows.exe →</strong></a>
</p>

</div>

### Desktop Features
- **One-Click Windows `.exe`:** Zero Python setup — stores resumes, settings, and Chrome profiles safely in `%LOCALAPPDATA%\ShrikarAutoApplier`.
- **Multi-Browser Choice:** Run automation in Google Chrome, Microsoft Edge, Brave, or Firefox.
- **On-Demand Playwright CDP Error Inspector:** Automatically attaches over CDP only when LinkedIn throws an inline validation error (`Invalid input`, missed privacy consent checkbox, radio/dropdown error), extracts exact field prompts, gets AI fixes, and applies them immediately.
- **In-App Update Alerts:** Checks for newer releases on startup and displays a one-click **Download Update** banner in the dashboard.

---

## Mobile App (Standalone Android `.apk` with Built-In Browser)

<div align="center">

<img src="docs/assets/mobile-hero.png" alt="ApplyFlow Android Mobile App" width="900"/>

<p>
  <strong>ApplyFlow for Android</strong> — Runs 100% on-device with no PC or backend server needed. Built-in Chromium <code>WebView</code> keeps you signed in, auto-attaches your resume file, and resolves form validation errors automatically.<br/>
  <a href="https://github.com/shrik4/applyflow-releases/releases/latest/download/ApplyFlow-debug.apk"><strong>Download ApplyFlow-debug.apk →</strong></a>
</p>

</div>

### Mobile Features
- **Built-In LinkedIn Browser:** Stays signed in across runs via `CookieManager`, supports Desktop Mode toggle, and shows floating **Continue / Stop** controls right over LinkedIn.
- **Zero-Tap Resume Attachment:** Intercepts `WebChromeClient.onShowFileChooser` during automation to attach your saved PDF/DOCX/TXT resume automatically.
- **Native Update Notifications & Installer:** Alerts you via Android notifications + dialog whenever a new version is published and installs the updated `.apk` directly on-device.

---

## Smart AI & Automation Highlights

| Capability | Details |
| :--- | :--- |
| **Resume Parser** | Extracts text & clickable hyperlinks (LinkedIn, GitHub, Portfolio) from **PDF**, **DOCX**, and **TXT** |
| **Multi-AI Auto-Switch** | Supports **Google Gemini**, **OpenAI (ChatGPT)**, and **Groq** — discovers live models and switches automatically on rate limits/errors |
| **Auto-Fill & Normalization** | Auto-fills job keywords & profile details, converts `4 LPA` → `400000` when INR is asked, picks nearest location suggestions, and never outputs `"Not specified"` |
| **Review Mode & CSV History** | Pauses before final submit if enabled (and auto-advances to the next job once you click Submit), exporting full results to CSV |

---

## Run Desktop from Source (Developers)

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe run.py
```

Open `http://127.0.0.1:8000` on your PC, or connect from your phone on the same Wi-Fi (`http://<windows-ip>:8000`) with an optional `$env:DASHBOARD_PIN`.

## Security & LinkedIn Notice
- LinkedIn passwords are kept in memory for the active session only and never written to disk.
- Keep **Pause before final submit** enabled to verify answers before submitting, and avoid excessive automated volumes that may trigger LinkedIn checkpoints.
