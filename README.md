# CreativePulse

CreativePulse is a full-stack social learning platform with profiles, posts, learning plans, achievements, notifications, media uploads, and Google sign-in.

## Stack

- React frontend
- Spring Boot backend
- MongoDB
- OAuth 2.0 and email integration through environment variables

## Local setup

1. Start MongoDB.
2. Configure `MONGODB_URI`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `MAIL_USERNAME`, and `MAIL_PASSWORD` as needed.
3. Run `npm install` and `npm start` inside `frontend`.
4. Run `.\mvnw.cmd spring-boot:run` inside `backend`.

Uploaded media, build output, IDE settings, secrets, and dependency folders are excluded from Git.
