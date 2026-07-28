# ⚡ PulseCraft — Full-Stack Mobile Application Monorepo

PulseCraft is a full-stack AI Fitness, Social Community, and Activity Tracking mobile application built with **React Native (Expo)**, **TypeScript**, **Node.js (Express)**, **Prisma ORM (PostgreSQL)**, **Redis**, and an **Admin Web Dashboard**.

---

## 📁 Monorepo Workspace Structure

```
pulse-craft/
├── mobile/                          # React Native (Expo) app
│   ├── src/
│   │   ├── app/ (login, register, home, workouts, feed, profile)
│   │   ├── components/ ui & shared design system
│   │   ├── hooks/ custom hooks (useAuth, useSync)
│   │   ├── store/ Zustand state management
│   │   └── services/ API client layer
│   ├── app.json
│   ├── package.json
│   └── tsconfig.json
│
├── backend/                         # Node.js + Express + TypeScript API
│   ├── src/
│   │   ├── modules/ (auth, workouts, feed, notifications)
│   │   ├── middleware/ (auth, rateLimiter, errorHandler)
│   │   ├── database/ (prisma/schema.prisma, seed.ts)
│   │   ├── config/ env.ts
│   │   ├── app.ts
│   │   └── server.ts
│   ├── tests/ auth.test.ts (Jest + Supertest)
│   ├── .env.example
│   ├── package.json
│   └── tsconfig.json
│
├── admin-dashboard/                 # Web Admin Console
│   └── src/
│
├── shared/                          # Shared TypeScript types & contracts
│   └── types/index.ts
│
├── docs/
│   ├── api-spec.yaml                # OpenAPI / Swagger 3.0 Documentation
│   └── architecture.md             # System ERD & Security Architecture
│
├── docker-compose.yml               # Local PostgreSQL + Redis containers
├── index.html                       # Interactive Web Preview & API Inspector
├── package.json                     # Monorepo root configuration
└── README.md
```

---

## ⚡ Quick Start & Installation

### 1. Prerequisites
- **Node.js**: `v18.x` or `v20.x`
- **Docker**: For running PostgreSQL & Redis locally (optional for mock mode)

### 2. Setup Dependencies
```bash
# Install all monorepo dependencies
npm install
```

### 3. Start PostgreSQL & Redis via Docker
```bash
docker-compose up -d
```

### 4. Initialize Database & Seed Fixtures
```bash
# Run database migrations
npm run db:migrate

# Seed sample users, workouts, and social posts
npm run db:seed
```

### 5. Run Services

#### Start Backend Express API (Port 5000)
```bash
npm run dev:backend
```

#### Start Mobile App (Expo Dev Server)
```bash
npm run dev:mobile
```

#### Open Web Interactive Showcase & API Inspector
Open `index.html` in your browser or serve via any static server.

---

## 🧪 Testing

Run backend automated unit and integration test suite:
```bash
npm run test:backend
```

---

## 🔑 Key Features Implemented

1. **Authentication End-to-End**:
   - Registration (`POST /api/v1/auth/register`)
   - Login (`POST /api/v1/auth/login`)
   - JWT Refresh Token Rotation (`POST /api/v1/auth/refresh`)
   - Logout (`POST /api/v1/auth/logout`)
   - Current User Profile (`GET /api/v1/auth/me`)

2. **Core Vertical Slice — Workout Tracker**:
   - Log Workout Session (`POST /api/v1/workouts`)
   - Fetch Workouts List (`GET /api/v1/workouts`)
   - Fetch Workout Details (`GET /api/v1/workouts/:id`)

3. **Social Community Feed**:
   - Post Feed Stream (`GET /api/v1/feed`)
   - Interactive Like Toggle (`POST /api/v1/feed/:id/like`)

4. **Notification Center**:
   - In-app alerts & streak milestones (`GET /api/v1/notifications`)
