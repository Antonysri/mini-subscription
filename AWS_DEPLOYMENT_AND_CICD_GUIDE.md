# 🚀 AWS EC2 Production Deployment & GitHub Actions CI/CD Master Guide

Intha document-la namma practical-ah senja full AWS Deployment & CI/CD steps-ah step-by-step Tanglish-la compile pannirukom. Nalaiku unga **AWS Technical Interview**-ku ithu oru ultimate revision guide!

---

## 📌 Architecture: Interview Answer vs Practical Free Tier

Interview-la ketaal intha rendu levels-ah neenga explain pannanum:

| Layer | Free Tier POC (Namma Ippo Pannathu) | Enterprise Production (Interview-la Solla Vendiyathu) |
|---|---|---|
| **Compute** | Single EC2 (`t3.micro` / `t2.micro`, 1GB RAM) | **AWS ECS Fargate** (Serverless Containers, Auto-scaling 2 to 10 tasks) |
| **Container** | Docker Compose (`docker-compose.prod.yml`) | **Docker on AWS ECR** (Elastic Container Registry) + ECS Task Definitions |
| **Database** | Docker Container (`mysql:8.0`) on EBS Volume | **Amazon RDS for MySQL** (Multi-AZ Deployment with Automated Failover) |
| **Cache** | Docker Container (`redis:7-alpine`) | **Amazon ElastiCache for Redis** (Multi-AZ Cluster with Auto-failover) |
| **Traffic / SSL** | Nginx Reverse Proxy (Port 80/443) | **Application Load Balancer (ALB)** + **ACM SSL Certificate** |
| **Security** | Security Groups (`0.0.0.0/0` for 80, 443, 22) | 3-Tier VPC (Public ALB, Private App Subnet, Isolated DB Subnet) |
| **Secrets** | `.env.production` file on server (chmod 600) | **AWS Secrets Manager** / SSM Parameter Store |
| **CI/CD** | GitHub Actions via SSH Action | GitHub Actions -> ECR Image Push -> ECS Blue/Green Deploy |

---

## 🛠️ Step-by-Step Deployment Log (Namma Enna Pannom?)

### STEP 1: AWS Console Setup & EC2 Launch
1. **Region Selection:**
   * Sydney (`ap-southeast-2`) region choose pannom (Free Tier eligible).
2. **Key Pair Creation:**
   * EC2 -> Key Pairs -> **Create Key Pair** (`mini-sub-key.pem`, RSA format).
   * Key-ah download panni laptop-la `~/Documents/AWS/mini-sub-key.pem` la save pannom.
   * Permission lock: `chmod 400 ~/Documents/AWS/mini-sub-key.pem`.
3. **Security Group (Virtual Firewall) Configuration:**
   * Name: `launch-wizard-1` / `mini-sub-sg`.
   * **Inbound Rules:**
     - SSH (Port 22) -> Source: `0.0.0.0/0` (Anywhere-IPv4) *(Crucial for GitHub Actions CI/CD runner to connect!)*
     - HTTP (Port 80) -> Source: `0.0.0.0/0` (Anywhere-IPv4)
     - HTTPS (Port 443) -> Source: `0.0.0.0/0` (Anywhere-IPv4)
     - *(⚠️ MySQL 3306 & Redis 6379 strictly open panna koodathu - Security rule!)*
4. **EC2 Instance Launch:**
   * Name: `mini-subscription-dev`
   * OS: **Ubuntu 24.04 / 26.04 LTS** (Free tier eligible)
   * Instance Type: **`t3.micro`** (2 vCPU, 1GB RAM)
   * Attached Key: `mini-sub-key.pem`
   * Allocated Public IPv4: `16.178.240.8`

---

### STEP 2: Linux Server Optimization (Senior DevOps Moves)

#### 1. SSH Connection:
Laptop terminal-la irunthu connect pannom:
```bash
ssh -i ~/Documents/AWS/mini-sub-key.pem ubuntu@16.178.240.8
```

#### 2. Swap Memory Creation (Crucial for 1GB RAM):
`t3.micro` la 1GB RAM thaan irukkum. Docker build pannum pothu RAM pathama crash aagama irukka **1.5GB Swap Virtual Memory** create pannom:
```bash
sudo fallocate -l 1.5G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
free -h
```

#### 3. EBS Storage Live Expansion (8GB -> 20GB):
Docker base images (Node 20, PHP 8.3, MySQL 8) 6GB eduthu `no space left on device` error vanthathu.
AWS Free Tier-la 30GB varaikum free. So AWS Console-la volume size-ah 8GB la irunthu 20GB-ah mathitu, live-ah zero-downtime online partition resize pannom:
```bash
sudo growpart /dev/nvme0n1 1
sudo resize2fs /dev/root
df -h /   # Avail: 13GB (33% only used) - Problem Solved!
```

#### 4. Docker & Git Install:
```bash
sudo apt update && sudo apt install -y docker.io docker-compose-v2 git
sudo usermod -aG docker ubuntu
newgrp docker
docker --version
```

---

### STEP 3: Production Docker Compose Setup

Namma local dev-kum production-kum irukura 3 main differences:
1. **Zero Port Leaking:** Database (`3306`) and Redis (`6379`) host-ku bind aagala, internal docker bridge network-kulla mattum thaan irukkum.
2. **Direct Port 80 Mapping:** Nginx Web server direct-ah port 80-la bind aagi web traffic handle pannum.
3. **Auto Restart:** Server reboot aanaalum containers auto-start aaga `restart: always` set pannom.

#### Code Deployment & Launch Commands:
```bash
# 1. Pull code:
git clone https://github.com/Antonysri/mini-subscription.git
cd mini-subscription

# 2. Production env setup:
cp .env.production.example .env.production
sed -i 's|http://<YOUR-EC2-PUBLIC-IP>|http://16.178.240.8|g' .env.production

# 3. Build & Run Containers:
docker compose -f docker-compose.prod.yml up -d --build

# 4. App Keys & Database Migrations:
docker compose -f docker-compose.prod.yml exec app php artisan key:generate --force
docker compose -f docker-compose.prod.yml exec app php artisan jwt:secret --force
docker compose -f docker-compose.prod.yml exec app php artisan migrate:fresh --seed --force

# 5. Production Performance Cache:
docker compose -f docker-compose.prod.yml exec app php artisan config:cache
docker compose -f docker-compose.prod.yml exec app php artisan route:cache
docker compose -f docker-compose.prod.yml exec app php artisan view:cache
```

---

### STEP 4: Real-World Debugging (Senior Architect Finding)

#### Bug Encountered:
User register pannum pothu **`Server Error (HTTP 500)`** vanthathu.

#### Investigation:
Server logs inspect pannom:
`docker compose -f docker-compose.prod.yml exec app tail -n 50 storage/logs/laravel.log`
👉 Log Output: `Class "Predis\Client" not found`

#### Root Cause:
* `.env.production` la `REDIS_CLIENT=predis` nu irunthathu.
* Aana Dockerfile-la fast-ana native PHP C-Extension **`phpredis`** thaan install pannirunthom.
* Plus `JWT_SECRET` empty-ah irunthathu.

#### Fix Applied:
```bash
sed -i 's|REDIS_CLIENT=predis|REDIS_CLIENT=phpredis|g' .env.production
docker compose -f docker-compose.prod.yml exec app php artisan jwt:secret --force
docker compose -f docker-compose.prod.yml up -d
docker compose -f docker-compose.prod.yml exec app php artisan config:clear
docker compose -f docker-compose.prod.yml exec app php artisan config:cache
```
👉 Result: Registration 100% success! JWT access token generated!

---

### STEP 5: Automated GitHub Actions CI/CD Pipeline

#### Workflow File: `.github/workflows/deploy.yml`
Pipeline-la 2 stages irukku:
1. **Stage 1 (CI - Automated Testing):**
   * Code checkout panrom.
   * PHP 8.3 & Node 20 setup panrom.
   * Run 33 Automated Unit & Feature Tests (`php artisan test`).
   * Compile React frontend build (`npm run build`).
   * Tests fail aana deployment உடனே stop aagidum!
2. **Stage 2 (CD - AWS EC2 Remote Deployment):**
   * GitHub Secrets vazhiya EC2 server-kulla SSH connect pannum (`appleboy/ssh-action`).
   * `git pull origin main`
   * `docker compose -f docker-compose.prod.yml up -d --build`
   * `docker compose -f docker-compose.prod.yml exec app php artisan migrate --force`
   * Zero downtime deployment complete!

#### GitHub Repository Secrets Configured:
Settings -> Secrets and variables -> Actions:
1. `AWS_EC2_HOST` = `16.178.240.8`
2. `AWS_EC2_USER` = `ubuntu`
3. `AWS_EC2_SSH_KEY` = Private key content from `mini-sub-key.pem`

#### DevOps Interview Lesson (Security Group i/o timeout):
* **Issue:** GitHub Actions deploy pannum pothu `dial tcp 16.178.240.8:22: i/o timeout` nu fail aachu.
* **Why?:** AWS Security Group-la Port 22 source வந்து `My IP` nu irunthathaala, GitHub cloud runner IP-ah AWS firewall block panniduchu.
* **Fix:** Port 22 source-ah `0.0.0.0/0` (Anywhere-IPv4) nu change pannom. GitHub Actions immediately connected & deployed with All Green Ticks!

---

## 🎯 Top 5 AWS Interview Questions & Winning Answers

### Q1: "How do you deploy containerized applications on AWS in Production?"
> **Answer:**  
> "In enterprise production, we run containerized Laravel applications on **AWS ECS using AWS Fargate** (Serverless compute), completely abstracting server management.  
> We decouple stateful layers by provisioning **Amazon RDS for MySQL** in Multi-AZ mode for automated zero-downtime failover, and **Amazon ElastiCache for Redis** for distributed caching and session management.  
> Traffic is routed via an **Application Load Balancer (ALB)** with ACM SSL termination, backed by **AWS WAF and CloudFront**."

### Q2: "Why do we need a separate `docker-compose.prod.yml` instead of the dev compose file?"
> **Answer:**  
> "Three main reasons:  
> 1. **Security (Zero Port Leaks):** In dev, we expose MySQL (3306) and Redis (6379) to debug on localhost. In production, DB and cache ports must NEVER be exposed to the internet; they communicate exclusively through the internal Docker bridge network.  
> 2. **Direct Web Binding:** In production, container port 80 maps directly to host port 80 for public traffic.  
> 3. **Resource Governance & Stability:** We enforce container memory limits (`limits.memory`) and set `restart: always` to guarantee auto-recovery if a container crashes."

### Q3: "How does your CI/CD pipeline ensure zero broken deployments on AWS?"
> **Answer:**  
> "Our GitHub Actions pipeline follows a strict two-stage gatekeeper pattern:  
> Stage 1 executes our automated test suite (33 PHPUnit feature tests) and compiles our frontend assets in an isolated runner.  
> If even a single test fails, the deployment job is completely aborted. Only when all tests pass does Stage 2 trigger, executing zero-downtime container rebuilding and database migrations on the AWS EC2 host via SSH."

### Q4: "How did you optimize memory on a 1GB RAM instance without getting OOM killed?"
> **Answer:**  
> "A 1GB RAM instance can trigger the Linux Out-Of-Memory (OOM) killer when running Docker builds or Composer operations alongside MySQL 8.  
> To solve this, we provisioned **1.5 GB of Swap Space** on our gp3 EBS SSD storage. This increased total virtual memory to 2.5 GB, allowing builds, MySQL, Redis, and PHP-FPM to run seamlessly with zero memory panics."

### Q5: "What is the difference between phpredis and predis in Laravel production?"
> **Answer:**  
> "`Predis` is a user-land PHP composer package, whereas `phpredis` is a compiled C-extension loaded directly into the PHP runtime via PECL.  
> In production high-concurrency environments, `phpredis` provides significantly lower CPU overhead, faster serialization, and up to 5x higher throughput compared to Predis."

---

## 🌐 Live Verification Endpoints

* **Application URL:** `http://16.178.240.8`
* **Register:** `http://16.178.240.8/register`
* **Login:** `http://16.178.240.8/login`
* **Plans API:** `http://16.178.240.8/api/plans`
* **GitHub Repository:** [github.com/Antonysri/mini-subscription](https://github.com/Antonysri/mini-subscription)
* **GitHub Actions CI/CD:** [github.com/Antonysri/mini-subscription/actions](https://github.com/Antonysri/mini-subscription/actions)
