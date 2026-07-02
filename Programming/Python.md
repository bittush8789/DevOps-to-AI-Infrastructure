# Python for AI Infrastructure Engineer

## Table of Contents

1. Introduction to Python
2. Python Fundamentals
3. Data Types
4. Operators
5. Conditional Statements
6. Loops
7. Functions
8. Modules & Packages
9. Exception Handling
10. File Handling
11. Object-Oriented Programming
12. Virtual Environments
13. Logging
14. Configuration Management
15. Linux Automation
16. Process Automation
17. API Development
18. REST APIs
19. Database Operations
20. Multithreading
21. Multiprocessing
22. Async Programming
23. Infrastructure Automation
24. Cloud Automation
25. Docker Automation
26. Kubernetes Automation
27. Monitoring Automation
28. AI Infrastructure Use Cases
29. Production Scripts
30. Hands-on Labs
31. Interview Questions

---

# 1. Introduction to Python

## Why Python for AI Infrastructure?

Python is widely used because it is:

- Easy to Learn
- Cross Platform
- Powerful Libraries
- Cloud Native
- Kubernetes Friendly
- Excellent for Automation

---

## AI Infrastructure Use Cases

- Infrastructure Automation
- Kubernetes Operations
- Monitoring Systems
- Log Analysis
- Cloud Automation
- GPU Monitoring
- CI/CD Pipelines
- AI Platform Development
- MLOps Pipelines
- LLMOps Platforms

---

# 2. Python Fundamentals

## Hello World

```python
print("Hello AI Infrastructure Engineer")
```

---

## Variables

```python
name = "Bittu"
experience = 2
salary = 250000

print(name)
```

---

## Variable Types

```python
name = "Bittu"
age = 24
salary = 250000.50
is_engineer = True
```

---

## Practice Task

Print your details.

### Solution

```python
name = "Bittu"
role = "AI Infrastructure Engineer"

print(name)
print(role)
```

---

# 3. Data Types

## String

```python
name = "OpenAI"
```

---

## Integer

```python
count = 100
```

---

## Float

```python
accuracy = 99.5
```

---

## Boolean

```python
healthy = True
```

---

## List

```python
servers = ["server1", "server2", "server3"]
```

---

## Tuple

```python
ports = (80, 443)
```

---

## Dictionary

```python
server = {
    "name": "server1",
    "ip": "10.0.0.1"
}
```

---

## Set

```python
unique_ips = {"10.0.0.1", "10.0.0.2"}
```

---

# 4. Operators

## Arithmetic

```python
a = 10
b = 5

print(a+b)
print(a-b)
print(a*b)
print(a/b)
```

---

## Comparison

```python
print(a > b)
print(a < b)
print(a == b)
```

---

## Logical

```python
print(True and False)
print(True or False)
```

---

# 5. Conditional Statements

## If

```python
cpu = 90

if cpu > 80:
    print("High CPU Usage")
```

---

## If Else

```python
cpu = 70

if cpu > 80:
    print("Alert")
else:
    print("Healthy")
```

---

## If Elif Else

```python
cpu = 85

if cpu > 90:
    print("Critical")
elif cpu > 80:
    print("Warning")
else:
    print("Normal")
```

---

# 6. Loops

## For Loop

```python
servers = ["web1", "web2", "web3"]

for server in servers:
    print(server)
```

---

## While Loop

```python
count = 1

while count <= 5:
    print(count)
    count += 1
```

---

# 7. Functions

## Function Example

```python
def greet():
    print("Welcome")
```

Call:

```python
greet()
```

---

## Function with Arguments

```python
def health_check(cpu):
    print(cpu)

health_check(85)
```

---

## Return Value

```python
def add(a, b):
    return a + b

result = add(5, 10)
```

---

# 8. Modules & Packages

## Import Module

```python
import os

print(os.getcwd())
```

---

## Math Module

```python
import math

print(math.sqrt(16))
```

---

## Create Custom Module

utils.py

```python
def greet():
    print("Hello")
```

main.py

```python
import utils

utils.greet()
```

---

# 9. Exception Handling

## Basic Example

```python
try:
    num = 10 / 0
except Exception as e:
    print(e)
```

---

## Real Example

```python
try:
    file = open("data.txt")
except FileNotFoundError:
    print("File Missing")
```

---

# 10. File Handling

## Read File

```python
with open("data.txt") as file:
    print(file.read())
```

---

## Write File

```python
with open("log.txt", "w") as file:
    file.write("Application Started")
```

---

## Append File

```python
with open("log.txt", "a") as file:
    file.write("New Entry")
```

---

# 11. Object-Oriented Programming

## Class

```python
class Server:
    pass
```

---

## Constructor

```python
class Server:

    def __init__(self, name):
        self.name = name
```

---

## Object

```python
server = Server("web01")
```

---

## Method

```python
class Server:

    def __init__(self, name):
        self.name = name

    def info(self):
        print(self.name)
```

---

# 12. Virtual Environments

## Create

```bash
python -m venv venv
```

---

## Activate Linux

```bash
source venv/bin/activate
```

---

## Install Packages

```bash
pip install requests
```

---

# 13. Logging

## Logging Example

```python
import logging

logging.basicConfig(level=logging.INFO)

logging.info("Application Started")
```

---

## Save Logs

```python
logging.basicConfig(
    filename="app.log",
    level=logging.INFO
)
```

---

# 14. Configuration Management

config.json

```json
{
  "host":"localhost",
  "port":5432
}
```

---

Read Config

```python
import json

with open("config.json") as file:
    config = json.load(file)

print(config)
```

---

# 15. Linux Automation

## Run Commands

```python
import os

os.system("df -h")
```

---

## Using subprocess

```python
import subprocess

subprocess.run(["df", "-h"])
```

---

## Get Disk Usage

```python
import shutil

disk = shutil.disk_usage("/")
print(disk)
```

---

# 16. Process Automation

## List Processes

```python
import psutil

for process in psutil.process_iter():
    print(process.name())
```

---

## CPU Usage

```python
import psutil

print(psutil.cpu_percent())
```

---

## Memory Usage

```python
print(psutil.virtual_memory())
```

---

# 17. API Development

## FastAPI

Install

```bash
pip install fastapi uvicorn
```

---

app.py

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def home():
    return {"message":"Hello"}
```

Run

```bash
uvicorn app:app --reload
```

---

# 18. REST APIs

## Requests Library

```python
import requests

response = requests.get(
    "https://api.github.com"
)

print(response.status_code)
```

---

# 19. Database Operations

## SQLite

```python
import sqlite3

conn = sqlite3.connect("db.sqlite")

cursor = conn.cursor()
```

---

Create Table

```python
cursor.execute("""
CREATE TABLE users(
id INTEGER PRIMARY KEY,
name TEXT
)
""")
```

---

# 20. Multithreading

```python
import threading

def worker():
    print("Running")

thread = threading.Thread(target=worker)

thread.start()
```

---

# 21. Multiprocessing

```python
from multiprocessing import Process

def worker():
    print("Process Running")

p = Process(target=worker)

p.start()
```

---

# 22. Async Programming

```python
import asyncio

async def hello():
    print("Hello")

asyncio.run(hello())
```

---

# 23. Infrastructure Automation

## Health Check Script

```python
import psutil

cpu = psutil.cpu_percent()

memory = psutil.virtual_memory().percent

disk = psutil.disk_usage("/").percent

print(cpu)
print(memory)
print(disk)
```

---

# 24. Cloud Automation

## AWS Boto3

Install

```bash
pip install boto3
```

---

List S3 Buckets

```python
import boto3

s3 = boto3.client("s3")

print(s3.list_buckets())
```

---

# 25. Docker Automation

Install

```bash
pip install docker
```

---

List Containers

```python
import docker

client = docker.from_env()

for c in client.containers.list():
    print(c.name)
```

---

# 26. Kubernetes Automation

Install

```bash
pip install kubernetes
```

---

List Pods

```python
from kubernetes import client, config

config.load_kube_config()

v1 = client.CoreV1Api()

pods = v1.list_pod_for_all_namespaces()

for pod in pods.items:
    print(pod.metadata.name)
```

---

# 27. Monitoring Automation

## Server Health Monitor

```python
import psutil

if psutil.cpu_percent() > 80:
    print("Alert")
```

---

# 28. AI Infrastructure Use Cases

## GPU Monitoring

```python
import subprocess

subprocess.run(["nvidia-smi"])
```

---

## Check CUDA

```python
import subprocess

subprocess.run(["nvcc", "--version"])
```

---

## Check Kubernetes Cluster

```python
import subprocess

subprocess.run(["kubectl", "get", "nodes"])
```

---

# 29. Production Scripts

## Disk Monitor

```python
import psutil

disk = psutil.disk_usage("/")

if disk.percent > 80:
    print("Disk Alert")
```

---

## Memory Monitor

```python
memory = psutil.virtual_memory()

if memory.percent > 80:
    print("Memory Alert")
```

---

## CPU Monitor

```python
cpu = psutil.cpu_percent()

if cpu > 80:
    print("CPU Alert")
```

---

# 30. Hands-on Labs

## Lab 1

Build Server Health Checker

Requirements:

- CPU Usage
- Memory Usage
- Disk Usage

---

## Lab 2

Build Log Analyzer

Requirements:

- Read Logs
- Count Errors
- Generate Report

---

## Lab 3

Build Kubernetes Health Checker

Requirements:

- Node Status
- Pod Status
- Failed Pods

---

## Lab 4

Build GPU Monitoring Tool

Requirements:

- GPU Usage
- Memory Usage
- Temperature

---

## Lab 5

Build Infrastructure Dashboard API

Requirements:

- FastAPI
- Health Endpoint
- Metrics Endpoint

---

# 31. Interview Questions

## Beginner

1. What is Python?
2. What are Lists?
3. What are Dictionaries?
4. Difference between List and Tuple?
5. What is a Function?
6. What is OOP?
7. What is Exception Handling?
8. What is a Module?
9. What is pip?
10. What is Virtual Environment?

---

## Intermediate

1. Explain Multithreading.
2. Explain Multiprocessing.
3. What is AsyncIO?
4. What is FastAPI?
5. How do you call REST APIs?
6. What is JSON?
7. Explain Logging.
8. Explain File Handling.
9. Explain Inheritance.
10. Explain Encapsulation.

---

## Advanced AI Infrastructure Engineer Questions

1. How would you automate Linux administration using Python?
2. How would you monitor 1000 servers?
3. How would you build a Kubernetes automation tool?
4. How would you automate cloud provisioning?
5. How would you monitor GPU clusters?
6. How would you build an infrastructure health dashboard?
7. How would you automate incident response?
8. How would you design a monitoring platform?
9. How would you automate AI model deployments?
10. How would you build an AI Infrastructure Platform?

---

# Final Outcome

After mastering Python for AI Infrastructure Engineering:

✅ Linux Automation

✅ Cloud Automation

✅ Kubernetes Automation

✅ Docker Automation

✅ Monitoring Systems

✅ API Development

✅ Infrastructure Tooling

✅ AI Platform Development

✅ MLOps Automation

✅ Production Engineering

✅ SRE Automation

✅ AI Infrastructure Operations