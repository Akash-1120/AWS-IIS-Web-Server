# 🚀 AWS IIS Web Server on Windows EC2

Deploy a static website on an AWS Windows EC2 instance using Internet Information Services (IIS).

---

## 📖 Project Overview

This project demonstrates how to host a static website on a Windows EC2 instance using IIS Web Server.

The website is deployed by placing the `index.html` file inside the IIS web root directory:

```
C:\inetpub\wwwroot
```

Once deployed, the website is accessible using the EC2 instance's Public IP address.

---

## 🛠️ Technologies Used

- AWS EC2 (Windows Server)
- IIS (Internet Information Services)
- Windows Server
- RDP (Remote Desktop Protocol)
- HTML
- Git & GitHub

---

## 📁 Project Structure

```
AWS-IIS-Web-Server/
│
├── screenshots/
│   ├── 01-launch-ec2.png
│   ├── 02-rdp-connection.png
│   ├── 03-install-iis.png
│   ├── 04-wwwroot-folder.png
│   ├── 05-index-html.png
│   └── 06-website-output.png
│
├── website/
│   └── index.html
│
├── architecture.png
│
└── README.md
```

---

## 🏗️ Architecture

```
Developer
      │
      │
      ▼
GitHub Repository
      │
      ▼
Windows EC2 Instance
      │
      ▼
IIS Web Server
      │
      ▼
C:\inetpub\wwwroot
      │
      ▼
Website
      │
      ▼
Browser (Public IP)
```

---

## 🚀 Deployment Steps

### 1. Launch Windows EC2 Instance

- Launch a Windows Server EC2 instance.
- Configure the Security Group:
  - Port **3389** (RDP)
  - Port **80** (HTTP)

---

### 2. Connect to Windows Server

- Download the RDP file.
- Decrypt the Administrator password.
- Connect to the EC2 instance using Remote Desktop.

---

### 3. Install IIS

Open

```
Server Manager
```

↓

```
Add Roles and Features
```

↓

```
Web Server (IIS)
```

↓

```
Install
```

---

### 4. Navigate to IIS Web Root

Open File Explorer.

Go to

```
C:\inetpub\wwwroot
```

Delete the default IIS files.

---

### 5. Deploy Website

Copy

```
website/index.html
```

into

```
C:\inetpub\wwwroot
```

---

### 6. Verify Deployment

Open a browser and visit

```
http://<EC2-Public-IP>
```

Your website should be displayed successfully.

---

## 📷 Screenshots

### EC2 Instance

![EC2](screenshots/01-launch-ec2.png)

### RDP Connection

![RDP](screenshots/02-rdp-connection.png)

### IIS Installation

![IIS](screenshots/03-install-iis.png)

### Website Output

![Output](screenshots/06-website-output.png)

---

## 📌 Learning Outcomes

- Launching a Windows EC2 instance
- Connecting through Remote Desktop (RDP)
- Installing IIS Web Server
- Hosting a static website on Windows
- Configuring AWS Security Groups
- Accessing the website using the EC2 Public IP

---

## 👨‍💻 Author

**Akash Yadav**

- GitHub: https://github.com/akash-1120
- LinkedIn: https://linkedin.com/in/akash-yadav-67267124a/