<div align="center">
  <h1>Hi, I'm Ignacio</h1>
  <h3>Full Stack Developer | Angular · React · Python · TypeScript · AWS · Azure | Applied AI</h3>
  <p>Business Solutions Consultant at Toox · Los Andes, Chile (UTC-3)</p>
</div>

I build backend systems that automate real business processes on AWS and Azure. At Toox I write the code and also work directly with clients. I graduated from Duoc UC in 2026 as an Analista Programador Computacional (Computer Programming Analyst).

## What I've built at Tooxs

This code belongs to Toox and its clients, so it isn't public. I'm happy to walk through the architecture.

- **Serverless document broker on AWS (sole author).** A containerized Lambda with Playwright that retrieves 6 types of official documents from government portals and returns them as PDFs, with SQS FIFO + DLQ, DynamoDB idempotency, a payment fence so nothing is paid twice, CloudFormation, CI/CD from Azure DevOps with OIDC federation, and 60+ test files. In production.
- **Traffic-light validation engine (sole author).** A second Lambda that compares the ID card (read with Azure OpenAI vision) and the official documents against the client's database, and flags a case green when everything matches. In production.
- **AI assistant for ServiceNow.** A FastAPI backend that finds similar past cases through MCP and writes step-by-step resolution guides with Azure OpenAI (validated JSON output, sensitive-data filter, caching), plus the embedded frontend and its Nginx proxy to Azure API Management. In production.
- **Telephony module.** The phone-line management module of a corporate app, built with NestJS, TypeORM, SQL Server and Angular, including a rehearsed migration of 4,653 lines from a legacy system. In production.
- **Computer vision pilot (team of 3).** Moved the AI review stage (DINOv2-small + LightGlue in ONNX) to GPU with CPU fallback and built the model evaluation. The pilot has analyzed 662 cameras on a production server.

## Projects

| Project | What it is | Stack | Links |
|---|---|---|---|
| **MIMS Chile** | Client project in production: website for an industrial services company in the mining sector. Responsive layout, a quote form with photo uploads, a news section the client edits through a CMS with invite-only login, and continuous deployment from GitHub. | HTML, CSS, JavaScript, Netlify Forms, Decap CMS, Netlify Identity | [Live site](https://mimschile.cl/) · [Repository](https://github.com/psyconach/MIMS_CHILE_V3) |
| **Los Robles** | Academic project: medication administration system for a nursing home, with role-based access (Admin, Nurse, TENS) and Chilean RUT validation, a nursing dashboard with late-dose detection and stock control, and filtered CSV reports. 102 passing Django tests. | Django, Python, Bootstrap, SQLite | [Repository](https://github.com/Immorningstaar/los-robles) |

My Duoc UC academic projects live on my university account, [@Immorningstaar](https://github.com/Immorningstaar).

**More academic projects (Duoc UC)**

- [Clínica Bosque Verde](https://github.com/Immorningstaar/Clinica_web): clinic management web app with appointment scheduling, electronic medical records, simulated WebPay payments and FONASA/Isapre budget calculation. Django, Bootstrap, Oracle/SQLite.
- [Raconto](https://github.com/Immorningstaar/appmovil_raconto): restaurant inventory mobile app with role-based access, offline SQLite storage, photo evidence and the OpenFoodFacts API. Angular, Ionic, Capacitor.

## Tech stack

- **Languages:** Python · TypeScript · JavaScript · SQL
- **Backend:** FastAPI · NestJS · Node.js · REST APIs · TypeORM
- **AWS:** Lambda (container images) · API Gateway · SQS · DynamoDB · S3 · ECR · CloudFormation · Secrets Manager · CloudWatch
- **Azure:** API Management · Web App for Containers · Azure OpenAI · Azure DevOps
- **DevOps:** Docker · CI/CD · OIDC federation · Git
- **AI and computer vision:** Azure OpenAI · Model Context Protocol (MCP) · DINOv2 · LightGlue · ONNX Runtime · OpenCV
- **Frontend:** Angular · React
- **Databases:** SQL Server · DynamoDB
- **Automation and low-code:** Playwright · Power Apps · Power Automate
- **From my degree:** Java · Django · Django REST Framework · MySQL · SQLite · Ionic · Bootstrap · Selenium · Cypress · Jenkins

## Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ignacio-ja%C3%B1a-olivarez/) [![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:ignacio.jana95@gmail.com)
