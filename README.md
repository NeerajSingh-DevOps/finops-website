<div align="center">

# Neeraj Singh
### FinOps • DevOps • Cloud • Finance Consultant

**Finance + Cloud + Security = Smart Business**

![Live](https://img.shields.io/badge/Live-Demo-22c55e?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-Server-009639?style=for-the-badge&logo=nginx&logoColor=white)
![【entity-GitHub¦canonical_name=GitHub】 Pages](https://img.shields.io/badge/Deployed-GitHub%20Pages-181717?style=for-the-badge&logo=github&logoColor=white)

[🌐 View Live Website](https://neerajsingh-devops.github.io/finops-website/) • [💬 Book Free Consultation](#-contact)

</div>

---

## 📋 Project Overview

A professional, Dockerized consulting portfolio website that presents **7+ years** of experience in **Finance + Cloud + DevOps** as a complete business solution.

Built for **US / UK clients** from India, with clear services, pricing, live FinOps dashboard demo, and one-click WhatsApp consultation.

> **Goal:** One link that explains who I am, what I do, and how much I can save for a client.

---

## 🏗️ How It Works — DevOps First

### Architecture

```mermaid
flowchart LR
    A[Developer<br/>VS Code + Codespaces] --> B[Source Code<br/>index.html + profile.jpg]
    B --> C[Dockerfile<br/>Nginx Base Image]
    C --> D[Docker Image<br/>finops-website]
    D --> E[Docker Container<br/>finops-site2 : 8081]
    E --> F[Live Website<br/>【entity-GitHub Pages¦canonical_name=GitHub】]
    F --> G[Client<br/>Any Device]


sequenceDiagram
    participant User as Client / Visitor
    participant Nginx as Nginx Server
    participant Docker as Docker Container
    User->>Docker: Opens Website (Port 8081)
    Docker->>Nginx: Serve index.html
    Nginx-->>User: Website + Images + Dashboard
    User->>User: Clicks WhatsApp → Direct Chat

finops-website/
├── index.html      # Complete Website - UI + Services + Dashboard
├── profile.jpg     # Profile Photo
├── Dockerfile      # Nginx + Docker Build Config
└── README.md       # Project Documentation


Service	What I Deliver
DevOps	CI/CD, Docker, Kubernetes, Terraform, Azure DevOps
FinOps	Azure / AWS Cost Optimization, Budget Alerts, Waste Removal
SecOps	Cloud Security, IAM, NSG, Monitoring, Compliance
Security Audit	Full Cloud Audit + Actionable Report


Service	What I Deliver
FP&A	Budget, Forecast, Variance Analysis, MIS Reports
R2R	Journals, Reconciliation, Month-End Close, US GAAP
O2C	Invoicing, AR, Collections, Cash Application
P2P	Vendor, AP, Invoice, Payments, 3-Way Match
Finance Automation	Excel Automation, Power BI Dashboards
US GAAP	US GAAP Reporting, Audit Support

Metric	Result
Projects Delivered	100+
Cloud Cost Saving	30%
Time Saved by Automation	10%
US GAAP Compliance	100%
Experience	7+ Years


Cloud	Monthly Cost	Usage
Azure - Production	$18,500	████████████████████ 85%
AWS - Dev	$8,200	█████████░░░░░░░░░ 45%
Waste - Unused Resources	$4,800	█████░░░░░░░░░░░░░ 25%
Security Score	92 / 100	✅ Secure


# 1. Clone the project
git clone https://github.com/NeerajSingh-DevOps/finops-website.git
cd finops-website

# 2. Build Docker Image
docker build -t finops-website .

# 3. Run Container
docker run -d -p 8081:80 --name finops-site2 finops-website

# 4. Open in browser
http://localhost:8081

docker stop finops-site2
docker rm finops-site2


Problem	Root Cause	Solution
profile.jpg not found	Image not in build context	Downloaded via wget, added COPY profile.jpg in Dockerfile
Port already allocated	Old container still using port	docker stop + docker rm, used port 8081
Layout broke on mobile	No responsive design	Added @media query, mobile-first layout
Local photo not in Codespace	Local ≠ Cloud machine	Uploaded to image host, pulled via Direct Link + wget



