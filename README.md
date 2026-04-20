# aws-projects

# 🔐 Connect Two EC2 Instances Using SSH (Bastion Host / Jump Server)

## 📌 Overview

This project demonstrates how to securely connect to a **private EC2 instance** using a **Bastion Host (Jump Server)** via SSH. This is a common architecture used in cloud environments to enhance security by restricting direct access to private servers.

---

## 🧱 Architecture Diagram

```
                🌐 Internet
                    |
                    |
            ┌──────────────────┐
            │  Bastion Host    │
            │  (Public EC2)    │
            │  Public IP       │
            └────────┬─────────┘
                     |
                     | SSH Connection
                     |
            ┌────────▼─────────┐
            │ Private EC2      │
            │ No Public IP     │
            │ (Application)    │
            └──────────────────┘
```

---

## ⚙️ Prerequisites

* AWS Account
* 2 EC2 Instances:

  * 1 Public Instance (Bastion Host)
  * 1 Private Instance
* Key Pair (.pem file)
* Basic knowledge of Linux & SSH

---

## 🚀 Step-by-Step Setup

### 1️⃣ Launch EC2 Instances

#### Bastion Host (Public Instance)

* Enable **Auto-assign Public IP**
* Security Group:

  * Allow SSH (Port 22) from your IP

#### Private EC2 Instance

* Disable Public IP
* Security Group:

  * Allow SSH (Port 22) **only from Bastion Host security group**

---

### 2️⃣ Connect to Bastion Host

```bash
ssh -i your-key.pem ec2-user@<Bastion-Public-IP>
```

---

### 3️⃣ Transfer Key to Bastion Host

```bash
scp -i your-key.pem your-key.pem ec2-user@<Bastion-Public-IP>:/home/ec2-user/
```

Then SSH into Bastion and set permission:

```bash
chmod 400 your-key.pem
```

---

### 4️⃣ Connect to Private EC2 from Bastion

```bash
ssh -i your-key.pem ec2-user@<Private-IP>
```

---

## 🔐 Security Best Practices

* Never expose private EC2 directly to the internet
* Restrict SSH access using security groups
* Use Bastion Host as a secure entry point
* Rotate keys regularly
* Consider using IAM roles and Session Manager for advanced setups

---

## ✅ Outcome

* Successfully connected to a **private EC2 instance**
* Implemented secure access using a **Bastion Host**
* Understood real-world cloud security architecture

---

## 📚 Use Cases

* Production environments
* Secure backend server access
* Enterprise cloud infrastructure


