<div align="center">

# 📋 Job Tracker

<a href="https://job-tracking-java-zeta.vercel.app/">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=3B5BDB&center=true&vCenter=true&width=640&lines=Track+every+job+application+in+one+place;Spring+Boot+4+%C2%B7+Java+21+%C2%B7+PostgreSQL;React+19+%C2%B7+TypeScript+%C2%B7+Tailwind+v4;JWT+auth+%C2%B7+Dockerized+%C2%B7+CI-tested" alt="Typing intro" />
</a>

[![CI](https://github.com/BurakCelebi-front/job_tracking_java/actions/workflows/ci.yml/badge.svg)](https://github.com/BurakCelebi-front/job_tracking_java/actions/workflows/ci.yml)
![Java](https://img.shields.io/badge/Java_21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_4.1-6DB33F?logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_v4-06B6D4?logo=tailwindcss&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

<a href="https://job-tracking-java-zeta.vercel.app/"><img src="https://img.shields.io/badge/🚀_Live_demo-3B5BDB?style=for-the-badge" alt="Live demo" /></a>
<a href="https://job-tracking-java.onrender.com/swagger-ui/index.html"><img src="https://img.shields.io/badge/📘_API_docs_(Swagger)-85EA2D?style=for-the-badge&logoColor=black" alt="Swagger UI" /></a>

<br/><br/>

<img src="docs/pipeline-animation.gif" alt="Animated pipeline: a CV travels from a candidate to a company, then branches into an offer or a rejection" width="640">

</div>

---

## 🧭 About

A full-stack job application tracker: register, save the companies you're applying to, log each application, and move it through a status pipeline (**Applied → Interview → Offer / Rejected**) with a full audit trail of every status change.

This is the **Java + Spring Boot** implementation. It's the first of two planned backends for the same app: a companion **Python + FastAPI** version will be built against the same React frontend and feature set, as a hands-on comparison between the two stacks.

> ⏳ **Heads-up:** the live demo runs on free tiers. After ~15 minutes without traffic the backend sleeps, so the **first request can take up to a minute** to wake it up. That's not an error, just the free-tier trade-off.

## ✨ Features

| | |
|---|---|
| 🔐 **Secure accounts** | Register / log in with BCrypt-hashed passwords and stateless JWT auth |
| 🏢 **Companies** | Save the companies you apply to, with location and website; paginated search |
| 📝 **Applications** | Log position, date and notes for every application; filter by status or company |
| 🔄 **Status pipeline** | Move applications through Applied → Interview → Offer / Rejected |
| 🕓 **Full history** | Every status change (with optional note) is recorded and shown as a timeline |
| 📧 **Password reset** | Email link with a single-use token that expires after 1 hour |
| 🗑️ **Account deletion** | Delete your account from **Settings** (two-step confirmation): removes all your companies, applications and history |
| 🛡️ **Data isolation** | Ownership checks in the service layer: users can never read or change another user's data |
| 🌗 **Dark mode** | Light / dark theme, follows your OS preference on first visit |

## 📸 Screenshots

| Landing page (light) | Landing page (dark) |
|---|---|
| ![Landing page light mode](docs/screenshots/dashboard-light.png) | ![Landing page dark mode](docs/screenshots/dashboard-dark.png) |

| Sign in | Create an account |
|---|---|
| ![Login page](docs/screenshots/login.png) | ![Register page](docs/screenshots/register.png) |

Every authenticated screen (companies, applications, application detail with status history, settings) shares the same dark-mode-aware design system.

## 🛠 Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,postgres,docker,react,ts,vite,tailwind,githubactions,vercel" alt="Tech stack icons" />
</p>

| Backend | Frontend |
|---|---|
| Java 21, Spring Boot 4.1.1 | React 19 + TypeScript |
| Spring Data JPA (Hibernate) + PostgreSQL | Vite 6 |
| Spring Security, stateless JWT filter (`jjwt` 0.13.0) | Tailwind CSS v4 (`@theme` tokens, class-based dark mode) |
| Bean Validation | React Router v7 |
| springdoc-openapi (Swagger UI) | Axios (interceptor attaches the JWT) |
| Brevo HTTPS API for email* | pnpm |
| Lombok · Maven wrapper · JUnit / Spring Boot Test | |

<sub>* Render's free tier blocks outbound SMTP ports, so password-reset email goes out over Brevo's HTTPS API instead.</sub>

## 🏗 Architecture

```mermaid
flowchart LR
    UI["⚛️ React SPA<br/>(Vercel)"] -- "REST + JWT" --> C
    subgraph API["☕ Spring Boot API (Render · Docker)"]
        C["Controllers"] --> S["Services"] --> R["Repositories"]
    end
    R --> DB[("🐘 PostgreSQL<br/>(Supabase)")]
    S -. "password reset" .-> M["📧 Brevo"]
```

- **Controllers** (`AuthController`, `CompanyController`, `ApplicationController`) only handle HTTP concerns (request mapping, validation, reading the authenticated user) and delegate everything else.
- **Services** own the business rules: ownership checks, status-change auditing, account deletion, and mapping entities to response DTOs.
- **Repositories** are Spring Data JPA interfaces; several extend `JpaSpecificationExecutor`, so the search endpoints filter dynamically (`CompanySpecification`, `ApplicationSpecification`) instead of one hand-written query per filter combination.
- **DTOs** keep entities off the wire in both directions: request DTOs carry `@NotBlank` / `@NotNull` / `@Email` / `@Size` validation, response DTOs shape exactly what the frontend needs.

<details>
<summary><b>🔑 Authentication flow</b></summary>

<br/>

Passwords are hashed with BCrypt. On login/register the server issues a JWT whose subject is the user's email and which expires after `jwt.expiration-ms`. `JwtAuthenticationFilter` runs once per request, validates the `Authorization: Bearer <token>` header and, if valid, populates the Spring Security context, so `Authentication.getName()` returns the caller's email everywhere downstream. Only `/api/auth/**`, `/api/health` and the Swagger routes are public (`SecurityConfig`).

**Frontend state.** Two small React contexts: `AuthContext` (JWT + email + full name, persisted to `localStorage`) and `ThemeContext` (light/dark via a `dark` class on `<html>`, persisted, defaulting to the OS preference). A `ProtectedRoute` wrapper redirects to `/login` when a protected route is hit without a token.

</details>

## 🗂 Data model

```mermaid
erDiagram
    USER ||--o{ COMPANY : owns
    USER ||--o{ PASSWORD_RESET_TOKEN : requests
    COMPANY ||--o{ APPLICATION : has
    APPLICATION ||--o{ STATUS_HISTORY : records
```

- A **User** owns many **Companies**; a **Company** has many **Applications** (deleting a company that still has applications is blocked server-side).
- An **Application** carries a `status` (`APPLIED`, `INTERVIEW`, `OFFER`, `REJECTED`). Every status change, including the initial `APPLIED`, writes a **StatusHistory** row (status, timestamp, optional note), so the full timeline can be rebuilt.
- A **PasswordResetToken** is single-use and expires one hour after creation; requesting a new one deletes any older unused token.
- **Deleting an account** removes the user together with all of their companies, applications and status history, in one transaction.

## 🔌 API endpoints

All routes are prefixed with `/api`. Everything except `/api/auth/*` and `/api/health` requires `Authorization: Bearer <token>`.

<details>
<summary><b>Show all endpoints</b></summary>

<br/>

| Method | Path | Description |
|---|---|---|
| GET | `/health` | Public health check (also runs a DB query) |
| POST | `/auth/register` | Create an account, returns a JWT |
| POST | `/auth/login` | Authenticate, returns a JWT |
| GET | `/auth/me` | Current user's id, full name, email |
| DELETE | `/auth/me` | Delete the current user's account and all their data |
| POST | `/auth/forgot-password` | Request a reset email; always returns success, so it can't be used to probe which emails are registered |
| POST | `/auth/reset-password` | Set a new password from a valid, unexpired token |
| GET | `/companies` | List the caller's companies |
| POST | `/companies` | Create a company |
| GET | `/companies/{id}` | Get one company (must be owned by the caller) |
| PUT | `/companies/{id}` | Update a company |
| DELETE | `/companies/{id}` | Delete a company (fails if it still has applications) |
| GET | `/companies/search` | Paginated search by name/location |
| GET | `/applications` | List the caller's applications |
| POST | `/applications` | Create an application (starts as `APPLIED`) |
| GET | `/applications/{id}` | Get one application |
| PUT | `/applications/{id}` | Update an application |
| PATCH | `/applications/{id}/status` | Change status (writes a StatusHistory entry) |
| GET | `/applications/{id}/status-history` | Full status timeline |
| DELETE | `/applications/{id}` | Delete an application |
| GET | `/applications/search` | Paginated search by status/company |

The same contract is browsable in **Swagger UI** at `/swagger-ui.html` (bearer-auth scheme already configured in `OpenApiConfig`).

</details>

## 🚀 Getting started

<details>
<summary><b>Run it locally</b></summary>

<br/>

**Prerequisites:** Java 21 · Node.js 20+ and pnpm · a local PostgreSQL database for this project.

### 1. Backend

`backend/src/main/resources/application.properties` is committed with local defaults (`localhost:5432/job_tracking`, a placeholder JWT secret); no real secrets live in it. Email keys (`BREVO_API_KEY`, `MAIL_FROM`, `APP_FRONTEND_URL`) come from environment variables; without them the app still boots, but password-reset email won't send.

If your Postgres setup differs from the defaults, override instead of editing the file:

```bash
export SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/job_tracking
export SPRING_DATASOURCE_USERNAME=<your-postgres-user>
export SPRING_DATASOURCE_PASSWORD=<your-postgres-password>
```

```bash
cd backend
./mvnw spring-boot:run
```

The API starts on `http://localhost:8080`; Hibernate creates the schema on first run.

### 2. Frontend

```bash
cd frontend
pnpm install
pnpm dev
```

Open `http://localhost:5173`, sign up and start tracking. CORS on the backend already allows this origin.

</details>

## ☁️ Deployment

```mermaid
flowchart LR
    V["▲ Vercel<br/>React frontend"] -->|VITE_API_URL| R["Render<br/>Spring Boot · Docker"]
    R -->|JDBC pooler| S[("Supabase<br/>PostgreSQL")]
    G["⚙️ GitHub Actions<br/>keep-alive, every 3 days"] -.->|GET /api/health| R
```

<details>
<summary><b>Deployment details & environment variables</b></summary>

<br/>

**Database: Supabase.** The pooled connection string (Session pooler) is split into the three JDBC variables below.

**Backend: Render.** Docker-based Web Service from `backend/Dockerfile` (`eclipse-temurin:21`), started with `java -jar target/*.jar --server.port=$PORT`.

| Variable | Value |
|---|---|
| `SPRING_DATASOURCE_URL` | `jdbc:postgresql://<supabase-pooler-host>:5432/postgres` |
| `SPRING_DATASOURCE_USERNAME` | `postgres.<project-ref>` |
| `SPRING_DATASOURCE_PASSWORD` | the Supabase database password |
| `SPRING_JPA_HIBERNATE_DDL_AUTO` | `update` |
| `JWT_SECRET` | a long random string |
| `JWT_EXPIRATION_MS` | `86400000` |
| `CORS_ALLOWED_ORIGINS` | e.g. `http://localhost:5173,https://<your-frontend>.vercel.app` |
| `BREVO_API_KEY` | Brevo API key (not SMTP credentials) |
| `MAIL_FROM` | a sender address verified in Brevo |
| `APP_FRONTEND_URL` | deployed frontend URL, used in the reset link |

**Frontend: Vercel.** Root directory `frontend`, Vite auto-detected. One variable: `VITE_API_URL` = the Render backend URL.

**No hardcoded URLs.** The frontend reads `VITE_API_URL` at build time; the backend reads `CORS_ALLOWED_ORIGINS` at runtime. Moving either service is an environment-variable change, not a code change.

**Keep-alive.** A scheduled GitHub Actions workflow (`keep-alive.yml`) calls `/api/health` every 3 days, so the free Supabase project never pauses from inactivity.

</details>

## 🧪 Testing

```bash
cd backend
./mvnw test
```

Controller and service tests for all three feature areas: `AuthControllerTest`, `AuthServiceTest`, `CompanyControllerTest`, `CompanyServiceTest`, `ApplicationControllerTest`, `ApplicationServiceTest`, plus a context-load smoke test. The suite runs in **GitHub Actions on every push**.

<details>
<summary><b>Try the API with Postman</b></summary>

<br/>

1. `POST /api/auth/register` with `fullname`, `email`, `password` → copy the `token`.
2. Save it as `{{token}}` and add `Authorization: Bearer {{token}}` to the other requests.
3. `POST /api/companies` → `POST /api/applications` with that company's id → `PATCH /api/applications/{id}/status` and watch `GET /applications/{id}/status-history` grow.
4. Or use Swagger UI's **Authorize** button instead of managing headers by hand.

</details>

## 💡 Design notes

- **Ownership enforced in the service layer,** not just by hiding UI: every lookup is scoped by the caller (`findByIdAndOwner`, `findByIdAndUser`), so guessing an id never exposes someone else's data.
- **Account deletion is transactional:** status history, applications, companies and the user are removed together, so no orphaned rows are left behind.
- **No user enumeration:** `forgot-password` returns the same response whether or not the email exists.
- **Dark mode is a CSS variable swap,** not a second stylesheet: Tailwind v4's `@theme` defines tokens once, and a `.dark` class overrides the same variable names.
- **The animated pipeline** on the landing page is hand-built SVG + SMIL (`<animateMotion>`): a few KB, no animation library.

## ⚠️ Known limitations

Being upfront about what's intentionally out of scope for a learning/comparison project:

- `UserController` (`/api/users/me`) and `AuthController` (`/api/auth/me`) duplicate the same "current user" lookup; should be collapsed into one.
- No refresh tokens: a JWT simply expires and the user logs in again. JWT is kept in `localStorage`; production would use an httpOnly cookie with refresh-token rotation.
- No rate limiting or account lockout on login.
- `ddl-auto=update` is used in the live demo too; a real deployment would use versioned migrations (Flyway/Liquibase).
- CI runs tests but doesn't deploy; Render and Vercel redeploy on push independently.
- Free tiers: the backend sleeps after ~15 minutes idle, so the first request can take about a minute.

## 🗺 Roadmap

- [x] Java / Spring Boot backend with JWT auth, search and status history
- [x] React + TypeScript frontend with dark mode
- [x] Dockerized deploy (Vercel · Render · Supabase) + CI tests
- [x] Password reset and account deletion
- [ ] Flyway migrations and login rate limiting
- [ ] **Python / FastAPI backend**: same data model, same frontend, side-by-side comparison

---

<div align="center">

Built by **Burak Çelebi** · [LinkedIn](https://www.linkedin.com/in/burakkcelebi/) · [GitHub](https://github.com/BurakCelebi-front)

</div>
