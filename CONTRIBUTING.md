# Contributing to ConnectAble AI

Thank you for helping build ConnectAble AI ("Breaking Communication Barriers with AI").

## Core Contribution Rules
1. **Accessibility First**: Target WCAG 2.2 AA. Every interactive control must have an accessible name, keyboard focus visibility (`:focus-visible`), and non-color status indicators.
2. **Honest AI & ISL Standards**:
   - MediaPipe extracts landmarks; never claim MediaPipe translates ISL alone.
   - Never fabricate datasets, accuracy metrics, or unverified ISL signs.
   - Always split train/test data by `signer_id` or `session_id` to prevent frame leakage.
3. **Privacy & Security**:
   - Never commit `.env*` files, Firebase service account JSON keys, or raw participant video/audio.
   - Keep Firestore rules least-privilege and verify Firebase ID tokens on backend routes.
4. **Verification Before PR**:
   - Run `npx tsc --noEmit` and `npm run build`
   - Run `backend\venv\Scripts\python.exe -m pytest backend/tests`
