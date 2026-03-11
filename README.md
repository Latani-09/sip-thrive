# Sip & Thrive — Social English Chat App

Sip & Thrive is a social chat application designed to help users **practice and improve English while chatting**. It combines real-time messaging with lightweight learning support (message correction, better phrasing suggestions, and conversation prompts).

## Tech Stack

### Backend
- Java (Spring Boot)
- Spring Security (JWT)
- WebSocket (STOMP) for real-time chat
- PostgreSQL (messages, rooms, users)
- (Optional) Redis (presence/rate limiting)

### Frontend
- React + TypeScript
- Vite
- (Recommended) Tailwind CSS or MUI for UI
- WebSocket client (STOMP/SockJS) for live messaging

---

## Features (Planned MVP)

### Chat
- User registration + login (JWT)
- Public chat rooms (topic-based)
- Real-time messaging (WebSocket)
- Message history (REST API)

### English Learning While Chatting
- “Correct my message” button (grammar + natural phrasing)
- Alternative phrasing suggestions (casual / formal)
- Short explanations for corrections
- Conversation prompts per room/topic

### Safety
- Basic reporting / blocking (post-MVP)
- Rate limiting (post-MVP)

---

## Repository Structure (Suggested)

> Adjust these paths to match your repo layout.

- `backend/` — Spring Boot API + WebSocket server
- `frontend/` — React (Vite) app
- `docker-compose.yml` — local Postgres (and optional Redis)
- `README.md` — this file

---

## Local Development Setup

### Prerequisites
- Java 17+ (recommended)
- Node.js 18+ (recommended)
- Docker (for Postgres)
- Git

---

## 1) Start the database (PostgreSQL)

Create a `docker-compose.yml` (if you don’t have one yet) and run:

```bash
docker compose up -d
```

---

## 2) Run the backend

From the backend folder (example):

```bash
cd backend
./mvnw spring-boot:run
```

Backend default URL:
- REST API: `http://localhost:8080`
- WebSocket: `ws://localhost:8080/ws`

---

## 3) Run the frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend default URL:
- `http://localhost:5173`

---

## Environment Variables

### Backend (example)
You can use `application.yml` or environment variables for:

- `SPRING_DATASOURCE_URL`
- `SPRING_DATASOURCE_USERNAME`
- `SPRING_DATASOURCE_PASSWORD`
- `JWT_SECRET`

### Frontend (example)
Create `frontend/.env`:

```bash
VITE_API_BASE_URL=http://localhost:8080
VITE_WS_URL=http://localhost:8080/ws
```

---

## API + WebSocket (Proposed Contract)

### REST (history + auth)
- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/me`
- `GET /api/rooms`
- `POST /api/rooms`
- `GET /api/rooms/{roomId}/messages?cursor=...`

### WebSocket (real-time)
- Subscribe: `/topic/rooms/{roomId}`
- Send: `/app/rooms/{roomId}/send`

Message payload (example):
```json
{
  "roomId": "123",
  "senderId": "456",
  "content": "Hi! How are you doing today?",
  "sentAt": "2026-03-11T12:00:00Z"
}
```

### English Assist
- `POST /api/assist/correct`

Request:
```json
{
  "text": "i am agree with you",
  "level": "A2",
  "mode": "NATURAL"
}
```

Response:
```json
{
  "corrected": "I agree with you.",
  "alternatives": [
    "I totally agree with you.",
    "Yes, I agree."
  ],
  "explanation": "In English we say “I agree,” not “I am agree.”"
}
```

---

## Roadmap

### Phase 1 — MVP
- Auth (JWT)
- Rooms + real-time chat
- Message persistence
- Basic “correct my message” assist

### Phase 2
- DMs (1:1 chat)
- User matching by level/interests
- Streaks / daily prompts
- Reports / moderation tools

### Phase 3
- Voice messages
- Advanced learning analytics
- Scaling WebSocket (Redis/pubsub)

---

## Contributing

1. Create a feature branch:
```bash
git checkout -b feature/my-feature
```

2. Commit changes:
```bash
git commit -m "Add my feature"
```

3. Push and open a PR:
```bash
git push origin feature/my-feature
```

---

## License
TBD
