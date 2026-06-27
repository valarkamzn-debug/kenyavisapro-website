# UptimeRobot Setup Guide - Keep Your Render Backend Awake

## Step 1: Sign Up for UptimeRobot (FREE)

1. Go to: https://uptimerobot.com
2. Click "Sign Up" (top right)
3. Enter:
   - Email: your email
   - Password: create a password
4. Click "Register"
5. Verify your email (check inbox)

## Step 2: Add Your Backend Monitor

1. Log in to UptimeRobot dashboard
2. Click the GREEN BUTTON: "+ Add New Monitor"
3. Fill in these details:

### Monitor Settings:

| Setting | Value |
|---------|-------|
| **Monitor Type** | HTTP(s) |
| **Friendly Name** | KenyaVisaPro Backend |
| **URL** | https://kenyavisapro-backend.onrender.com/api/health |
| **Monitoring Interval** | 5 minutes (free plan) |

4. Click "Create Monitor"

## Step 3: That's It!

UptimeRobot will now ping your backend every 5 minutes, keeping it awake 24/7.

### What You'll See:
- Green status: "Up" (your server is running)
- Response time: how fast it responds
- Uptime percentage: 99.9%+

## Step 4 (Optional): Get Alerts

If your server goes down, UptimeRobot can notify you:

1. Click on your monitor
2. Click "Alert Contacts"
3. Add:
   - Email notifications
   - SMS (paid)
   - Telegram (free)
   - Discord/Slack (free)

## How It Works

```
Every 5 minutes:
  UptimeRobot → pings your Render backend
  Your server → responds with {"status":"ok"}
  Render sees → "this app is active, don't sleep"
```

Result: Your backend stays awake 24/7, so payments are always instant!

## Cost: FREE

- Up to 50 monitors
- 5-minute checks
- Email alerts
- No credit card needed

## Alternative: Cron-Job.org (Also Free)

If you prefer:
1. Go to https://cron-job.org
2. Sign up
3. Create job: https://kenyavisapro-backend.onrender.com/api/health
4. Set to run every 5 minutes
5. Done!
