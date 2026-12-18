# Contributing to PHPSmoker Studio

Thank you for taking the time to contribute! All **PHPSmoker Studio** tools (`EventCut Studio`, `Video Montage Studio`, `AI Video Director MCP`) are open-source, local-first projects built around clarity, speed, and zero-setup usability.

## Guiding Principles

Before opening a PR or feature request, please keep our core design principles in mind:

1. **100% Local & Private** — Features must run locally without requiring cloud accounts, API keys, or uploading user videos.
2. **Non-Destructive Workflow** — Never overwrite or silently delete original user media files.
3. **Clean, Distraction-Free UI** — Keep defaults smart and simple; hide advanced technical knobs until needed.
4. **Bilingual (`EN | PL`)** — Any new user-facing UI text should include both English and Polish strings.
5. **Zero-Setup Friendly** — Avoid heavy system-wide dependencies that break the 1-click `START.bat` experience on Windows 10/11.

## How to Contribute

### Reporting Bugs
Use the **Bug Report** issue form and include:
- App version / release tag
- OS and GPU (e.g., Windows 11, RTX 4070 / CPU-only)
- Steps to reproduce and any relevant console/FFmpeg log output

### Suggesting Features
Use the **Feature Request** issue form and describe the **real creator problem** you want to solve first, rather than just naming a feature from another editor.

### Pull Requests
1. Fork the target repository and create a focused branch (`feat/...` or `fix/...`).
2. Keep changes small, well-scoped, and tested locally on real media files.
3. Run existing smoke tests if available (e.g., `test_smoke.py`).
4. Open a Pull Request describing **what** changed, **why**, and how you verified it.

---

## 🇵🇱 Wkład w rozwój projektów (PL)

Dziękujemy za pomoc w rozwijaniu **PHPSmoker Studio**!
- Zgłaszaj błędy i pomysły przez formularze **Issues** (możesz pisać po polsku lub angielsku).
- W przypadku Pull Requestów trzymaj się naszych 4 zasad: **100% lokalnie**, **bez nadpisywania oryginałów**, **czysty interfejs bez przeładowania** oraz **dwujęzyczność `EN | PL`**.
