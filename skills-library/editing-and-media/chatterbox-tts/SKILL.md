---
name: chatterbox-tts
description: >-
  Generate expressive text-to-speech, paralinguistic audio tags ([laugh], [cough],
  [chuckle]), multilingual speech (23+ languages), and zero-shot voice cloning
  locally in Python using Resemble AI's Chatterbox models (Turbo, Nano,
  Multilingual V3). Note: archived/unmaintained research repo as of Aug 2026.
---

# Chatterbox TTS

Open-source local text-to-speech and voice-conversion library (`resemble-ai/chatterbox`).

## Model Variants
- **Chatterbox-Turbo (350M, English)**: Low-latency voice agents and narration; supports paralinguistic tags (`[cough]`, `[laugh]`, `[chuckle]`).
- **Chatterbox-Nano (110M, English)**: CPU-friendly on-device inference (~3x realtime on 8 cores) with paralinguistic tags.
- **Chatterbox-Multilingual V3 (500M, 23+ languages)**: Cross-language voice cloning and multilingual TTS.

## Installation
```powershell
pip install chatterbox-tts
```
*(Tested on Python 3.11; pinned dependencies are in `pyproject.toml`.)*

## Python Usage (Chatterbox-Turbo)
```python
import torchaudio as ta
import torch
from chatterbox.tts_turbo import ChatterboxTurboTTS

model = ChatterboxTurboTTS.from_pretrained(device="cuda" if torch.cuda.is_available() else "cpu")
wav = model.generate("Hi there! [chuckle] Let's get started.", audio_prompt_path="ref_voice.wav")
ta.save("output.wav", wav, model.sr)
```
