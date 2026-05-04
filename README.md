# 🛡️ SecureCall Guard

**SecureCall Guard** is a production-ready Android application that silently blocks unwanted calls using Android's official **Caller ID & Spam** role (`CallScreeningService`). It supports manual blacklisting, spam-prefix detection, blocking hidden/private numbers, and optionally blocking all non-contact callers — all without ringing your phone.

> Developed by **Sapreet Singh** — cybercrime expert & privacy advocate.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🚫 **Blacklist** | Manually add any phone number to a persistent block list |
| 🔕 **Block Unknown Numbers** | Silently reject hidden / private caller-ID calls |
| 👥 **Block Non-Contacts** | Reject any caller not saved in your contacts |
| 🤖 **Spam Prefix Detection** | Auto-detects common telemarketer & toll-free prefixes |
| 📋 **Call Logs** | Full history of every blocked call with block reason |
| 🔔 **Blocked Call Notifications** | Instant notification showing who was blocked and why |
| 🛑 **Silent Rejection** | Calls are rejected silently — no ring, no disturbance |
| ℹ️ **About Screen** | Developer credentials, mission, and privacy philosophy |

---

## 📱 Screens

| Screen | Purpose |
|---|---|
| **Home** | Live status — role activation, permission health checks, quick stats |
| **Blacklist** | Add / remove / search numbers in your block list |
| **Call Logs** | Browse all blocked calls, filter by reason, clear history |
| **Settings** | Toggle Block Unknown & Block Non-Contacts switches |
| **About** | Developer info, social links, app mission |

---

## 🔒 How Call Screening Works

Every incoming call is evaluated in order:

```
1. Hidden number (no caller ID)?
   → Blocked if "Block Unknown Numbers" is ON

2. Spam prefix detected? (e.g., 1800, 0800, 140x)
   → Blocked automatically

3. Number in manual blacklist?
   → Blocked

4. Number not in contacts?
   → Blocked if "Block Non-Contacts" is ON

5. Otherwise → Call is allowed through
```

Each blocked call is **silently rejected**, **logged to the database**, and **notified** to the user.

---

### First-Time Setup (on device)
1. Open the app → tap **"Activate"** on the Home screen
2. Go to **Settings → Default Apps → Caller ID & spam app**
3. Select **SecureCall Guard**
4. Grant all requested permissions
5. The app is now actively screening every incoming call

---

## 👨‍💻 Developer

**Sapreet Singh**  
Cybercrime Expert | Privacy & Women's Safety Advocate

- App mission: protect users from spam, harassment, and unwanted intrusions
- Built with a security-first mindset on Android's official screening APIs

---

## 📄 License

This project is proprietary software. All rights reserved © 2026 Sapreet Singh.
