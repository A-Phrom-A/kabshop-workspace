# KabShop Workspace (Dev Environment)

Repository สำหรับจัดการสภาพแวดล้อมการพัฒนา (Development) ของโปรเจกต์ KabShop

## โครงสร้างโปรเจกต์
- `kabshop-frontend` — Next.js App Router (Deploy บน Vercel)
- `kabshop-backend` — FastAPI + RAG Vector Search (Deploy บน Hugging Face Spaces)
- `kabshop-workspace` — Docker Compose และเครื่องมือสำหรับพัฒนาในเครื่อง

## วิธีรันในเครื่อง (Local Dev)
1. Clone ทั้ง 3 repo ให้อยู่ในโฟลเดอร์เดียวกัน
2. คัดลอก `.env.example` เป็น `.env` แล้วใส่ API Key
3. รันคำสั่ง:
   ```bash
   docker compose up --build
   ```
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:7860/docs
