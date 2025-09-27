# Finance Dashboard — Updated (Client-side)
This repository contains a **client-side** demo of a finance dashboard with improved login, UI/UX, and features.

## Files
- `index_updated.html` — Signup / Login page (stores demo accounts in `localStorage`). 
- `dashboard_updated.html` — Main dashboard that checks for a session in `localStorage` and provides calculators, AI assistant (mock), and document upload demo.
- This is a **front-end only** demo (no backend). User data is stored in browser `localStorage` for demonstration purposes. **Do not** use real passwords here.

## Features & Improvements
- Secure-ish client-only session using `localStorage` (no cookies) and clear session lifecycle (login, remember, logout).
- Clean, responsive UI with modern spacing, icons and components (no external libraries required).
- EMI calculator with total interest breakdown.
- Loan eligibility quick check.
- AI assistant mock (rule-based), supports simple Q&A and auto responses.
- Drag & drop document upload with lightweight mock analysis and preview.
- Better UX: inline validation, friendly messages, optional "Remember me", and guest mode.

## How to use
1. Place both HTML files in the same folder on your machine. Rename to `index_updated.html` and `dashboard_updated.html` as provided.
2. Open `index_updated.html` in your browser.
3. Create a demo account (or login with saved demo credentials) — account is saved in localStorage only.
4. After login, you'll be redirected to the dashboard. Use calculators and tools.
5. Click **Logout** to clear the session.

## Notes & Next steps
- This is intentionally front-end only to keep deployment simple. For production, add a backend with secure authentication (bcrypt, sessions, JWT) and a database.
- For document analysis, integrate a server-side OCR (Tesseract/PaddleOCR) and PDF parser to extract real data.
- To add real AI responses, integrate OpenAI (or similar) on the server-side and proxy requests securely.

---
Made for demonstration and portfolio use.