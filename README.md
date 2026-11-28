# Kanban Task Manager — Automated CI/CD Pipeline on AWS

Automated end-to-end CI/CD deployment of a React + TypeScript + Vite Kanban Task Manager web application using **Docker**, **Docker Hub**, **Jenkins**, **GitHub Webhooks**, and **AWS EC2**.

Built as part of **HCL GUVI DevOps Project-02** by **Pushparaj S**.

- **GitHub Repository:** `Pushraj/Kanban-dashboard-GUVI`
- **Docker Hub Image:** `pushparaj44/kanban-dashboard`

---

## Architecture & Workflow

Every commit pushed to the `main` branch automatically builds a fresh container image, publishes it to Docker Hub, and updates the live container on AWS EC2 with zero manual intervention:

```text
Developer (git push origin main)
      │
      ▼
GitHub Repository (Pushraj/Kanban-dashboard-GUVI)
      │  [Webhook POST /github-webhook/]
      ▼
Jenkins CI/CD Server on AWS EC2 (Port 8080)
      ├── 1. Checkout SCM (main branch)
      ├── 2. Build Multi-Stage Docker Image (:v<BUILD_NUMBER> & :latest)
      ├── 3. Push Image to Docker Hub (via Jenkins Credentials)
      └── 4. Deploy Container on EC2 (Port 3000) & Prune Old Layers
      │
      ▼
Live Kanban Dashboard (Nginx Alpine, Non-Root, Port 3000)
```

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React, TypeScript, Tailwind CSS, Vite |
| **Containerization** | Docker (Multi-stage: `node:20-alpine` → `nginx:1.27-alpine`) |
| **Container Registry** | Docker Hub (`pushparaj44/kanban-dashboard`) |
| **CI/CD Automation** | Jenkins Declarative Pipeline (`Jenkinsfile`) + GitHub Webhooks |
| **Cloud Infrastructure** | AWS EC2 (Ubuntu, `ap-south-1` Mumbai) |

---

## Repository Structure

```text
.
├── public/             # Static public assets
├── scripts/            # Project helper scripts
├── src/                # React/TypeScript Kanban application source
├── .dockerignore       # Excludes node_modules, .git, and build artifacts from Docker context
├── Dockerfile          # Hardened multi-stage build (non-root Nginx + healthcheck)
├── Jenkinsfile         # 4-stage declarative CI/CD pipeline
├── index.html          # Vite entry HTML
├── package.json        # Dependencies and build scripts
└── README.md           # Project documentation
```

---

## Docker Hardening & Optimization

The `Dockerfile` uses a two-stage build to keep the final image lightweight (~20.1 MB compressed on Docker Hub) and secure:

- **Multi-Stage Build:** Compiles the production bundle in `node:20-alpine` using `npm ci` and copies only `/app/dist` into `nginx:1.27-alpine`, keeping Node.js and build tools out of the runtime container.
- **Non-Root Execution:** Creates a dedicated `appuser`/`appgroup` and switches runtime ownership (`USER appuser`).
- **Unprivileged Port:** Reconfigures Nginx to listen on port `3000` instead of privileged port `80`, and writes the PID file to `/tmp/nginx.pid`.
- **Health Check:** Includes a built-in Docker `HEALTHCHECK` polling `http://127.0.0.1:3000/` every 30 seconds.

---

## Quick Start

### Option 1: Run Directly from Docker Hub

```bash
docker pull pushparaj44/kanban-dashboard:latest
docker run -d --name kanban-app --restart unless-stopped -p 3000:3000 pushparaj44/kanban-dashboard:latest
```

Then open `http://localhost:3000` (or `http://<EC2-PUBLIC-IP>:3000`) in your browser.

### Option 2: Build Locally with Docker

```bash
git clone [https://github.com/Pushraj/Kanban-dashboard-GUVI.git](https://github.com/Pushraj/Kanban-dashboard-GUVI.git)
cd Kanban-dashboard-GUVI
docker build -t kanban-dashboard:local .
docker run -d --name kanban-local -p 3000:3000 kanban-dashboard:local
```

### Option 3: Run in Local Development Mode

```bash
npm install
npm run dev
```

---

## CI/CD Pipeline Setup Summary

1. **AWS EC2 Security Group:** Open inbound TCP ports `22` (SSH), `3000` (application), and `8080` (Jenkins & GitHub webhook).
2. **Docker Permissions for Jenkins:** Add the `jenkins` system user to the `docker` group and restart Jenkins:
   ```bash
   sudo usermod -aG docker jenkins
   sudo systemctl restart jenkins
   ```
3. **Jenkins Credentials:** Store your Docker Hub username and Personal Access Token under **Manage Jenkins → Credentials → Global credentials** with ID `dockerhub-creds`.
4. **Pipeline Job:** Create a Jenkins Pipeline job using **Pipeline script from SCM (Git)** pointing to `https://github.com/Pushraj/Kanban-dashboard-GUVI.git` (branch `*/main`, script path `Jenkinsfile`) and enable **GitHub hook trigger for GITScm polling**.
5. **GitHub Webhook:** Under **Repository Settings → Webhooks**, add:
   - **Payload URL:** `http://<EC2-PUBLIC-IP>:8080/github-webhook/`
   - **Content type:** `application/json`
   - **Trigger:** Just the `push` event

---

## Troubleshooting Notes

- **Nginx PID Permission Denied under Non-Root User:** `nginx:1.27-alpine` defaults to writing `/run/nginx.pid`, which `appuser` cannot modify. Fixed in the `Dockerfile` by redirecting the PID path to `/tmp/nginx.pid` and removing the root-only `user nginx;` directive.
- **Jenkins Built-In Node Offline on Small EC2 Instances:** Ubuntu mounts `/tmp` as a `tmpfs` partition slightly below Jenkins' default `1.00 GiB` Free Temp Space threshold. Resolved by adjusting the Free Temp Space monitor threshold to `500MiB` under **Manage Jenkins → Nodes → Configure Monitors**.
- **Disk Space Management Across Builds:** Added `docker image prune -f` in the `Deploy Container` stage so dangling image layers are automatically cleaned up after every deployment.

---

## Author

**Pushparaj S**  
- GitHub: [@Pushraj](https://github.com/Pushraj)  
- Docker Hub: `pushparaj44`
