# 📔 MoodNote - Ứng Dụng Nhật Ký Cảm Xúc Thông Minh

![Node.js](https://img.shields.io/badge/Node.js-LTS-339933?logo=node.js&logoColor=white)
![React Native](https://img.shields.io/badge/React%20Native-0.81-61DAFB?logo=react&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.104-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791?logo=postgresql&logoColor=white)
![License](https://img.shields.io/badge/License-ISC-blue.svg)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow)

> Ghi chép nhật ký cảm xúc, AI phân tích, gợi ý nhạc thông minh dựa trên tâm trạng

**MoodNote** là một hệ thống toàn diện cho phép người dùng ghi lại cảm xúc hàng ngày, nhận phân tích AI tự động, và được gợi ý nhạc phù hợp với tâm trạng hiện tại.

---

## 📑 Mục Lục

- [Quick Start](#-quick-start)
- [Tổng Quan Dự Án](#-tổng-quan-dự-án)
- [Kiến Trúc Hệ Thống](#-kiến-trúc-hệ-thống)
- [Cách Cài Đặt](#-cách-cài-đặt)
- [Chạy Ứng Dụng](#-chạy-ứng-dụng)
- [Cấu Trúc Dự Án](#-cấu-trúc-dự-án)
- [Các Tính Năng Chính](#-các-tính-năng-chính)
- [Technology Stack](#-technology-stack)
- [API Documentation](#-api-documentation)
- [Contribute](#-contribute)
- [Troubleshooting](#-troubleshooting)
- [Resources](#-resources)

---

## 🚀 Quick Start

### Yêu cầu tối thiểu

- **Node.js** v18+ (Backend, Admin)
- **Python** 3.11+ (AI Service)
- **PostgreSQL** 15+ (Main Database)
- **MongoDB** 6+ (AI Service)
- **Android SDK** 8.0+ (Mobile) hoặc **Expo** (Development)

### Clone & Setup (5 phút)

```bash
# Clone toàn bộ dự án
git clone https://github.com/your-org/MoodNote.git
cd MoodNote

# Setup Backend
cd MoodNote-BE
npm install
cp .env.example .env          # Setup biến môi trường
npx prisma migrate dev        # Database setup
npm run dev                   # Backend chạy ở :3000

# (Ở terminal khác) Setup Frontend
cd MoodNote-FE
npm install
npm start                     # Expo ở :8081

# (Ở terminal khác) Setup AI Service
cd MoodNote-AI
pip install -r requirements.txt
python scripts/run_api.py     # AI Service ở :8000

# (Ở terminal khác) Setup Admin Dashboard
cd MoodNote-Admin
npm install
npm run dev                   # Admin ở :5173
```

### Truy cập ứng dụng

- 📱 **Mobile**: Expo app (scan QR code từ terminal)
- 💻 **Admin Dashboard**: http://localhost:5173
- 🔧 **Backend API**: http://localhost:3000
- 🧠 **AI Service**: http://localhost:8000

---

## 🎯 Tổng Quan Dự Án

### Mục tiêu

MoodNote giúp người dùng:

- 📝 **Ghi chép cảm xúc** hàng ngày dưới dạng văn bản hoặc giọng nói
- 🧠 **Phân tích cảm xúc** tự động bằng AI với độ chính xác ≥75%
- 🎵 **Nhận gợi ý nhạc** phù hợp với tâm trạng (Mirror Mode hoặc Shift Mode)
- 📊 **Theo dõi xu hướng** cảm xúc theo thời gian
- 🔔 **Nhận nhắc nhở** hàng ngày để ghi chép
- 💾 **Bảo vệ dữ liệu** với mã hóa AES-256-GCM

### Các Tính Năng Chính

| Tính Năng                 | Mô Tả                                              | Status       |
| ------------------------- | -------------------------------------------------- | ------------ |
| **Xác thực người dùng**   | Register, Login, Forgot Password, 2FA              | ✅ Phase 2   |
| **Ghi nhật ký cảm xúc**   | Rich text, voice input, tags, offline support      | ⏳ Phase 3   |
| **Phân tích cảm xúc AI**  | 6 loại cảm xúc, sentiment score, intensity         | ⏳ Phase 4-5 |
| **Gợi ý nhạc thông minh** | Mirror Mode (cùng cảm xúc), Shift Mode (cải thiện) | ⏳ Phase 6   |
| **Thống kê & biểu đồ**    | Emotion trends, keywords, pattern detection        | ⏳ Phase 7   |
| **Admin Dashboard**       | User management, music database, analytics         | ⏳ Phase 8   |
| **Notification**          | Daily reminders, push notifications                | ✅ Phase 2   |

### Platform Hỗ Trợ

- 📱 **Android** (v8.0+) — ưu tiên
- 🌐 **Web Admin Dashboard** (Chrome, Firefox)
- 📝 **Voice-to-text** tiếng Việt
- 🔌 **Offline support** (ghi nhật ký, auto-sync sau)

### Ngôn Ngữ & Vùng

- 🇻🇳 **Tiếng Việt** (primary)
- ✅ Xử lý dấu + không dấu
- ✅ Tuân thủ Nghị định 13/2023/NĐ-CP (GDPR equivalent)

---

## 🏗️ Kiến Trúc Hệ Thống

### Sơ Đồ Kiến Trúc

```
┌─────────────────────────────────────────────┐
│           CLIENT LAYER                      │
│  ┌──────────────────┐   ┌─────────────────┐ │
│  │  Mobile App      │   │  Admin Web      │ │
│  │ (React Native)   │   │  (React)        │ │
│  │  Android 8.0+    │   │                 │ │
│  └──────────────────┘   └─────────────────┘ │
└────────────┬─────────────────────────────────┘
             │ HTTPS/REST + JWT
┌────────────▼──────────────────────────────────┐
│   MAIN BACKEND (Node.js + Express)           │
│  ┌────────────────────────────────────────┐  │
│  │ Routes & Controllers                   │  │
│  │- Auth, Entries, Analytics, Admin       │  │
│  └────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────┐  │
│  │ Business Logic Services                │  │
│  │- User, Mood, Music, Statistics         │  │
│  └────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────┐  │
│  │ Data Access (Prisma ORM)               │  │
│  └────────────────────────────────────────┘  │
└────────────┬──────────────────────────────────┘
             │ SQL Protocol
             │
    ┌────────┴────────────┬──────────────────┐
    │                     │                  │
┌───▼────────┐   ┌────────▼────┐    ┌───────▼────────┐
│PostgreSQL  │   │  MongoDB    │    │AI Service      │
│(Main DB)   │   │(AI Results) │    │(FastAPI)       │
└────────────┘   └─────────────┘    │                │
                                     │- NLP Pipeline  │
                                     │- Vietnamese    │
                                     │- Emotion      │
                                     │  Classification│
                                     └────────────────┘
```

### 5 Repositories Chính

#### 1. **MoodNote-BE** (Backend Server)

- **Công nghệ**: Node.js, Express, TypeScript, Prisma
- **Database**: PostgreSQL
- **Trách nhiệm**: API logic, user management, entry storage, notifications
- **Status**: ✅ Phase 2 (Auth + Foundation)
- **Port**: 3000
- [📖 Chi tiết](../MoodNote-BE/README.md)

#### 2. **MoodNote-FE** (Mobile App)

- **Công nghệ**: React Native, Expo, TypeScript
- **Platform**: Android (priority), Web, iOS
- **Trách nhiệm**: UI/UX, voice input, offline support, real-time sync
- **Status**: ⏳ Phase 7+ (Planning)
- [📖 Chi tiết](../MoodNote-FE/CLAUDE.md)

#### 3. **MoodNote-Admin** (Admin Dashboard)

- **Công nghệ**: React, TypeScript, Vite
- **Database**: Rest API từ MoodNote-BE
- **Trách nhiệm**: User management, music database, system analytics
- **Status**: ⏳ Phase 8 (Planning)
- **Port**: 5173
- [📖 Chi tiết](../MoodNote-Admin/README.md)

#### 4. **MoodNote-AI** (AI Emotion Service)

- **Công nghệ**: FastAPI, Python, PhoBERT NLP
- **Database**: MongoDB
- **Trách nhiệm**: Vietnamese emotion classification, sentiment analysis, keyword extraction
- **Status**: ⏳ Phase 4 (Planning)
- **Port**: 8000
- [📖 Chi tiết](../MoodNote-AI/README.md)

#### 5. **MoodNote-Music** (Music Database & Scripts)

- **Công nghệ**: Python scripts, CSV/JSON data
- **Trách nhiệm**: Music data preparation, genre enrichment, filtering
- **Status**: 🔄 Support (Data prep)
- [📖 Chi tiết](../MoodNote-Music/README.md)

### Quan Hệ Giữa Các Component

```
Mobile App (FE)
    ↓ REST API + JWT
Backend API (BE) ←→ PostgreSQL
    ↓ HTTP (emotion analysis)          ↓ Admin Web
AI Service (AI) ←→ MongoDB             (Admin)
    ↓ Music recommendations
Music Database (Music)
```

---

## 📥 Cách Cài Đặt

### Bước 1: Clone Repository

```bash
git clone https://github.com/your-org/MoodNote.git
cd MoodNote
```

### Bước 2: Backend Setup

```bash
cd MoodNote-BE

# Install dependencies
npm install

# Setup environment variables
cp .env.example .env

# Edit .env file với các biến:
# - DATABASE_URL=postgresql://user:password@localhost:5432/moodnote
# - JWT_SECRET=your-secret-key
# - FIREBASE_SERVICE_ACCOUNT_KEY=...
# - SMTP_*=...

# Database migrations
npx prisma migrate dev

# Seeding (optional)
npx prisma db seed
```

### Bước 3: AI Service Setup

```bash
cd MoodNote-AI

# Create Python virtual environment
python -m venv venv

# Activate venv
# Windows: venv\Scripts\activate
# macOS/Linux: source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Setup environment
cp .env.example .env

# Download pre-trained model (first time only)
# Model sẽ được tải từ Hugging Face tự động
```

### Bước 4: Mobile App Setup

```bash
cd MoodNote-FE

# Install dependencies
npm install

# Setup environment
cp .env.example .env
# - API_URL=http://localhost:3000
# - AI_API_URL=http://localhost:8000

# Install Expo CLI (if not already)
npm install -g expo-cli
```

### Bước 5: Admin Dashboard Setup

```bash
cd MoodNote-Admin

# Install dependencies
npm install

# Setup environment
cp .env.example .env
# - VITE_API_URL=http://localhost:3000
# - VITE_API_TIMEOUT=10000
```

### Bước 6: Database Setup

**PostgreSQL**:

```bash
# macOS
brew install postgresql@15
brew services start postgresql@15

# Linux (Ubuntu/Debian)
sudo apt-get install postgresql postgresql-contrib
sudo systemctl start postgresql

# Windows
# Download từ https://www.postgresql.org/download/windows/

# Tạo database
createdb moodnote
```

**MongoDB**:

```bash
# macOS
brew install mongodb-community
brew services start mongodb-community

# Linux
sudo apt-get install -y mongodb

# Windows / Docker
docker run -d -p 27017:27017 --name mongodb mongo:latest
```

---

## 🚀 Chạy Ứng Dụng

### Terminal 1: Backend API

```bash
cd MoodNote-BE
npm run dev
# Output:
# listening on port 3000
# Database connected
```

### Terminal 2: AI Service

```bash
cd MoodNote-AI
python scripts/run_api.py
# Output:
# Uvicorn running on http://0.0.0.0:8000
```

### Terminal 3: Mobile App

```bash
cd MoodNote-FE
npm start
# Quét QR code với Expo app trên điện thoại
```

### Terminal 4: Admin Dashboard

```bash
cd MoodNote-Admin
npm run dev
# Output:
# Local: http://localhost:5173
```

### Verify Services

```bash
# Backend health check
curl http://localhost:3000/health

# AI Service health check
curl http://localhost:8000/health

# Admin Dashboard
open http://localhost:5173
```

---

## 📁 Cấu Trúc Dự Án

### MoodNote-BE (Backend)

```
MoodNote-BE/
├── src/
│   ├── config/              # Database, auth, email configuration
│   ├── controllers/         # Request handlers
│   ├── services/            # Business logic
│   ├── routes/              # API routes
│   ├── middlewares/         # Auth, validation, error handling
│   ├── utils/               # JWT, password, token helpers
│   ├── validators/          # Zod validation schemas
│   ├── app.ts              # Express setup
│   └── index.ts            # Entry point
├── prisma/
│   ├── schema.prisma        # Database schema
│   ├── migrations/          # Database migrations
│   └── seed.ts              # Database seeding
├── docs/                    # API documentation
├── package.json
└── .env
```

**Công nghệ chính**:

- Express 5.2+
- Prisma 7.4+
- PostgreSQL 15+
- TypeScript 5.9+
- JWT + bcrypt
- Zod validation

### MoodNote-FE (Mobile)

```
MoodNote-FE/
├── src/
│   ├── app/                 # Expo Router file-based routing
│   │   ├── (auth)/         # Unauthenticated screens
│   │   └── (app)/          # Protected screens
│   ├── components/
│   │   ├── ui/             # Base UI components
│   │   └── layout/         # Layout components
│   ├── contexts/           # React Context
│   ├── hooks/              # Custom hooks
│   ├── lib/                # Configured libraries
│   ├── services/           # API calls
│   └── schemas/            # Zod validation
├── package.json
├── app.json                # Expo config
└── .env
```

**Công nghệ chính**:

- React Native 0.81+
- Expo 54+
- TypeScript 5.9+
- Zustand (state management)
- react-hook-form (forms)
- Axios (http client)

### MoodNote-Admin (Admin Web)

```
MoodNote-Admin/
├── src/
│   ├── components/         # Reusable React components
│   ├── contexts/           # Context providers
│   ├── hooks/              # Custom hooks
│   ├── pages/              # Page components
│   ├── services/           # API clients
│   ├── styles/             # CSS/styling
│   ├── types/              # TypeScript types
│   ├── utils/              # Utilities
│   ├── App.tsx             # Main component
│   └── main.tsx            # Entry point
├── public/
├── vite.config.ts
├── tsconfig.json
└── package.json
```

**Công nghệ chính**:

- React 18+
- TypeScript 5.9+
- Vite (bundler)
- Axios (http)

### MoodNote-AI (AI Service)

```
MoodNote-AI/
├── src/
│   ├── data/              # Data loading & preprocessing
│   ├── models/            # Model definitions & inference
│   ├── training/          # Training scripts
│   ├── inference/         # FastAPI server & endpoints
│   └── utils/             # Helpers & utilities
├── scripts/
│   ├── prepare_data.py    # Dataset preparation
│   ├── train.py           # Training script
│   └── run_api.py         # API server
├── configs/               # YAML configuration files
├── data/                  # Dataset directory
│   ├── raw/
│   ├── processed/
│   └── cache/
├── models/                # Saved models
├── requirements.txt       # Python dependencies
└── .env
```

**Công nghệ chính**:

- FastAPI 0.104+
- Python 3.11+
- PhoBERT (Vietnamese BERT)
- PyTorch
- MongoDb (result storage)
- Weights & Biases (experiment tracking)

---

## 💡 Các Tính Năng Chính

### 🔐 Authentication & Security

- **Registration**: Email verification với OTP 6 chữ số
- **Login**: JWT tokens (access: 24h, refresh: 7 days)
- **Password**: Bcrypt hashing (12 salt rounds)
- **Account Lockout**: 5 lần sai → lock 15 phút
- **Encryption**: AES-256-GCM cho sensitive data
- **GDPR Compliant**: Tuân thủ quy định bảo vệ dữ liệu

### 📝 Mood Entry Management

- **Rich Text**: Quill Delta JSON editor
- **Voice Input**: Speech-to-text tiếng Việt
- **Tags**: Custom mood tags
- **Offline Support**: Auto-sync khi có mạng
- **Auto-save**: Mỗi 5-10 giây
- **Encryption**: Dữ liệu được mã hóa lưu trữ
- **Capacity**: 10-5000 ký tự per entry

### 🧠 AI Emotion Analysis

**6 Loại Cảm Xúc**:

1. 😊 **Vui vẻ** (Happy) — Enjoyment, joy, excitement
2. 😢 **Buồn bã** (Sad) — Sadness, grief, melancholy
3. 😠 **Tức giận** (Angry) — Anger, frustration, rage
4. 😟 **Lo lắng** (Anxious) — Worry, nervousness, stress
5. 😨 **Sợ hãi** (Fearful) — Fear, terror, panic
6. 😐 **Bình thường** (Neutral) — Other, mixed emotions

**Output Analysis**:

- **Emotion Type**: One of 6 emotions (highest confidence)
- **Sentiment Score**: -1.0 (very negative) → +1.0 (very positive)
- **Intensity**: 0-100 (how strong)
- **Keywords**: 3-10 important terms
- **Confidence**: Probability score

**Performance**:

- Accuracy: ≥ 75%
- Latency: ≤ 3 giây (<1000 ký tự)
- Model: PhoBERT fine-tuned on UIT-VSMEC

### 🎵 Music Recommendation Engine

**2 Chế độ Gợi ý**:

| Mode            | Mô Tả                               | Ứng dụng                     |
| --------------- | ----------------------------------- | ---------------------------- |
| **Mirror Mode** | Gợi ý nhạc cùng tâm trạng hiện tại  | Phản chiếu, xác nhận cảm xúc |
| **Shift Mode**  | Gợi ý nhạc giúp cải thiện tâm trạng | Nâng cao tâm trạng tiêu cực  |

**Mapping Cảm Xúc → Nhạc**:

```
😊 Happy    → Tags: happy, upbeat, energetic  | Genre: Pop, Dance
😢 Sad      → Tags: sad, melancholic          | Genre: Ballad, Acoustic
😠 Angry    → Tags: angry, intense            | Genre: Rock, Metal
😟 Anxious  → Tags: calm, peaceful            | Genre: Chill, Ambient
😨 Fearful  → Tags: comforting, soothing      | Genre: Soft, Instrumental
😐 Neutral  → Tags: various                   | Genre: All
```

**Database Nhạc**:

- 500-1000+ bài hát
- Metadata: Tên, nghệ sĩ, album, năm, thể loại
- Mood tagging: 1+ tags per song
- Vietnamese & International artists

### 📊 Statistics & Analytics

**User Statistics**:

- 📈 Emotion distribution (pie chart)
- 📅 Daily/weekly/monthly trends
- 🏆 Most common emotions
- 📝 Top keywords
- 🎵 Top recommended songs

**System Analytics** (Admin):

- 👥 DAU, MAU, retention rate
- 📱 Platform distribution
- 🎉 Content metrics (total entries, average per user)
- 🔧 System health (API response time, error rate)

### ⚙️ Admin Dashboard

**Features**:

- 👤 **User Management**: List, search, filter, lock/unlock, delete
- 🎵 **Music Database**: CRUD songs, bulk import CSV, manage genres
- 📊 **Analytics**: User metrics, content metrics, system health
- 🔔 **Push Notifications**: Send bulk notifications to users
- ⚙️ **System Config**: Settings, feature flags
- 📋 **Audit Logs**: Activity tracking

---

## 🛠️ Technology Stack

### Frontend

| Layer          | Technology        | Version |
| -------------- | ----------------- | ------- |
| **Mobile**     | React Native      | 0.81+   |
| **Platform**   | Android / Expo    | 54.0+   |
| **Language**   | TypeScript        | 5.9+    |
| **State**      | Zustand           | 5.0+    |
| **Forms**      | react-hook-form   | 7.7+    |
| **HTTP**       | Axios             | 1.13+   |
| **Validation** | Zod               | 4.3+    |
| **Storage**    | expo-secure-store | 15.0+   |

### Backend

| Layer          | Technology  | Version |
| -------------- | ----------- | ------- |
| **Runtime**    | Node.js     | 18+ LTS |
| **Framework**  | Express     | 5.2+    |
| **Language**   | TypeScript  | 5.9+    |
| **ORM**        | Prisma      | 7.4+    |
| **Validation** | Zod         | 4.3+    |
| **Security**   | bcrypt, JWT | Latest  |
| **Email**      | Nodemailer  | 8.0+    |

### Database

| Database       | Version | Purpose              |
| -------------- | ------- | -------------------- |
| **PostgreSQL** | 15+     | Main data store      |
| **MongoDB**    | 6+      | AI results & caching |

### AI/ML

| Technology       | Version | Purpose        |
| ---------------- | ------- | -------------- |
| **FastAPI**      | 0.104+  | API framework  |
| **Python**       | 3.11+   | Core language  |
| **PhoBERT**      | Latest  | Vietnamese NLP |
| **PyTorch**      | 2.0+    | Deep learning  |
| **scikit-learn** | 1.3+    | ML utilities   |

### DevOps

| Technology         | Purpose                       |
| ------------------ | ----------------------------- |
| **Docker**         | Containerization              |
| **Docker Compose** | Multi-container orchestration |
| **GitHub Actions** | CI/CD pipeline                |
| **PostgreSQL**     | Database                      |
| **MongoDB**        | NoSQL database                |

### Security

| Technology        | Purpose              |
| ----------------- | -------------------- |
| **bcrypt**        | Password hashing     |
| **JWT**           | Token authentication |
| **AES-256-GCM**   | Data encryption      |
| **HTTPS/TLS**     | Transport security   |
| **Rate Limiting** | DDoS protection      |

---

## 📡 API Documentation

### Base URLs

```
Production:
- Backend API: https://api.moodnote.com
- AI Service: https://ai.moodnote.com
- Admin Dashboard: https://admin.moodnote.com

Development:
- Backend API: http://localhost:3000
- AI Service: http://localhost:8000
- Admin Dashboard: http://localhost:5173
```

### Authentication

Tất cả requests (ngoại trừ auth endpoints) cần JWT token trong header:

```http
Authorization: Bearer <access_token>
```

### Main Endpoints

#### Authentication

```
POST   /api/auth/register          Register new user
POST   /api/auth/login             Login user
POST   /api/auth/verify-email      Verify email with OTP
POST   /api/auth/refresh-token     Refresh access token
POST   /api/auth/logout            Logout user
POST   /api/auth/forgot-password   Request password reset
POST   /api/auth/reset-password    Reset password
```

#### Mood Entries

```
POST   /api/entries                Create mood entry
GET    /api/entries                List user's entries
GET    /api/entries/:id            Get entry detail
PUT    /api/entries/:id            Update entry
DELETE /api/entries/:id            Delete entry
```

#### Emotion Analysis

```
POST   /api/entries/:id/analyze    Analyze entry emotions (AI)
GET    /api/entries/:id/analysis   Get analysis results
```

#### Music Recommendations

```
GET    /api/music/recommendations  Get music based on mood
GET    /api/music/recommendations/:entryId  Get for specific entry
POST   /api/music/playlists        Create playlist
GET    /api/music/playlists        List user playlists
```

#### Statistics

```
GET    /api/statistics/emotions    Emotion distribution
GET    /api/statistics/trends      Trends over time
GET    /api/statistics/keywords    Top keywords
```

#### Admin (Admin Dashboard/Mobile)

```
GET    /api/admin/users            List all users
GET    /api/admin/analytics        System analytics
POST   /api/admin/music            Add/edit music
DELETE /api/admin/music/:id        Delete music
```

### Full API Specs

- 📖 [Auth API Specification](../MoodNote-Docs/API/api-spec-auth.pdf)
- 📖 [Entries API Specification](../MoodNote-Docs/API/api-spec-entries.pdf)
- 📖 [Users API Specification](../MoodNote-Docs/API/api-spec-users.pdf)
- 📖 [AI Service API](../MoodNote-AI/README.md#api-endpoints)

---

## 🤝 Contribute

### Cách Đóng Góp

1. **Fork** repository
2. **Create** feature branch: `git checkout -b feature/your-feature`
3. **Commit** changes: `git commit -m "Add your feature"`
4. **Push** to branch: `git push origin feature/your-feature`
5. **Open** Pull Request

### Code Style

- **Language**: TypeScript (strict mode)
- **Formatter**: ESLint + Prettier
- **Naming**: camelCase for variables/functions, PascalCase for classes/components
- **Comments**: JSDoc for functions, meaningful comments for complex logic
- **Testing**: Unit tests for utils, integration tests for APIs

### Commit Messages

```
feat: Add new feature
fix: Fix bug
docs: Update documentation
style: Format code
refactor: Restructure code
test: Add/update tests
chore: Update dependencies
```

### Pull Request Guidelines

- ✅ Tests pass locally
- ✅ Code follows style guide
- ✅ Documentation updated
- ✅ No console errors/warnings
- ✅ PR description explains changes

### Setup Development Environment

```bash
# Clone your fork
git clone https://github.com/your-username/MoodNote.git
cd MoodNote

# Create development branch
git checkout -b feature/your-feature

# Install all dependencies
npm install         # MoodNote-BE, MoodNote-Admin, MoodNote-FE
pip install -r requirements.txt  # MoodNote-AI

# Run tests
npm test

# Format code
npm run lint
npm run format
```

### Development Workflow

```bash
# Before submitting PR:
1. npm run build      # Build check
2. npm test           # Run tests
3. npm run lint       # Check linting
4. npm run format     # Auto-format code
5. git push origin feature/your-feature
```

---

## 🐛 Troubleshooting

### Backend Issues

**Error: "Cannot connect to PostgreSQL"**

```bash
# Check PostgreSQL is running
psql -U postgres -c "SELECT 1"

# Verify DATABASE_URL in .env
# Format: postgresql://user:password@localhost:5432/moodnote

# Run migrations
npx prisma migrate dev
```

**Error: "Port 3000 already in use"**

```bash
# Kill process on port 3000
lsof -ti:3000 | xargs kill -9

# Or use different port
PORT=3001 npm run dev
```

**Error: "Prisma migration failed"**

```bash
# Reset database (development only!)
npx prisma migrate reset

# Or manually drop and recreate
psql -U postgres -c "DROP DATABASE moodnote;"
psql -U postgres -c "CREATE DATABASE moodnote;"
npx prisma migrate dev
```

### AI Service Issues

**Error: "Model not found"**

```bash
# Models are downloaded on first run
# If stuck, manually download:
python -c "from transformers import AutoModel; AutoModel.from_pretrained('vinai/phobert-base')"
```

**Error: "MongoDB connection failed"**

```bash
# Check MongoDB is running
mongosh

# Verify MONGODB_URL in .env
# Format: mongodb://localhost:27017/moodnote
```

### Mobile App Issues

**Error: "Cannot connect to backend"**

```bash
# Check API_URL in .env matches backend port
API_URL=http://localhost:3000

# Check backend is running
curl http://localhost:3000/health
```

**Error: "Expo QR code not scanning"**

```bash
# Restart Expo server
npm start --clear

# Use Tunnel mode instead of LAN
npm start -- --tunnel
```

### Admin Dashboard Issues

**Error: "Page not loading"**

```bash
# Clear cache and rebuild
rm -rf node_modules
npm install
npm run dev

# Check VITE_API_URL in .env
```

### Database Issues

**PostgreSQL: "Too many connections"**

```bash
# Check connections
psql -U postgres -c "SELECT datname, count(*) FROM pg_stat_activity GROUP BY datname;"

# Kill idle connections
psql -U postgres -c "SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE state='idle';"
```

**MongoDB: "Connection timeout"**

```bash
# Restart MongoDB
brew services restart mongodb-community

# Or with Docker
docker restart mongodb
```

---

## 📚 Resources

### Documentation

- 📋 [Software Requirements Specification (SRS)](../MoodNote-Docs/MoodNote_SRS.md) — Chi tiết yêu cầu
- 🗓️ [Implementation Plan](../MoodNote-Docs/implementation_plan.md) — Kế hoạch triển khai
- 🏗️ [System Architecture](../MoodNote-Docs/MoodNote%20System%20Architecture/MoodNote_System_Architecture.plantuml) — Sơ đồ kiến trúc

### Individual Repositories

- 🔵 [MoodNote-BE](../MoodNote-BE/README.md) — Backend API
- 📱 [MoodNote-FE](../MoodNote-FE/CLAUDE.md) — Mobile App
- 🌐 [MoodNote-Admin](../MoodNote-Admin/README.md) — Admin Dashboard
- 🧠 [MoodNote-AI](../MoodNote-AI/README.md) — AI Service
- 🎵 [MoodNote-Music](../MoodNote-Music/README.md) — Music Database

### Getting Help

- 📧 **Email**: support@moodnote.com
- 💬 **Discord**: [Join our community](#)
- 🐛 **Issues**: [GitHub Issues](#)
- 📝 **Discussions**: [GitHub Discussions](#)

### License

ISC License — See [LICENSE](../LICENSE) file for details.

---

## 📊 Project Status

| Component              | Phase | Status         |
| ---------------------- | ----- | -------------- |
| **Foundation & Auth**  | 1-2   | ✅ Complete    |
| **Mood Entry CRUD**    | 3     | ⏳ In Progress |
| **AI Emotion Service** | 4-5   | ⏳ Planning    |
| **Music Service**      | 6     | ⏳ Planning    |
| **Statistics**         | 7     | ⏳ Planning    |
| **Admin Dashboard**    | 8     | ⏳ Planning    |
| **Non-functional**     | 9     | ⏳ Planning    |
| **Deployment**         | 10    | ⏳ Planning    |

### Roadmap

- **Q2 2026**: Phase 3-4 (Mood entries + AI analysis)
- **Q3 2026**: Phase 5-6 (Integration + music recommendations)
- **Q4 2026**: Phase 7-8 (Statistics + admin features)
- **Q1 2027**: Phase 9-10 (Quality + deployment)

---

## 👥 Authors & Contributors

- **Huyền Nhật Toàn** — Project Lead, Full Stack
- **Team Members** — Engineering & Design

---

**Last Updated**: April 2, 2026

**Made with ❤️ for mental health awareness**
