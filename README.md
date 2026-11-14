# Cheques-and-Invoices

Signature Holdings (PVT) Ltd — Internal Cheque & Credit Invoice Management System.

## Setup (Local)

1. Copy `config.example.js` to `config.js`
2. Set your password in `config.js`
3. Open `chequesandcreditnew.html` in a browser

```bash
cp config.example.js config.js
# Edit config.js and set your password
```

## GitHub Pages Deployment

The app is deployed via GitHub Actions. The password is stored as a **GitHub Secret** (`APP_PASSWORD`) and injected into `config.js` at deploy time.

To set it up:
1. Go to your repo → **Settings → Secrets and variables → Actions**
2. Add a secret named `APP_PASSWORD` with value `helloworld123`
3. Push to `main` — GitHub Actions will auto-deploy to GitHub Pages

## Features

- 🧾 **Cheques** — Track received cheques through their full lifecycle (collected → deposited → realized / returned → resolved)
- 🧾 **Credit Invoices** — Track credit sales with partial payment support
- 📊 **Reports** — Export as PDF, Excel, or Word
- ✨ **AI Summaries** — Gemini-powered financial summaries and reminder email drafts
- 🗑️ **Recycle Bin** — Soft-delete with restore
- 📱 **Responsive** — Table on desktop, card view on mobile
- ☁️ **Firebase** — Real-time Firestore sync, multi-user ready
