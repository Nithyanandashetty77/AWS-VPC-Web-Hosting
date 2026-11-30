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
- Apache Web Server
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
sudo apt update
sudo apt install apache2 -y
sudo systemctl enable --now apache2
sudo systemctl status apache2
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
