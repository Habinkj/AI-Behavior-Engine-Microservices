# AI Financial Behavior Engine

![Status](https://img.shields.io/badge/Status-Live-success)
![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-black?logo=vercel)

**🌐 Live Application:** [AI Finance Dashboard](https://finance-dashboard-ui-blond-omega.vercel.app/)

> ### 🔑 Demo Credentials (Recommended for Reviewers)
> To bypass registration and view the live AI clustering and Gemini analysis with pre-loaded transactional data, use the following test account:
> * **Email:** test@test.com
> * **Password:** password123

A decoupled full-stack application that analyzes user financial data using K-Means Clustering and Generative AI to provide real-time, actionable behavioral insights.

---

## 🏗 System Architecture

The system is built on a modern, separated 3-tier architecture:

* **Frontend (Vercel):** React.js Single Page Application (SPA) handling dynamic charting and secure JWT session management.
* **Core API (Render):** Java Spring Boot RESTful service managing business logic, secure endpoints, and database transactions.
* **AI Microservice (Render):** Python FastAPI service running Scikit-Learn for transaction clustering and Google Gemini for contextual financial analysis.
* **Database (Neon):** Serverless PostgreSQL for persistent storage and relational data management.

## 🚀 Key Engineering Focus

* **Service Decoupling:** Engineered asynchronous data pipelines bridging the Java transactional backend and the Python analytical service.
* **Algorithmic Data Pipeline:** Developed a flow where Java extracts and serializes database records to feed a live Python Scikit-Learn model for multi-dimensional data clustering.
* **Generative AI Fusion:** Translated raw mathematical clustering outputs from the ML model into human-readable financial intelligence via the Gemini API.

## 🛠 Tech Stack
* **Frontend:** React, TailwindCSS, Axios, Chart.js
* **Backend:** Java 21, Spring Boot, Spring Security, Hibernate/JPA
* **AI/ML:** Python, FastAPI, Scikit-Learn, Google Gemini API
* **Infrastructure:** PostgreSQL (Neon), Render, Vercel

## 📸 Preview
*(Insert a high-quality screenshot or GIF of the dashboard here)*

## 💻 Local Setup & Installation

### Prerequisites
* Java 21
* Python 3.9+
* Node.js & npm
* PostgreSQL

### Environment Variables
Create a `.env` file in the respective directories with the following variables:
* `GEMINI_API_KEY=`
* `DB_URL=`
* `DB_PASSWORD=`
* `JWT_SECRET=`

### Running Locally
1. **Frontend:** `cd frontend-react` -> `npm install` -> `npm run dev`
2. **Java API:** `cd backend-java` -> `./mvnw spring-boot:run`
3. **AI Core:** `cd ai-core-python` -> `pip install -r requirements.txt` -> `uvicorn main:app --reload`
