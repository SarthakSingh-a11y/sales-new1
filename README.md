# DMH Sales Training Portal

Digital Marketing Heroes — Internal Sales Training Platform

## ⚠️ IMPORTANT: Folder Structure

When uploading to GitHub, the structure MUST look exactly like this:

```
your-repo/
├── src/
│   ├── App.jsx
│   └── main.jsx
├── public/
│   └── favicon.svg
├── .github/
│   └── workflows/
│       └── deploy.yml
├── index.html
├── package.json
├── vite.config.js
└── .gitignore
```

**Do NOT upload files individually to the repo root.**  
**Upload the entire unzipped folder contents.**

---

## 🚀 Deploy to Vercel (Recommended — Easiest)

1. Unzip the downloaded file
2. Go to [vercel.com](https://vercel.com) → **Add New Project**
3. Click **"Import Git Repository"** → connect your GitHub
4. Push the unzipped folder to a new GitHub repo first (see below)
5. Vercel auto-detects Vite → click **Deploy** ✅

### How to push to GitHub correctly:
```bash
# In terminal, go into the unzipped folder
cd dmh-portal

# Initialize git
git init
git add .
git commit -m "Initial commit"

# Create repo on github.com, then:
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git branch -M main
git push -u origin main
```

---

## 💻 Run Locally

```bash
npm install
npm run dev
```

## 🔨 Build for Production

```bash
npm run build
```

---

## ⚙️ Config (src/App.jsx — top of file)

```js
const ADMIN = {
  whatsappNumber: "919336286116",
};

const PHASE_CODES = {
  INITIAL: "DMH-INIT",
  DAY1: "DMH-DAY1",
  // etc...
};
```
