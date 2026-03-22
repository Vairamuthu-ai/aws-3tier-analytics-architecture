# AWS 3-Tier Web Architecture with Data Analytics Pipeline

## 📌 Project Overview
This project demonstrates a scalable and highly available cloud architecture built on AWS. It combines a 3-tier web application with a data analytics pipeline to process and visualize large datasets.

The architecture is designed for high performance, fault tolerance, and scalability using AWS managed services.

---

## 🚀 Key Features
- High availability using multiple EC2 instances
- Load balancing with Application Load Balancer
- Scalable storage using Amazon S3
- Managed database using Amazon RDS
- Real-time data analytics pipeline
- Serverless visualization using QuickSight

## 💡 Use Case
This architecture can be used for:
- E-commerce platforms
- Healthcare data analytics
- Financial reporting dashboards
- Large-scale web applications

## 🔐 Security Considerations
- Use IAM roles for access control
- Enable HTTPS via CloudFront
- Store secrets using AWS Secrets Manager

## 🏗️ Architecture Summary

### 🌐 Web Application Flow
- Users access the application via DNS routing.
- Traffic is routed through a Content Delivery Network (CDN) for low latency.
- Requests are forwarded to an Application Load Balancer.
- Load balancer distributes traffic across multiple EC2 instances.
- Backend servers interact with a managed relational database.

### 📊 Data Analytics Flow
- Data is stored in Amazon S3 (data lake).
- Data is processed using Amazon EMR.
- Insights are visualized using Amazon QuickSight.

---

## 🧩 AWS Services Used

### 🔹 Networking & Delivery
- Amazon Route 53 – DNS routing
- Amazon CloudFront – CDN

### 🔹 Compute Layer
- Application Load Balancer (ALB)
- Amazon EC2 – Web servers

### 🔹 Database Layer
- Amazon RDS (MySQL)

### 🔹 Data Analytics
- Amazon S3 – Storage (Data Lake)
- Amazon EMR – Data processing
- Amazon QuickSight – Visualization

---

## 🔁 Architecture Diagram
![Architecture Diagram](AWS%203%20tier%20Architecture%20with%20Data%20Analytics.drawio.png)


---

## 👨‍💻 Author
Vairamuthu Manikandan
