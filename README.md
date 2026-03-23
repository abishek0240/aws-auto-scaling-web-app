#  AWS Auto Scaling Web Application

Highly available web app using AWS Load Balancer and Auto Scaling

---

## 📌 Description
This project demonstrates the deployment of a highly available and scalable web application using AWS services.

---

## Architecture
User → DNS → Load Balancer → Target Group → Auto Scaling Group → EC2 Instances

---

## ⚙️ Technologies Used
- AWS EC2  
- Application Load Balancer (ALB)  
- Auto Scaling Group (ASG)  
- Launch Template  
- Apache Web Server  
- Linux  

---

##  Features
- Load balancing across multiple EC2 instances  
- Automatic scaling based on CPU utilization  
- Health checks for fault tolerance  
- Multi-Availability Zone deployment  

---

##  How It Works
- User accesses the application via Load Balancer DNS  
- Load Balancer distributes traffic across EC2 instances  
- Auto Scaling automatically launches new instances during high load  
- Unhealthy instances are automatically replaced  

---

##  💻 User Data Script
```bash
#!/bin/bash
sudo apt update -y
sudo apt install apache2 -y
echo "<h1>Auto Scaling Server</h1>" > /var/www/html/index.html
sudo systemctl start apache2
sudo systemctl enable apache2
```
---

##   Screenshot
Running EC2 
<img width="1920" height="1020" alt="Screenshot 2026-03-23 151929" src="https://github.com/user-attachments/assets/0b3f0b2b-4ede-4141-b641-8c045df4605b" />

Load Balancer
<img width="1920" height="1020" alt="Screenshot 2026-03-23 152107" src="https://github.com/user-attachments/assets/5013173a-03d5-4087-a480-a1a016b83089" />


Target Group (healthy) 
<img width="1920" height="1020" alt="Screenshot 2026-03-23 152202" src="https://github.com/user-attachments/assets/c1942acd-02ca-43ea-97a7-9df1cb4417b5" />


Auto Scaling Group
<img width="1920" height="1020" alt="Screenshot 2026-03-23 152235" src="https://github.com/user-attachments/assets/d182955a-7149-4e77-8417-251f55ba0a8f" />








