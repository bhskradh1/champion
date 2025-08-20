# Champion Connect — Full-Stack Upgrade

This upgrade adds:
- **Express API** with JWT auth and RBAC (Student/Teacher/Admin)
- **SQLite via Prisma** (easy local dev) — seed data included
- **Core features**: Notices, Events, Class Activities, Routines, "Today's Routine" for the logged-in user
- **React front-end** (Vite + Tailwind) wired to the API

## Getting Started (Local)

### 1) API
```bash
cd apps/api
cp .env.example .env  # edit secrets if you like
npm install
npm run prisma:generate
npm run prisma:migrate
npm run prisma:seed
npm run dev
# API runs on http://localhost:4000
```

### 2) Web
```bash
cd ../../../  # project root with Vite app
cp .env.example .env
# set VITE_API_URL to http://localhost:4000/api/v1 if different
npm install
npm run dev
# web runs on http://localhost:5173
```

### Demo Accounts
- Admin — `admin@champion.edu.np` / `admin123`
- Teacher — `teacher@champion.edu.np` / `teacher123`
- Student — `student@champion.edu.np` / `student123`

## Feature Endpoints (API)
- `POST /api/v1/auth/login` — returns `{ accessToken, refreshToken, user }`
- `GET /api/v1/notices` — public list
- `POST /api/v1/notices` — **ADMIN**
- `DELETE /api/v1/notices/:id` — **ADMIN**
- `GET /api/v1/events` — public list
- `POST /api/v1/events` — **ADMIN**
- `GET /api/v1/classes` — public list of classes
- `GET /api/v1/classes/:id/routine` — **STUDENT/TEACHER/ADMIN**
- `GET /api/v1/me/routine/today` — **STUDENT/TEACHER**
- `GET/POST /api/v1/classes/:id/activities` — GET public, POST **TEACHER**

## Next Steps / Ideas
- Attendance & homework submission
- File uploads (S3/R2)
- Admin user/class manager UI
- Refresh-token rotation + blacklist
- TanStack Query + Zustand for better state
- Route-based code splitting and real navigation (react-router)
- PWA offline cache for notices/events/home
- i18n (English/Nepali)
