# Automation Scripting for AI Infrastructure Engineer

## Table of Contents

1. Introduction to Automation
2. Why Automation Matters
3. Automation Fundamentals
4. Linux Automation
5. File & Directory Automation
6. User Management Automation
7. Process Automation
8. Service Automation
9. Log Automation
10. Backup Automation
11. Monitoring Automation
12. Network Automation
13. API Automation
14. Database Automation
15. Cloud Automation
16. Infrastructure Automation
17. Docker Automation
18. Kubernetes Automation
19. CI/CD Automation
20. Security Automation
21. AI Infrastructure Automation
22. GPU Automation
23. MLOps Automation
24. LLMOps Automation
25. Incident Response Automation
26. Production Automation Projects
27. Hands-on Labs
28. Interview Questions

---

# 1. Introduction to Automation

## What is Automation?

Automation means using scripts and software to perform repetitive tasks automatically.

Instead of:

```text
Engineer
   |
Manual Work
   |
Server
```

Use:

```text
Script
   |
Automation
   |
100 Servers
```

---

## Benefits

- Reduce Human Errors
- Save Time
- Improve Reliability
- Increase Productivity
- Faster Operations
- Consistent Execution

---

# 2. Why Automation Matters

AI Infrastructure Teams manage:

- Kubernetes Clusters
- GPU Servers
- AI Models
- APIs
- Databases
- Monitoring Systems
- Cloud Resources

Without automation:

```text
100 Servers
100 Manual Tasks
```

With automation:

```text
1 Script
100 Servers
```

---

# 3. Automation Fundamentals

## Automation Lifecycle

```text
Task
 ↓
Script
 ↓
Testing
 ↓
Scheduling
 ↓
Monitoring
 ↓
Optimization
```

---

## Automation Languages

### Python

Best for:

- APIs
- Cloud
- Kubernetes
- AI Systems

---

### Bash

Best for:

- Linux
- Cron Jobs
- Server Automation

---

### Go

Best for:

- High Performance Tools
- Kubernetes Controllers
- Monitoring Agents

---

# 4. Linux Automation

## Disk Usage Script

```bash
#!/bin/bash

df -h
```

---

## Python Version

```python
import shutil

usage = shutil.disk_usage("/")

print(usage)
```

---

# 5. File & Directory Automation

## Create Directories

```python
import os

folders = [
    "logs",
    "backup",
    "models",
    "datasets"
]

for folder in folders:
    os.makedirs(folder, exist_ok=True)
```

---

## Find Large Files

```python
import os

for root, dirs, files in os.walk("/tmp"):
    for file in files:
        print(file)
```

---

# 6. User Management Automation

## Create Linux User

```bash
sudo useradd aiuser
```

---

## Python Automation

```python
import subprocess

subprocess.run([
    "useradd",
    "aiuser"
])
```

---

# 7. Process Automation

## Check Process

```python
import psutil

for process in psutil.process_iter():
    print(process.name())
```

---

## Kill Process

```python
import psutil

for process in psutil.process_iter():
    if process.name() == "test":
        process.kill()
```

---

# 8. Service Automation

## Check Service

```bash
systemctl status nginx
```

---

## Restart Automatically

```python
import subprocess

subprocess.run([
    "systemctl",
    "restart",
    "nginx"
])
```

---

# 9. Log Automation

## Read Logs

```python
with open("app.log") as file:
    logs = file.readlines()
```

---

## Count Errors

```python
count = 0

for line in logs:
    if "ERROR" in line:
        count += 1

print(count)
```

---

# 10. Backup Automation

## Backup Script

```python
import shutil

shutil.make_archive(
    "backup",
    "zip",
    "project"
)
```

---

## Scheduled Backup

```bash
0 2 * * * backup.sh
```

---

# 11. Monitoring Automation

## CPU Monitoring

```python
import psutil

cpu = psutil.cpu_percent()

print(cpu)
```

---

## Memory Monitoring

```python
memory = psutil.virtual_memory()

print(memory.percent)
```

---

## Disk Monitoring

```python
disk = psutil.disk_usage("/")

print(disk.percent)
```

---

# 12. Network Automation

## Ping Server

```python
import subprocess

subprocess.run([
    "ping",
    "-c",
    "4",
    "google.com"
])
```

---

## Port Scan

```python
import socket

socket.create_connection(
    ("localhost", 80)
)
```

---

# 13. API Automation

## Call API

```python
import requests

response = requests.get(
    "https://api.example.com"
)

print(response.status_code)
```

---

## Health Check API

```python
response = requests.get(
    "http://localhost:8000/health"
)
```

---

# 14. Database Automation

## PostgreSQL Connection

```python
import psycopg2

conn = psycopg2.connect(
    database="test"
)
```

---

## Backup Database

```bash
pg_dump database > backup.sql
```

---

# 15. Cloud Automation

## AWS

Install

```bash
pip install boto3
```

---

## List Buckets

```python
import boto3

s3 = boto3.client("s3")

print(s3.list_buckets())
```

---

## Start EC2

```python
ec2.start_instances(
    InstanceIds=["id"]
)
```

---

# 16. Infrastructure Automation

## Terraform Execution

```python
import subprocess

subprocess.run([
    "terraform",
    "apply",
    "-auto-approve"
])
```

---

## Ansible

```bash
ansible-playbook site.yml
```

---

# 17. Docker Automation

## List Containers

```python
import docker

client = docker.from_env()

for c in client.containers.list():
    print(c.name)
```

---

## Restart Container

```python
container.restart()
```

---

# 18. Kubernetes Automation

Install Client

```bash
pip install kubernetes
```

---

## List Pods

```python
from kubernetes import client
from kubernetes import config

config.load_kube_config()

v1 = client.CoreV1Api()

pods = v1.list_pod_for_all_namespaces()

for pod in pods.items:
    print(
      pod.metadata.name
    )
```

---

## Delete Failed Pods

```python
if pod.status.phase == "Failed":
    delete()
```

---

# 19. CI/CD Automation

## GitHub Actions

```yaml
name: Deploy

on:
 push:

jobs:
 deploy:
  runs-on: ubuntu-latest
```

---

## Jenkins

```groovy
pipeline {

 agent any

 stages {

  stage("Build") {

   steps {

    sh "docker build ."
   }
  }
 }
}
```

---

# 20. Security Automation

## Vulnerability Scan

```bash
trivy image app:latest
```

---

## Secret Detection

```bash
gitleaks detect
```

---

# 21. AI Infrastructure Automation

## AI Platform Tasks

Automate:

- Model Deployment
- Model Rollback
- Monitoring
- GPU Scheduling
- Health Checks

---

## Model Deployment

```python
deploy_model()
```

---

# 22. GPU Automation

## GPU Metrics

```bash
nvidia-smi
```

---

## Python

```python
import subprocess

subprocess.run([
    "nvidia-smi"
])
```

---

## GPU Alert

```python
if gpu_usage > 90:

    send_alert()
```

---

# 23. MLOps Automation

## Pipeline Automation

```text
Data
 ↓
Training
 ↓
Validation
 ↓
Deployment
```

---

## MLflow

```bash
mlflow server
```

---

## DVC

```bash
dvc repro
```

---

# 24. LLMOps Automation

## RAG Pipeline

```text
Documents
 ↓
Embedding
 ↓
Vector DB
 ↓
LLM
```

---

## Automated Evaluation

Tools:

- Ragas
- DeepEval
- LangSmith

---

# 25. Incident Response Automation

## Incident Lifecycle

```text
Alert
 ↓
Detection
 ↓
Investigation
 ↓
Mitigation
 ↓
Resolution
```

---

## Auto Restart

```python
if service_down:

    restart_service()
```

---

# 26. Production Automation Projects

## Project 1

Server Health Monitor

Features:

- CPU
- Memory
- Disk
- Alerts

---

## Project 2

Kubernetes Auto-Healer

Features:

- Detect Failed Pods
- Restart Pods
- Notifications

---

## Project 3

GPU Monitoring System

Features:

- GPU Usage
- Temperature
- Alerts

---

## Project 4

Cloud Cost Optimizer

Features:

- Idle Resources
- Auto Shutdown
- Cost Reports

---

## Project 5

AI Platform Automation

Features:

- Model Deployment
- Monitoring
- Rollback
- Logging

---

# 27. Hands-on Labs

## Lab 1

Build Health Monitoring Script

Requirements:

- CPU
- Memory
- Disk

---

## Lab 2

Build Log Analyzer

Requirements:

- Count Errors
- Generate Report

---

## Lab 3

Build Kubernetes Health Checker

Requirements:

- Nodes
- Pods
- Failures

---

## Lab 4

Build GPU Monitoring Tool

Requirements:

- Usage
- Memory
- Temperature

---

## Lab 5

Build AI Deployment Automation

Requirements:

- Deploy Model
- Health Check
- Rollback

---

# 28. Interview Questions

## Beginner

1. What is automation?
2. Why automate infrastructure?
3. Difference between Bash and Python?
4. What is cron?
5. What is subprocess?

---

## Intermediate

1. How do you automate Linux administration?
2. How do you monitor servers?
3. How do you automate backups?
4. How do you automate Docker?
5. How do you automate Kubernetes?

---

## Advanced AI Infrastructure Engineer

1. Design a Kubernetes Auto-Healer.
2. Design a GPU Monitoring Platform.
3. Design Infrastructure Monitoring Automation.
4. Design Automated Incident Response.
5. Design AI Model Deployment Automation.
6. Design Multi-Cloud Automation.
7. Design Enterprise Monitoring Platform.
8. Design Infrastructure Self-Healing System.
9. Design AI Platform Automation Framework.
10. Design End-to-End MLOps Automation.

---

# Production Automation Roadmap

## Level 1

- Bash
- Python
- Linux Automation

---

## Level 2

- APIs
- Databases
- Monitoring

---

## Level 3

- Docker
- Kubernetes
- Terraform

---

## Level 4

- AWS Automation
- CI/CD
- Security Automation

---

## Level 5

- AI Infrastructure Automation
- MLOps Automation
- LLMOps Automation
- Self-Healing Platforms

---

# Final Outcome

After mastering Automation Scripting:

✅ Linux Automation

✅ Cloud Automation

✅ Kubernetes Automation

✅ Docker Automation

✅ Monitoring Automation

✅ Incident Response Automation

✅ AI Infrastructure Automation

✅ GPU Cluster Automation

✅ MLOps Automation

✅ LLMOps Automation

✅ Production Engineering

✅ Platform Engineering