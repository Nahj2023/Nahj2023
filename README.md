# Juan Vallejos Horstmeier

**Full-Stack Developer & IT Solutions Architect** — Santiago, Chile

Building production systems that solve real business problems: ITSM platforms, AI-powered surveillance, e-commerce, and SaaS tools.

[![Website](https://img.shields.io/badge/jvhsoporte.cl-0A66C2?style=flat&logo=google-chrome&logoColor=white)](https://www.jvhsoporte.cl)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jvallejosh/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Nahj2023)

---

## Production Systems (Live)

### JVH ITSM — IT Service Management Platform
> Full ITIL-based platform managing real IT operations for enterprise clients

- **Stack:** Node.js · Express · MySQL (RDS) · JWT · Gemini AI · AWS EC2
- **Scope:** 20+ modules — Incidents, Problems, Changes, SLA/SLM, CSAT surveys, Knowledge Base, ERP (10 modules), Reporting
- **Apps:** 5 specialized interfaces — Dashboard, Field Service (PWA), Field Service Management, Unit Lead (executive), Client Portal
- **Features:** RBAC with app-level access control, AI chatbot (Gemini 2.5 Flash), in-app notifications, email templates (SES), audit logging, Transbank payments integration
- **Live:** [itsm.jvhsoporte.cl](https://itsm.jvhsoporte.cl)

### DeepCamera JVH — AI Video Surveillance System
> Edge AI surveillance with remote dashboard for multi-tenant monitoring

- **Stack:** Node.js · Express · sql.js · MQTT · YOLOv8 · Python (edge agent)
- **Architecture:** Edge computing (local AI inference) + Cloud dashboard (remote monitoring)
- **Features:** Real-time object detection, multi-camera support, alert system, customer management
- **Dashboard:** [jvhsoporte.cl/deepcamera](https://jvhsoporte.cl/deepcamera/login.html)
- **Repo:** [`deepcamera-jvh`](https://github.com/Nahj2023/deepcamera-jvh)

### RemoteCheck — Remote Work Certification Platform
> Skill assessment and certification platform for remote workers in Chile

- **Stack:** Node.js · Express · MySQL · PDFKit · Transbank · AWS SES
- **Flow:** Registration → Payment (Transbank) → Timed assessment (35 questions) → Auto-grading → PDF certificate → Public verification
- **Features:** Proctored tests, certificate directory, email delivery, retry system
- **Live:** [jvhsoporte.cl/remotecheck](https://www.jvhsoporte.cl/remotecheck.html)

### JVH Soporte — Corporate Website & E-commerce
> Company website with integrated store, payment processing, and admin panel

- **Stack:** Vanilla HTML/CSS/JS · AWS Lambda · API Gateway · DynamoDB · Transbank · SES
- **Features:** Product catalog, shopping cart, Transbank checkout, discount codes, admin panel (CRUD), customer management, help center
- **Live:** [jvhsoporte.cl](https://www.jvhsoporte.cl)

---

## Tech Stack

```
Backend       Node.js · Express · FastAPI · Python
Frontend      Next.js 14 · React · TypeScript · Tailwind CSS · Vanilla JS
Databases     MySQL (RDS) · PostgreSQL · sql.js · DynamoDB
Cloud         AWS (EC2, RDS, Lambda, S3, SES, API Gateway) · cPanel
Auth          JWT · bcrypt · RBAC · 2FA · Transbank integration
AI/ML         YOLOv8 · Gemini 2.5 Flash · MQTT · OpenCV
DevOps        PM2 · Nginx · Passenger · GitHub · Docker
Tools         Swagger · PDFKit · Chart.js · Jinja2 · Socket.io
```

---

## Open Source & Portfolio

| Project | Description | Stack |
|---------|-------------|-------|
| [`deepcamera-jvh`](https://github.com/Nahj2023/deepcamera-jvh) | AI surveillance system with edge computing | Node.js · sql.js · MQTT |
| [`rest-api-express`](https://github.com/Nahj2023/rest-api-express) | Production REST API with auth, pagination & Swagger | Express · TypeScript · PostgreSQL |
| [`nextjs-saas-starter`](https://github.com/Nahj2023/nextjs-saas-starter) | SaaS boilerplate with auth, dashboard & Prisma | Next.js 14 · Tailwind · Prisma |
| [`github-activity-digest`](https://github.com/Nahj2023/github-activity-digest) | Automated GitHub activity reports via email | Python · GitHub API · Chart.js |

---

## GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Nahj2023&theme=github_dark&show_icons=true&hide_border=true&count_private=true" alt="GitHub Stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Nahj2023&theme=github_dark&layout=compact&hide_border=true" alt="Top Languages" />
</p>

---

## Currently Building

- **DeepCamera Edge Agent** — Python + YOLOv8 + CUDA on local GPU for real-time inference
- **SaaS Analytics Platform** — FastAPI + Groq + LlamaIndex for email intelligence
- **ITSM Commercialization** — Preparing the platform for external client licensing

---

## Let's Connect

I build **production-grade systems** — not just demos. Every project listed above is live, serving real users, and processing real transactions.

**Open to:** Freelance projects · SaaS partnerships · IT consulting · Remote positions

📧 contacto@jvhsoporte.cl · 🌐 [jvhsoporte.cl](https://www.jvhsoporte.cl)
