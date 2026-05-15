# Scalable Web App with NLB and Auto Scaling

## Project Overview
AWS infrastructure setup using Network Load Balancer (NLB) with EC2 instances and Auto Scaling for handling high-performance and low-latency traffic.

## AWS Services Used
- Amazon EC2
- Network Load Balancer (NLB)
- Auto Scaling Group
- Launch Template
- Security Groups
- boto3

## Features
- High-performance traffic handling
- Low-latency load balancing
- Infrastructure automation using Python
- Secure and scalable cloud setup

## Tech Stack
- Python
- boto3
- AWS Cloud Services

## Architecture
Users → Network Load Balancer → EC2 Instances → Auto Scaling Group

## Purpose
This project helps handle very high traffic efficiently using Network Load Balancer and automatically scales infrastructure based on workload.

## Setup Steps
1. Configure AWS CLI
2. Install boto3
3. Update AWS resource IDs in script
4. Run Python automation script
5. Access application using NLB DNS

## Install Dependencies
```bash
pip install boto3
