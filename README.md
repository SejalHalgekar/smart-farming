# 🌱 AgriSmart – Smart Farming Web Application

**An AI-powered agricultural decision support system for smarter, sustainable and data-driven farming.**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)

---

## ✨ Overview

AgriSmart is an AI-powered smart farming web application designed to help farmers make informed agricultural decisions.

It provides recommendations for crop selection, fertilizer planning, irrigation scheduling and weather-based alerts using farm inputs and data-driven decision support.

The project focuses on sustainable farming, efficient water usage and improved agricultural productivity.

## 🚀 Features

| Feature | Description |
|---|---|
| Farm Input Form | Collects soil type, season, temperature, water availability and land size. |
| Crop AI Engine | Uses weighted multi-factor scoring across 15+ crops. |
| Fertilizer Advisor | Provides NPK ratios, organic options and soil amendments per crop. |
| Irrigation Planner | Generates weekly schedules, daily water estimates and conservation tips. |
| Weather Insights | Provides rainfall alerts and heat/frost warnings using Open-Meteo. |
| History Database | PostgreSQL stores farmers, inputs and recommendation history. |

## 🖥️ Application Screenshots

Screenshots of the application will be added here.

## 🏗️ Architecture

The application is organized into separate frontend, backend, database and deployment components.

- **Frontend:** Next.js and React
- **Backend:** FastAPI and SQLAlchemy
- **Database:** PostgreSQL
- **Deployment and automation:** Docker Compose, Jenkins and Ansible

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | Next.js 15, React 19, Tailwind CSS |
| Backend | Python, FastAPI, SQLAlchemy |
| Database | PostgreSQL |
| DevOps | Docker Compose, Jenkins, Ansible |
| Cloud | AWS EC2 |
| Version Control | Git, GitHub |

## 📁 Project Structure

```text
smart-farming/
├── backend/          # FastAPI, AI engines and PostgreSQL models
├── frontend/         # Next.js farmer interface
├── ansible/          # EC2 provisioning and deployment
├── docs/             # AWS deployment documentation
├── .env.example
├── docker-compose.yml
├── Jenkinsfile
└── README.md
```

## ⚙️ Getting Started

### Prerequisites

- Python
- Node.js and npm
- Docker and Docker Compose
- PostgreSQL (for local development)

### Run with Docker

```bash
git clone https://github.com/SejalHalgekar/smart-farming.git
cd smart-farming
cp .env.example .env
docker compose up --build
```

After starting the application:

| Service | URL |
|---|---|
| Web UI | http://localhost:3000 |
| Backend API | http://localhost:8000 |
| API Documentation | http://localhost:8000/docs |

## 💻 Local Development

### Backend Setup

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Configure the database:

```bash
set DATABASE_URL=postgresql://agri_user:agri_pass@localhost:5432/smart_farming
```

Start the backend:

```bash
uvicorn app.main:app --reload
```

### Frontend Setup

```bash
cd frontend
npm install
set NEXT_PUBLIC_API_URL=http://localhost:8000
npm run dev
```

## 🧪 Testing

Run backend tests:

```bash
cd backend
pytest -q
```

## 🔄 CI/CD Pipeline – Jenkins

The Jenkins pipeline is configured to perform:

1. Backend unit tests using pytest.
2. Frontend production build.
3. Docker image build on the main branch.
4. Optional container registry push.
5. Ansible deployment to AWS EC2.

Jenkins credentials and environment variables must be configured before deployment.

## ☁️ AWS Deployment with Ansible

The project includes Ansible configuration for EC2 provisioning and deployment.

Refer to [AWS Deployment Guide](docs/AWS_DEPLOYMENT.md) for setup instructions, security groups and playbook usage.

## 🔮 Future Enhancements

- Crop disease detection using image-based ML.
- Agricultural market price prediction.
- Multilingual user interface.
- IoT sensor integration using MQTT.

## 🌐 Project Website

[Visit AgriSmart Project Website](https://sites.google.com/kletech.ac.in/devops68/home)

## 👩‍💻 Author

**Sejal Halgekar**

- [GitHub Profile](https://github.com/SejalHalgekar)
- [LinkedIn](https://www.linkedin.com/in/sejal-halgekar-bbba73356/)

---

⭐ If you found this project useful, consider giving it a star!
