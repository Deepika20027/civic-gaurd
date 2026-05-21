# 🛡️ CivicGuard — Crowdsourced Infrastructure Reporting Platform

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-Express-green?style=for-the-badge&logo=node.js"/>
  <img src="https://img.shields.io/badge/React-18-blue?style=for-the-badge&logo=react"/>
  <img src="https://img.shields.io/badge/PostgreSQL-16-blue?style=for-the-badge&logo=postgresql"/>
  <img src="https://img.shields.io/badge/Prisma-ORM-white?style=for-the-badge&logo=prisma"/>
  <img src="https://img.shields.io/badge/MinIO-Storage-red?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Podman-Container-purple?style=for-the-badge&logo=podman"/>
</p>

> A full-stack civic tech platform that bridges the gap between **citizens** and **municipal authorities** for transparent infrastructure issue reporting and resolution.

---

## ✨ Features

- 📸 **Report Issues** with photos, GPS location & category tagging
- 📊 **Real-time Tracking** of issue resolution status
- 👆 **Community Upvoting** to prioritize critical issues
- 🏛️ **Authority Dashboard** with KPIs, charts & issue management
- 🗺️ **Map View** to visualize issues across the city
- 🔐 **JWT Authentication** with role-based access (Citizen / Authority)
- 🪣 **MinIO Object Storage** for photo uploads
- 📈 **Analytics** — monthly trends, category breakdown, priority queue

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18 (CDN + Babel), Tailwind CSS, Leaflet.js, Chart.js |
| Backend | Node.js, Express, Prisma ORM |
| Database | PostgreSQL 16 |
| Object Storage | MinIO (S3-compatible, self-hosted) |
| Auth | JWT + bcrypt |
| Runtime | Podman + podman-compose |

---

## 📁 Project Structure

```
civic-gaurd/
├── docker-compose.yml
├── civicguard-backend/
│   ├── src/
│   │   ├── index.js
│   │   ├── middleware/auth.js
│   │   └── routes/
│   │       ├── auth.js
│   │       ├── issues.js
│   │       ├── upload.js
│   │       └── stats.js
│   ├── prisma/
│   │   ├── schema.prisma
│   │   └── migrations/
│   └── .env
└── civicguard-frontend/
    ├── index.html
    └── js/
        ├── api.js
        ├── utils.js
        ├── components.js
        ├── App.js
        └── pages/
```

---

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) v18+
- [Podman Desktop](https://podman.io/)
- Python (for podman-compose)

### Run Locally

**1. Install podman-compose**
```bash
pip install podman-compose
```

**2. Start Podman machine**
```bash
podman machine start
```

**3. Start containers**
```bash
podman compose up -d
```

**4. Run migrations**
```bash
cd civicguard-backend
npx prisma migrate deploy
```

**5. Start Backend** (Terminal 2)
```bash
cd civicguard-backend
npm install && npm run dev
```

**6. Start Frontend** (Terminal 3)
```bash
cd civicguard-frontend
npx serve .
```

Open **http://localhost:3000** in your browser 🎉

---
  ## 📸 Screenshots

### 🔐 Login Page
![Login Page](screenshots/login.png)

### 🏠 Citizen Dashboard
![Citizen Dashboard](screenshots/citizen-dashboard.png)

### 📝 Report an Issue
![Report Issue](screenshots/report-issue.png)

### 🗺️ Issue Detail & Map View
![Issue Detail](screenshots/issue-detail.png)

### 🏛️ Authority Dashboard
![Authority Dashboard](screenshots/authority-dashboard.png)
---
## 🌐 Services & Ports

| Service | Port | Description |
|---|---|---|
| Frontend | 3000 | React app |
| Backend API | 4000 | Express REST API |
| PostgreSQL | 5432 | Database |
| MinIO API | 9000 | Object storage |
| MinIO Console | 9001 | Admin UI |

---

## 📡 API Reference

### Auth
| Method | Route | Description |
|---|---|---|
| POST | `/api/auth/register` | Create account, returns JWT |
| POST | `/api/auth/login` | Login, returns JWT |
| GET | `/api/auth/me` | Current user |

### Issues
| Method | Route | Description |
|---|---|---|
| GET | `/api/issues` | List issues with filters |
| POST | `/api/issues` | Create issue (Citizen) |
| GET | `/api/issues/:id` | Single issue details |
| PATCH | `/api/issues/:id/status` | Update status (Authority) |
| POST | `/api/issues/:id/upvote` | Toggle upvote |
| POST | `/api/issues/:id/comments` | Add comment |

---

## 🗃️ Database Schema

```
User        id, name, email, password, phone, role (CITIZEN|AUTHORITY), department
Issue       id, title, description, category, status (PENDING|INPROGRESS|RESOLVED),
            priority (LOW|MEDIUM|HIGH), lat, lng, imageUrls[], upvoteCount
IssueEvent  id, type (STATUS_CHANGE|COMMENT), remark, newStatus, createdAt
Upvote      userId + issueId (composite PK)
```

---

## 🏷️ Issue Categories

`pothole` · `waterlogging` · `streetlight` · `garbage` · `sewage` · `footpath` · `tree` · `signboard`

---

## 🔮 Future Enhancements

- [ ] Real-time push notifications (WebSocket)
- [ ] AI image verification for submitted photos
- [ ] Multilingual support (Hindi, Kannada, Tamil)
- [ ] PWA for offline support
- [ ] Mobile app (React Native)

---

## 👩‍💻 Developer

**Deepika Singh** — MCA Final Year  
GitHub: [@Deepika20027](https://github.com/Deepika20027)

---

*🛡️ Built to empower citizens and build better cities*
