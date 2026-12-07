---
name: python-automation-snippets
description: >-
  Scaffolds practical Python automation utilities (OCR, TTS/STT, PDF handling,
  file organization, web scraping, OpenCV face detection, email sending)
  inspired by avinashkranjan/Amazing-Python-Scripts. Use when adding a small
  automation feature fast.
---

# Python Automation Snippets

Inspired by `avinashkranjan/Amazing-Python-Scripts`, this skill guides rapid
implementation of common Python automation utilities using clean, modern
libraries.

## Common Categories & Modern Libraries

| Task | Recommended Modern Libraries | Notes |
| :--- | :--- | :--- |
| **OCR (Image to Text)** | `pytesseract` + `Pillow`, or `easyocr` | Requires Tesseract binary installed for `pytesseract` |
| **Text-to-Speech / STT** | `edge-tts` / `pyttsx3` (TTS), `faster-whisper` / `SpeechRecognition` (STT) | Prefer `edge-tts` or `faster-whisper` for quality |
| **PDF Utilities** | `pypdf` / `pymupdf` (`fitz`) | Prefer `pypdf` over deprecated `PyPDF2` |
| **File Organization / Backup** | `pathlib`, `shutil`, `zipfile`, `concurrent.futures` | Use `pathlib.Path` for cross-platform paths |
| **Web Scraping** | `httpx` + `beautifulsoup4`, or `playwright` (JS-rendered) | Respect `robots.txt` and rate limits |
| **Face Detection / Vision** | `opencv-python` (`cv2`), `mediapipe` | Test camera permissions & lighting |
| **Email Sending** | `smtplib` + `email.message.EmailMessage` | Use app passwords / env vars, never hardcode credentials |

## Workflow When Adapting Scripts

1. **Check Python & dependencies first**: Avoid outdated packages (e.g., replace `PyPDF2` with `pypdf`, `urllib2` with `httpx`/`requests`).
2. **Parameterize inputs**: Replace hardcoded file paths, URLs, or credentials with `argparse` CLI flags or environment variables.
3. **Add basic error handling**: Catch missing files, network timeouts, and empty responses cleanly so the script is reliable in a demo or pipeline.
