# AWS DevOps Engineer Intern Assignment

Deployment of a simple static website on an AWS EC2 instance running Nginx, as part of a 1-day DevOps intern assignment.

**Live site:** http://3.82.65.139

---

## Overview

This project demonstrates:
- Launching and configuring an AWS EC2 instance
- Basic Linux server administration
- Installing and configuring Nginx as a web server
- Hosting a static HTML page
- Version control with Git & GitHub

---

## 1. EC2 Instance Setup

| Setting | Value |
|---|---|
| Instance ID | `i-0d85562e97799f92d` |
| Instance name | `devops-intern-server` |
| AMI | `ami-0b6d9d3d33ba97d99` — ubuntu/images/hvm-ssd-gp3/ubuntu-resolute-26.04-amd64-server-20260604 |
| Instance type | t3.micro |
| vCPUs | 2 |
| Region | us-east-1 (N. Virginia) |
| VPC ID | `vpc-0bc59b7dd797c854c` |
| Subnet ID | `subnet-054395b658d677d67` |
| Public IPv4 | `3.82.65.139` |
| Private IPv4 | `172.31.20.174` |
| Public DNS | `ec2-3-82-65-139.compute-1.amazonaws.com` |
| Key pair | `key1` (RSA `.pem`, created during launch) |
| Security Group | `launch-wizard-1` |
| Platform | Linux/UNIX (Ubuntu) |
| Virtualization | hvm |
| Boot mode | uefi-preferred |
| IMDSv2 | Required |

**Security Group inbound rules:**

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | 0.0.0.0/0 |
| HTTP | TCP | 80 | 0.0.0.0/0 |
| HTTPS | TCP | 443 | 0.0.0.0/0 |

**Connecting via SSH:**
```bash
chmod 400 intern-key.pem
ssh -i intern-key.pem ubuntu@3.82.65.139
```
(Also used AWS's browser-based **EC2 Instance Connect** for quick access.)

---

## 2. Linux Basics

Commands used to update the system and inspect it:
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install nginx -y

sudo systemctl status nginx
sudo systemctl restart nginx

df -h        # disk usage
free -h      # memory usage
ps aux       # running processes
```

---

## 3. Website Deployment

Replaced the default Nginx landing page with a custom HTML page containing personal details (name, college, branch, email, date):

```bash
sudo nano /var/www/html/index.html
```

Or, to avoid paste issues in a browser-based terminal, wrote the file directly:
```bash
cat > /tmp/index.html << 'EOF'
<!DOCTYPE html>
<html>
<head><title>My AWS Deployment</title></head>
<body style="font-family: Arial; text-align: center; margin-top: 50px;">
  <h1>Your Name</h1>
  <p>College: Your College Name</p>
  <p>Branch: Your Branch</p>
  <p>Email: your.email@example.com</p>
  <p>Date: 12 July 2026</p>
</body>
</html>
EOF
sudo mv /tmp/index.html /var/www/html/index.html
```

Verified deployment:
```bash
cat /var/www/html/index.html
curl http://localhost
```

Site accessible at: **http://3.82.65.139**

---

## 4. Git & GitHub

```bash
git init
git add index.html README.md
git commit -m "Initial commit - AWS DevOps intern assignment"
git branch -M main
git remote add origin https://github.com/atharvgarg18/aws-devops-intern-assignment.git
git push -u origin main
```

Repository: https://github.com/atharvgarg18/aws-devops-intern-assignment

---

## Problems Faced & Fixes

- **`sudo: command not found`** — occurred when a stray escape sequence (from a pasted multi-line block) got mixed into the terminal input; resolved by re-running commands one at a time.
- **Package fetch `404 Not Found` from security.ubuntu.com** — resolved by running `sudo apt update` first to refresh package indexes before installing.
- **Site unreachable in browser (`ERR_CONNECTION_REFUSED`)** — root caused to the Brave browser blocking/interfering with the plain HTTP request (likely Shields). Confirmed AWS-side networking (Security Group, Network ACL, Nginx status) was correctly configured by testing in Chrome, which worked immediately.
- **Kernel upgrade pending after `apt upgrade`** — noted or a reboot; did not block the assignment as Nginx ran fine on the active kernel.

---

## Learnings

- How to provision and secure an EC2 instance using Security Groups
- Basic Linux server administration (package management, service management, resource monitoring)
- Installing, configuring, and verifying an Nginx web server
- Debugging network connectivity issues by isolating Security Groups vs Network ACLs vs local client/browser issues
- Version controlling and publishing a project with Git and GitHub

---

## Bonus (if completed)

- [ ] Elastic IP attached
- [ ] Additional Security Group created
- [ ] Docker installed and `hello-world` run
- [ ] Shell script created to restart Nginx

---

## Total Time Taken

~[X hours] (fill in based on actual time spent)
