<div align="center">

# 𓅝 DreamTeamThoth

**Thoth** — a gamified study app for higher-education students.

Course material is split into short, quiz-style lessons, and progress is rewarded with XP, levels, achievements and rankings — in the spirit of Duolingo, built for university courses.

![Java](https://img.shields.io/badge/Java_25-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_4-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_17-4169E1?logo=postgresql&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-61DAFB?logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/Expo-000020?logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)

</div>

---

## 🎯 What Thoth is

Thoth turns studying into a game. A student works through short lessons built from their course material and earns rewards as they go:

- **Quizzes and level-based challenges** built from course content
- **XP, levels and achievements** that reward steady progress
- **Rankings** to compare progress with other students
- **Spaced repetition**, so material comes back when it is about to be forgotten
- **Progress tracking** across courses and lessons

## 📦 Repositories

| Repository | What it holds | Stack |
|---|---|---|
| [**Thoth-Backend**](https://github.com/DreamTeamThoth/Thoth-Backend) | The REST API and the database: business logic, authentication, educational content, quizzes, challenges, scoring, achievements, rankings and student progress. | Java 25 · Spring Boot 4 · Spring Modulith · PostgreSQL 17 · Flyway |
| [**Thoth-Mobile**](https://github.com/DreamTeamThoth/Thoth-Mobile) | The mobile app students use. Talks to the backend only through its REST API. | React Native · Expo · TypeScript |
| [**Thoth-Agents**](https://github.com/DreamTeamThoth/Thoth-Agents) | The single source of documentation and context: product vision, guidelines, ADRs, implementation plans, audits and AI agent definitions. | Markdown |
| [**Thoth-Concept**](https://github.com/DreamTeamThoth/Thoth-Concept) | The experimental version of Thoth, where ideas production has not decided on yet are tried out. Not the real app. | Spring Boot · Expo · shared JSON content |

## 🏗️ How it fits together

```
                ┌──────────────────────┐
                │     Thoth-Agents     │   docs, ADRs, plans, agents
                │  (single source of   │   ── read by people and AI tools
                │       context)       │
                └──────────┬───────────┘
                           │ guides
            ┌──────────────┴──────────────┐
            ▼                             ▼
┌──────────────────────┐   REST API   ┌──────────────────────┐
│     Thoth-Mobile     │ ───────────▶ │    Thoth-Backend     │
│  React Native + Expo │              │ Spring Boot modular  │
│                      │ ◀─────────── │ monolith + PostgreSQL│
└──────────────────────┘     JSON     └──────────────────────┘

                ┌──────────────────────┐
                │    Thoth-Concept     │   experimental sandbox,
                │ backend/ · mobile/ · │   same stack and methodology,
                │      content/        │   runs side by side on other ports
                └──────────────────────┘
```

- **Code repositories hold code only.** Every decision, plan and product note lives in [Thoth-Agents](https://github.com/DreamTeamThoth/Thoth-Agents) and is linked, never copied.
- **The backend owns the database** and its schema, applied through Flyway migrations.
- **The mobile app and the backend share one contract**: the REST API documented in `docs/backend/BACKEND.md`.

## 📚 Where to start

| If you want to… | Read |
|---|---|
| Understand the product | [`docs/THOTH.md`](https://github.com/DreamTeamThoth/Thoth-Agents/blob/main/docs/THOTH.md) |
| Work on the backend | [`docs/backend/BACKEND.md`](https://github.com/DreamTeamThoth/Thoth-Agents/blob/main/docs/backend/BACKEND.md) |
| Work on the mobile app | [`docs/mobile/MOBILE.md`](https://github.com/DreamTeamThoth/Thoth-Agents/blob/main/docs/mobile/MOBILE.md) |
| Learn the Git workflow and CI/CD | [`docs/GITHUB.md`](https://github.com/DreamTeamThoth/Thoth-Agents/blob/main/docs/GITHUB.md) |
| Try the experimental version | [`Thoth-Concept/docs/CONCEPT.md`](https://github.com/DreamTeamThoth/Thoth-Concept/blob/main/docs/CONCEPT.md) |

## 🧪 Quality

- **Unit and integration tests**: JUnit with Testcontainers on the backend, Jest with React Native Testing Library on mobile
- **Module boundaries** checked by Spring Modulith
- **Allure reports, a test dashboard and an endpoint map** that shows which API responses are covered by tests
- **JaCoCo coverage gates** per module
- **CI** on every pull request

---

<div align="center">

Made with ☕ by **DreamTeamThoth**

</div>
