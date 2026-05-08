# 💰 AdsCash - Complete Setup Guide

## What's Included
- `index.html` — Complete frontend (works standalone with localStorage)
- `server.js` — Node.js/Express backend API
- `schema.sql` — MySQL database schema
- `package.json` — Node dependencies
- `.env.example` — Environment variables template

---

## 🚀 OPTION 1: Deploy Frontend Only (Fastest - No Backend Needed)
The `index.html` works as a complete standalone app using browser localStorage.

1. Upload `index.html` to Netlify, Vercel, or any static hosting
2. Done! All data stored in users' browsers.

**Admin Login:** username: `eesha10` | password: `admin2025`

---

## 🖥️ OPTION 2: Full Stack with MySQL Backend

### Requirements
- Node.js 18+
- MySQL 8.0+
- A server (VPS, Railway, Render, etc.)

### Step 1: Database Setup
```bash
mysql -u root -p -e "CREATE DATABASE adscash;"
mysql -u root -p adscash < schema.sql
```

### Step 2: Set Admin Password
```bash
node -e "const b=require('bcryptjs');b.hash('admin2025',10).then(h=>console.log('Hash:',h))"
```
Copy the hash and update the users table:
```sql
UPDATE users SET password_hash='YOUR_HASH_HERE' WHERE username='eesha10';
```

### Step 3: Configure Environment
```bash
cp .env.example .env
# Edit .env with your database credentials
```

### Step 4: Install & Run
```bash
npm install
npm start
```

### Step 5: Connect Frontend to Backend
In `index.html`, the frontend uses localStorage by default.
To connect to the backend, replace the `DB` object calls with `fetch()` API calls to your backend URL.

---

## 🌐 Deploy to Railway (Recommended Free Hosting)

1. Push code to GitHub
2. Go to [railway.app](https://railway.app) → New Project → Deploy from GitHub
3. Add MySQL plugin
4. Set environment variables from `.env.example`
5. Deploy!

---

## 📋 Admin Panel Access
- URL: Login with admin credentials
- **Username:** `eesha10`
- **Password:** `admin2025`
- **Change password immediately after first login!**

### Admin Capabilities:
- ✅ See all users with real balances
- ✅ Ban / Unban users
- ✅ Forfeit user balance
- ✅ Approve / Reject withdrawals (auto-refunds on reject)
- ✅ See all ads watched (full log)
- ✅ View total & pending withdrawals
- ✅ Add / Delete ad tasks
- ✅ Overview stats dashboard

---

## 💸 Withdrawal Methods
| Method | Details |
|--------|---------|
| 🏦 Bank Transfer (Nigeria) | Bank name, account number, account name |
| ₿ Bitcoin | Wallet address |
| 💎 USDT TRC20 | Wallet address |

---

## ⚙️ Key Settings
| Setting | Value |
|---------|-------|
| Earn per ad | $0.10 |
| Per referral | $0.20 |
| Min withdrawal | $10.00 |
| Max ads/day | 20 |
| 72h reset | Yes |
| Ads needed to withdraw | 80 total |
| Referral threshold | 5 ads watched |

---

## 🛡️ Security Notes
1. Change `JWT_SECRET` in `.env` before going live
2. Change admin password immediately
3. Use HTTPS in production
4. Keep your `.env` file private — never commit it to git

---

## 📞 Support
- Email: ola068527@gmail.com
- Telegram: @eesha10
