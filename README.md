<div align="center">

# ☁️ AWS Cloud Setup using EC2

### Week 2 Internship Assignment | WeIntern Pvt Ltd

<img src="https://img.shields.io/badge/AWS-Cloud%20Computing-orange?style=for-the-badge&logo=amazonaws" />
<img src="https://img.shields.io/badge/Ubuntu-22.04-orange?style=for-the-badge&logo=ubuntu" />
<img src="https://img.shields.io/badge/Nginx-Web%20Server-green?style=for-the-badge&logo=nginx" />
<img src="https://img.shields.io/badge/EC2-Free%20Tier-blue?style=for-the-badge&logo=amazonaws" />

### 🚀 Hands-on AWS EC2 Deployment, Security Configuration, SSH Access & Nginx Hosting

</div>

---

## 📌 Project Overview

This project demonstrates the deployment and configuration of a cloud-based virtual server using **Amazon EC2**. The objective was to gain practical experience with cloud infrastructure, remote server management, security configurations, and web server deployment.

The project includes:

✅ EC2 Instance Launch

✅ Security Group Configuration

✅ SSH Remote Access

✅ Nginx Web Server Installation

✅ Public Website Hosting

✅ AMI Snapshot Creation

---

## 🎯 Objective

The primary objective of this assignment was to:

- Understand AWS Cloud Fundamentals
- Launch and configure an EC2 Virtual Machine
- Establish secure SSH access
- Configure networking and security groups
- Deploy a web server on cloud infrastructure
- Create an AMI backup image

---

## 🛠 Technology Stack

| Technology | Purpose |
|------------|----------|
| AWS EC2 | Virtual Server Hosting |
| Ubuntu 22.04 LTS | Operating System |
| Nginx | Web Server |
| SSH | Secure Remote Access |
| Security Groups | Firewall Configuration |
| AMI | Backup & Recovery |

---

## 📂 Project Architecture

```text
┌─────────────┐
│   User      │
└──────┬──────┘
       │ HTTP Request
       ▼
┌──────────────────┐
│ AWS EC2 Instance │
│ Ubuntu 22.04 LTS │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│     Nginx        │
│   Web Server     │
└──────────────────┘
```

---

# 🔥 Implementation Steps

## Step 1: AWS Account Setup

- Created AWS Free Tier Account
- Logged into AWS Management Console
- Accessed EC2 Dashboard
## Step 2: EC2 Instance Launch

Instance Configuration:

| Configuration | Value |
|--------------|--------|
| AMI | Ubuntu 22.04 LTS |
| Instance Type | t2.micro |
| Storage | Default |
| Network | Default VPC |

### Screenshot

<img width="1376" height="731" alt="EC2-Lunching-proccess" src="https://github.com/user-attachments/assets/b2acfbde-4511-4375-ac48-e6ab18082082" />

## Step 3: Key Pair Creation

Created a secure RSA key pair and downloaded the `.pem` file for SSH authentication.

### Screenshot

<img width="1376" height="731" alt="Createing-KeyPair" src="https://github.com/user-attachments/assets/242cfd86-3850-4721-a6c6-ba937be2a374" />

## Step 4: Security Group Configuration

Configured inbound rules:

| Type | Port | Source |
|--------|------|----------|
| SSH | 22 | My IP |
| HTTP | 80 | Anywhere |

### Screenshot

<img width="1376" height="731" alt="SG-Configration" src="https://github.com/user-attachments/assets/6b9affb2-cf0f-401c-97bd-cdf4d146e654" />

## Step 5: Connect Using SSH

```bash
ssh -i aws-key.pem ubuntu@Public-IP
```

Successfully connected to the EC2 instance.

### Screenshot

<img width="1376" height="731" alt="Login-UsingSSH" src="https://github.com/user-attachments/assets/efd4a114-599b-497a-a6a4-7cc3060aa435" />

## Step 6: Update Packages

```bash
sudo apt update
```

## Step 7: Install Nginx

```bash
sudo apt install nginx -y
```

## Step 8: Start and Enable Nginx

```bash
sudo systemctl start nginx

sudo systemctl enable nginx
```

Check status:

```bash
sudo systemctl status nginx
```
<img width="1376" height="731" alt="NginxInstall" src="https://github.com/user-attachments/assets/9627fecf-f407-4e3b-8551-741a20c9cfe8" />

## Step 9: Verify Web Server

Open:

```text
http://PUBLIC-IP
```

Expected Output:

Nginx Welcome Page

<img width="1376" height="731" alt="Website-Running" src="https://github.com/user-attachments/assets/d15a4ec7-22a1-413f-84ac-6a7b32687bb4" />

## Step 10: Create AMI Snapshot

Created an AMI image for backup and recovery.

<img width="1376" height="731" alt="Snapshot-Creation" src="https://github.com/user-attachments/assets/4cd14c36-6f8e-4d3f-964d-66e1e0b1631a" />

# ✅ Results

The project was successfully completed with the following outcomes:

- EC2 Instance Running Successfully
- SSH Access Configured
- Security Groups Implemented
- Nginx Installed and Running
- Website Accessible via Public IP
- AMI Snapshot Created Successfully

---

# 📚 Learning Outcomes

Through this project, I gained hands-on experience in:

- AWS Cloud Computing
- EC2 Instance Management
- Linux Server Administration
- Nginx Configuration
- Security Group Management
- SSH Authentication
- Cloud Backup Strategies

---

# 🚧 Challenges & Solutions

| Challenge | Solution |
|------------|------------|
| SSH Permission Error | Modified key permissions using `chmod 400` |
| Website Not Loading | Added HTTP Port 80 Rule |
| Service Not Running | Restarted and Enabled Nginx Service |

---

# 📸 Project Screenshots

| Screenshot | Description |
|------------|-------------|
| AWS Dashboard | EC2 Overview |
| Instance Running | Running State |
| Security Group | Firewall Rules |
| SSH Login | Remote Access |
| Nginx Installation | Installation Process |
| Nginx Welcome Page | Public Website |
| AMI Creation | Snapshot Verification |

---

# 💻 Important Commands Used

```bash
ssh -i aws-key.pem ubuntu@Public-IP

sudo apt update

sudo apt install nginx -y

sudo systemctl start nginx

sudo systemctl enable nginx

sudo systemctl status nginx
```

---

# 🌟 Key Skills Demonstrated

- Cloud Computing
- AWS EC2
- Linux Administration
- Networking Fundamentals
- Web Server Deployment
- Infrastructure Management
- Security Configuration

---

## 👨‍💻 Author

**Dhruv Tailor**

Cloud Computing Intern

WeIntern Pvt Ltd

---

<div align="center">

### ⭐ If you found this project useful, consider giving it a star!

Made with ❤️ using AWS Cloud

</div>
