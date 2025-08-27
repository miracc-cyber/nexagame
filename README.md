# NexaGame
Minimal starter scaffold for **NexaGame** marketplace.

Contents:
- nexagame-backend/ : Minimal Express + TypeScript backend (auth, listings, orders)
- prisma/            : Prisma schema for PostgreSQL
- nexagame-frontend/ : Minimal Next.js (TypeScript + Tailwind) placeholder
- .gitignore

Quick notes:
- This is a lightweight starter for NexaGame. It omits production-level features (real payment, KYC, monitoring).
- Backend uses TypeScript + Express.
- Prisma schema ready for migrations.

Next steps:
1. Install deps in backend and frontend (`npm install`).
2. Set up environment variables (DATABASE_URL, JWT_SECRET, payment provider keys).
3. Implement real payment/escrow.
4. Deploy: Vercel (frontend), Render/Hetzner/Fly.io (backend), Neon/Supabase (DB).
