# 🐳 Docker Getting Started Lab (EC2 + Docker Hub)

In this lab, I learned how to **containerize a Node.js application using Docker**, run it on an **Amazon EC2 instance**, and **publish and pull the image from Docker Hub** to prove portability.

This lab follows **Docker Docs – Getting Started Workshop (Parts 1–3)** and mirrors a **real-world cloud setup** rather than running Docker locally.

---

## 📋 Lab Overview

### **Goal**

* Provision an EC2 instance using Terraform
* Prepare the EC2 environment for Docker development
* Build a Docker image from an existing Dockerfile
* Run the container on EC2 with proper networking
* Push the image to Docker Hub
* Pull and run the image again to prove portability

### **Learning Outcomes**

* Understand the role of **base images, runtime, and dependencies**
* Interpret an existing **Dockerfile**
* Build Docker images using `docker build`
* Run containers with port mapping on EC2
* Configure EC2 security groups for container access
* Authenticate Docker with Docker Hub
* Tag, push, pull, and re-run Docker images
* Understand the difference between **images, containers, and tags**

---

## 🛠 Step-by-Step Journey

---

### Step 1: Provision EC2 Using Terraform

**Commands:**

```bash
terraform init
terraform plan
terraform apply
```

* Used existing Terraform code to create an EC2 instance
* Chose this approach to replicate **real-world infrastructure workflows**
* Confirmed the instance was running via the AWS Console

---

### Step 2: Connect to the EC2 Instance

**Commands:**

```bash
cd Downloads
chmod 400 lab-ec2.pem
ssh -i "lab-ec2.pem" ec2-user@<EC2_PUBLIC_IP>
```

* Adjusted key permissions
* Successfully SSH’d into the Amazon Linux EC2 instance

---

### Step 3: Install Required Tools (Git & Docker)

**Issue Encountered:**
`git: command not found`

**Resolution:**

```bash
sudo dnf update -y
sudo dnf install -y git
sudo dnf install -y docker
```

* Learned that **EC2 instances do not include developer tools by default**
* Confirmed installed versions:

```bash
git --version
docker --version
```

---

### Step 4: Clone the Docker Workshop App

**Command:**

```bash
git clone https://github.com/docker/getting-started-todo-app.git
cd getting-started-todo-app
```

* Pulled a ready-made Node.js app designed for Docker learning

---

### Step 5: Inspect the Existing Dockerfile

**Command:**

```bash
cat Dockerfile
```

**Key Observations:**

* `FROM node:22` → defines the **runtime (Node.js engine)**
* `WORKDIR /usr/local/app` → sets the container’s working directory
* Multi-stage build used to:

  * Separate **build-time dependencies** from **runtime dependencies**
  * Reduce final image size
* Learned:

  * **Runtime** = engine that executes code (Node.js)
  * **Dependencies** = libraries the app needs (node_modules)
  * **Build-time dependencies** are not always required at runtime

---

### Step 6: Build the Docker Image

**Command:**

```bash
docker build -t getting-started .
```

* `-t` tags the image
* `.` uses the current directory as the build context
* Docker created image layers from the Dockerfile instructions

---

### Step 7: Configure EC2 Networking (Port 3000)

**Reasoning:**

* The “host” in Docker port mapping refers to **the EC2 instance**, not the laptop
* The application listens on port `3000`

**Action Taken:**

* Edited EC2 Security Group
* Added inbound rule:

  * **Protocol:** TCP
  * **Port:** 3000
  * **Source:** My IP only (best practice)

---

### Step 8: Run the Container on EC2

**Command:**

```bash
docker run -d -p 3000:3000 getting-started
```

* `-d` → detached mode
* `-p 3000:3000` → maps EC2 port to container port

**Verification:**

```text
http://<EC2_PUBLIC_IP>:3000
```

✔ Application loaded successfully in the browser

<img width="1157" height="391" alt="Hello world!" src="https://github.com/user-attachments/assets/37c708cd-2dda-447a-9933-1f1d8b562746" />

---

### Step 9: Authenticate with Docker Hub

**Command:**

```bash
docker login
```

* Created a Docker Hub account
* Learned that:

  * Docker Hub usernames are **public and permanent**
  * Docker authentication allows future CI/CD usage

---

### Step 10: Tag the Image for Docker Hub

**Command:**

```bash
docker tag getting-started 1suleyman/getting-started:latest
```

* Tags are **labels**, not copies
* Multiple tags can point to the same image ID

**Verification:**

```bash
docker images
```

---

### Step 11: Push the Image to Docker Hub

**Command:**

```bash
docker push 1suleyman/getting-started:latest
```

* Image successfully uploaded
* Verified via Docker Hub UI

<img width="1009" height="346" alt="Screenshot 2026-02-05 at 09 26 57" src="https://github.com/user-attachments/assets/8decf5e3-139c-4ba3-9f33-f3313e0fd8b1" />

---

### Step 12: Remove Local Images & Containers

**Commands:**

```bash
docker ps -a
docker rm <container_id>
docker rmi getting-started
docker rmi 1suleyman/getting-started:latest
```

**Key Insight:**

* Docker will not delete an image if a container still references it
* Tags are pointers to the same image ID

---

### Step 13: Pull and Run the Image Again

**Commands:**

```bash
docker pull 1suleyman/getting-started:latest
docker run -d --name pulled-image -p 3000:3000 1suleyman/getting-started:latest
```

**Verification:**

```text
http://<EC2_PUBLIC_IP>:3000
```

✔ App ran successfully **without local source code**

<img width="1076" height="434" alt="Screenshot 2026-02-05 at 09 38 23" src="https://github.com/user-attachments/assets/0562dd30-4c97-4e5a-9eca-53dcbe0dca91" />

---

## ✅ Key Commands Summary

| Task             | Command                                      |
| ---------------- | -------------------------------------------- |
| Provision EC2    | `terraform apply`                            |
| Connect to EC2   | `ssh -i key.pem ec2-user@IP`                 |
| Install Git      | `sudo dnf install -y git`                    |
| Build image      | `docker build -t getting-started .`          |
| Run container    | `docker run -d -p 3000:3000 getting-started` |
| Docker login     | `docker login`                               |
| Tag image        | `docker tag image user/repo:latest`          |
| Push image       | `docker push user/repo:latest`               |
| Pull image       | `docker pull user/repo:latest`               |
| Remove container | `docker rm <id>`                             |
| Remove image     | `docker rmi <image>`                         |

---

## 💡 Key Takeaways

* Docker images are **portable artifacts**
* Containers do **not require source code** once built
* EC2 networking must explicitly allow container ports
* Docker tags are labels, not separate images
* Multi-stage builds optimize image size by separating responsibilities
* This workflow mirrors real-world **cloud + CI/CD** pipelines

---

## ✅ References

* Docker Getting Started Workshop
  [https://docs.docker.com/get-started/](https://docs.docker.com/get-started/)
* Dockerfile Reference
  [https://docs.docker.com/engine/reference/builder/](https://docs.docker.com/engine/reference/builder/)
* Docker Hub
  [https://hub.docker.com/](https://hub.docker.com/)
* Amazon EC2 Security Groups
  [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html)
