WA-SNATCH v3.0 — WA Security Lab

Flask-Based WhatsApp Security Research & Monitoring Dashboard

«A security research project demonstrating web security monitoring, simulated OTP verification, service-worker behaviour, Telegram notifications and real-time event monitoring.»

⚠️ Security Notice: This project must only be used in authorized security research environments. It must not be used to impersonate WhatsApp, collect real verification codes, hijack accounts, or access devices without permission.

---

1. Project Overview

WA Security Lab is a Python Flask-based web application designed to demonstrate security monitoring and authentication-related web technologies.

The application uses:

- Python 3
- Flask
- SQLite
- Flask-SocketIO
- Telegram Bot API
- HTML, CSS and JavaScript
- Service Workers

2. Features

Dashboard

- Web-based security dashboard.
- Security event monitoring.
- Real-time Socket.IO updates.
- System statistics.
- Research activity logs.

Authentication Research

- Simulated OTP verification.
- Test phone-number validation.
- Authentication event logging.
- No collection of real WhatsApp verification codes.

Database

- SQLite database.
- Security event records.
- Research session records.
- Timestamped activity logs.

Telegram Notifications

- Security event notifications.
- Dashboard alerts.
- Research activity updates.

Service Worker Research

- Service-worker registration demonstration.
- Browser lifecycle monitoring.
- Cache behaviour demonstration.
- User-controlled registration and removal.

3. Project Structure

WA-SNATCH/
│
├── app.py
├── requirements.txt
├── README.md
├── wa_snatch.db
│
├── templates/
│   ├── dashboard.html
│   └── victim.html
│
├── static/
│   ├── css/
│   │   ├── dashboard.css
│   │   └── style.css
│   │
│   ├── js/
│   │   ├── dashboard.js
│   │   └── security.js
│   │
│   └── images/
│       └── logo.png
│
└── .env.example

4. Requirements

- Python 3.10+
- pip
- Flask
- SQLite
- Internet connection for optional Telegram notifications

5. Installation

Clone the repository:

git clone YOUR_REPOSITORY_URL

Enter the project directory:

cd WA-SNATCH

Create a virtual environment:

python -m venv venv

Activate it:

Linux / Termux:

source venv/bin/activate

Windows:

venv\Scripts\activate

Install dependencies:

pip install -r requirements.txt

6. Environment Configuration

Create a ".env" file using ".env.example" as a template.

Example:

SECRET_KEY=replace_with_a_secure_random_secret
PORT=5000

TELEGRAM_BOT_TOKEN=
TELEGRAM_CHAT_ID=

Never publish your Telegram bot token or secret key.

7. Running the Application

Start the Flask application:

python app.py

Open your browser:

http://127.0.0.1:5000

For a production deployment, configure HTTPS, authentication, access controls and secure database storage.

8. API Documentation

The defensive research edition can expose these endpoints:

Endpoint| Method| Purpose
"/"| GET| Dashboard
"/api/stats"| GET| Research statistics
"/api/events"| GET| Security event records
"/api/simulate"| POST| Simulated authentication event
"/api/health"| GET| Application health
"/sw.js"| GET| Safe service-worker demonstration

All simulation endpoints must use test data and must not interact with real WhatsApp authentication services.

9. Security Recommendations

- Use HTTPS.
- Restrict administrative access.
- Protect environment variables.
- Validate all incoming requests.
- Use parameterized SQL queries.
- Never store real OTPs or passwords.
- Restrict Telegram commands to authorized administrators.
- Do not expose operating-system shell commands through HTTP or Telegram.
- Provide a way to unregister service workers.
- Maintain audit logs.

10. Deployment

Supported deployment environments include:

- Render
- Railway
- Fly.io
- Local Linux servers
- Termux development environments

Check each provider's current free-tier limits before deployment.

11. Disclaimer

WA Security Lab is an independent educational security research project.

It is not affiliated with WhatsApp, Meta or any of their subsidiaries.

The project is intended for authorized testing, security education and defensive research.

The developers are not responsible for unauthorized use, privacy violations or misuse of the software.

---

Project: WA Security Lab
Version: 3.0
Backend: Python / Flask
Database: SQLite
Real-time: Flask-SocketIO
Notifications: Telegram Bot API
License: MIT (subject to third-party dependencies)
