# Multi-Environment Application Deployment (Docker)

## Project Overview
This project demonstrates the deployment of a **multi-environment ticket management application** using **Docker and Docker Compose**.  
It includes:

- **Development Backend** – Flask (Port 3001)
- **Production Backend** – Flask (Port 3002)
- **Frontend Dashboard** – React (Port 3000)

The frontend communicates with both backend environments and dynamically routes requests based on the selected environment.

---

## Architecture Diagram (Logical)

Frontend (React)
⬇
- /dev  → backend-dev (Flask, 3001)
- /prod → backend-prod (Flask, 3002)

All services run as **isolated Docker containers** on the same Docker network using **Docker Compose**.

---

## Prerequisites

### System Requirements
- OS: Linux / macOS / Windows (WSL)
- RAM: Minimum 4 GB
- Disk Space: 10 GB

### Required Tools
- Docker (v20+)
- Docker Compose (v2+)
- Git

Verify installation:
```bash
docker --version
docker compose version
git --version
```

---

## Project Structure

```text
multiEnv/
├── docker-compose.yml
├── backend/
│   ├── dev/
│   │   ├── app.py
│   │   ├── requirements.txt
│   │   ├── Dockerfile
│   │   └── .env
│   └── prod/
│       ├── app.py
│       ├── requirements.txt
│       ├── Dockerfile
│       └── .env
└── frontend/
    ├── src/
    ├── public/
    ├── Dockerfile
    ├── package.json
```

---

## Ports & Access URLs

| Service | Port |
|------|------|
| Frontend | 3000 |
| Backend Dev | 3001 |
| Backend Prod | 3002 |

### Application URLs
- Frontend Dashboard: http://localhost:3000
- Development Environment: http://localhost:3000/dev
- Production Environment: http://localhost:3000/prod

---

## Quick Start (Recommended)

### 1. Clone Repository
```bash
git clone https://github.com/mohanDevOps-arch/MultienvApp.git
cd multiEnv
```

### 2. Build and Run Application
```bash
docker compose up -d --build
```

### 3. Verify Running Containers
```bash
docker ps
```

Expected containers:
- frontend
- backend-dev
- backend-prod

---

## Docker Configuration Summary

### Backend (Dev & Prod)
- Python 3.10 slim image
- Flask application
- Environment-based configuration using `.env`
- Dedicated ports per environment

### Frontend
- Node 18 Alpine image
- React application
- Optimized Dockerfile using `package*.json`

### Docker Compose
- Centralized orchestration
- Internal container-to-container networking
- Service dependency management

---

## Testing & Verification

### Backend Health Check
```bash
curl http://localhost:3001
curl http://localhost:3002
```

### Frontend UI Verification
Open browser:
- http://localhost:3000/dev
- http://localhost:3000/prod

### Logs (For Troubleshooting)
```bash
docker logs backend-dev
docker logs backend-prod
docker logs frontend
```

---

## Assumptions & Limitations

### Assumptions
- Docker is installed on host system
- No persistent database required
- Application is stateless

### Limitations
- No external authentication
- No HTTPS (local deployment)
- No persistence layer

---

## Troubleshooting Guide

### Common Issues & Fixes

**Port Already in Use**
```bash
sudo lsof -i :3000
```

**Docker Permission Issue**
```bash
sudo usermod -aG docker $USER
logout
```

**Frontend Build Failure**
- Ensure `package.json` exists
- Dockerfile uses:
```dockerfile
COPY package*.json ./
```

---

## VIVA Preparation Notes

Be prepared to explain:
- Why Docker Compose was used
- Difference between Dev and Prod backends
- How frontend communicates with backends
- How to add a new environment (QA/Staging)
- How errors were troubleshooted

---

## Enhancement Ideas (Future Work)
- Add Nginx reverse proxy
- Add database support
- Add environment-based build pipeline
- Deploy on AWS EC2 with Load Balancer

---

## Author
**Sirajuddin Mohammed**
