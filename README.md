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
