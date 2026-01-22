<p align="center">
  <img src="assets/banner.svg" alt="Andrei Kakhanouski — Senior Salesforce Developer" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Open%20to%20work-Senior%20Salesforce%20Developer-2ea44f?style=flat-square" alt="Open to work">
  <img src="https://img.shields.io/badge/Location-Wroc%C5%82aw%2C%20Poland-0A66C2?style=flat-square" alt="Location: Wrocław, Poland">
  <a href="https://www.linkedin.com/in/akohan"><img src="https://img.shields.io/badge/LinkedIn-akohan-0A66C2?style=flat-square" alt="LinkedIn"></a>
  <a href="mailto:akohan91@gmail.com"><img src="https://img.shields.io/badge/Email-akohan91%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

## About me

I've been a Salesforce Developer since **2020 (6+ years)**. I work in **fintech / financial services** and have delivered projects for many clients through **consulting companies**.
My focus is the hard parts of the platform: **integrations, asynchronous processing at scale, and clean, reusable Apex architecture**. When I solve the same problem twice, I turn it into a framework.
Several of those frameworks are open source as **LibAK**, and they **run in production**.

- 🏗️ **Apex architecture:** frameworks, SOLID and design patterns, governor-limit-aware async processing
- 🔌 **Integrations:** REST APIs, MuleSoft, Kafka, API Gateway, External Objects, Platform Events
- ⚡ **UI:** Lightning Web Components, Aura and Visualforce (including PDF generation) on Sales, Service and Experience Cloud
- ♻️ **Legacy org recovery:** refactoring tech debt, rewriting broken test suites
- 🛠️ **Tooling:** TypeScript/Node.js CLIs, CI/CD with GitHub/BitBucket Actions, PMD, Salesforce CLI
- 👥 **Team:** tech design, pull request reviews, mentoring juniors; I built a training program for Salesforce interns
- 🤖 AI-assisted development as part of my daily workflow

## 💼 Experience highlights

**IPF Digital** · *Aug 2022 – present* · Fintech (consumer lending)<br>
Customer Care Service on **Service Cloud + Experience Cloud** that covers the customer journey from loan application to contract closing. It sits alongside a Java loan engine, an Angular front end and a mobile app.
- **Drove the team's engineering standards:**
  - Introduced development standards and coding conventions for Apex and LWC
  - Introduced shared frameworks for REST APIs, async job orchestration and queueable chains, which became the team's standard and the basis of LibAK
  - Set up **repository health checks and PR validation**: PMD static analysis and deployment validation in CI, with results posted on every pull request

- Write tech designs from business requirements, build new components from scratch, and review pull requests

**Trex** · *Sep 2021 – Jun 2022* · Org health & refactoring
- Rebuilt a heavily customized org: moved every trigger to **a single trigger framework**, took SOQL/DML/callouts out of loops, and added recursion protection
- Introduced a **SOQL builder** for dynamic queries and removed duplicated and dead code
- Rewrote the test suite: `@testSetup`, a TestDataUtility factory, meaningful asserts, no `SeeAllData`

**Byner** · *Oct 2020 – Sep 2021* · Applicant Tracking System (ATS)
- **Extended an existing ATS** with new features, built end to end in Apex and LWC
- Created an **LWC micro-framework** of reusable components and **replaced six near-duplicate components with one**
- Prepared the codebase for **AppExchange security review** and fixed the vulnerabilities it found

**Earlier projects** · *2020*
- **1M+ record** data model and two-way sync between Salesforce and Brightpearl CRM (Jitterbit)
- Multilingual (EN/FR/DE/IT) multi-step web-to-lead wizard; inbound and outbound REST web services
- Complex **PDF invoices** in Visualforce, bank-format document generation, batch and scheduled Apex, Flows

### 🔎 What I'm looking for

**Senior Salesforce Developer** role · Full-time (UoP) or B2B · Remote (worldwide / EU) or hybrid / on-site in Poland

## 🧰 Open source: LibAK

A family of Salesforce libraries and tools I build and maintain. ✅ means it's used in production.

| Project | What it solves | Stack |
|---|---|---|
| [**REST API Framework**](https://github.com/akohan91/libak-salesforce-rest-api-framework) ✅ | Lightweight framework for Apex REST APIs: routing, error handling, response building and logging, so endpoints contain only business logic | Apex |
| [**Data Migration CLI**](https://github.com/akohan91/libak-salesforce-data-migration-cli-tool) ✅ | Moves related data trees between orgs and keeps parent-child relationships intact: config-driven, dependency analyzer, upsert, rollback on failure | TypeScript, Node.js, JSforce |
| [**Queueable Job Chain**](https://github.com/akohan91/libak-salesforce-queueable-job) ✅ | Chainable Queueable jobs with automatic retries and Finalizer-based error handling | Apex |
| [**Dynamic SOQL**](https://github.com/akohan91/libak-salesforce-dynamic-soql) ✅ | Object-oriented SOQL query builder for Apex **and** JavaScript, with bind variables to prevent SOQL injection | Apex, JavaScript |
| [**Async Job Load Balancer**](https://github.com/akohan91/libak-salesforce-async-job-load-balancer) | Event-driven orchestration for multiple of Batch & Queueable jobs: flex-queue-aware load balancing, lifecycle tracking, error logging | Apex, Platform Events |
| [**Salesforce CI**](https://github.com/akohan91/libak-salesforce-ci) | Reusable GitHub Actions workflows: PMD analysis and deployment validation, with formatted results posted as PR comments | GitHub Actions, JavaScript |

<details>
<summary><b>Smaller utilities</b></summary>

- [SObject Collection](https://github.com/akohan91/libak-salesforce-sobject-collection): in-memory filtering of SObject lists with nested AND/OR conditions
- [SObject Field Path](https://github.com/akohan91/libak-salesforce-sobject-field-path): resolves field paths like `Account.Owner.Name` to their describe information
- [LWC Framework](https://github.com/akohan91/libak-salesforce-lwc-framework): shared building blocks for Lightning Web Components
- [LWC SObject Table](https://github.com/akohan91/libak-saleforce-lwc-sobject-table): configurable LWC data table for SObject records
- [LibAK (original monorepo)](https://github.com/akohan91/libak-salesforce): where the libraries started

</details>

## ✍️ Articles

- [Mastering REST Framework: building robust RESTful web services in Apex](https://www.linkedin.com/pulse/mastering-rest-framework-building-robust-restful-web-apex-andrei-wefqe/)
- [DynamicSOQL: a flexible, object-oriented solution](https://www.linkedin.com/pulse/dynamicsoql-flexible-object-oriented-solution-andrew-kohanovskij/)

## ✈️ Side projects: flight simulation

Outside Salesforce I build free tools for X-Plane 12 under [**flysimdev**](https://github.com/flysimdev):

- [**OrthoStreamXP**](https://github.com/flysimdev/OrthoStreamXP): Windows app (C#) that streams aerial photo scenery into X-Plane while you fly, with no region downloads
- [**TrimSpeedXP**](https://github.com/flysimdev/TrimSpeedXP): cross-platform X-Plane plugin for smooth, per-aircraft trim control

## 🧑‍💻 Tech stack

![Apex](https://img.shields.io/badge/Apex-00A1E0?style=flat-square)
![LWC](https://img.shields.io/badge/LWC-00A1E0?style=flat-square)
![SOQL](https://img.shields.io/badge/SOQL-00A1E0?style=flat-square)
![Aura](https://img.shields.io/badge/Aura-00A1E0?style=flat-square)
![Visualforce](https://img.shields.io/badge/Visualforce-00A1E0?style=flat-square)
![Flows](https://img.shields.io/badge/Flows-00A1E0?style=flat-square)
![Platform Events](https://img.shields.io/badge/Platform%20Events-00A1E0?style=flat-square)
![Sales Cloud](https://img.shields.io/badge/Sales%20Cloud-032D60?style=flat-square)
![Service Cloud](https://img.shields.io/badge/Service%20Cloud-032D60?style=flat-square)
![Experience Cloud](https://img.shields.io/badge/Experience%20Cloud-032D60?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Salesforce CLI](https://img.shields.io/badge/Salesforce%20CLI-032D60?style=flat-square)
![PMD](https://img.shields.io/badge/PMD-555555?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## 🌍 Languages & education

**Languages:** English (professional working proficiency) · Polish (professional working proficiency) · Belarusian and Russian (native)<br>
**Education:** Yanka Kupala State University of Grodno

## 📫 Contact

The fastest way to reach me is [LinkedIn](https://www.linkedin.com/in/akohan) or [akohan91@gmail.com](mailto:akohan91@gmail.com).
