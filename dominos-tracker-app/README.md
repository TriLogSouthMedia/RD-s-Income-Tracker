# 🍕 Dominos Delivery Tracker

A full-stack web app for Domino's delivery drivers to track shifts, earnings, and expenses with user accounts.

## ✨ Features
- **User Registration & Login** — Create your own account
- **Add/Edit/Delete Shifts** — Track every work day
- **Automatic Calculations** — Hours, gross, tax, net, profit
- **Editable Pay Settings** — Hourly rate, tax %, overtime rules
- **Personal Expense Tracking** — Grocery, phone, WiFi, food, car maintenance, insurance, misc
- **Weekly & Monthly Summaries**
- **Interactive Charts** — Earnings trend, fuel vs earnings, hours & deliveries, expense breakdown
- **Export to CSV**
- **Cloud Database** — Data saved online, access from any device

## 🚀 Deploy to Render.com (Free Hosting)

### Step 1: Create a GitHub Repository
1. Go to [github.com](https://github.com) and sign in
2. Click the **+** button (top right) → **"New repository"**
3. Name it: `dominos-tracker`
4. Make it **Public**
5. Check **"Add a README file"**
6. Click **"Create repository"**

### Step 2: Upload These Files
In your new repo, click **"Add file"** → **"Upload files"** and upload ALL these files:
- `server.js`
- `package.json`
- `public/index.html`
- `public/app.js`
- `.gitignore`
- `README.md`

**OR** use drag & drop to upload the entire folder contents.

### Step 3: Deploy on Render
1. Go to [render.com](https://render.com) and sign up (free)
2. Click **"New +"** → **"Web Service"**
3. Connect your GitHub account and select `dominos-tracker` repo
4. Render will auto-detect Node.js
5. Set these settings:
   - **Name:** dominos-tracker
   - **Region:** closest to you
   - **Branch:** main
   - **Build Command:** `npm install`
   - **Start Command:** `node server.js`
   - **Plan:** Free
6. Click **"Create Web Service"**
7. Wait 2-3 minutes for deployment
8. Your site will be live at: `https://dominos-tracker.onrender.com`

### Step 4: Use Your Tracker
1. Open your live URL
2. Click **"Create Account"** to register
3. Log in and start tracking!

## 🔧 Tech Stack
- **Backend:** Node.js + Express
- **Database:** SQLite (auto-created, no setup needed)
- **Frontend:** HTML/CSS/JS + Chart.js
- **Hosting:** Render (free tier)

## 📝 Notes
- Free Render sites "sleep" after 15 min of inactivity (wake up in ~30 sec)
- Data persists in SQLite database file
- Each user has their own isolated data
