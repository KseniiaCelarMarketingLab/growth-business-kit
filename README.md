# Equesolution — Horse Business Growth System (Product)

The digital product delivered to buyers after purchase.  
Self-contained single HTML file. No dependencies. No build step.

---

## 📁 Files

```
├── index.html      ← The full product app
├── vercel.json     ← Vercel deployment config
├── .gitignore
└── README.md
```

---

## 🚀 Deploy to Vercel

### Option A — Vercel Dashboard (recommended)

1. Push this repo to GitHub
2. Go to [vercel.com](https://vercel.com) → **Add New Project**
3. Import your GitHub repo
4. Framework Preset: **Other**
5. Root Directory: `/` (default)
6. Click **Deploy** → live in ~30 seconds ✅

### Option B — Vercel CLI

```bash
npm i -g vercel
vercel
```

---

## 🔗 How It Works

- Buyers receive the URL to this deployment after Stripe payment
- All progress (simulator, competitor scores, challenge days) saves automatically via `localStorage`
- No login, no backend, no database needed
- Works fully offline after first load

---

## 🌐 Recommended Setup

| | URL |
|--|--|
| Landing page | `https://equesolution.com/` |
| This product | `https://app.equesolution.com/` or `https://equesolution.com/product` |

Set your **Stripe Payment Link success URL** to this deployment's URL  
so buyers land here automatically after payment.

---

## ✏️ Editing

Open `index.html` in any text editor.  
All content, styling, and logic is in one file.

---

*Equesolution · Professional growth tools for the equestrian world.*
