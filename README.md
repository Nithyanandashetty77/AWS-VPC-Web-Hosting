# AWS VPC-Based Website Hosting Project

## Project Overview

This project demonstrates how to create an AWS Virtual Private Cloud
and host a website using a Linux EC2 instance.

## AWS Services Used

- Amazon VPC
- Amazon EC2
- Public and Private Subnets
- Internet Gateway
- Route Tables
- Security Groups

## Technologies Used

- AWS Cloud
- Linux
- HTTPD Web Server
- HTML
- CSS

## Architecture

The project uses a VPC with public and private subnets.

The public EC2 instance hosts the website using Apache.
The private subnet is reserved for internal resources.

## Website Hosting

The website is hosted on a Linux EC2 instance using Apache HTTP Server.

## Linux Commands

```bash
sudo yum update
sudo yum install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
sudo systemctl status httpd
cd /var/www/html
sudo vim index.html
sudo service httpd start
```

## Project Learning Outcomes

- Understanding AWS VPC networking
- Configuring public and private subnets
- Creating route tables
- Connecting an Internet Gateway
- Launching Linux EC2 instances
- Hosting a website using Apache
- Understanding AWS Security Groups

## Author

Cloud Computing and AWS Hands-On Project

## Project Screenshots

### 1. Project Architecture
<img width="1251" height="905" alt="Screenshot 2026-11-30 122623" src="https://github.com/user-attachments/assets/eee8180d-85e0-464c-ac8f-4419d2e2123b" />

### 2. Webpage Output
<img width="1863" height="880" alt="AWS-Website- output png" src="https://github.com/user-attachments/assets/833a3d9b-8628-4fc4-bc16-0d011990d557" />

### 3. Created AWS VPC
<img width="1327" height="676" alt="VPC.png" src="https://github.com/user-attachments/assets/27db5ca4-6990-43a8-b348-f0deaec5ab9a" />

### 4. Internet Gateway & Attach to VPC
<img width="1612" height="345" alt="Internet-Gateway.png" src="https://github.com/user-attachments/assets/87136622-170d-4e38-af40-d64710ae1aa3" />

### 5. Public and Private Subnets
<img width="1590" height="347" alt="Public   Private Subnets.png" src="https://github.com/user-attachments/assets/b9c3c29d-6693-4404-a3d6-812a3aa35ae9" />

### 6. Route Tables
<img width="1607" height="348" alt="Route Tables.png" src="https://github.com/user-attachments/assets/f84eacd2-2cf6-438c-b874-00a48022e947" />

### 7. Route Edits
<img width="1888" height="452" alt="Routes Edit.png" src="https://github.com/user-attachments/assets/ec9d74f7-afaa-420d-81cb-3b406ef98a9c" />

### 8. Attach Routable to Public-Subnet
<img width="1891" height="560" alt="Attach Rot table to Pub-Subnet.png" src="https://github.com/user-attachments/assets/6009b330-8409-409f-b644-5d9f58c117a9" />

### 9. EC2 Instances Public & Private
<img width="1597" height="246" alt="Instances Public and Private png" src="https://github.com/user-attachments/assets/480cc3a1-1b8d-47cc-b664-a6b0f1078ff0" />

### 10. EC2 Launch Public Instances
<img width="1863" height="655" alt="EC2 Lanunch- Pub-Subnet" src="https://github.com/user-attachments/assets/a2a350f4-0d7c-4dd9-a0ac-9887c624587c" />

### 11. Linux Command
<img width="1910" height="623" alt="Linux Command png" src="https://github.com/user-attachments/assets/a763ce27-59f4-4abe-87ce-52c94f65d1a1" />


### 12. HTTP Status
 <img width="1401" height="447" alt="HTTP Status png" src="https://github.com/user-attachments/assets/ce4f8fcd-4c2a-40c0-90f0-b9305afd121e" />

### 12. Linux Command 2
<img width="927" height="282" alt="Linux Command 2 png" src="https://github.com/user-attachments/assets/4f1f4d15-db9d-4ffd-8c4b-937b70e3d841" />

### 13. Private-EC2-Connection-Error
<img width="1917" height="787" alt="Private-EC2-Connection-Error png" src="https://github.com/user-attachments/assets/6f9ec763-1e43-4e7a-91ac-5fc63ae1ed55" />

Project managed using Git commands.

