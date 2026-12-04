<div align="center">

<img src="./assets/banner.svg" width="100%" alt="Navin Sharma - Java Backend Developer"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=00F7FF&center=true&vCenter=true&width=800&lines=Building+secure%2C+production-style+backends;Spring+Boot+%C2%B7+JWT+%C2%B7+RBAC+%C2%B7+PostgreSQL+%C2%B7+Docker;27+REST+endpoints+%7C+58+req%2Fs+%7C+45ms+p95+latency;ResNet-50+deep+learning+meets+Java+backend;Open+to+Java+Software+Engineer+internships" alt="Typing SVG" />
</a>

<br/>

<img src="https://img.shields.io/badge/Open%20to-Java%20Internships-00C853?style=for-the-badge&logo=openjdk&logoColor=white"/>
<img src="https://img.shields.io/badge/Mumbai%2C%20India-Remote%20%7C%20On--site-2962FF?style=for-the-badge&logo=googlemaps&logoColor=white"/>
<img src="https://img.shields.io/badge/B.E.%20Computer%20Eng.-AI%20%26%20ML%20Hons-8E24AA?style=for-the-badge&logo=graduation-cap&logoColor=white"/>

<br/><br/>

<a href="https://www.linkedin.com/in/navin-sharma08/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="mailto:navin04.sharma@gmail.com"><img src="https://img.shields.io/badge/Gmail-Email%20Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://github.com/Navin9-Sh?tab=repositories"><img src="https://img.shields.io/badge/GitHub-Repositories-181717?style=for-the-badge&logo=github&logoColor=white"/></a>

</div>

---

## 👨‍💻 About Me

```java
public class NavinSharma implements BackendDeveloper {

    String role      = "Java Backend Developer";
    String education = "B.E. Computer Engineering (Honours in AI & ML), University of Mumbai, 2027";
    String focus     = "Spring Boot | REST APIs | Spring Security | JWT | RBAC | PostgreSQL";
    String devOps    = "Docker | GitHub Actions CI/CD | Prometheus | Grafana | AWS";
    String strength  = "Production-style systems: secure, tested, load-tested, observable";
    boolean openToWork = true;   // Java Software Engineer internship (Remote / On-site)
}
```

> I build **production-style backend systems**, not just CRUD demos: stateless JWT auth with **rotating refresh tokens**, role-based access control, centralized exception handling, Flyway migrations, automated tests with **Testcontainers**, **CI/CD**, and **Prometheus/Grafana** observability, all backed by **k6 load-test numbers**.

---

## 📊 Impact at a Glance

<div align="center">

| 🔌 REST Endpoints | ⚡ Throughput | ⏱️ p95 Latency | ✅ Failure Rate | 🧪 Automated Tests | 🎯 Model Accuracy |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **27 + 14** | **58 req/s** | **45 ms** | **0%** | **64** | **97.85%** |
| across 2 platforms | at 50 users (k6) | PixelVault | 3,500+ requests | TerraVision | EuroSAT, 10 classes |

</div>

---

## 🛠️ Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=java,spring,hibernate,postgres,mysql,redis,kafka,docker,aws,githubactions,prometheus,grafana,git,idea,postman&perline=8" /><br/>
<img src="https://skillicons.dev/icons?i=py,pytorch,flask,nextjs&perline=8" />

</div>

<details open>
<summary><b>📚 Full skill breakdown (click to collapse)</b></summary>
<br/>

| Area | Technologies |
|---|---|
| ☕ **Languages** | Java (21), SQL, Python |
| 🌱 **Backend** | Spring Boot, Spring MVC, Spring Security, Spring Data JPA, Hibernate, REST APIs, JWT, RBAC, Bean Validation, Exception Handling |
| 🗄️ **Databases** | PostgreSQL, MySQL, Redis (caching / NoSQL), Flyway migrations |
| 🏗️ **Architecture** | Microservices, Distributed Systems, Event-Driven Architecture, Apache Kafka |
| 🧪 **Testing & Quality** | JUnit, Integration Testing, Testcontainers, JaCoCo, Postman, k6 (performance testing) |
| 🚀 **DevOps & Cloud** | Docker, Docker Compose, GitHub Actions (CI/CD), AWS (EC2, S3, IAM, CLI), Git |
| 📡 **Observability** | Prometheus, Grafana, Metrics, Monitoring |
| 🧠 **AI / ML** | PyTorch, ResNet-50 transfer learning, Deep Java Library (DJL), Flask inference service |
| 📐 **CS Fundamentals** | Data Structures, Algorithms, OOP, Design Patterns (Dependency Injection, Repository, Filter Chain), DBMS, OS, Computer Networks |

</details>

---

## 🚀 Featured Projects

### 📸 PixelVault: Full-Stack Photo Management Platform
`Spring Boot` `Spring Security` `JPA/Hibernate` `PostgreSQL` `JWT` `Next.js` `Docker` `k6` `ImageKit`

- 🔌 **27 REST endpoints** across **5 domains** with a **6-entity PostgreSQL schema** (Spring Data JPA / Hibernate)
- 🔐 **Stateless JWT auth**: short-lived access tokens + **DB-backed rotating refresh tokens** via a custom Spring Security filter chain, BCrypt hashing, and **RBAC**
- 🛡️ Centralized exception handling (`@ControllerAdvice`) and Bean Validation
- ⚡ **k6 load test: 58 req/s at 50 users, 45 ms p95, 0% failures** (3,500+ requests)
- 🎨 **9 ImageKit AI transformations** (background removal, generative fill, upscaling) with non-destructive editing that preserves originals

<details>
<summary><b>🔎 View authentication flow (interactive diagram)</b></summary>

```mermaid
sequenceDiagram
    autonumber
    participant C as Client (Next.js)
    participant F as JWT Filter Chain
    participant S as Spring Boot API
    participant DB as PostgreSQL

    C->>S: POST /auth/login (credentials)
    S->>DB: Verify user (BCrypt)
    S-->>C: Access token (short-lived) + Refresh token
    C->>F: Request + Bearer access token
    F->>F: Validate JWT and check role (RBAC)
    F->>S: Authorized request
    S-->>C: 200 OK
    C->>S: POST /auth/refresh (refresh token)
    S->>DB: Rotate: invalidate old, issue new token
    S-->>C: New access + new refresh token
```

</details>

<a href="https://github.com/Navin9-Sh?tab=repositories"><img src="https://img.shields.io/badge/View%20Repo-PixelVault-181717?style=for-the-badge&logo=github"/></a>

---

### 🌍 TerraVision: Satellite Land-Cover Classification Platform
`Java 21` `Spring Boot 3` `PostgreSQL` `DJL` `PyTorch` `ResNet-50` `Flyway` `Testcontainers` `Prometheus` `Grafana` `Docker`

- 🧠 Serves a fine-tuned **PyTorch ResNet-50 in-process via Deep Java Library**: **97.85% test accuracy** on EuroSAT (10 land-use classes)
- 🔌 **14 REST endpoints** on a Spring Boot 3 (Java 21) backend
- 🔐 JWT with **rotating refresh tokens (reuse detection)**, BCrypt, email verification, password reset, RBAC, **rate limiting & account lockout**
- 🗄️ PostgreSQL + Flyway migrations; per-user history with filters & pagination; role-restricted **admin dashboard**
- 🧪 **64 automated tests** (JUnit + Testcontainers) and a **GitHub Actions CI/CD** pipeline
- 📈 **Prometheus metrics + Grafana dashboards**; load-tested at ~180 ms median latency

<details>
<summary><b>🔎 View system architecture (interactive diagram)</b></summary>

```mermaid
flowchart LR
    U[User] --> API[Spring Boot 3 API<br/>Java 21]
    API --> SEC[Spring Security<br/>JWT + RBAC + Rate Limit]
    API --> DJL[Deep Java Library<br/>ResNet-50 Inference]
    API --> PG[(PostgreSQL<br/>Flyway)]
    API --> PM[Prometheus]
    PM --> GF[Grafana Dashboards]
    GH[GitHub Actions CI/CD] --> D[Docker Image]
    D --> API
```

</details>

<a href="https://github.com/Navin9-Sh?tab=repositories"><img src="https://img.shields.io/badge/View%20Repo-TerraVision-181717?style=for-the-badge&logo=github"/></a>

---

<!-- ===== ADD YOUR OTHER GITHUB PROJECTS HERE, COPY THIS TEMPLATE =====

### 🔧 Project Name: One-line value statement
`Tech1` `Tech2` `Tech3`

- Impact bullet with a number (endpoints, latency, users, tests, accuracy)
- Security / architecture bullet
- Testing / deployment bullet

=================================================================== -->

## 🏆 Achievements & Certifications

- 🥇 **1st Place, Paper-A-Thon 2026** (MLSC, VCET) with a co-authored research paper
- 🧩 Solved **100+ Data Structures & Algorithms** problems
- ⚙️ Hackathons & technical competitions: built working prototypes in teams under tight deadlines
- ☁️ **Oracle Cloud Infrastructure 2025 Certified AI Foundations Associate**
- ☕ Decode Java with DSA (Physics Wallah) · Java Programming Fundamentals (Infosys Springboard)

---

## 📈 GitHub Activity

<div align="center">

<img src="https://streak-stats.demolab.com?user=Navin9-Sh&theme=tokyonight&hide_border=true&background=0D1117" alt="GitHub streak" />

<br/><br/>

<img src="./profile-summary-card-output/tokyonight/3-stats.svg" alt="GitHub stats" width="49%"/>
<img src="./profile-summary-card-output/tokyonight/2-most-commit-language.svg" alt="Most used languages" width="49%"/>

<br/>

<img src="./profile-summary-card-output/tokyonight/1-repos-per-language.svg" alt="Repos per language" width="49%"/>
<img src="./profile-summary-card-output/tokyonight/4-productive-time.svg" alt="Productive time" width="49%"/>

<br/><br/>

### 🐍 My contribution graph, being eaten by a snake

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Navin9-Sh/Navin9-Sh/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Navin9-Sh/Navin9-Sh/output/github-snake.svg" />
  <img alt="GitHub contribution snake" src="https://raw.githubusercontent.com/Navin9-Sh/Navin9-Sh/output/github-snake-dark.svg" width="100%" />
</picture>

</div>

---

## 🎯 What I'm Looking For

**Java Software Engineer internship** (Remote or On-site) where I can build scalable, cloud-native microservices, work with Spring Boot, Kafka and AWS, and learn from experienced engineers.

<div align="center">

### 📬 Let's connect

<a href="https://www.linkedin.com/in/navin-sharma08/"><img src="https://img.shields.io/badge/LinkedIn-navin--sharma08-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="mailto:navin04.sharma@gmail.com"><img src="https://img.shields.io/badge/Email-navin04.sharma%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>

<br/><br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&duration=3000&pause=1000&color=7CFFB2&center=true&vCenter=true&width=600&lines=Thanks+for+stopping+by!;Let's+build+something+reliable+together." alt="footer" />

</div>
