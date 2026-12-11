# CloudDesk — Automated CI/CD Deployment on AWS

![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonwebservices)
![Node.js](https://img.shields.io/badge/Node.js-22-339933?logo=nodedotjs)
![GitHub Actions](https://img.shields.io/badge/GitHub-Actions-2088FF?logo=githubactions)
![Nginx](https://img.shields.io/badge/Nginx-Reverse_Proxy-009639?logo=nginx)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?logo=ubuntu)

## Project Overview

CloudDesk is a responsive cloud infrastructure management dashboard deployed on AWS EC2 using an automated CI/CD pipeline powered by GitHub Actions.

This project demonstrates an end-to-end software delivery workflow, from local development and automated testing to cloud deployment, process management and post-deployment health verification.

The objective is to automate application delivery so that changes pushed to the main branch can be tested, validated and deployed without manual application updates on the server.

## Real-World Scenario

A technology company needs to deploy its infrastructure dashboard reliably while reducing manual deployment tasks and human error. CloudDesk addresses this requirement through automated testing, dependency installation, application packaging, deployment and health checks.

## Architecture

```mermaid
flowchart TD
    A[Developer / VS Code] -->|Git push| B[GitHub Repository]
    B --> C[GitHub Actions]
    C --> D[Install Dependencies]
    D --> E[Automated Tests and Build Checks]
    E --> F[Package Application]
    F -->|SSH / SCP| G
    subgraph AWS[AWS EC2 - Ubuntu 24.04]
        G[Application Deployment] --> H[PM2 Process Manager]
        H -. Manages .-> I[Node.js / Express - Port 3000]
        J[Nginx - Port 80] --> I
        I --> K[Dashboard and API Endpoints]
    end
    L[End User / Browser] -->|HTTP| J
    C -. Post-deployment health check .-> J
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Node.js 22 | Backend runtime |
| Express.js | Web server and API routing |
| HTML, CSS, JavaScript | Responsive frontend |
| npm | Dependency management |
| Node.js Test Runner | Automated application testing |
| Git and GitHub | Version control and source code management |
| GitHub Actions | CI/CD automation |
| AWS EC2 | Cloud hosting |
| Ubuntu 24.04 LTS | Linux server environment |
| Nginx | Reverse proxy |
| PM2 | Application process management |
| SSH and SCP | Remote deployment and file transfer |

## Application Features

- Responsive infrastructure dashboard with sidebar navigation
- Infrastructure overview cards and sample server health metrics
- Deployment activity section and status indicators
- Application uptime and live API health endpoint
- Automated application tests and JavaScript syntax checks
- Automated deployment to AWS EC2
- Process restart and reboot recovery through PM2

**Note:** Infrastructure metrics are sample data for demonstration purposes. This project is not a live AWS infrastructure monitoring platform.

## CI/CD Pipeline

The workflow is defined in `.github/workflows/deploy.yml` and runs on pushes to the `main` branch. It can also be triggered manually using `workflow_dispatch`.

### Continuous Integration (CI)

1. Check out the source code.
2. Configure Node.js 22 on the GitHub-hosted runner.
3. Install locked dependencies using `npm ci`.
4. Execute automated tests using `npm test`.
5. Validate JavaScript syntax using `npm run build`.

### Continuous Deployment (CD)

1. Configure SSH access to the EC2 instance.
2. Package the application into a compressed archive.
3. Transfer the application to EC2 using SCP.
4. Install production dependencies using `npm ci --omit=dev`.
5. Start or reload the application using PM2.
6. Save the PM2 process configuration.
7. Verify the deployed application through its health endpoint.

## Project Structure

```text
CloudDesk/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── public/
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── test/
│   └── app.test.js
├── app.js
├── server.js
├── ecosystem.config.cjs
├── package.json
├── package-lock.json
├── .gitignore
├── .env.example
└── README.md
```

## Running Locally

Prerequisites: Git, Node.js 22 and npm.

```bash
git clone https://github.com/YOUR_USERNAME/clouddesk.git
cd clouddesk
npm ci
npm run dev
```

Open `http://localhost:3000` in your browser.

Run automated tests and build checks:

```bash
npm test
npm run build
```

The tests verify that the health endpoint returns a healthy status and that the dashboard homepage is served successfully. The build command performs syntax validation rather than compiling a frontend bundle.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Serves the CloudDesk dashboard |
| GET | `/api/health` | Returns application health and uptime |
| GET | `/api/metrics` | Returns sample infrastructure metrics |

Example health response:

```json
{
  "status": "healthy",
  "service": "CloudDesk",
  "uptimeSeconds": 30,
  "timestamp": "2026-12-11T12:00:00.000Z"
}
```

## AWS Infrastructure and Deployment

The application is hosted on an Ubuntu 24.04 LTS EC2 instance (`t3.micro`, 8 GiB storage in the lab configuration).

### 1. Prepare the EC2 server

```bash
sudo apt update -y
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs nginx
sudo npm install -g pm2
sudo systemctl enable --now nginx
pm2 startup systemd -u ubuntu --hp /home/ubuntu
```

Execute the additional startup command generated by PM2.

### 2. Configure Nginx

Create `/etc/nginx/sites-available/clouddesk` with the following configuration:

```nginx
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/clouddesk /etc/nginx/sites-enabled/clouddesk
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

Nginx receives public HTTP traffic on port 80 and forwards requests to the Node.js application on port 3000. Port 3000 does not need to be publicly accessible.

### 3. Configure GitHub Actions Secrets

Navigate to **Settings → Secrets and variables → Actions** in the GitHub repository.

| Secret | Description |
|---|---|
| `EC2_HOST` | EC2 public IPv4 address |
| `EC2_USER` | SSH username (`ubuntu`) |
| `EC2_SSH_KEY` | Private SSH key used for deployment |

Never commit private keys or environment secrets to the repository. Commit `package-lock.json` to ensure reproducible dependency installation.

### 4. Trigger Deployment

```bash
git add .
git commit -m "Update CloudDesk application"
git push origin main
```

Monitor the `CloudDesk CI/CD` workflow in the GitHub Actions tab. Once deployment succeeds, access the application at `http://YOUR_EC2_PUBLIC_IP`.

## Deployment Verification

Use the following checks to validate the deployment:

- Confirm the `test-and-deploy` job succeeds in GitHub Actions.
- Confirm the `clouddesk` process is online in PM2.
- Access the dashboard through the EC2 public IP.
- Verify `/api/health` returns a healthy response.
- Push a frontend change and confirm it appears on the deployed dashboard after the pipeline completes.

```bash
pm2 status
pm2 logs clouddesk
sudo nginx -t
sudo systemctl status nginx
curl -f http://localhost/api/health
```

## Project Screenshots

<!-- Add your actual screenshots to a screenshots/ directory and uncomment the relevant Markdown below. -->

### CloudDesk Dashboard
<!-- ![CloudDesk Dashboard](screenshots/dashboard.png) -->

### Successful GitHub Actions Pipeline
<!-- ![CI/CD Pipeline](screenshots/github-actions.png) -->

### Automated Tests
<!-- ![Automated Tests](screenshots/tests.png) -->

### PM2 Application Status
<!-- ![PM2 Status](screenshots/pm2-status.png) -->

### Live API Health Check
<!-- ![API Health](screenshots/api-health.png) -->

## DevOps Skills Demonstrated

- Linux server provisioning and configuration
- AWS EC2 application hosting
- CI/CD pipeline design and implementation
- Automated testing and build validation
- SSH-based application deployment
- Reverse proxy configuration with Nginx
- Node.js process management with PM2
- GitHub Secrets management
- Post-deployment health verification
- Application troubleshooting and log inspection

## Security and Future Improvements

This project uses a single EC2 instance and HTTP for demonstration. For a production environment, potential improvements include:

- Configure a custom domain and HTTPS/TLS.
- Restrict SSH access using an appropriate private deployment runner or controlled network access instead of exposing port 22 to the internet.
- Verify SSH host keys during deployment.
- Introduce real infrastructure metrics and centralized monitoring.
- Add rollback capabilities and deployment environments.
- Provision infrastructure using Terraform.
- Introduce load balancing and high availability.

## Resource Cleanup

Stop or terminate the EC2 instance when it is no longer needed. Review associated storage and networking resources to avoid unnecessary AWS charges.

## Author

**Mary Ajayi** — Cloud & DevOps Engineer | Technical Trainer

[LinkedIn](https://www.linkedin.com/in/maryajayisam/)
