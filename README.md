<p align="center">
  <img src="./assets/profile.svg" width="100%" alt="Luis Aneuris Tavarez · Software Engineer at Qik Banco Digital · Santo Domingo, Dominican Republic">
</p>

<p align="center">
  <a href="https://www.ltavarez.me">Portfolio</a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/luis-aneuris-tavarez-de-jesus-a2400b174/">LinkedIn</a> &nbsp; · &nbsp;
  <a href="https://www.ltavarez.me/blog">Writing</a> &nbsp; · &nbsp;
  <a href="https://www.npmjs.com/~luisaneuris60">npm</a> &nbsp; · &nbsp;
  <a href="https://hub.docker.com/u/uppython19">Docker Hub</a> &nbsp; · &nbsp;
  <a href="mailto:luisaneuris60@gmail.com">Email</a>
</p>

I build and run backend services at **Qik Banco Digital**. Over the past **9 years**, I’ve worked mostly in financial services, connecting digital banking products to core banking, payments and credit decision systems.

My work spans code reviews, release coordination and incident response. I also teach programming and mentor engineers. Some of my open-source tools grew out of questions I bring to code reviews. Could this migration drop customer data? Could this log expose a personal identifier?

## Products I founded

| Product | What you can do |
| --- | --- |
| **[ZeroBlind](https://zeroblind.digital)** | Monitor service availability, track vulnerabilities and get real-time alerts when something changes. |
| **[MiSalario.do](https://misalario.do)** | Estimate take-home pay in the Dominican Republic, compare compensation and set savings goals. |

## Open source

### [CedroDB](https://www.ltavarez.me/cedrodb) · Local vector database

I built CedroDB in Rust to store documents and search them by keyword or meaning. It combines BM25 and vector search with atomic transactions, persistent jobs and verified backups for applications such as RAG and agent memory.

```bash
docker pull uppython19/cedrodb      # server
pip install cedrodb                  # Python SDK
npm install cedrodb                  # Node.js SDK
```

[Docker Hub](https://hub.docker.com/r/uppython19/cedrodb) · [Dashboard image](https://hub.docker.com/r/uppython19/cedrodb-dashboard) · [PyPI](https://pypi.org/project/cedrodb/) · [npm](https://www.npmjs.com/package/cedrodb)

[Read the CedroDB docs →](https://www.ltavarez.me/cedrodb/docs/)

### [Dominican Republic Map](https://www.ltavarez.me/docs) · Web and mobile

Add an interactive map of the Dominican Republic to a web or mobile app. Use the geographic data separately if you want to build your own visualization.

[Web](https://www.npmjs.com/package/dominican-republic-map) · [React Native](https://github.com/uppy19d0/react-native-dominican-republic-map) · [Flutter](https://pub.dev/packages/dominican_republic_map) · [Geodata](https://www.npmjs.com/package/dominican-republic-geodata)

### More developer tools

| Project | Use case |
| --- | --- |
| [Migration Guard](https://www.npmjs.com/package/node-orm-migration-guard) | Check migrations for risky changes across Prisma, TypeORM, Sequelize, Drizzle, Knex and MikroORM. |
| [PII Safe Logger](https://www.npmjs.com/package/pii-safe-logger) | Redact personal information from structured JavaScript and TypeScript logs. |
| [Container Memory Watch](https://www.npmjs.com/package/container-memory-watch) | Track memory use inside containers. |
| [JWT Policy Guard](https://pypi.org/project/jwt-policy-guard/) | Check JWT policies in Python applications. |
| [Sillar UI](https://github.com/uppy19d0/sillar-ui) | Build React interfaces with reusable components. |

## GitHub

[![Public repositories, stars, forks and primary languages](./assets/github.svg)](https://github.com/uppy19d0?tab=repositories)

[Repositories](https://github.com/uppy19d0?tab=repositories) · [Dominican Republic ranking](https://user-badge.committers.top/dominican_republic/uppy19d0) · [How the metrics are calculated](./scripts/profile.py)

## My everyday stack

**Backend** · TypeScript, Node.js, NestJS, PostgreSQL, Redis, Kafka and Amazon SQS  
**Delivery** · AWS, Docker, Kubernetes, GitLab CI/CD and Azure DevOps  
**Production** · Dynatrace and CloudWatch for tracing requests, investigating latency and verifying releases.

<details>
<summary>More technologies I’ve worked with</summary>

| Area | Tools |
|---|---|
| **Languages** | TypeScript, JavaScript, Java, C#, Python, Go, Rust, PHP, Dart |
| **Backend** | Node.js, NestJS, Express, Spring Boot, ASP.NET Core, Django, Flask, Laravel, GraphQL, REST |
| **Frontend and mobile** | React, Next.js, Angular, Vue, React Native, Flutter |
| **Cloud** | AWS (Lambda, ECS, S3, RDS, CloudWatch, SQS), Azure (Functions, DevOps), Google Cloud |
| **Platforms and delivery** | Docker, Kubernetes, OpenShift, GitHub Actions, Jenkins, Azure DevOps, Nginx, Dokploy |
| **Messaging** | Apache Kafka, RabbitMQ, Amazon SQS |
| **Data** | PostgreSQL, MySQL, MariaDB, SQL Server, Oracle, Aurora, SQLite, MongoDB, DynamoDB, Redis, OpenSearch |
| **ORMs** | Prisma, TypeORM, Sequelize, Drizzle, Knex, MikroORM, Hibernate, Entity Framework Core, Dapper |
| **Observability and APIs** | Dynatrace, CloudWatch, IBM API Connect, Postman |
| **Identity** | Keycloak, Auth0 |

I’ve also worked on ERP, CRM, retail and e-commerce integrations with Odoo and SAP Business One.

</details>

---

Working on a banking integration or using one of my packages? [Get in touch](mailto:luisaneuris60@gmail.com) or open an issue in the project repository.
