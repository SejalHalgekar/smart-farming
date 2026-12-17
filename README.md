# 🌱 AgriSmart — Smart Farming Web Application

\<p align="center">
&#x20; \<strong>An AI-powered agricultural decision support system for smarter, sustainable and data-driven farming.\</strong>
\</p>

\<p align="center">
&#x20; \<img src="assets/agri-hero.jpeg" width="420" alt="AgriSmart"/>
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white](https://img.shields.io/badge/Next.js-000000?style=for-the-badge\&logo=next.js\&logoColor=white)"/>
&#x20; \<img src="[https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB](https://img.shields.io/badge/React-20232A?style=for-the-badge\&logo=react\&logoColor=61DAFB)"/>
&#x20; \<img src="[https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3776AB?style=for-the-badge\&logo=python\&logoColor=white)"/>
&#x20; \<img src="[https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge\&logo=fastapi\&logoColor=white)"/>
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge\&logo=postgresql\&logoColor=white)"/>
&#x20; \<img src="[https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge\&logo=docker\&logoColor=white)"/>
&#x20; \<img src="[https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge\&logo=jenkins\&logoColor=white)"/>
&#x20; \<img src="[https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge\&logo=ansible\&logoColor=white)"/>
\</p>

---

## ✨ Overview

AgriSmart is an AI-powered smart farming web application designed to help farmers make informed agricultural decisions.

It provides recommendations for crop selection, fertilizer planning, irrigation scheduling and weather-based alerts using farm inputs and data-driven decision support.

The project focuses on sustainable farming, efficient water usage and improved agricultural productivity.

\<p align="center">
&#x20; \<img src="assets/growth-stages.webp" width="45%" alt=""/>
&#x20; \<img src="assets/sustainable-farming.webp" width="45%" alt=""/>
\</p>

## 🚀 Features

| Feature                | Description                                                                                         |
| ---------------------- | --------------------------------------------------------------------------------------------------- |
| **Farm Input Form**    | Collects soil type, season, temperature, water availability and land size.                          |
| **Crop AI Engine**     | Uses weighted multi-factor scoring across 15+ crops.                                                |
| **Fertilizer Advisor** | Provides NPK ratios, organic options and soil amendments per crop.                                  |
| **Irrigation Planner** | Generates weekly schedules, daily water estimates and conservation tips.                            |
| **Weather Insights**   | Provides rainfall alerts and heat/frost warnings using Open-Meteo.                                  |
| **History Database**   | PostgreSQL stores farmers, inputs and recommendation history.                                       |
| **Roadmap**            | Extensible architecture for disease detection, market prices, multilingual support and IoT sensors. |

## 🏗️ Architecture

The application is organized into separate frontend, backend, database and deployment components.

- **Frontend:** Next.js and React
- **Backend:** FastAPI and SQLAlchemy
- **Database:** PostgreSQL
- **Deployment and automation:** Docker Compose, Jenkins and Ansible
- **Cloud:** AWS EC2

## 🛠️ Technology Stack

| Category        | Technologies                       |
| --------------- | ---------------------------------- |
| Frontend        | Next.js 15, React 19, Tailwind CSS |
| Backend         | Python, FastAPI, SQLAlchemy        |
| Database        | PostgreSQL                         |
| DevOps          | Docker Compose, Jenkins, Ansible   |
| Cloud           | AWS EC2                            |
| Version Control | Git, GitHub                        |

## 📁 Project Structure

```text
smart-farming/
│
├── assets/
│   ├── agri-hero.jpeg
│   ├── growth-stages.webp
│   └── sustainable-farming.webp
│
├── backend/
│   ├── AI engines
│   └── PostgreSQL models
│
├── frontend/
│   └── Next.js farmer interface
│
├── ansible/
│   └── EC2 provisioning and deployment
│
├── docs/
│   └── AWS deployment guide
│
├── .env.example
├── docker-compose.yml
├── Jenkinsfile
└── README.md
```

## ⚙️ Quick Start (Docker)

### Prerequisites

- Python
- Node.js and npm
- Docker and Docker Compose
- PostgreSQL

### 1. Clone the Repository

```bash
git clone https://github.com/SejalHalgekar/smart-farming.git
cd smart-farming
```

### 2. Configure Environment Variables

```bash
cp .env.example .env
```

Configure the required database credentials and API settings in the `.env` file.

### 3. Start the Application

```bash
docker compose up --build
```

### 4. Access the Application

| Service           | URL                                                      |
| ----------------- | -------------------------------------------------------- |
| Web UI            | [http://localhost:3000](http://localhost:3000)           |
| Backend API       | [http://localhost:8000](http://localhost:8000)           |
| API Documentation | [http://localhost:8000/docs](http://localhost:8000/docs) |

## 💻 Local Development

### Backend Setup

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Start PostgreSQL or run the database service using Docker Compose.

Configure the database:

```cmd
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
```

Configure the API URL:

```cmd
set NEXT_PUBLIC_API_URL=http://localhost:8000
```

Start the frontend:

```bash
npm run dev
```

## 🧪 Testing

Run backend tests:

```bash
cd backend
pytest -q
```

## 🔄 CI/CD Pipeline — Jenkins

The Jenkins pipeline is configured to perform:

1. Backend unit tests using pytest.
2. Frontend production build.
3. Docker image build on the main branch.
4. Optional container registry push.
5. Ansible deployment to AWS EC2.

Configure Jenkins credentials:

- `docker-hub-credentials`
- `IMAGE_PREFIX`
- `GIT_REPO_URL`

Ensure the required credentials and environment variables are configured before deployment.

## ☁️ AWS Deployment with Ansible

The project includes Ansible configuration for EC2 provisioning and deployment.

Refer to the [AWS Deployment Guide](docs/AWS_DEPLOYMENT.md) for EC2 setup, security groups and playbook instructions.

## 🔌 API Examples

Example recommendation request:

```bash
curl -X POST http://localhost:8000/api/recommendations/analyze \
  -H "Content-Type: application/json" \
  -d '{
    "farmer_name": "Demo Farmer",
    "soil_type": "loam",
    "season": "kharif",
    "temperature_c": 28,
    "water_availability": "medium",
    "land_size_acres": 2.5
  }'
```

## 🔮 Future Enhancements

- Crop disease detection using image-based machine learning.
- Agricultural market price prediction.
- Multilingual user interface.
- IoT sensor integration using MQTT.
- Advanced weather and soil analytics.
- Enhanced agricultural recommendation models.

## 🌐 Project Website

\<p align="center">
&#x20; \<a href="[https://sites.google.com/kletech.ac.in/devops68/home](https://sites.google.com/kletech.ac.in/devops68/home)">
&#x20;   \<strong>Visit AgriSmart Project Website ↗\</strong>
&#x20; \</a>
\</p>

## 👩‍💻 Project Author

**Sejal Halgekar**

- GitHub: [SejalHalgekar](https://github.com/SejalHalgekar)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/sejal-halgekar-bbba73356/)

---

\<p align="center">   \<strong>Growing a smarter and more sustainable future with technology. 🌱\</strong>   \<br/>   ⭐ If you found this project useful, consider giving it a star! \</p>
