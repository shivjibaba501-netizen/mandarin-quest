# Mandarin Quest — Android-installable PWA

## Install on Android
1. Upload the contents of this folder to a static HTTPS host (for example, a GitHub Pages site).
2. Open the HTTPS address in Chrome on your Android phone.
3. Allow microphone access when prompted.
4. Chrome menu (⋮) → **Add to Home screen** or **Install app**.

A secure HTTPS origin is required for microphone access and service-worker offline caching. Opening `index.html` directly as a local file will not provide the full experience.

## What works in this starter build
- Three progressive worlds with beginner Mandarin syllables and expressions.
- Chinese characters, tone-marked pinyin and English meanings.
- Mandarin reference speech through the device/browser Chinese text-to-speech voice, if installed.
- Microphone recording and estimated pitch-contour comparison for tones 1–4.
- Repeat practice, XP, mastery tracking and local progress saving.
- Service-worker caching for the lesson app after its first HTTPS load.

## Important scoring limitation
The tone score is a pitch-contour estimate, not a validated native-speaker score. It does not reliably assess initials/finals, lexical correctness, naturalness, or all Mandarin tone-sandhi rules. The score is most useful for practising isolated syllables in a quiet environment. Reference audio depends on a Chinese TTS voice available on the device. A production-grade evaluator would need a validated Mandarin pronunciation assessment model and calibration across speakers.

## Files
- `index.html`: app
- `manifest.json`: install metadata
- `sw.js`: offline cache
- `icon.svg`: app icon
