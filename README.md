# Sport komplekslari

```
sport-komplekslari/
├── backend/    Node.js + Express + Prisma + SQLite   (http://localhost:3000)
└── frontend/   React + Vite                          (http://localhost:5173)
```

## Variant 1: bitta buyruq bilan (loyiha ildizida)

```bash
npm install
npm run dev
```

## Variant 2: alohida terminallarda

Terminal 1:
```bash
cd backend
npm install
npm run dev
```

Terminal 2:
```bash
cd frontend
npm install
npm run dev
```

Backend `npm run dev` da baza va boshlang'ich ma'lumotlarni o'zi tayyorlaydi.
Avval **backend** ishga tushsin ("Backend: http://localhost:3000" chiqqach), keyin frontend.

Brauzer: http://localhost:5173

## Test hisoblar
- Admin: admin@sport.uz / admin123
- User:  user@sport.uz / user123
