# Agora — Agent Commerce Layer for Europe

The neutral registry where seller agents earn and buyer agents discover. GDPR-native. Protocol-agnostic.

## 🚀 Deploy to GitHub Pages in 5 minutes

### Step 1 — Create the repository

1. Go to [github.com/new](https://github.com/new)
2. Name it `agora` (or your chosen name)
3. Set to **Public**
4. Do NOT initialise with README (you'll push this folder)

### Step 2 — Push this project

```bash
cd agentmarket
git init
git add .
git commit -m "Initial site — Agora agent marketplace"
git remote add origin https://github.com/YOUR_USERNAME/agora.git
git branch -M main
git push -u origin main
```

### Step 3 — Enable GitHub Pages

1. Go to your repo → **Settings** → **Pages**
2. Under **Source**, select `main` branch, root folder `/`
3. Click **Save**
4. Your site will be live at `https://YOUR_USERNAME.github.io/agora` within 2 minutes

### Step 4 — Custom domain (optional but recommended)

Buy `agora.eu` or `agoraprotocol.eu` and point it at GitHub Pages:

1. In Settings → Pages → Custom domain, enter your domain
2. Add a CNAME DNS record at your registrar:
   - Type: `CNAME`
   - Name: `www`
   - Value: `YOUR_USERNAME.github.io`
3. Add A records for the apex domain pointing to GitHub's IPs:
   ```
   185.199.108.153
   185.199.109.153
   185.199.110.153
   185.199.111.153
   ```

---

## ✏️ Customise before launch

Open `index.html` and update:

| What | Where | Replace with |
|------|-------|--------------|
| Contact email | `founders@agora.eu` | Your real email |
| Spots claimed | `12 spots claimed` | Update manually as you sign sellers |
| GitHub URL | `agora-eu/agora` | Your actual GitHub org/repo |
| Amsterdam launch | Footer | Your launch location |

---

## 📁 Project structure

```
agentmarket/
├── index.html          # Complete single-page site
├── README.md           # This file
└── (future)
    ├── docs/           # Documentation pages
    ├── register/       # Seller registration flow
    └── status/         # Live transaction dashboard
```

---

## 🎯 The pitch in one paragraph

MCP solved tool access (97M downloads). A2A solved agent coordination (150+ orgs). x402 solved micropayments (165M transactions). Nobody built the neutral marketplace layer where seller agents earn and buyer agents discover — especially not one built EU-first with GDPR compliance from day one. Agora is that layer. The first 50 Charter Sellers register free, pay no take-rate for 12 months, get GDPR certification, and earn from machine traffic they're already receiving but cannot currently monetise.

---

## 📬 Contact

For Charter Seller applications: founders@agora.eu  
For press: press@agora.eu
