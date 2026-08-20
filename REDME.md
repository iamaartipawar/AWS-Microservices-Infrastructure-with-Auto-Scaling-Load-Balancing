# ☁️ AWS Microservices Infrastructure with Auto Scaling & Load Balancing

## 📌 Project Overview

This project demonstrates the deployment of a scalable microservices infrastructure on AWS using Auto Scaling and Load Balancing. The architecture is designed to provide high availability, fault tolerance, and automatic scaling based on workload demands.

The infrastructure distributes traffic across multiple EC2 instances running different microservices while ensuring reliability and improved performance.

---
🏗️ Architecture Diagram

<p align="center">
  <img src="images/Architec.png" width="700">
</p>

---

## 🛠️ Technologies Used

☁️ AWS EC2

📈 AWS Auto Scaling

⚖️ AWS Application Load Balancer

🌐 AWS VPC

📄 Launch Templates

🔒 Security Groups

🐧 Linux Server
---

## Implementation Steps

### 1️⃣ Create Launch Templates

- Configure EC2 instance setting
- Add required user data script
- Define security configurations

<p align="center">
  <img src="images/1.png" width="700">
</p>

---

<p align="center">
  <img src="images/2.png" width="700">
</p>

---

<p align="center">
  <img src="images/3.png" width="700">
</p>

---

<p align="center">
  <img src="images/4.png" width="700">
</p>

---

<p align="center">
  <img src="images/5.png" width="700">
</p>

---

<p align="center">
  <img src="images/6.png" width="700">
</p>

---

<p align="center">
  <img src="images/7.png" width="700">
</p>

---

<p align="center">
  <img src="images/8.png" width="700">
</p>

---

<p align="center">
  <img src="images/9.png" width="700">
</p>

---

<p align="center">
  <img src="images/10.png" width="700">
</p>

---

<p align="center">
  <img src="images/11.png" width="700">
</p>

---

<p align="center">
  <img src="images/12.png" width="700">
</p>

---

<p align="center">
  <img src="images/13.png" width="700">
</p>

---

<p align="center">
  <img src="images/14.png" width="700">
</p>

---

<p align="center">
  <img src="images/15.png" width="700">
</p>

---

<p align="center">
  <img src="images/16.png" width="700">
</p>

---

<p align="center">
  <img src="images/17.png" width="700">
</p>

---

<p align="center">
  <img src="images/18.png" width="700">
</p>

---

<p align="center">
  <img src="images/19.png" width="700">
</p>

---

### 2️⃣ Create Auto Scaling Group

- Attach Launch Template
- Configure minimum, maximum, and desired capacity
- Enable automatic scaling based on workload


<p align="center">
  <img src="images/21.png" width="700">
</p>

---

<p align="center">
  <img src="images/22.png" width="700">
</p>

---

<p align="center">
  <img src="images/23.png" width="700">
</p>

---

<p align="center">
  <img src="images/24.png" width="700">
</p>

---

<p align="center">
  <img src="images/25.png" width="700">
</p>

---

<p align="center">
  <img src="images/26.png" width="700">
</p>

---

<p align="center">
  <img src="images/27.png" width="700">
</p>

---

<p align="center">
  <img src="images/28.png" width="700">
</p>

---

<p align="center">
  <img src="images/29.png" width="700">
</p>

---

<p align="center">
  <img src="images/30.png" width="700">
</p>

---

<p align="center">
  <img src="images/31.png" width="700">
</p>

---

<p align="center">
  <img src="images/32.png" width="700">
</p>

---

<p align="center">
  <img src="images/33.png" width="700">
</p>

---

<p align="center">
  <img src="images/34.png" width="700">
</p>

---

<p align="center">
  <img src="images/35.png" width="700">
</p>

---

<p align="center">
  <img src="images/36.png" width="700">
</p>

---

<p align="center">
  <img src="images/37.png" width="700">
</p>

---

<p align="center">
  <img src="images/38.png" width="700">
</p>

---

<p align="center">
  <img src="images/39.png" width="700">
</p>

---

<p align="center">
  <img src="images/40.png" width="700">
</p>

---

<p align="center">
  <img src="images/41.png" width="700">
</p>

---

<p align="center">
  <img src="images/42.png" width="700">
</p>

---

<p align="center">
  <img src="images/43.png" width="700">
</p>

---

<p align="center">
  <img src="images/44.png" width="700">
</p>

---

<p align="center">
  <img src="images/45.png" width="700">
</p>

---

<p align="center">
  <img src="images/46.png" width="700">
</p>

---

<p align="center">
  <img src="images/47.png" width="700">
</p>

---

<p align="center">
  <img src="images/48.png" width="700">
</p>

---

<p align="center">
  <img src="images/49.png" width="700">
</p>

---

<p align="center">
  <img src="images/50.png" width="700">
</p>

---

<p align="center">
  <img src="images/51.png" width="700">
</p>

---

<p align="center">
  <img src="images/52.png" width="700">
</p>

---

<p align="center">
  <img src="images/53.png" width="700">
</p>

---

<p align="center">
  <img src="images/54.png" width="700">
</p>

---

<p align="center">
  <img src="images/55.png" width="700">
</p>

---

<p align="center">
  <img src="images/56.png" width="700">
</p>

---
### 4️⃣ Create Target Groups

- Register EC2 instances
- Configure health checks

<p align="center">
  <img src="images/58.png" width="700">
</p>

---

<p align="center">
  <img src="images/59.png" width="700">
</p>

---

<p align="center">
  <img src="images/60.png" width="700">
</p>

---

<p align="center">
  <img src="images/61.png" width="700">
</p>

---

<p align="center">
  <img src="images/62.png" width="700">
</p>

---

<p align="center">
  <img src="images/63.png" width="700">
</p>

---

<p align="center">
  <img src="images/64.png" width="700">
</p>

---

<p align="center">
  <img src="images/65.png" width="700">
</p>

---

<p align="center">
  <img src="images/66.png" width="700">
</p>

---

<p align="center">
  <img src="images/67.png" width="700">
</p>

---

<p align="center">
  <img src="images/68.png" width="700">
</p>

---

<p align="center">
  <img src="images/69.png" width="700">
</p>

---

<p align="center">
  <img src="images/70.png" width="700">
</p>

---

<p align="center">
  <img src="images/71.png" width="700">
</p>

---

<p align="center">
  <img src="images/72.png" width="700">
</p>

---

<p align="center">
  <img src="images/73.png" width="700">
</p>

---

<p align="center">
  <img src="images/74.png" width="700">
</p>

---



<p align="center">
  <img src="images/75.png" width="700">
</p>

---



<p align="center">
  <img src="images/76.png" width="700">
</p>

---

<p align="center">
  <img src="images/77.png" width="700">
</p>

---

<p align="center">
  <img src="images/78.png" width="700">
</p>

---

<p align="center">
  <img src="images/79.png" width="700">
</p>

---

<p align="center">
  <img src="images/80.png" width="700">
</p>

---

<p align="center">
  <img src="images/81.png" width="700">
</p>

---

<p align="center">
  <img src="images/82.png" width="700">
</p>

---

<p align="center">
  <img src="images/83.png" width="700">
</p>

---

<p align="center">
  <img src="images/84.png" width="700">
</p>

---

<p align="center">
  <img src="images/85.png" width="700">
</p>

---

<p align="center">
  <img src="images/86.png" width="700">
</p>

---

<p align="center">
  <img src="images/87.png" width="700">
</p>

---

### 3️⃣ Configure Load Balancer

- Create Application Load Balancer
- Configure listeners and routing rules

<p align="center">
  <img src="images/89.png" width="700">
</p>

---

<p align="center">
  <img src="images/92.png" width="700">
</p>

---

<p align="center">
  <img src="images/93.png" width="700">
</p>

---


<p align="center">
  <img src="images/95.png" width="700">
</p>

---

<p align="center">
  <img src="images/96.png" width="700">
</p>

---

<p align="center">
  <img src="images/97.png" width="700">
</p>

---

<p align="center">
  <img src="images/101.png" width="700">
</p>

---

<p align="center">
  <img src="images/102.png" width="700">
</p>

---

<p align="center">
  <img src="images/107.png" width="700">
</p>

---


<p align="center">
  <img src="images/109.png" width="700">
</p>

---

<p align="center">
  <img src="images/110.png" width="700">
</p>

---

<p align="center">
  <img src="images/111.png" width="700">
</p>

---

<p align="center">
  <img src="images/112.png" width="700">
</p>

---

## 📈 Auto Scaling Benefits

- Automatically adds instances during high traffic

- Reduces infrastructure cost during low traffic

- Improves availability and reliability


## 🎓 Learning Outcomes

- Hands-on experience with AWS Infrastructure

- Understanding of Auto Scaling Concepts

- Load Balancer Configuration

- Microservices Deployment Strategy

- High Availability Architecture Design

## 🔮 Future Improvements

- Add Monitoring using CloudWatch

- Implement CI/CD Pipeline

- Add Database Layer

- Containerize Services using Docker









