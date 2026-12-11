# ConnectAble AI — Breaking Communication Barriers with AI

ConnectAble AI is an inclusive communication platform designed for people with hearing, speech, and visual impairments. It brings Indian Sign Language (ISL) landmark recognition, speech-to-text, text-to-speech, verified ISL dictionary lookup, real-time Firestore messaging, and an Accessibility Assistant into one keyboard- and screen-reader-friendly workspace.

## Key Capabilities & Honest Scope
- **ISL Sign to Text (`/sign-to-text`)**: Uses `@mediapipe/tasks-vision` (`HandLandmarker`) in the browser to extract 21 hand landmarks (normalized to 63 wrist-relative scale-invariant features). MediaPipe extracts landmarks only; classification uses our FastAPI `RandomForestClassifier` when trained (with explicit calibration/fallback status when untrained). Starter vocabulary is strictly limited to 10 verified ISL signs: `HELLO`, `THANK YOU`, `YES`, `NO`, `HELP`, `WATER`, `FOOD`, `STOP`, `SORRY`, `GOODBYE`.
- **Speech to Text (`/speech-to-text`)**: Live Web Speech API transcription across `en-IN`, `hi-IN`, `te-IN`, `ta-IN`, and `en-US`, editable transcript, manual entry fallback, and FastAPI `/api/speech/transcribe` clip fallback.
- **Text to Speech (`/text-to-speech`)**: Browser Speech Synthesis with Play, Pause/Resume, Stop, Replay, voice selection, and `0.5x`–`1.8x` speed control.
- **Text to ISL (`/text-to-isl`)**: Phrase-by-phrase lookup against the verified ISL dictionary, explicitly marking unverified words as `"Unavailable in verified ISL dictionary"`.
- **Communication (`/communication`)**: Protected Firebase Auth + Cloud Firestore `onSnapshot` real-time conversations supporting typed text, imported confirmed sign output, and spoken playback.
- **Accessibility Assistant (`/assistant`)**: Voice & text guide with one-click theme, high-contrast, font-scaling toggles, and `Alt+1`..`Alt+0` keyboard shortcuts.

## Quick Start

### 1. Configure Environment
```powershell
Copy-Item .env.example .env.local
# Fill in NEXT_PUBLIC_FIREBASE_* values in .env.local
```

### 2. Run Frontend (Next.js)
```powershell
npm run dev
```
Open [http://localhost:3000](http://localhost:3000).

### 3. Run Backend (FastAPI)
```powershell
backend\venv\Scripts\python.exe -m uvicorn backend.app.main:app --reload --port 8000
```
API docs available at [http://localhost:8000/docs](http://localhost:8000/docs).

### 4. Optional: Collect ISL Landmarks & Train Model
```powershell
backend\venv\Scripts\python.exe ai-ml\scripts\collect_landmarks.py --signer-id signer_01 --label HELLO --samples 100
backend\venv\Scripts\python.exe ai-ml\scripts\train_model.py
```

## Hackathon Demo Checklist
- [ ] Start Next.js (`npm run dev`) and FastAPI (`uvicorn backend.app.main:app --reload --port 8000`).
- [ ] Verify `/dashboard` shows Backend Online and Active Accessibility Profile.
- [ ] Demonstrate **High-Contrast Mode**, **Dark/Light Theme**, and **Font Scaling** via `/assistant` or `/settings`.
- [ ] Open `/sign-to-text`, enable webcam, show live 21-landmark `<canvas>` overlay, demonstrate Confirm / Reject / Manual Correction, and send confirmed sign text to `/communication` or `/text-to-speech`.
- [ ] Open `/text-to-isl` and enter `"HELLO THANK YOU HOSPITAL"` to show verified sign cards alongside the honest `"Unavailable in verified ISL dictionary"` card for `HOSPITAL`.
- [ ] Open `/speech-to-text` and `/text-to-speech` to demonstrate speech-to-text editing and adjustable-speed spoken playback (`0.5x`–`1.8x`).
- [ ] Sign in on `/communication` and send a confirmed sign message + play a received message aloud.

## Documentation
- [Project Audit](docs/project-audit.md)
- [Architecture](docs/architecture.md)
- [API Documentation](docs/api-documentation.md)
- [Security & Privacy](docs/security.md)
- [Dataset Acquisition & Licensing](docs/dataset-acquisition.md)
- [Testing Guide](docs/testing.md)
- [Deployment Guide](docs/deployment.md)
- [Flutter Mobile Companion](mobile/README.md)

## Automated Tests
```powershell
npx tsc --noEmit
npm run build
backend\venv\Scripts\python.exe -m pytest backend/tests ai-ml/tests -v
```
