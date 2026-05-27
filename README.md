# 💍 Our Big Day Planner

A beautiful, fully functional **Wedding Planner Web App** — single HTML file with real-time Firebase Firestore sync. No build step required. Deploy instantly on GitHub Pages.

---

## ✨ Features

| Module | What's included |
|---|---|
| **Dashboard** | Live countdown timer, quick stats, category progress bars, upcoming tasks, recent activity feed |
| **Tasks & Checklist** | Add/edit/delete tasks with category, priority, status, due date, assignee; append timestamped notes; search & filter |
| **Budget Tracker** | Per-expense tracking with payer, payment status & method; over-budget highlighting; payer breakdown chart |
| **Preparation List** | Shopping/prep items grouped by category with quantity, cost, and status |
| **Updates Feed** | Auto-logged activity feed for every Firestore write; manual notes on tasks |
| **Settings** | Edit couple names, wedding date, total budget; export JSON/CSV; reset all data |

**Technical highlights:** Firebase offline persistence · real-time `onSnapshot` listeners · 🟢 Live / 🔴 Offline indicator · responsive sidebar (collapsible on mobile) · toast notifications · confirmation dialogs · XSS-safe rendering

---

## 🚀 Setup & Deployment

### Step 1 — Create a Firebase Project

1. Go to [firebase.google.com](https://firebase.google.com) and click **Get started**
2. Create a new project (e.g. `my-wedding-planner`)
3. In the project console, click **Firestore Database → Create database**
4. Choose **Start in test mode** → select a region → **Enable**

### Step 2 — Get Your Firebase Config

1. In the Firebase console, click the ⚙️ gear icon → **Project settings**
2. Scroll to **Your apps** → click the `</>` (Web) icon to register a web app
3. Copy the `firebaseConfig` object shown

### Step 3 — Paste Config into index.html

Open `index.html` and replace the placeholder block near the bottom:

```js
const firebaseConfig = {
  apiKey:            "PASTE_YOUR_API_KEY",
  authDomain:        "PASTE_YOUR_AUTH_DOMAIN",
  projectId:         "PASTE_YOUR_PROJECT_ID",
  storageBucket:     "PASTE_YOUR_STORAGE_BUCKET",
  messagingSenderId: "PASTE_YOUR_SENDER_ID",
  appId:             "PASTE_YOUR_APP_ID"
};
```

### Step 4 — Deploy on GitHub Pages

```bash
git init
git add index.html README.md
git commit -m "Initial wedding planner"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

Then in GitHub:  
**Settings → Pages → Source: Deploy from branch → Branch: main → / (root) → Save**

Your app will be live at:  
`https://YOUR_USERNAME.github.io/YOUR_REPO/`

### Step 5 — Share with Family 🎉

Share the GitHub Pages URL — everyone opens the same app, sees live data instantly (powered by Firestore real-time sync). Works on any phone or browser, even offline temporarily.

---

## 🔒 Firestore Security (Recommended before sharing)

The default "test mode" rules expire after 30 days. Add these rules in **Firestore → Rules**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true; // Keep open for family use
    }
  }
}
```

For a private setup, replace `if true` with an auth check after enabling Firebase Authentication.

---

## 📁 Firestore Collections

| Collection | Purpose |
|---|---|
| `/settings` | Wedding date, couple names, total budget (single `main` doc) |
| `/tasks` | All checklist tasks with notes array |
| `/budget` | Per-expense items |
| `/preparation` | Shopping / preparation list |
| `/activity_log` | Auto-logged and manual activity feed |

---

## 📦 Tech Stack

- **Vanilla HTML + CSS + JavaScript** — no frameworks, no build tools
- **Firebase v10 (compat CDN)** — Firestore real-time database
- Deployable on **GitHub Pages**, Netlify, Vercel, or any static host
