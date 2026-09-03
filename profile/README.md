# 📔 MoodNote — AI-Assisted Emotional Journaling

![NestJS](https://img.shields.io/badge/NestJS-11-E0234E?logo=nestjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-7-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Expo](https://img.shields.io/badge/Expo-57-000020?logo=expo&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.135-009688?logo=fastapi&logoColor=white)
![PhoBERT](https://img.shields.io/badge/Model-PhoBERT--base--v2-orange)

> Write a diary entry, get an automatic Vietnamese emotion analysis, and receive
> a music recommendation that matches — or gently shifts — your mood.

**MoodNote** is a multi-repo system built as a research / capstone project. A user
logs how they feel each day; the backend hands the text to an AI service that
classifies emotion on the Vietnamese **UIT-VSMEC** scheme; the result drives a
music recommendation engine based on the affect circumplex.

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Architecture](#-architecture)
- [Components](#-components)
- [Prerequisites](#-prerequisites)
- [Quick Start](#-quick-start)
- [AI Emotion Analysis](#-ai-emotion-analysis)
- [Music Recommendation](#-music-recommendation)
- [API](#-api)
- [Project Layout](#-project-layout)
- [Contributing](#-contributing)
- [Authors](#-authors)

---

## 🎯 Overview

| Area                     | What it does                                                                                                                          |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------- |
| **Authentication**       | Register, email verification (OTP), login with JWT access/refresh, password reset, account lockout                                    |
| **Mood journaling**      | Rich-text entries (Quill delta), custom mood tags, content encrypted at rest (AES-256-GCM), analysis triggered automatically on write |
| **AI emotion analysis**  | 7 UIT-VSMEC emotion labels + sentiment score + intensity + keywords, from a fine-tuned PhoBERT model                                  |
| **Music recommendation** | Mirror mode (match the mood) and Shift mode (move toward a target mood), over a ~15k-track Spotify feature dataset                    |
| **Admin**                | User management, music catalog CRUD, system metrics, push notifications                                                               |

**Platforms:** Android first (React Native / Expo), plus a web client and an admin
dashboard. Primary language is Vietnamese.

---

## 🧩 Components

All components live in their own repositories under
[`github.com/MoodNote`](https://github.com/MoodNote).

| Repo                                                                 | Stack                                                                                                                               | Port        | Notes                                                                                                                                                                                                                              |
| -------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [MoodNote-Backend](https://github.com/MoodNote/MoodNote-Backend)     | NestJS 11, Prisma 7 + PostgreSQL, Redis + BullMQ, Nodemailer, Firebase Admin (FCM), Cloudinary. Node ≥ 22.                          | `3000`      | REST API, module-based monolith. Ships `docker-compose.infra.yml` (Postgres + Redis) and `docker-compose.yml` (full).                                                                                                              |
| [MoodNote-Mobile](https://github.com/MoodNote/MoodNote-Mobile)       | React Native 0.86, Expo 57, expo-router, React 19, Zustand, react-hook-form + Zod, i18next (vi/en), Firebase messaging, Reanimated. | Expo `8081` | Android-first mobile app.                                                                                                                                                                                                          |
| [MoodNote-WebClient](https://github.com/MoodNote/MoodNote-WebClient) | Vite + React 19 + TS, React Router v7 (library mode), CSS Modules, Recharts, react-hook-form + Zod, axios.                          | Vite `5173` | End-user web client. **API layer not wired up yet.**                                                                                                                                                                               |
| [MoodNote-Admin](https://github.com/MoodNote/MoodNote-Admin)         | Vite + React 19 + TS, React Router v7, Radix UI, Recharts, sonner, axios.                                                           | Vite `5173` | Admin dashboard (users, music catalog, analytics).                                                                                                                                                                                 |
| [MoodNote-AI](https://github.com/MoodNote/MoodNote-AI)               | FastAPI, PhoBERT-base-v2 fine-tuned on UIT-VSMEC, PyTorch, Transformers, vncorenlp / pyvi, MongoDB, Weights & Biases. Python 3.11+. | `8000`      | **Being rebuilt in 7 phases (currently early phases: scaffold, data, training/ablation).** The serving layer is not yet stable.                                                                                                    |
| [MoodNote-Music](https://github.com/MoodNote/MoodNote-Music)         | Python data pipeline (`download_music.py` → `enrich_genres.py` → `clean_music.py`).                                                 | —           | ~15k Spotify tracks with audio features, filtered to a VN / K-pop / international artist allowlist. Output (`music.csv/json/parquet`) is gitignored and regenerated; seeded into Postgres via `npm run seed:music` in the backend. |

---

## ✅ Prerequisites

- **Node.js** ≥ 22 + npm — backend, web client, admin, landing page, mobile
- **Python** 3.11+ — AI service, music pipeline
- **PostgreSQL** 15+ — backend main store
- **Redis** 7+ — backend cache & queues
- **MongoDB** 6+ — AI service result storage
- **Docker** + Docker Compose — optional; the backend can start Postgres + Redis for you
- **Android Studio** or **Expo Go** — to run the mobile app

---

## 🚀 Quick Start

Clone the repos you need side by side:

```bash
git clone https://github.com/MoodNote/MoodNote-Backend.git
git clone https://github.com/MoodNote/MoodNote-AI.git
git clone https://github.com/MoodNote/MoodNote-WebClient.git
git clone https://github.com/MoodNote/MoodNote-Admin.git
git clone https://github.com/MoodNote/MoodNote-Mobile.git
git clone https://github.com/MoodNote/MoodNote-LandingPage.git
git clone https://github.com/MoodNote/MoodNote-Music.git
```

### Backend — `:3000`

```bash
cd MoodNote-Backend
npm install
cp .env.example .env            # fill in DATABASE_URL, JWT secrets, SMTP, FCM, Cloudinary
npm run docker:infra:up         # start PostgreSQL + Redis (or bring your own)
npm run prisma:generate
npm run prisma:migrate:dev
npm run db:seed                 # optional base data
npm run seed:music              # optional: load ../MoodNote-Music output into Postgres
npm run start:dev
```

### AI Service — `:8000`

```bash
cd MoodNote-AI
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
pytest -q                       # the serving entrypoint is still being rebuilt
```

### Web Client / Admin / Landing Page — Vite `:5173`

```bash
cd MoodNote-WebClient    # or MoodNote-Admin, or MoodNote-LandingPage
npm install
cp .env.example .env     # where present; set the backend URL
npm run dev
```

### Mobile — Expo `:8081`

```bash
cd MoodNote-Mobile
npm install
cp .env.example .env     # API_URL, AI_API_URL
npm start                # scan the QR code with Expo Go
```

---

## 🧠 AI Emotion Analysis

MoodNote-AI classifies a Vietnamese text into **7 UIT-VSMEC labels**:

| Label     | Sentiment weight |
| --------- | ---------------- |
| Enjoyment | `+1.0`           |
| Surprise  | `+0.3`           |
| Other     | `0.0`            |
| Fear      | `-0.5`           |
| Disgust   | `-0.7`           |
| Sadness   | `-0.8`           |
| Anger     | `-0.9`           |

For each entry the service returns the dominant emotion, a **sentiment score**
(−1.0 … +1.0), an **intensity** value, and extracted **keywords**. The model is
**PhoBERT-base-v2** fine-tuned on UIT-VSMEC.

> Training and ablation are in progress. No accuracy or latency figures are
> published here — they will ship with the research report.

---

## 🎵 Music Recommendation

Two modes, selected per request (`RecommendationMode` = `MIRROR` | `SHIFT`):

- **Mirror** — recommend tracks that sit at the same point on the affect
  circumplex as the analysed emotion.
- **Shift** — interpolate from the current mood toward a target mood using the
  **ISO principle** (bounded by `shiftBudget` / `alphaMax`), so the playlist eases
  the listener across rather than jarring them.

The engine places tracks against **eight mood centroids** on Russell's circumplex
(valence / arousal), scores by weighted distance over Spotify audio features, then
applies a popularity bonus and a per-artist cap. Constants and algorithm live in
[`MoodNote-Backend/src/modules/shared/music/`](https://github.com/MoodNote/MoodNote-Backend/tree/main/src/modules/shared/music).
The catalog (~15k tracks) comes from **MoodNote-Music**.

---

## 📡 API

Development base URLs:

```
Backend    http://localhost:3000/api/v1
AI Service http://localhost:8000
```

All backend endpoints except auth require `Authorization: Bearer <accessToken>`.
There is no Swagger on the backend — written specs live in
`MoodNote-Backend/docs/api-spec/` (`admin/` and `users/`). The AI service exposes
Swagger at `http://localhost:8000/docs`.

---

## 👥 Authors

- **Huynh Nhat Toan** ([@ToanHuynh](https://github.com/ToanHuynh)) — project lead, full stack

---

**Made with ❤️ for mental-health awareness.**
