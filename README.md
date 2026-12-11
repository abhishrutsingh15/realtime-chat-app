# Realtime Chat App

A full-stack realtime chat application with JWT authentication, websocket messaging, and persistent chat history.

## Features

- User registration and login with JWT authentication
- Realtime messaging with STOMP over WebSocket
- Persistent users, chats, and messages
- Angular client with responsive views
- Docker-based local development environment

## Tech Stack

### Backend

- Java 17
- Spring Boot 3
- Spring Security and OAuth2 resource server
- Spring Data JPA and Hibernate
- Liquibase
- PostgreSQL

### Frontend

- TypeScript
- Angular 15
- RxJS and RxStomp
- Angular Material

### Infrastructure

- Docker and Docker Compose
- Nginx

## Getting Started

### Prerequisites

- Docker Desktop or Docker Engine with Docker Compose
- Git

### Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/abhishrutsingh15/realtime-chat-app.git
   cd realtime-chat-app
   ```

2. Create a `.env` file in the project root using the variables required by `docker-compose.yaml`.

3. Build and start the application:

   ```bash
   docker compose up --build
   ```

4. Open `http://localhost:9090` in a browser.

If port `9090` is already in use, update `NGINX_LOCAL_PORT` in `.env` and make sure `CORS_ORIGIN` matches the new frontend URL.

## Project Structure

```text
backend/   Spring Boot API and websocket server
frontend/  Angular client application
docker-compose.yaml
```

## Development

Backend tests:

```bash
cd backend
./mvnw test
```

Frontend tests:

```bash
cd frontend
npm install
npm test
```

## License

This project is available for personal and educational use.
