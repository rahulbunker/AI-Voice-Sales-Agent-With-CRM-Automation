# 🤖 AI Voice Sales Agent With CRM Automation

> An intelligent AI-powered voice agent that automates sales conversations, handles customer queries, and seamlessly integrates with CRM systems to manage leads, track interactions, and improve sales efficiency.

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.1.0-black?logo=flask)
![Firebase](https://img.shields.io/badge/Firebase-Firestore-orange?logo=firebase)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow?logo=javascript)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📌 Table of Contents

- [About The Project](#about-the-project)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Setup](#environment-setup)
- [Usage](#usage)
- [API Endpoints](#api-endpoints)
- [CRM Automation](#crm-automation)
- [Contributing](#contributing)
- [License](#license)

---

## 📖 About The Project

The **AI Voice Sales Agent** is a full-stack web application designed to automate the sales process using artificial intelligence. It handles inbound and outbound sales calls, processes natural language, captures lead data, and automatically syncs everything to a Firebase-powered CRM — eliminating manual data entry and improving sales team productivity.

---

## ✨ Features

- 🎙️ **AI-Powered Voice Conversations** — Handles real-time sales calls using NLP
- 📞 **Outbound Call Automation** — Automatically initiates and manages outbound sales calls
- 🗄️ **CRM Integration** — Syncs leads, call logs, and customer interactions to Firebase Firestore
- 📊 **Lead Management** — Tracks lead status, history, and follow-ups automatically
- 🌐 **Web Dashboard** — Clean frontend to monitor calls and manage CRM data
- 🔐 **Secure Config** — Environment-based secrets management with `.env`
- ☁️ **Firebase Ready** — Firestore rules and config pre-configured for deployment

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python, Flask 3.1.0 |
| Database / CRM | Firebase Firestore |
| Authentication | Firebase Admin SDK |
| Frontend | HTML, CSS, JavaScript (ES6+) |
| Environment | python-dotenv |
| HTTP Requests | requests 2.32.3 |

---

## 📁 Project Structure

```
AI-Voice-Sales-Agent-With-CRM-Automation/
│
├── static/                  # CSS, JS, assets
├── templates/               # HTML templates (Jinja2)
├── thesis/                  # Research/documentation files
│
├── main.py                  # Main Flask application & routes
├── outbound.py              # Outbound call logic & automation
├── firebase_config.json     # Firebase project configuration
├── firebase.json            # Firebase deployment config
├── firestore.rules          # Firestore security rules
├── requirements.txt         # Python dependencies
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- Python 3.10+
- pip
- A Firebase project (with Firestore enabled)
- API keys for your voice/AI provider

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/rahulbunker/AI-Voice-Sales-Agent-With-CRM-Automation.git
cd AI-Voice-Sales-Agent-With-CRM-Automation
```

**2. Create a virtual environment**

```bash
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

### Environment Setup

**4. Create a `.env` file in the root directory**

```env
FLASK_SECRET_KEY=your_secret_key_here
FIREBASE_CREDENTIALS_PATH=firebase_config.json
AI_VOICE_API_KEY=your_voice_api_key_here
AI_VOICE_API_URL=https://api.your-voice-provider.com
```

**5. Add your Firebase credentials**

- Go to Firebase Console → Project Settings → Service Accounts
- Generate a new private key
- Save it as `firebase_config.json` in the root directory

---

## ▶️ Usage

**Run the Flask development server:**

```bash
python main.py
```

The app will be available at: `http://localhost:5000`

**To trigger outbound calls:**

```bash
python outbound.py
```

---

## 🔗 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | Dashboard home page |
| `POST` | `/call/inbound` | Handle incoming voice call webhook |
| `POST` | `/call/outbound` | Initiate an outbound sales call |
| `GET` | `/crm/leads` | Fetch all leads from Firestore |
| `POST` | `/crm/leads` | Add a new lead to CRM |
| `PUT` | `/crm/leads/<id>` | Update lead status or details |

> ⚠️ Endpoints may vary — refer to `main.py` for the full route list.

---

## 🗃️ CRM Automation

The system automatically:

- **Creates a new lead** when a call is initiated or received
- **Logs every interaction** (call duration, sentiment, outcome) to Firestore
- **Updates lead status** based on conversation outcome (Interested / Not Interested / Follow-up)
- **Stores call transcripts** for future reference and training

All data is secured using Firestore security rules defined in `firestore.rules`.

---

## 🤝 Contributing

Contributions are welcome! Here's how:

```bash
# 1. Fork the repo
# 2. Create your feature branch
git checkout -b feature/AmazingFeature

# 3. Commit your changes
git commit -m 'Add some AmazingFeature'

# 4. Push to the branch
git push origin feature/AmazingFeature

# 5. Open a Pull Request
```

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

## 👨‍💻 Author

**Rahul Bunker**
- GitHub: [@rahulbunker](https://github.com/rahulbunker)

---

> ⭐ If you found this project helpful, please give it a star!
