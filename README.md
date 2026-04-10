# CI/CD ResuMatch Pipeline (Jenkins)

This repository documents the CI/CD pipeline built for **ResuMatch**.

## Main Project
- ResuMatch GitHub Repository: [github.com/Lokesh-Sutar/ResuMatch](https://github.com/Lokesh-Sutar/ResuMatch)

---

## Pipeline Overview
The pipeline is implemented using **3 Jenkins jobs**:
1. **Build**
2. **Test**
3. **Deploy**

Flow:
- Developer pushes code to GitHub
- Jenkins triggers Build → Test → Deploy
- Deploy job publishes frontend to Nginx and runs backend on EC2

---

## Architecture
![CI/CD Architecture](screenshots/architecture.png)

---

## Jenkins Jobs and Commands

### 1) Build Job
```bash
echo "BUILD START"
echo "Frontend"
cd frontend
npm install

echo "Backend"
cd ../backend
export PATH="$HOME/.local/bin:$PATH"
uv sync
echo "BUILD DONE"
```

### 2) Test Job
```bash
echo "TEST START"
echo "Frontend"
cd frontend
npm install
npm run test

echo "Backend"
cd ../backend
export PATH="$HOME/.local/bin:$PATH"
uv run pytest
echo "TEST DONE"
```

### 3) Deploy Job
```bash
echo "DEPLOY START"

ssh -o StrictHostKeyChecking=no ubuntu@54.160.166.161 << 'EOF'

cd /home/ubuntu

# REMOVE old folder completely (important)
rm -rf ResuMatch

# Fresh clone
git clone https://github.com/Lokesh-Sutar/ResuMatch.git

cd ResuMatch/frontend
cp /home/ubuntu/.env .
# Install frontend deps and build
npm ci
npm run build

# Serve built frontend from nginx web root
sudo rm -rf /var/www/html/*
sudo cp -r dist/* /var/www/html/
sudo systemctl restart nginx

cd /home/ubuntu/ResuMatch/backend
export PATH="$HOME/.local/bin:$PATH"
/home/ubuntu/.local/bin/uv sync
cp /home/ubuntu/.env .
# stop old backend if running
pkill -f "uv run uvicorn main:app" || true
# start backend in background (no --reload in deploy)
nohup /home/ubuntu/.local/bin/uv run uvicorn main:app --host 0.0.0.0 --port 8000 \
  > /home/ubuntu/resumatch-backend.log 2>&1 < /dev/null
EOF

echo "DEPLOY DONE"
```

---

## Jenkins & EC2 Instance
![Jenkins Jobs](screenshots/jenkins-jobs.png)
![AWS Instances](screenshots/aws-instances.png)

---

## ResuMatch Application Screenshots
![ResuMatch Home](screenshots/app-home.png)
![ResuMatch Analyze](screenshots/app-analyze.png)
![ResuMatch Results](screenshots/app-results.png)

---

## Presentation (PPT)
Upload your PPT file in this repository and update the link below.

- Project Presentation: [Open PPT](./ResuMatch-CICD-Pipeline.pdf)

---

## Deployment Target
- **Cloud**: AWS EC2
- **Web Server**: Nginx
- **Backend Runtime**: FastAPI via `uvicorn`

---

## Notes
- Frontend and backend `.env` are copied from `/home/ubuntu/.env` in deploy job.
- Deploy job performs clean clone every run.
- Backend process is restarted using `pkill` and `nohup`.
