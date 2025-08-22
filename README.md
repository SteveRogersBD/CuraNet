<div align="center">

# 🩺 CuraNet
### *Connecting Patients and Doctors Seamlessly*

[![Platform](https://img.shields.io/badge/Platform-Web%20%26%20Mobile-blue.svg)]()
[![Database](https://img.shields.io/badge/Database-SQL-green.svg)]()
[![Security](https://img.shields.io/badge/Security-2FA%20%7C%20Encryption-red.svg)]()

*A secure and reliable patient–doctor portal for appointment scheduling, messaging, and digital health record sharing.*

[🚀 Features](#features) • [🛠️ Tech Stack](#tech-stack) • [📖 Documentation](#documentation) • [🤝 Contributing](#contributing)

</div>

---

## 🌟 Overview

**HealthConnect** is a full-stack healthcare platform designed to improve the patient–doctor experience. It enables patients to search availability, book/reschedule appointments, securely message providers with attachments, and access digital visit notes and e-prescriptions.  

The system emphasizes **security, reliability, and scalability**, incorporating features like **two-factor authentication, encrypted storage, fine-grained permissions, and audit logging**.  

---

## 🚀 Features

- 🔎 **Smart Appointment Booking** – Patients can check availability, book, reschedule, and cancel appointments.  
- 💬 **Secure Messaging** – End-to-end encrypted chat with file/attachment support.  
- 📑 **Visit Notes & Prescriptions** – Doctors can generate shareable PDFs with medical notes and prescriptions.  
- 🔐 **Strong Security** – 2FA, encrypted storage, role-based access control, and audit trails.  
- ⚙️ **Production-Ready Workflow** – Database migrations, CI/CD setup, and zero-downtime deployments.  

---

## 🛠️ Tech Stack

- **Backend**: Java, Spring Boot, REST API  
- **Database**: PostgreSQL / MySQL with migrations  
- **Frontend**: React / Android (if mobile client used)  
- **Authentication**: JWT, OAuth2, 2FA  
- **DevOps**: Docker, Kubernetes, CI/CD pipelines  
- **Other**: PDF Generation, Audit Logging  

---

## 📂 Project Structure
```
HealthConnect/
│── backend/ # Spring Boot backend
│ ├── src/main/java/com/healthconnect/app
│ │ ├── controller/ # REST Controllers (Doctor, Patient, Appointment, Message)
│ │ ├── domain/ # JPA Entities
│ │ ├── dto/ # Request/Response DTOs
│ │ ├── repo/ # Spring Data Repositories
│ │ ├── service/ # Business Logic
│ │ ├── security/ # JWT, 2FA, RBAC
│ │ └── config/ # App & DB Configuration
│ ├── src/main/resources/
│ │ ├── application.yml # Spring Boot config
│ │ └── db/migration/ # Flyway/Liquibase migrations
│ └── pom.xml # Maven dependencies
│
│── android/ # Android client (Kotlin/Java)
│ ├── app/src/main/java/... # Activities, Fragments, API calls
│ ├── app/src/main/res/ # Layouts, Drawables
│ └── build.gradle # Gradle config
│
│── docs/ # Documentation (system design, api reference)
│── docker/ # Dockerfiles and Compose configs
│── k8s/ # Kubernetes manifests
│── README.md
```

---

## 📖 Documentation

- [System Design](docs/system_design.md)  
- [API Reference](docs/api_reference.md)  
- [Deployment Guide](docs/deployment.md)  

---
## 🔑 Environment Variables

Create a `.env` inside `frontend/` (Vite uses `VITE_` prefix):

```
VITE_API_BASE_URL=http://localhost:8080
VITE_APP_NAME=InterviewPrep.io
```

*(Backend secrets—`DB_URL`, `REDIS_URL`, `JWT_SECRET`, etc.—will live in `backend/.env` or your K8s secrets.)*

---

## ▶️ Usage / Quick Start

1. Start the frontend: `npm run dev` and open **[http://localhost:5173](http://localhost:5173)**.
2. By default, the app uses **mocked API** responses for booking, room, and feedback.
3. When the backend is ready, set `VITE_API_BASE_URL` and toggle `useMock=false` in the API client.

**Sample Flows (MVP):**

* **Book a Slot** → pick a time → confirm → see it under *My Sessions*.
* **Join Room** → coding editor opens → chat appears → timer starts.
* **Submit Feedback** → rubric scores + notes → stored locally/mock persisted.

---

## 📖 API Documentation

* Placeholder OpenAPI spec: \[`/docs/openapi.yaml`] *(to be generated when backend is scaffolded)*
* Core endpoints (planned):

  * `POST /auth/login`, `POST /auth/register`
  * `GET /slots`, `POST /bookings`, `GET /bookings/:id`
  * `GET /rooms/:id` (WS handshake), `POST /feedback`

---

## 🗄️ Database Schema / ER Diagram

Entities (planned): **User, Slot, Booking, Room, Message, Feedback, Rubric**

* ERD placeholder: \[`/docs/erd.png`]
* Migrations (planned): Flyway or Liquibase in `/backend`.

---

## 🧪 Testing

**Frontend**: Jest + React Testing Library, Playwright for E2E.

**Backend (planned)**: JUnit, Mockito, Spring MockMvc.

---

## 🚀 Deployment Instructions

* **Frontend**: build with `npm run build`, deploy static assets to Vercel/Netlify or Nginx.
* **Backend**: containerize, push to **GCR**, deploy to **GKE** with Helm/Kustomize.
* **CI/CD**: GitHub Actions workflows for lint/test/build/deploy.

---

## 🔒 Security Notes

* Role‑based access control (candidate/interviewer)
* JWT access tokens; refresh tokens; secure cookie options in production
* CSRF protection for non‑idempotent routes; strict CORS
* Rate limiting on auth and booking endpoints
* WebSocket auth via token on connect

---

## 📊 Performance & Observability

* Redis caching for slot lookups and session presence
* Zipkin for distributed tracing across API calls & WS events
* Prometheus metrics: latency, error rate, WS connections, queue depth
* Frontend Web Vitals reporting (CLS/LCP/TTI)

---

## 🗺️ Roadmap / Future Work

* [x] Frontend MVP with mocks
* [x] Spring Boot backend with REST + WS
* [ ] CI/CD pipelines (Actions)
* [ ] GKE deployment with autoscaling
* [ ] Interviewer dashboards & analytics
* [ ] Calendar sync (Google/Microsoft)
* [ ] Payments (Stripe) for premium features

---

## 🤝 Contributing Guidelines

Pull requests are welcome! For major changes, open an issue first to discuss scope/design.

**Branching**: `feat/*`, `fix/*`, `chore/*`
**Commit style**: Conventional Commits
**PR checklist**: tests, docs, accessible UI, screenshots for UI changes

---
## 🤝 Contributing

We welcome contributions from the community! Here's how you can help:

### Ways to Contribute
- 🐛 **Bug Reports**: Found a bug? [Open an issue](https://github.com/SteveRogersBD/CuraNet/issues)
- 💡 **Feature Requests**: Have an idea? [Start a discussion](https://github.com/SteveRogersBD/CuraNet/discussions)
- 🔧 **Code Contributions**: Submit pull requests for bug fixes or new features
- 📖 **Documentation**: Help improve our docs and tutorials
---

## 👤 Contact / Author Info

**Aniruddha Biswas**

* GitHub: [https://github.com/SteveRogersBD](https://github.com/SteveRogersBD)
* LinkedIn: [https://linkedin.com/in/your-profile](https://www.linkedin.com/in/aniruddha-biswas-atanu-16b708228)
* Email: [cd43641@truman.edu](mailto:cd43641@truman.edu)

---


