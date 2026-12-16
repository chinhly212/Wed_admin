# ConTra Web

This folder is the web-first port of ConTra. The recovered Android project remains in the repository for reference and feature parity checks.

## Current web shell
- Responsive liquid-glass UI and floating rounded navigation.
- Home, screen-translation workspace, subtitles, video preview/editor workspace, downloader workspace, Text-to-Speech, settings.
- Supabase Auth integration points for email/password sign-in and registration, with session persistence in this browser.
- Developer label: `chinhly`; TikTok: `@tyty_99_4`.
- Trial, app-lock and unlock screens are intentionally absent.

## Configure authentication
Edit `config.js` and set the public Supabase project URL and anon/publishable key. Do not add service-role keys, database passwords, or admin secrets to browser code. The current UI deliberately reports that auth is not configured until these values are supplied.

## Feature-port status
The UI shell is not a claim that every Android capability is already implemented. Browser-compatible functions must be ported individually:
- OCR/screen translation: image upload is wired; OCR and translation provider calls still need a secure server endpoint.
- Subtitle pipeline: text editing and SRT export are wired; speech recognition, translation, timing and local-model processing remain to be ported.
- Video editing: local preview is wired; trimming, compositing and rendering remain to be ported.
- Video download: interface only; a server-side downloader and platform compliance checks are required.
- VieNeu, model downloads and voice cloning: not yet ported. Browser speech synthesis is only a local preview.

## Run locally
Serve this folder with any static HTTP server. Do not open index.html as a file URL if browser modules/auth need network access.
