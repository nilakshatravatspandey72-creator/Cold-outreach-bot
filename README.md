# Cold-outreach-bot
AI-powered cold outreach automation with lead discovery, personalization, email scheduling, reply tracking, CRM, analytics, and reporting.
# 🚀 Cold Email Bot

An AI-powered cold outreach platform built with Node.js. It brings lead discovery, qualification, personalized email generation, automated sending, reply tracking, CRM, scheduling, and analytics into one dashboard.

## ✨ Features

* 🎯 **Lead Discovery & Qualification** — Find leads and automatically score them.
* 🤖 **AI Personalization** — Generate outreach messages based on lead information and selected services.
* 👥 **Lead CRM** — Search, filter, manage statuses, add notes, and view lead profiles.
* 📧 **SMTP Email Sending** — Send emails through Nodemailer.
* 🧪 **Mock Mode** — Test the entire workflow without sending real emails.
* ⏰ **Automated Scheduling** — Configure sending days, times, limits, and service categories.
* 💬 **Reply Inbox** — Track replies, classify sentiment, and sync lead statuses.
* 🛑 **Suppression & Opt-Outs** — Prevent further outreach to opted-out leads.
* 📊 **Analytics Dashboard** — Track leads, emails, replies, campaigns, and conversion funnels.
* 📄 **Reports & Exports** — Export replies as CSV/PDF and generate daily or weekly performance reports.
* 💾 **Local Data Storage** — Runs without requiring an external database.

## 🛠️ Requirements

* Node.js 18+ recommended
* npm
* An SMTP email account for real email sending

## ⚡ Setup

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd cold-email-bot
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start the server

```bash
npm start
```

Then open:

```text
http://localhost:3000
```

### 4. ⚙️ Configure Email

Open **Settings** in the dashboard and configure your SMTP host, port, username, password, sender name, and sender email.

### 5. 🧪 Test Safely

Enable **Mock Mode** first. This lets you test the outreach workflow without accidentally sending real emails.

### 6. 🚀 Start Outreach

Once everything is tested, configure your SMTP account, choose your services, set sending limits and schedules, then enable the bot.

## 📌 Notes

The project includes seeded mock companies and replies so you can explore the dashboard immediately.

For real outreach, make sure your campaigns follow applicable email, privacy, and anti-spam requirements.

All application data is stored locally, so no separate database setup is required.

**Built to automate the boring parts of outreach — while keeping the human part in control. 🤝**
