# EduAI Flow — Frontend-only Higher Education AI Platform

A static frontend-only website. No backend, server, API, or cloud database is connected.

## Chrome local database
Uses browser `localStorage` to save the demo login session, student records and module activity. Records remain on the same browser profile/device after refresh. They do not sync to other devices. Clearing site data, using Incognito, or selecting **Clear saved demo data** removes stored records.

## Seven modules
1. AI Admission Assistance — course/application guidance demo.
2. Smart Student Management — add and persist student records in Chrome.
3. Student Performance Prediction — illustrative rule-based support indicator.
4. AI Resume Analyzer — local file selection and pasted-text keyword demo.
5. Career Recommendation Engine — skills/interests-based role suggestion.
6. Personalized Learning Path Generator — four-week study roadmap.
7. AI Interview Preparation — practice questions and answer checklist.

## Run locally
Extract the ZIP and open `index.html` in Chrome. Sign in with any valid email and a password of at least 4 characters. No installation or build step is needed.

## GitHub Pages
Upload `index.html`, `README.md`, and `vercel.json` to a GitHub repository. Go to Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save.

## Vercel
Import the GitHub repository into Vercel. Choose Framework Preset **Other**, leave build command empty, set output directory to `.` if requested, and deploy.

## Limitations
- Login is a demo-only client-side gate, not secure authentication.
- localStorage is local to one browser profile/device, is not a shared database, and is not encrypted application storage.
- AI-like outputs are local JavaScript templates/heuristics, not real AI model calls. Predictions, admission guidance, ATS scores and interview feedback are illustrative.
- Resume file selection stays in the browser; the file is not uploaded or parsed. Pasted text powers the keyword demo.
- Do not enter real student personal, academic, or sensitive information.
