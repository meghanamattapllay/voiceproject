# VoiceBridge
Voice-first translator for India: speak in one language, be heard in another, in a voice matched to yours. AI-generated audio is always labelled.

**Core flow:** consent → record 10s voice sample → speak/type (e.g. Malayalam) → translated (e.g. Telugu) → audio playback with "AI-generated voice" badge.

## Run (no secret keys needed)
- Open `index.html` via `python3 -m http.server 8000` then http://localhost:8000 (mic needs localhost/HTTPS), **or**
- `docker build -t voicebridge . && docker run -p 8080:80 voicebridge`

Use Chrome (Android/desktop) for speech recognition.

## How it works
Web Speech API (speech-to-text, text-to-speech) + MyMemory free translation (offline demo phrases as fallback). Voice engine is swappable: demo mode tunes a browser voice to the pitch estimated from your sample; set `CLONE_API` in `index.html` to plug in a real voice-cloning service.

## Safety
Consent checkbox, own-voice-only, delete profile button, nothing uploaded anywhere. Roadmap: smart keyboard, chat threads, watermarking.
-------------------------------------------------
