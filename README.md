# PlanCircle — social discovery MVP

Prototype with Expo/React Native TypeScript mobile app and Node.js 22 built-in HTTP REST API + SQLite. No cloud credentials needed. Backend uses native HTTP instead of Express to eliminate backend package installation. 

## Run on Windows/macOS/Linux
Install Node.js 22.13+ and Expo Go on your phone (SDK 54 compatible), or use an emulator.

Terminal 1:
```
cd backend
npm start
```
Terminal 2:
```
cd mobile
npm install
npm start
```
For a physical phone, create `mobile/.env` with `EXPO_PUBLIC_API_URL=http://YOUR_COMPUTER_LAN_IP:4000` before starting Expo. Phone and computer must be on the same network; allow port 4000 through local firewall. Android emulator defaults to 10.0.2.2, iOS simulator localhost. Scan Expo QR code. If Expo Go no longer supports SDK 54, use a compatible development build or upgrade Expo dependencies together.

Demo: demo@example.com / Demo1234! (or use Explore demo account). Register another account to test independent membership. Demo data is seeded on a fresh database. New users can edit their profiles. Plans support search/category filters, creation, capacity-limited joining/leaving, and My plans.

## API
GET /health; POST /auth/register (name,email,password); POST /auth/login (email,password). Remaining routes require Bearer JWT: GET/PATCH /me, GET /people, GET/POST /plans, POST/DELETE /plans/:id/join. Create plan fields: title, category, location, date (ISO timestamp), description, capacity (2–100). Profile fields: name,bio,interests,city.

## Limits and production work
This is a local demo, not a production service. Set a persistent JWT_SECRET for sessions to survive server restart. Demo accounts have known passwords; remove seed accounts before public deployment. Add HTTPS, rate limiting, account verification/recovery, moderation/reporting, privacy controls, database migrations/backups, automated tests, and managed hosting before launch. Firebase/Supabase, Zustand/TanStack Query, notifications, messaging, and store builds are not included. Frontend dependencies and native builds were not executed in the authoring environment. Backend smoke tests covered login, plan list, join/leave, creation and people listing. No live deployment or store submission.
