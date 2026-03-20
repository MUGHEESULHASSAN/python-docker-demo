# 🐍 Python + Docker + GitHub Actions → AWS EC2

A simple demo showing a full CI/CD pipeline:
**Push to GitHub → Build Docker Image → Push to Docker Hub → Deploy on AWS EC2**

---

## 📁 Project Structure

```
├── app.py                        # Flask hello world app
├── requirements.txt              # Python dependencies
├── Dockerfile                    # Container definition
└── .github/
    └── workflows/
        └── deploy.yml            # GitHub Actions pipeline
```

---

## 🔐 GitHub Secrets Required

Go to your repo → **Settings → Secrets and variables → Actions → New repository secret**

| Secret Name       | Value                                      |
|-------------------|--------------------------------------------|
| `DOCKER_USERNAME` | Your Docker Hub username                   |
| `DOCKER_PASSWORD` | Your Docker Hub password or access token   |
| `EC2_HOST`        | Your EC2 public IP (e.g. `54.123.45.67`)  |
| `EC2_USER`        | EC2 login user (`ubuntu` or `ec2-user`)   |
| `EC2_SSH_KEY`     | Full contents of your `.pem` private key  |

---

## 🖥️ EC2 Pre-requisites (one-time setup)

SSH into your EC2 instance and install Docker:

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl start docker
sudo systemctl enable docker

# Allow your user to run docker without sudo
sudo usermod -aG docker ubuntu
```

Also open **port 80** in your EC2 Security Group (inbound rule).

---

## 🚀 How the Pipeline Works

```
git push origin main
        │
        ▼
┌─────────────────────┐
│  Job 1: Build&Push  │
│  ─────────────────  │
│  1. Checkout code   │
│  2. Login DockerHub │
│  3. Build image     │
│  4. Push image      │
└────────┬────────────┘
         │  (on success)
         ▼
┌─────────────────────┐
│  Job 2: Deploy      │
│  ─────────────────  │
│  1. SSH into EC2    │
│  2. Pull new image  │
│  3. Stop old app    │
│  4. Run new app     │
└─────────────────────┘
```

---

## 🧪 Test Locally

```bash
# Build image
docker build -t hello-python .

# Run container
docker run -p 5000:5000 hello-python

# Visit http://localhost:5000
```

---

## 🌐 After Deployment

Visit: `http://<your-ec2-public-ip>`

You should see: **Hello from Python + Docker + GitHub Actions! 🚀**
