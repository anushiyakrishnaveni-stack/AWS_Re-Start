
**AWS EC2 Instance Deployment: Ubuntu Web Server**

This project demonstrates the deployment and configuration of an Amazon EC2 instance on AWS, specifically an Ubuntu-based server designed for web hosting or application development.

**🚀 Project Overview**

The goal of this project was to provision a scalable cloud compute instance, configure networking (VPC/Subnets), and establish security protocols to allow external access via HTTP/HTTPS.

**🛠️ Infrastructure & Setup**

**1. Instance Provisioning**

The instance was launched using a standard Ubuntu AMI. The t3.micro type was selected to balance performance and cost-efficiency.

**2. Networking & Connectivity**

Public IPv4: 54.80.90.92

Private IPv4: 172.31.39.179

VPC ID: vpc-01ac7a9160fc53fe4

Subnet ID: subnet-064af0503cd6335c4

**3. Security Configuration**

The instance is protected by a Security Group (launch-wizard-1) with the following inbound rules:

Port 22 (SSH): Remote terminal access.

Port 80 (HTTP): Standard web traffic.

Port 443 (HTTPS): Secure web traffic.

**📖 Deployment Steps**

Launch Instance:Select the Ubuntu AMI and t3.micro instance type.

Configure Security Group: Add rules for SSH, HTTP, and HTTPS to allow traffic from 0.0.0.0/0.

Key Pair: Assign an existing .pem or .ppk key (e.g., AM.pem) for secure authentication.

Verification: Monitor the Status Checks (2/2 check passed) to ensure the hardware and software are initialized correctly.

**🛡️ Monitoring & Maintenance**

CloudWatch:Used to monitor CPU utilization and network I/O.

Storage: 8 GiB EBS Volume (/dev/sda1) attached for root data.

Auto-recovery: Enabled to maintain high availability.



**🖥️ Post-Launch Configuration (Web Server Setup)**

Once the instance is "Running" and "Status Checks" have passed, follow these steps to deploy a basic web server.

**1. Connect to your Instance**

Use SSH to log in via your terminal (replace AM.pem with your actual key file name):

Bash

ssh -i "AM.pem" ubuntu@54.80.90.92

**2. Update & Install Nginx**

Run the following commands to ensure your OS is up to date and install the Nginx web server:

Bash
sudo apt update && sudo apt upgrade -y
sudo apt install nginx -y

**3. Verify the Installation**

Check if the service is running:

Bash
systemctl status nginx

**🌐 Testing the Deployment**

Copy your Public IPv4 address (54.80.90.92) from the AWS Console.

Paste it into your browser's address bar.

You should see the "Welcome to nginx!" landing page.

Note: Since your Security Group already allows Port 80 (TCP), you don't need to change any firewall settings on AWS to see this page.

**📂 File Directory Structure**

To host your own custom HTML/CSS project, upload your files to the following directory on the server:

Web Root: /var/www/html/

Configuration Files: /etc/nginx/sites-available/

