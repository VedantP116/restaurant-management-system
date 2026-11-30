# Restaurant Management System

A university team project built by Team 18 at Royal Holloway. The application connects a React frontend to a Java Spring Boot backend. It supports restaurant workflows including menu management, customer orders, kitchen service, billing and staff rotas.

## Explore the project

Extract `restaurant-source.zip` to access the original source tree. The backend controllers, models and tests are in `Backend/src`. The React application is in `Frontend/src`. The archive also includes the team's original README and GitLab CI configuration.

## Run locally

From the extracted directory, start the backend with Maven:

```bash
cd Backend
mvn spring-boot:run
```

In a second terminal, start the frontend:

```bash
cd Frontend
npm ci
npm run dev
```

Use the local URL printed by Vite. Run the backend tests with `mvn test` in Backend and the frontend tests with `npm test` in Frontend.

## Credits

This repository contains a snapshot of Team 18's shared coursework.
