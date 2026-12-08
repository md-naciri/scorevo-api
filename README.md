# Scorevo API

Backend for Scorevo, a small app to keep score in activities with friends (games, challenges, sports...).

## Features

- Sign up / sign in with JWT
- Create an activity and invite people by email. Invitations have a link that expires
- Record points for each participant
- Roles for users

## Stack

Java, Spring Boot, Spring Security, JWT, Spring Data JPA, Spring Mail.

The Angular frontend is in [scorevo-web](https://github.com/md-naciri/scorevo-web).

## Run it

```bash
./mvnw spring-boot:run
```

Database and mail settings are in `src/main/resources/application.properties`.
