# 💧 AquaTrack — Full Stack Water Usage Tracker

A complete Node.js/Express backend connected to the AquaTrack frontend. When a user submits the **Contact Form**, they instantly receive a **confirmation email** at the address they entered.

---

## 📁 Project Structure

```
aquatrack/
├── server.js          ← Express backend (email API)
├── package.json       ← Dependencies
├── .env               ← Your secrets (create from .env.example)
├── .env.example       ← Template for environment variables
└── public/
    └── index.html     ← Frontend (served by Express)
```

---

## 🚀 Setup & Run (Step-by-Step)

### Step 1 — Install Node.js
Download from https://nodejs.org (use the LTS version).

### Step 2 — Install dependencies
Open a terminal inside the `aquatrack/` folder and run:
```bash
npm install
```

### Step 3 — Create your `.env` file
```bash
cp .env.example .env
```
Then open `.env` and fill in your Gmail details:
```
PORT=3000
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password_here
EMAIL_FROM=AquaTrack <your_email@gmail.com>
```

### Step 4 — Get a Gmail App Password
> ⚠️ You MUST use an **App Password**, NOT your normal Gmail password.

1. Go to [myaccount.google.com](https://myaccount.google.com)
2. Click **Security** → Enable **2-Step Verification** (if not already on)
3. Go to **Security** → **App Passwords**
4. Select app: **Mail**, device: **Other** → name it "AquaTrack"
5. Copy the 16-character password into your `.env` as `EMAIL_PASS`

### Step 5 — Start the server
```bash
npm start
```

### Step 6 — Open the website
Visit: **http://localhost:3000**

---

## 📧 How Email Works

When someone submits the Contact form:

| Email | Recipient | Content |
|-------|-----------|---------|
| **Confirmation** | The user (their email address) | Branded thank-you email with their message preview |
| **Notification** | You (EMAIL_USER) | Full message details so you can reply |

---

## 🔌 API Endpoint

### `POST /send-email`
**Body (JSON):**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "subject": "Feedback",
  "message": "Great project!"
}
```
**Response (success):**
```json
{ "success": true }
```
**Response (error):**
```json
{ "success": false, "error": "Error message here" }
```

---

## 🌐 Deploy Online (Optional)

To make your site publicly accessible:

| Platform | How |
|----------|-----|
| **Railway.app** | Connect GitHub repo → auto-deploy |
| **Render.com** | Free tier, add env vars in dashboard |
| **Heroku** | `heroku create` → `git push heroku main` |

Set your environment variables in the platform's dashboard instead of `.env`.

---

## 🛠 Troubleshooting

| Problem | Solution |
|---------|----------|
| `Invalid login` error | Make sure you used an **App Password**, not your Gmail password |
| Emails go to spam | Add a proper FROM name in `EMAIL_FROM` |
| `ECONNREFUSED` | Make sure server is running (`npm start`) |
| Port 3000 in use | Change `PORT=3001` in `.env` |

---

*Built as a B.Tech Computer Engineering project — Maharashtra, India*
