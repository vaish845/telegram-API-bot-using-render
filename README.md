# 🤖 Telegram Chatbot using Python & Render

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-2.x-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com)
[![Telegram](https://img.shields.io/badge/Telegram_Bot_API-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://core.telegram.org/bots/api)
[![Render](https://img.shields.io/badge/Deployed_on-Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://render.com)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

A simple yet powerful **Telegram Chatbot** built using Python and deployed on the cloud via **Render**. The bot interacts with users in real-time on Telegram, responding to messages, greetings, queries, and custom commands — available 24/7 without any local server.

---

## 📌 Table of Contents

- [Features](#-features)
- [Technologies Used](#-technologies-used)
- [Project Structure](#-project-structure)
- [How It Works](#-how-it-works)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Configuration](#configuration)
  - [Running Locally](#running-locally)
- [Deployment on Render](#-deployment-on-render)
- [Bot Commands](#-bot-commands)
- [Use Cases](#-use-cases)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🚀 Features

- 💬 **Smart Replies** — Responds to messages like `"hi"`, `"how are you"`, and more
- 🤖 **Automated Logic** — Rule-based response engine using Python
- 🌐 **Cloud Hosted** — Deployed on Render; no local server needed
- ⚡ **Lightweight** — Fast, minimal footprint using Flask/FastAPI
- 🔄 **Real-Time** — Webhook-based communication with Telegram API
- 📡 **Always Online** — 24/7 availability via Render's free tier
- 🔒 **Secure** — Token-based authentication via environment variables

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| **Python 3.10+** | Core backend logic |
| **Flask / FastAPI** | Web server to receive webhook events |
| **Telegram Bot API** | Communication with Telegram platform |
| **Render** | Cloud deployment and hosting |
| **python-telegram-bot** | Python wrapper for Telegram Bot API |
| **dotenv** | Environment variable management |

---

## 📁 Project Structure

```
telegram-chatbot/
│
├── app.py                  # Main application entry point
├── bot.py                  # Bot logic and message handlers
├── requirements.txt        # Python dependencies
├── render.yaml             # Render deployment configuration
├── .env.example            # Sample environment variables
├── .gitignore              # Files to ignore in version control
└── README.md               # Project documentation
```

---

## ⚙️ How It Works

```
User sends message on Telegram
        │
        ▼
Telegram servers receive the message
        │
        ▼
Telegram forwards it to your Webhook URL (Render)
        │
        ▼
Flask/FastAPI server receives the POST request
        │
        ▼
Python bot logic processes the message
        │
        ▼
Bot sends a response back via Telegram API
        │
        ▼
User receives the reply in real-time ✅
```

---

## 🏁 Getting Started

### Prerequisites

- Python **3.10+** installed
- A **Telegram account**
- A bot token from **[@BotFather](https://t.me/BotFather)** on Telegram
- A **Render** account for deployment
- `git` installed on your machine

---

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/your-username/telegram-chatbot.git
   cd telegram-chatbot
   ```

2. **Create and activate a virtual environment**

   ```bash
   python -m venv venv

   # On Windows
   venv\Scripts\activate

   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

---

### Configuration

1. Copy the sample environment file:

   ```bash
   cp .env.example .env
   ```

2. Open `.env` and fill in your credentials:

   ```env
   BOT_TOKEN=your_telegram_bot_token_here
   WEBHOOK_URL=https://your-app-name.onrender.com
   PORT=5000
   ```

> ⚠️ **Never commit your `.env` file or expose your `BOT_TOKEN` publicly.**

---

### Running Locally

```bash
python app.py
```

For local testing with a webhook, use **[ngrok](https://ngrok.com/)** to expose your local server:

```bash
ngrok http 5000
```

Then set the Telegram webhook to the ngrok URL:

```
https://api.telegram.org/bot<YOUR_BOT_TOKEN>/setWebhook?url=https://your-ngrok-url.ngrok.io/webhook
```

---

## 🌍 Deployment on Render

1. **Push your code to GitHub**

   ```bash
   git add .
   git commit -m "Initial commit"
   git push origin main
   ```

2. **Create a new Web Service on [Render](https://render.com)**

   - Connect your GitHub repository
   - Set **Build Command**: `pip install -r requirements.txt`
   - Set **Start Command**: `python app.py`

3. **Add Environment Variables** in Render Dashboard

   | Key | Value |
   |---|---|
   | `BOT_TOKEN` | Your Telegram bot token |
   | `WEBHOOK_URL` | Your Render public URL |
   | `PORT` | `5000` |

4. **Deploy** — Render will build and deploy your app automatically.

5. **Set the Webhook** — Once deployed, register the webhook:

   ```
   https://api.telegram.org/bot<YOUR_BOT_TOKEN>/setWebhook?url=https://your-app.onrender.com/webhook
   ```

✅ Your bot is now live and accessible 24/7!

---

## 🤖 Bot Commands

| Command | Description |
|---|---|
| `/start` | Welcome message and bot introduction |
| `/help` | List of available commands |
| `/about` | Information about this bot |
| `hi` / `hello` | Friendly greeting response |
| `how are you` | Bot replies with its status |

---

## 📌 Use Cases

- 🎓 **Learning Projects** — Understand API integration and webhooks
- 🤝 **Customer Support** — Basic automated FAQ bot
- 📋 **Task Automation** — Trigger scripts or notifications via Telegram
- 🔔 **Alerts & Notifications** — Send automated alerts to users or groups
- 🧪 **Prototyping** — Quickly test chatbot logic before scaling

---

## 🤝 Contributing

Contributions are welcome! Here's how to get started:

1. Fork the repository
2. Create a new branch: `git checkout -b feature/your-feature-name`
3. Make your changes and commit: `git commit -m "Add your feature"`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a **Pull Request**

Please ensure your code follows PEP 8 style guidelines and includes relevant comments.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 🙌 Acknowledgements

- [Telegram Bot API](https://core.telegram.org/bots/api) — For the amazing bot platform
- [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot) — Python wrapper library
- [Render](https://render.com) — For free and easy cloud hosting
- [Flask](https://flask.palletsprojects.com) — Lightweight Python web framework

---

<p align="center">
  Made with ❤️ using Python & Telegram Bot API
</p>
