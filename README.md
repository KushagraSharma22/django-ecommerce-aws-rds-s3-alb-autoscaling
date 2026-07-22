<p align="center">
  <img src="assets/banner.png" width="100%" alt="Django E-Commerce AWS Banner">
</p>

# Django E-Commerce Web Application on AWS

<p align="center">

![AWS](https://img.shields.io/badge/AWS-Cloud-orange?style=for-the-badge&logo=amazonaws)
![Django](https://img.shields.io/badge/Django-Framework-darkgreen?style=for-the-badge&logo=django)
![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![Amazon EC2](https://img.shields.io/badge/EC2-Compute-orange?style=for-the-badge&logo=amazonec2)
![Amazon RDS](https://img.shields.io/badge/RDS-MySQL-blue?style=for-the-badge&logo=amazonrds)
![Amazon S3](https://img.shields.io/badge/S3-Storage-green?style=for-the-badge&logo=amazons3)
![ALB](https://img.shields.io/badge/Application_Load_Balancer-ALB-red?style=for-the-badge)
![Auto Scaling](https://img.shields.io/badge/Auto_Scaling-High_Availability-orange?style=for-the-badge)

</p>

---

## Project Overview

This project demonstrates the deployment of a **production-inspired Django E-Commerce Web Application** on AWS using a scalable and highly available architecture.

The application is deployed on Amazon EC2 instances behind an **Application Load Balancer (ALB)** and managed by an **Auto Scaling Group** to ensure fault tolerance and automatic scaling. **Amazon RDS MySQL** is used as the relational database, while **Amazon S3** stores media and static assets. Secure HTTPS access is enabled using **AWS Certificate Manager (ACM)** and **Amazon Route 53**.

The deployment follows AWS best practices for networking, security, scalability, and high availability by using a custom VPC with public and private subnets, Internet and NAT Gateways, Route Tables, and Security Groups. This implementation mirrors the architecture described in the project documentation. :contentReference[oaicite:0]{index=0}

---

## Key Features

- Production-inspired AWS deployment
- Django application served using Nginx & Gunicorn
- Amazon RDS MySQL integration
- Amazon S3 for media & static files
- Application Load Balancer (ALB)
- Auto Scaling Group
- Route 53 custom domain
- ACM SSL Certificate (HTTPS)
- Multi-AZ deployment
- High Availability Architecture
- Fault Tolerant Infrastructure

## AWS Services Used

| AWS Service | Purpose |
|------------|---------|
| Amazon EC2 | Hosts the Django application |
| Amazon VPC | Provides isolated networking |
| Amazon RDS (MySQL) | Relational database for application data |
| Amazon S3 | Stores media and static files |
| Application Load Balancer (ALB) | Distributes incoming traffic across EC2 instances |
| Auto Scaling Group | Automatically launches or terminates EC2 instances based on demand |
| Launch Template | Standardizes EC2 instance configuration |
| Amazon Machine Image (AMI) | Creates reusable deployment images |
| IAM Role | Securely grants EC2 access to AWS services |
| Route 53 | DNS management and custom domain routing |
| AWS Certificate Manager (ACM) | Provides SSL/TLS certificates for HTTPS |
| Security Groups | Controls inbound and outbound network traffic |
| Internet Gateway | Enables internet access for public resources |
| NAT Gateway | Allows private subnet resources to access the internet |
| Route Tables | Controls routing between subnets and gateways |

---

# Architecture Diagram

<p align="center">
<img src="architecture/architecture-diagram.png" width="100%" alt="AWS Architecture Diagram">
</p>

---

# Deployment Workflow

```text
                    Internet Users
                           │
                           ▼
                    Amazon Route 53
                           │
                           ▼
            AWS Certificate Manager (HTTPS)
                           │
                           ▼
            Application Load Balancer (ALB)
                           │
                           ▼
                 Auto Scaling Group
               ┌────────────┴────────────┐
               ▼                         ▼
         EC2 Instance A            EC2 Instance B
      Ubuntu • Nginx • Gunicorn  Ubuntu • Nginx • Gunicorn
               │                         │
               └────────────┬────────────┘
                            │
           ┌────────────────┴───────────────┐
           ▼                                ▼
    Amazon RDS MySQL              Amazon S3 Bucket
      Application Data        Media & Static Assets
```

---

# Infrastructure Summary

| Component | Configuration |
|-----------|---------------|
| Region | ap-south-1 (Mumbai) |
| Architecture | Production-inspired |
| Compute | Amazon EC2 |
| Web Server | Nginx |
| WSGI Server | Gunicorn |
| Framework | Django |
| Database | Amazon RDS MySQL |
| Object Storage | Amazon S3 |
| Load Balancing | Application Load Balancer |
| Scaling | Auto Scaling Group |
| DNS | Amazon Route 53 |
| SSL | AWS Certificate Manager |
| Networking | Custom VPC with Public & Private Subnets |
| Security | IAM Roles & Security Groups |
| Availability | Multi-AZ Deployment |

# Deployment Screenshots

## Network Infrastructure

| VPC Configuration | Subnets |
|-------------------|----------|
| <img src="screenshots/01-vpc-resource-map.jpg" width="450"> | <img src="screenshots/02-public-private-subnets.jpg" width="450"> |

| Route Tables | Internet Gateway |
|---------------|------------------|
| <img src="screenshots/03-route-tables.jpg" width="450"> | <img src="screenshots/04-internet-gateway.jpg" width="450"> |

---

## Security Configuration

| ALB Security Group | EC2 Security Group |
|--------------------|--------------------|
| <img src="screenshots/05-alb-security-group.jpg" width="450"> | <img src="screenshots/06-ec2-security-group.jpg" width="450"> |

| RDS Security Group | IAM Role |
|--------------------|----------|
| <img src="screenshots/07-rds-security-group.jpg" width="450"> | <img src="screenshots/10-iam-role.jpg" width="450"> |

---

## Database & Storage

| Amazon RDS | Amazon S3 |
|------------|-----------|
| <img src="screenshots/08-amazon-rds-instance.jpg" width="450"> | <img src="screenshots/09-amazon-s3-bucket.jpg" width="450"> |

---

## Compute & Scaling

| EC2 Instance | Custom AMI |
|--------------|------------|
| <img src="screenshots/11-ec2-instance.jpg" width="450"> | <img src="screenshots/12-custom-ami.jpg" width="450"> |

| Launch Template | Auto Scaling Group |
|-----------------|--------------------|
| <img src="screenshots/14-launch-template.jpg" width="450"> | <img src="screenshots/13-auto-scaling-group.jpg" width="450"> |

| Target Group | Application Load Balancer |
|--------------|---------------------------|
| <img src="screenshots/15-target-group.jpg" width="450"> | <img src="screenshots/16-application-load-balancer.jpg" width="450"> |

---

## Domain & HTTPS

| ACM SSL Certificate | Route 53 Hosted Zone |
|----------------------|----------------------|
| <img src="screenshots/17-acm-ssl-certificate.jpg" width="450"> | <img src="screenshots/18-route53-hosted-zone.jpg" width="450"> |

---

## Final Application

<p align="center">

<img src="screenshots/19-final-website-output.jpg" width="900">

</p>

---

# Challenges Faced

- Configuring Django to use Amazon RDS instead of the default SQLite database.
- Integrating Amazon S3 for media and static file storage using `django-storages` and `boto3`.
- Configuring Nginx and Gunicorn to serve the Django application reliably.
- Setting up Application Load Balancer health checks for the Django application.
- Configuring Auto Scaling while maintaining application availability.
- Setting up Route 53 and validating the ACM SSL certificate for secure HTTPS access.
- Managing Security Groups to allow only the required network traffic.

---

# Key Learnings

- Deploying production-inspired Django applications on AWS.
- Designing highly available architectures using ALB and Auto Scaling.
- Configuring Amazon RDS for scalable relational database management.
- Using Amazon S3 for scalable object storage.
- Implementing HTTPS with AWS Certificate Manager and Route 53.
- Understanding IAM Roles for secure AWS service access.
- Applying AWS networking concepts using VPC, public/private subnets, Internet Gateway, NAT Gateway, and Route Tables.

---

# Future Improvements

- Deploy the application using Docker containers.
- Automate infrastructure provisioning with Terraform.
- Implement CI/CD using GitHub Actions.
- Add CloudWatch monitoring and centralized logging.
- Use Amazon ElastiCache for application caching.
- Integrate AWS WAF for enhanced application security.

---

# Author

**Kushagra Sharma**

- GitHub: https://github.com/KushagraSharma22
- LinkedIn: https://linkedin.com/in/kushagra-sharma-416877289

---

# License

This project is licensed under the **MIT License**.

---

## ⭐ Support

If you found this project helpful, consider giving this repository a **Star ⭐**.

It motivates me to continue building production-inspired AWS and DevOps projects.