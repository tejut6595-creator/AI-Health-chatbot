# 🏥 AI Health Chatbot for Rural Areas

> An AI-powered health guidance system built for underserved communities with limited access to healthcare. Describe your symptoms in plain language and get instant condition suggestions, personalized recommendations, and nearby facility directions — in 6 regional languages.

![Tech Stack](https://img.shields.io/badge/stack-Next.js%20%7C%20Fastify%20%7C%20FastAPI%20%7C%20Expo-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Docker](https://img.shields.io/badge/docker-ready-blue)

---

## ✨ Features

- 💬 **Conversational symptom collection** — free-text input with AI extraction
- 🧠 **ML-powered condition detection** — scikit-learn classifier with LLM fallback
- 🚨 **Emergency detection** — instant alert for chest pain, difficulty breathing, etc.
- 💊 **Personalized recommendations** — filtered by your allergies and conditions
- 🗺️ **Nearby facility finder** — PHCs, CHCs, ASHA workers sorted by distance
- 🌐 **6 regional languages** — English, Hindi, Tamil, Telugu, Bengali, Marathi
- 🎤 **Voice input** — speak your symptoms, confirm before sending
- 📱 **Mobile app** — Expo React Native for iOS and Android
- 🌙 **Dark/light mode** — persisted preference
- 📶 **Offline support** — message queue syncs when connectivity restores
- 🔒 **Secure** — JWT auth, AES-256 encryption, bcrypt passwords, OTP verification

---

## 🖥️ Live Demo Screenshots

| Chat Interface | Emergency Alert | Facility Finder |
|---|---|---|
| Describe symptoms → get conditions | Instant alert for emergencies | Find nearest health centers |

---

## 🏗️ Architecture

```
Browser / Mobile App
        │
    Nginx (:80)
   ┌────┴────┐
   │         │
frontend   /api/
(:3000)   (:4000)
            │
         Fastify API
        ┌───┼───┐
        │   │   │
    Postgres Redis ML-Service
    (:5432) (:6379) (:8000)
                    │
              scikit-learn
              + LLM fallback
```

### Tech Stack

| Layer | Technology |
|---|---|
| Web Frontend | Next.js 14, TypeScript, Tailwind CSS, shadcn/ui |
| Mobile App | Expo React Native, TypeScript, NativeWind |
| Admin Dashboard | Next.js 14, TypeScript |
| Backend API | Node.js, Fastify, TypeScript, Prisma |
| ML Microservice | Python, FastAPI, scikit-learn, Pydantic |
| Database | PostgreSQL 15 |
| Cache / Sessions | Redis 7 |
| Infrastructure | Docker, Docker Compose, Nginx |

---

## 🚀 Quick Start (Docker)

### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop) installed and running
- Node.js 20+ (only for generating secrets)

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/ai-health-chatbot.git
cd ai-health-chatbot
```

### 2. Set up environment variables

```bash
cp .env.example .env
```

Generate your secrets:

```bash
# Run each command and paste the output into .env
node -e "console.log('JWT_SECRET=' + require('crypto').randomBytes(32).toString('hex'))"
node -e "console.log('ENCRYPTION_KEY=' + require('crypto').randomBytes(32).toString('hex'))"
```

Your `.env` minimum required values:
```env
JWT_SECRET=your_64_char_hex_string
ENCRYPTION_KEY=your_64_char_hex_string
```

### 3. Start everything

```bash
docker-compose up --build
```

First build takes ~3-5 minutes. After that it's fast.

### 4. Open the app

| Service | URL |
|---|---|
| **Web App** | http://localhost |
| **Admin Dashboard** | http://localhost:3001 |
| **API Health Check** | http://localhost:4000/health |
| **ML Service Health** | http://localhost:8000/health |

---

## 👤 Default Admin Account

After the app starts, a seed admin account is created:

```
Email:    admin@healthchatbot.com
Password: Admin@12345
```

Login at `http://localhost:3001`

---

## 📁 Project Structure

```
ai-health-chatbot/
├── apps/
│   ├── frontend/          # Next.js 14 web app (PWA)
│   │   ├── src/app/       # App Router pages
│   │   ├── src/components/# Chat, Facilities, UI components
│   │   ├── src/hooks/     # useChat, useAuth, useVoiceInput
│   │   └── src/lib/       # API client, auth helpers, i18n
│   ├── mobile/            # Expo React Native app
│   │   ├── src/app/       # Expo Router screens
│   │   ├── src/components/# ChatBubble, FacilityCard, OfflineBanner
│   │   └── src/services/  # API client, offline queue, local cache
│   └── admin/             # Admin dashboard
│       └── src/app/       # Metrics, user management, facility CRUD
├── services/
│   ├── api/               # Fastify REST API
│   │   ├── src/routes/    # auth, chat, profile, facilities, admin
│   │   ├── src/services/  # Business logic
│   │   ├── src/middleware/ # JWT auth, rate limit, CORS, trace ID
│   │   └── prisma/        # Database schema + seed
│   └── ml-service/        # Python ML microservice
│       ├── app/models/    # Symptom classifier + LLM client
│       ├── app/routers/   # /predict endpoint
│       └── app/data/      # symptom_mappings.json (51 conditions)
├── nginx/
│   └── nginx.conf         # Reverse proxy (SSE support included)
├── docker-compose.yml
└── .env.example
```

---

## 🔧 Local Development (without Docker)

### API Service

```bash
cd services/api
cp .env.example .env
# Edit .env with your local Postgres and Redis URLs

npm install
npx prisma migrate dev
npx prisma db seed
npm run dev
```

### ML Service

```bash
cd services/ml-service
python -m venv .venv

# Windows
.venv\Scripts\activate

# Mac/Linux
source .venv/bin/activate

pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

### Frontend

```bash
cd apps/frontend
cp .env.example .env.local
npm install
npm run dev
# Open http://localhost:3000
```

### Mobile App

```bash
cd apps/mobile
npm install
npx expo start
# Scan QR code with Expo Go app on your phone
```

---

## 🧪 Running Tests

```bash
# API tests (unit + integration + smoke)
cd services/api
npm test

# ML service tests (property-based with Hypothesis)
cd services/ml-service
pytest

# Frontend tests
cd apps/frontend
npm test
```

---

## 🌍 Deploying to Railway (free)

1. Push this repo to GitHub
2. Go to [railway.app](https://railway.app) → **Login with GitHub**
3. Click **New Project** → **Deploy from GitHub repo**
4. Select this repository
5. Add environment variables in the Railway dashboard:
   - `JWT_SECRET`
   - `ENCRYPTION_KEY`
6. Railway auto-deploys on every push to `main`

---

## 🔑 Environment Variables

| Variable | Required | Description |
|---|---|---|
| `JWT_SECRET` | ✅ | Secret for signing JWTs (min 32 chars) |
| `ENCRYPTION_KEY` | ✅ | AES-256 key as 64-char hex string |
| `DATABASE_URL` | ✅ | PostgreSQL connection string |
| `REDIS_HOST` | ✅ | Redis hostname |
| `TWILIO_ACCOUNT_SID` | Optional | For OTP SMS verification |
| `TWILIO_AUTH_TOKEN` | Optional | For OTP SMS verification |
| `OPENAI_API_KEY` | Optional | LLM fallback for low-confidence predictions |
| `SENDGRID_API_KEY` | Optional | New-IP login email alerts |

See `.env.example` for the full list.

---

## 📱 Mobile App (Expo)

The mobile app mirrors all web features with offline support:

```bash
cd apps/mobile
npx expo start
```

- Scan the QR code with **Expo Go** (iOS/Android)
- Or press `a` for Android emulator, `i` for iOS simulator

---

## 🛡️ Security Features

- Passwords hashed with **bcrypt** (cost factor 12)
- Sensitive health data encrypted with **AES-256-GCM**
- JWT tokens with **24h expiry** + 30-day refresh rotation
- **Redis token blacklist** for instant logout
- **Rate limiting** — 60 requests/min per user
- **Account lockout** after 3 failed login attempts
- **PII redacted** from all server logs
- New-IP login **email notifications**

---

## 🤝 Contributing

1. Fork the repo
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m 'Add my feature'`
4. Push to the branch: `git push origin feature/my-feature`
5. Open a Pull Request

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgements

Built to improve healthcare access for rural communities in India and similar underserved regions worldwide.
