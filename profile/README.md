<p align="center">
  <a href="https://phpsmoker.pl">
    <img src="./banner.png" alt="PHPSmoker Studio — Local-first open-source video tools" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://phpsmoker.pl"><img src="https://img.shields.io/badge/Website-phpsmoker.pl-6366f1?style=for-the-badge&logo=googlechrome&logoColor=white" alt="phpsmoker.pl" /></a>
  <img src="https://img.shields.io/badge/100%25_Local-Zero_Cloud-10b981?style=for-the-badge" alt="100% Local" />
  <img src="https://img.shields.io/badge/Windows_10%2F11-Zero_Setup-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11" />
  <img src="https://img.shields.io/badge/UI-EN_%7C_PL-334155?style=for-the-badge" alt="EN | PL" />
  <img src="https://img.shields.io/badge/License-MIT-2ea44f?style=for-the-badge" alt="MIT License" />
</p>

<p align="center">
  <strong>Fast, 100% local open-source video tools powered by FFmpeg, GPU acceleration &amp; on-device DSP/AI.</strong><br/>
  No subscriptions, no accounts, no watermarks, and no cloud uploads — double-click <code>START.bat</code> and edit straight from disk.
</p>

---

## 🧩 Our Local Video Ecosystem

Every app works great **standalone** and connects seamlessly into one **end-to-end local video workflow**:

<table>
  <tr>
    <td width="33.3%" valign="top">
      <a href="https://github.com/PHPSmoker/Video-Trimmer">
        <img src="https://raw.githubusercontent.com/PHPSmoker/Video-Trimmer/main/docs/social-preview.png" alt="EventCut Studio" width="100%" />
      </a>
      <br/><br/>
      <strong>✂️ <a href="https://github.com/PHPSmoker/Video-Trimmer">EventCut Studio</a></strong><br/>
      <a href="https://github.com/PHPSmoker/Video-Trimmer/releases/latest"><img src="https://img.shields.io/github/v/release/PHPSmoker/Video-Trimmer?color=10b981&label=Release" alt="EventCut Release" /></a>
      <br/><br/>
      Batch-trim dozens of 4K gameplay or event clips in seconds with <strong>0% quality loss</strong> (Stream Copy) or <code>0.01s</code> GPU Smart Cut, Audio+Motion Best Moment detection, and safe Recycle Bin cleanup.
      <br/><br/>
      <a href="https://github.com/PHPSmoker/Video-Trimmer/releases/latest"><strong>⬇️ Download</strong></a> ·
      <a href="https://www.youtube.com/watch?v=Qdg-Hk1onyE">▶️ YT (EN)</a> ·
      <a href="https://www.youtube.com/watch?v=DbnSZsbC_gs">▶️ YT (PL)</a>
    </td>
    <td width="33.3%" valign="top">
      <a href="https://github.com/PHPSmoker/Video-Montage">
        <img src="https://raw.githubusercontent.com/PHPSmoker/Video-Montage/main/docs/social-preview.png" alt="Video Montage Studio" width="100%" />
      </a>
      <br/><br/>
      <strong>🎬 <a href="https://github.com/PHPSmoker/Video-Montage">Video Montage Studio</a></strong><br/>
      <a href="https://github.com/PHPSmoker/Video-Montage/releases/latest"><img src="https://img.shields.io/github/v/release/PHPSmoker/Video-Montage?color=6366f1&label=Release" alt="Montage Release" /></a>
      <br/><br/>
      Turn folders of clips into beat-synced <code>9:16</code> / <code>16:9</code> / <code>1:1</code> compilations with <strong>ActionLock Smart Follow</strong>, <strong>RhythmDNA</strong> drop sync, 33 transitions, Impact FX + SFX, AI Kinetic Lyrics &amp; <code>.ecmix</code> recipes.
      <br/><br/>
      <a href="https://github.com/PHPSmoker/Video-Montage/releases/latest"><strong>⬇️ Download</strong></a> ·
      <a href="https://www.youtube.com/watch?v=odhOyGJBGo8">▶️ YT (EN)</a> ·
      <a href="https://www.youtube.com/watch?v=8i022ZrHCBs">▶️ YT (PL)</a>
    </td>
    <td width="33.3%" valign="top">
      <a href="https://github.com/PHPSmoker/Video-Director-MCP">
        <img src="https://raw.githubusercontent.com/PHPSmoker/Video-Director-MCP/main/docs/social-preview.png" alt="AI Video Director MCP" width="100%" />
      </a>
      <br/><br/>
      <strong>🤖 <a href="https://github.com/PHPSmoker/Video-Director-MCP">AI Video Director MCP</a></strong><br/>
      <a href="https://github.com/PHPSmoker/Video-Director-MCP/releases/latest"><img src="https://img.shields.io/github/v/release/PHPSmoker/Video-Director-MCP?color=f59e0b&label=Release" alt="MCP Release" /></a>
      <br/><br/>
      Local <strong>MCP server + AI Director skill</strong> for Antigravity, Claude Desktop &amp; Cursor. Lets AI agents inspect storyboards, detect highlights, batch-trim clips, and render complete edits using both studio engines.
      <br/><br/>
      <a href="https://github.com/PHPSmoker/Video-Director-MCP/releases/latest"><strong>⬇️ Release</strong></a> ·
      <a href="https://github.com/PHPSmoker/Video-Director-MCP#-quick-start-english">📘 Quick Start</a>
    </td>
  </tr>
</table>

---

## ⚡ How the Pipeline Connects

```mermaid
flowchart LR
    A["Raw 4K / Gameplay Clips"] --> B["✂️ EventCut Studio\nLossless & GPU Smart Cut\n+ Action DNA Peaks"]
    B -- "1-Click Handoff" --> C["🎬 Video Montage Studio\nActionLock 9:16 • RhythmDNA\nImpact FX • Kinetic Lyrics"]
    C --> D["Ready-to-Post MP4\n+ Editable .ecmix Recipe"]
    E["🤖 AI Video Director MCP\nStoryboards • Autopilot • Trends"] -. "Controls Both Engines Locally" .-> B
    E -. "Controls Both Engines Locally" .-> C
```

---

## 🛠️ Which Tool Should You Start With?

| Goal | Best Tool | Highlights |
| :--- | :--- | :--- |
| Trim 20+ shadowplay / camera clips fast & reclaim SSD space | **[EventCut Studio](https://github.com/PHPSmoker/Video-Trimmer)** | Bit-for-bit `-c copy`, GPU Smart Cut, Audio/Motion peak finder |
| Build beat-synced Shorts, Reels, TikToks or YouTube montages | **[Video Montage Studio](https://github.com/PHPSmoker/Video-Montage)** | ActionLock 9:16 follow, RhythmDNA drop sync, Impact FX, Whisper Lyrics |
| Let an AI agent watch storyboards & assemble edits for you | **[AI Video Director MCP](https://github.com/PHPSmoker/Video-Director-MCP)** | 15 local MCP tools, 1-call autopilot, Social Media Trends specialist |

---

## 🧭 Engineering Philosophy

- **100% Local & Private** — Your raw footage never leaves your machine. All video processing, DSP audio analysis, and Whisper transcription run on your own CPU/GPU.
- **Zero-Setup on Windows** — Every desktop app ships with a 1-click `START.bat` that auto-fetches portable Python & FFmpeg locally (no admin rights, no system clutter).
- **Non-Destructive by Design** — Originals are never overwritten or modified. Exports always create fresh files, and disk cleanup uses the Windows Recycle Bin with confirmation.
- **Bilingual (`EN | PL`) & Open Source** — Clean, distraction-free UI in English and Polish under the permissive **MIT License**.

---

<p align="center">
  Made in Poland by <a href="https://phpsmoker.pl"><strong>PHPSmoker Studio</strong></a> ·
  Found a bug or have an idea? Open an issue in any repository — we read every one.
</p>
