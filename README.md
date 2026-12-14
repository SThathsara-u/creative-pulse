<div align="center">

# CreativePulse

**A full-stack social learning platform where users share skills, follow learning plans and track their progress.**

![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.4-6DB33F?style=for-the-badge)
![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge)

</div>

---

## Overview

CreativePulse brings learning and social interaction together. Users create a profile, post their work, build structured learning plans, earn achievements and get notified when others interact with them.

## Features

| Module | What it does |
|---|---|
| User management | Registration, profiles and Google sign-in (OAuth 2.0) |
| Posts | Create, edit and delete posts with image and video uploads |
| Learning plans | Build step-by-step learning plans and track progress |
| Achievements | Record and showcase milestones |
| Notifications | Alerts for likes, comments and follows, plus email notifications |

## Tech Stack

- **Frontend:** React 19, React Router, Axios, Framer Motion
- **Backend:** Java 21, Spring Boot 3.4 (Web, Security, OAuth2 Client, Data MongoDB, Mail)
- **Database:** MongoDB

## Getting Started

### Prerequisites
- JDK 21
- Node.js 18+
- MongoDB

### Configuration

Set these environment variables before starting the backend:

```
MONGODB_URI=mongodb://localhost:27017/creativepulse
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
MAIL_USERNAME=your_email
MAIL_PASSWORD=your_app_password
```

### Run

```bash
# Backend
cd backend
./mvnw spring-boot:run        # Windows: .\mvnw.cmd spring-boot:run

# Frontend
cd frontend
npm install
npm start
```

## Project Structure

```
creative-pulse/
├── backend/     # Spring Boot REST API (users, posts, learning plans, achievements, notifications, OAuth)
└── frontend/    # React app (pages for each module, shared layout and navigation)
```

## Author

**Saveen Thathsara**
[GitHub](https://github.com/SThathsara-u) · [LinkedIn](https://www.linkedin.com/in/saveen-thathsara-715a5b21a)
