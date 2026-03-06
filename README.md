# 📈 NEPSE AI Trader

A free, live Nepal Stock Exchange (NEPSE) tracker with AI-powered stock predictions — runs entirely in the browser, no server needed.

![NEPSE AI Trader](https://img.shields.io/badge/NEPSE-AI%20Trader-00e5ff?style=for-the-badge)
![Free](https://img.shields.io/badge/Hosting-Free%20Forever-00ff88?style=for-the-badge)
![No Backend](https://img.shields.io/badge/Backend-None%20Required-ff6b35?style=for-the-badge)

## 🌐 Live Site

**→ [https://YOUR-USERNAME.github.io/nepse-tracker](https://YOUR-USERNAME.github.io/nepse-tracker)**

*(Replace YOUR-USERNAME with your GitHub username after deploying)*

---

## ✨ Features

- 📊 **Live NEPSE market data** — 20+ stocks across Banking, Hydro, Insurance, Finance & Microfinance
- 📉 **Mini sparkline charts** per stock card with real-time price movement
- 🤖 **Claude AI analysis** — BULLISH / BEARISH / NEUTRAL predictions with confidence score
- 💰 **Earnings calculator** — shows profit/loss if you buy N units at current price
- ⏰ **NST clock** + market open/close status
- 🔁 **Auto-refresh** every 60 seconds
- 📱 **Mobile responsive**

---

## 🚀 Deploy to GitHub Pages (Free, 5 minutes)

### Step 1 — Create Repository
1. Go to [github.com](https://github.com) → **New repository**
2. Name it: `nepse-tracker`
3. Set to **Public**
4. Click **Create repository**

### Step 2 — Upload Files
1. Click **Add file → Upload files**
2. Upload `index.html` and `README.md`
3. Click **Commit changes**

### Step 3 — Enable GitHub Pages
1. Go to **Settings → Pages**
2. Under **Source**, select `Deploy from a branch`
3. Branch: `main` / Folder: `/ (root)`
4. Click **Save**
5. Wait ~2 minutes → your site is live at `https://YOUR-USERNAME.github.io/nepse-tracker`

---

## 🔑 API Key Setup (For AI Features)

The AI analysis uses the [Anthropic Claude API](https://console.anthropic.com).

1. Visit [console.anthropic.com](https://console.anthropic.com)
2. Sign up (free) → **API Keys** → **Create Key**
3. Copy your key (starts with `sk-ant-...`)
4. On the website, paste it in the popup or click **NO API KEY** in the header

**Your key is stored only in your own browser's localStorage — never sent anywhere except directly to Anthropic.**

> Free tier: ~$5 credit = ~500 AI analyses. More than enough for personal use.

---

## 🔒 Security

- ✅ No backend server — nothing to hack
- ✅ API key stored in browser `localStorage` only
- ✅ Key sent only to `api.anthropic.com` directly
- ✅ Open source — audit every line

---

## ⚠️ Disclaimer

This tool is for **educational and informational purposes only**. AI predictions are not financial advice. Always consult a SEBON-registered broker before investing. Past performance does not guarantee future results.

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Pure HTML + CSS + Vanilla JS |
| AI | Claude Sonnet (Anthropic API) |
| Hosting | GitHub Pages (free) |
| Fonts | Google Fonts (Bebas Neue, Space Mono, DM Sans) |
| Charts | HTML5 Canvas |

---

Made with ❤️ for Nepali investors
