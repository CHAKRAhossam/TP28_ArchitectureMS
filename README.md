# TP28 - CI/CD Pipeline with Jenkins

## 📋 Description

Continuous Integration and Deployment pipeline for microservices. Automated build, test, and deployment using Jenkins with Docker integration.

## 🛠️ Technologies

| Technology | Purpose |
|------------|--------|
| Jenkins | CI/CD Automation |
| Docker | Build & Deploy |
| Git | Version Control |
| Maven | Build Tool |
| SonarQube | Code Quality |

## 📁 Project Structure

```
TP28-Microservices/
├── Jenkinsfile            # Pipeline definition
├── docker-compose.yml     # Jenkins setup
├── src/
└── README.md
```

## 📊 Pipeline Stages

1. **Checkout** - Clone repository
2. **Build** - Maven compile
3. **Test** - Run unit tests
4. **SonarQube** - Code analysis
5. **Docker Build** - Create image
6. **Deploy** - Push to registry

## 🚀 Getting Started

```bash
git clone https://github.com/CHAKRAhossam/TP28_ArchitectureMS.git
cd TP28_ArchitectureMS

# Start Jenkins
docker-compose up -d
```

Access Jenkins: `http://localhost:8080`

## 👤 Author

**CHAKRA Hossam**

## 📸 Screenshots
<img width="1789" height="977" alt="image" src="https://github.com/user-attachments/assets/007b41eb-bd40-49ac-a50a-8b0fbff8e297" />
<img width="1809" height="1052" alt="image" src="https://github.com/user-attachments/assets/573a1a7d-bc47-4afd-a78c-c6678d8712b0" />
<img width="1755" height="912" alt="image" src="https://github.com/user-attachments/assets/5c94d61b-ba1d-4fe4-96ac-39e917c7832b" />
<img width="1726" height="688" alt="image" src="https://github.com/user-attachments/assets/dae9131c-1358-49bf-b222-5d0ddbeb4a8e" />
