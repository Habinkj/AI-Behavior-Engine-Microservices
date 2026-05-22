# AI Financial Behavior Engine

A distributed, multi-cloud microservices architecture that analyzes user financial data using machine learning (K-Means Clustering) and generative AI to provide real-time behavioral insights.

## 🏗 System Architecture

The application is split across three distinct cloud environments to optimize for performance, security, and ML processing.

* **Frontend (Vercel):** React.js Single Page Application (SPA) handling secure JWT authentication and dynamic charting.
* **Traffic Controller (Render):** Java Spring Boot REST API protecting endpoints with Spring Security and managing database transactions.
* **AI Core (Render):** Python FastAPI service running Scikit-Learn (K-Means) for transaction clustering and Gemini 2.5 Flash for contextual financial advice.
* **Database (Neon):** Cloud-native PostgreSQL storing hashed credentials (Bcrypt) and relational financial records.

## 🚀 Key Engineering Achievements

* **Multi-Cloud Orchestration:** Successfully routed cross-origin resource sharing (CORS) and data payloads across Vercel, Render, and Neon infrastructure.
* **Algorithmic Data Pipeline:** Engineered a pipeline that extracts database rows in Java, serializes them via DTOs, and feeds them into a Python Scikit-Learn model for live multi-dimensional clustering.
* **Generative AI Fusion:** Integrated the Gemini API to translate raw mathematical clustering data into human-readable, actionable financial intelligence.
* **Zero-Downtime Deployments:** Handled "Cold Start" cloud resource limitations and asynchronous network timeouts between separated microservices.

## 🛠 Tech Stack
* **Frontend:** React, TailwindCSS, Axios, Chart.js
* **Backend:** Java 21, Spring Boot, Spring Security, Hibernate/JPA
* **AI/ML:** Python, FastAPI, Scikit-Learn, Google Gemini API
* **Infrastructure:** PostgreSQL, Neon, Render, Vercel
