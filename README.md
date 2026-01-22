# AWS EC2 Website Deployment – Hands-on Project

## 📌 Overview
This project demonstrates how to deploy a website on an AWS EC2 instance with a public IP address.  
It covers the full workflow from launching the instance, configuring security groups, installing a web server, and making the site accessible to the internet.

## 🛠️ Tech Stack
- **AWS EC2 (Ubuntu Server)** – cloud infrastructure
- **Apache/Nginx** – web server
- **Git & GitHub** – version control and documentation
- **Shell Scripts** – provisioning and automation

## 🚀 Deployment Steps
1. **Launch EC2 Instance**  
   - Selected Ubuntu AMI in AWS Management Console  
   - Configured key pair (`.pem` file) for secure access  

2. **Configure Security Groups**  
   - Allowed inbound traffic on port 22 (SSH) and 80 (HTTP)  

3. **Install Web Server**  
   ```bash
   sudo apt update
   sudo apt install apache2 -y


## 🖥️ Command Reference

This section collects all the key commands used in the project for deployment, file transfer, and GitHub publishing.

### 1. EC2 Setup & Deployment
```bash
# Connect to EC2 instance
ssh -i Moso-dev-nvirginia.pem ubuntu@<PUBLIC_IP>

# Update packages
sudo apt update

# Install Apache (or Nginx)
sudo apt install apache2 -y

# Copy website files into web server directory
sudo cp -r ~/2150_living_parallax/* /var/www/html/

# Verify files
ls /var/www/html

2. Download Project Files to Local Machine
Run these from your local terminal (Git Bash), not inside EC2:
# Copy website files from EC2 to local machine

scp -i /d/Projects/Moso-dev-nvirginia.pem -r ubuntu@44.210.235.161:/var/www/html ./Moso-dev-nvirginia-website-project

# (Alternative if .pem is in Downloads)
scp -i ~/Downloads/Moso-dev-nvirginia.pem -r ubuntu@44.210.235.161:/var/www/html ./Moso-dev-nvirginia-website-project


3. GitHub Repository Setup
Run these inside the local folder where you downloaded the files (./Moso-dev-nvirginia-website-project):


# Move into project folder
cd ./Moso-dev-nvirginia-website-project

# Initialize Git
git init

# Add all files
git add .

# Commit changes
git commit -m "Initial commit: AWS EC2 website deployment project"

# Link to GitHub repository (replace with your repo URL)
git remote add origin https://github.com/imourada/AWS-EC2-Website-Deployment-Hands-on-Project-.git

# Rename branch to main
git branch -M main

# Push to GitHub
git push -u origin main

