# Bash Scripting for AI Infrastructure Engineer

## Table of Contents

1. Introduction to Bash
2. Bash Fundamentals
3. Variables
4. User Input
5. Operators
6. Conditional Statements
7. Loops
8. Functions
9. Arrays
10. String Manipulation
11. File Operations
12. Process Management
13. System Monitoring
14. Log Analysis
15. Networking Automation
16. Cron Jobs
17. Linux Administration Automation
18. Docker Automation
19. Kubernetes Automation
20. Cloud Automation
21. Backup Automation
22. Security Automation
23. AI Infrastructure Use Cases
24. Production Scripts
25. Hands-on Labs
26. Interview Questions

---

# 1. Introduction to Bash

## What is Bash?

Bash (Bourne Again Shell) is a command-line interpreter used to:

- Automate Linux Tasks
- Manage Servers
- Deploy Applications
- Monitor Infrastructure
- Manage Kubernetes Clusters
- Automate AI Platforms

---

## Why Bash for AI Infrastructure?

AI Infrastructure Engineers use Bash for:

- GPU Server Management
- Kubernetes Operations
- Model Deployment Automation
- Infrastructure Monitoring
- Log Analysis
- Incident Response
- CI/CD Automation

---

# 2. Bash Fundamentals

## First Script

Create file:

```bash
nano hello.sh
```

Script:

```bash
#!/bin/bash

echo "Hello AI Infrastructure Engineer"
```

Run:

```bash
chmod +x hello.sh
./hello.sh
```

---

## Comments

```bash
# Single line comment
```

---

## Print Output

```bash
echo "Hello World"
```

---

# 3. Variables

## Create Variables

```bash
NAME="Bittu"

echo $NAME
```

---

## System Variables

```bash
echo $HOME
echo $USER
echo $HOSTNAME
```

---

## Command Output

```bash
DATE=$(date)

echo $DATE
```

---

## Practice

```bash
SERVER=$(hostname)

echo "Server Name: $SERVER"
```

---

# 4. User Input

## Read Input

```bash
read -p "Enter Name: " NAME

echo $NAME
```

---

## Practice

```bash
read -p "Enter Environment: " ENV

echo "Deploying to $ENV"
```

---

# 5. Operators

## Arithmetic

```bash
a=10
b=5

echo $((a+b))
echo $((a-b))
echo $((a*b))
echo $((a/b))
```

---

## Comparison

```bash
if [ 10 -gt 5 ]
then
 echo "True"
fi
```

---

## Logical

```bash
if [ 10 -gt 5 ] && [ 20 -gt 10 ]
then
 echo "Valid"
fi
```

---

# 6. Conditional Statements

## If

```bash
CPU=90

if [ $CPU -gt 80 ]
then
 echo "High CPU"
fi
```

---

## If Else

```bash
CPU=70

if [ $CPU -gt 80 ]
then
 echo "Alert"
else
 echo "Healthy"
fi
```

---

## If Elif

```bash
CPU=85

if [ $CPU -gt 90 ]
then
 echo "Critical"
elif [ $CPU -gt 80 ]
then
 echo "Warning"
else
 echo "Normal"
fi
```

---

# 7. Loops

## For Loop

```bash
for i in {1..5}
do
 echo $i
done
```

---

## Loop Through Servers

```bash
for server in web1 web2 web3
do
 echo $server
done
```

---

## While Loop

```bash
count=1

while [ $count -le 5 ]
do
 echo $count
 ((count++))
done
```

---

# 8. Functions

## Function Example

```bash
greet() {
 echo "Welcome"
}

greet
```

---

## Function with Arguments

```bash
health_check() {
 echo $1
}

health_check "Healthy"
```

---

# 9. Arrays

## Create Array

```bash
SERVERS=("web1" "web2" "web3")
```

---

## Access Elements

```bash
echo ${SERVERS[0]}
```

---

## Loop Array

```bash
for server in "${SERVERS[@]}"
do
 echo $server
done
```

---

# 10. String Manipulation

## Length

```bash
NAME="OpenAI"

echo ${#NAME}
```

---

## Replace

```bash
TEXT="AI Infrastructure"

echo ${TEXT/AI/ML}
```

---

# 11. File Operations

## Create File

```bash
touch file.txt
```

---

## Check File Exists

```bash
if [ -f file.txt ]
then
 echo "Exists"
fi
```

---

## Read File

```bash
cat file.txt
```

---

## Delete File

```bash
rm file.txt
```

---

# 12. Process Management

## View Processes

```bash
ps aux
```

---

## Search Process

```bash
ps aux | grep nginx
```

---

## Kill Process

```bash
kill PID
```

---

## Force Kill

```bash
kill -9 PID
```

---

# 13. System Monitoring

## CPU Usage

```bash
top
```

---

## Memory Usage

```bash
free -h
```

---

## Disk Usage

```bash
df -h
```

---

## System Load

```bash
uptime
```

---

# 14. Log Analysis

## View Logs

```bash
cat app.log
```

---

## Live Logs

```bash
tail -f app.log
```

---

## Error Search

```bash
grep ERROR app.log
```

---

## Count Errors

```bash
grep ERROR app.log | wc -l
```

---

# 15. Networking Automation

## Ping

```bash
ping google.com
```

---

## Check Open Ports

```bash
ss -tulpn
```

---

## DNS Lookup

```bash
nslookup google.com
```

---

## HTTP Check

```bash
curl google.com
```

---

# 16. Cron Jobs

## Open Cron

```bash
crontab -e
```

---

## Every Minute

```bash
* * * * * /home/script.sh
```

---

## Daily Backup

```bash
0 2 * * * /home/backup.sh
```

---

# 17. Linux Administration Automation

## User Creation

```bash
sudo useradd devops
```

---

## Add Password

```bash
sudo passwd devops
```

---

## Create Directory

```bash
mkdir project
```

---

## Create Multiple Directories

```bash
mkdir logs backups scripts
```

---

# 18. Docker Automation

## List Containers

```bash
docker ps
```

---

## Start Container

```bash
docker start container_name
```

---

## Stop Container

```bash
docker stop container_name
```

---

## Cleanup

```bash
docker system prune -f
```

---

# 19. Kubernetes Automation

## Cluster Nodes

```bash
kubectl get nodes
```

---

## Pods

```bash
kubectl get pods -A
```

---

## Services

```bash
kubectl get svc
```

---

## Restart Deployment

```bash
kubectl rollout restart deployment app
```

---

# 20. Cloud Automation

## AWS CLI

List Buckets

```bash
aws s3 ls
```

---

## List EC2

```bash
aws ec2 describe-instances
```

---

# 21. Backup Automation

## Backup Directory

```bash
tar -czvf backup.tar.gz /data
```

---

## Restore

```bash
tar -xzvf backup.tar.gz
```

---

## Rsync

```bash
rsync -av source/ backup/
```

---

# 22. Security Automation

## Check Failed Logins

```bash
grep "Failed password" /var/log/auth.log
```

---

## Check Open Ports

```bash
netstat -tulpn
```

---

## File Permissions

```bash
chmod 600 secrets.txt
```

---

# 23. AI Infrastructure Use Cases

## GPU Monitoring

```bash
nvidia-smi
```

---

## Continuous GPU Monitoring

```bash
watch -n 1 nvidia-smi
```

---

## Check CUDA

```bash
nvcc --version
```

---

## Check Kubernetes Health

```bash
kubectl get nodes
kubectl get pods -A
```

---

## Model Server Health Check

```bash
curl localhost:8000/health
```

---

# 24. Production Scripts

## Server Health Check Script

```bash
#!/bin/bash

echo "Hostname:"
hostname

echo "CPU:"
top -bn1 | head

echo "Memory:"
free -h

echo "Disk:"
df -h
```

---

## Disk Usage Alert

```bash
#!/bin/bash

usage=$(df / | tail -1 | awk '{print $5}' | sed 's/%//')

if [ $usage -gt 80 ]
then
 echo "Disk Alert"
fi
```

---

## Service Health Check

```bash
#!/bin/bash

systemctl is-active nginx
```

---

## Kubernetes Health Check

```bash
#!/bin/bash

kubectl get nodes

kubectl get pods -A
```

---

# 25. Hands-on Labs

## Lab 1

Create AI Infrastructure Project Structure

Requirements:

- logs
- backups
- scripts
- models

Solution:

```bash
mkdir logs backups scripts models
```

---

## Lab 2

Build CPU Monitoring Script

Requirements:

- CPU Usage
- Memory Usage
- Disk Usage

---

## Lab 3

Build Kubernetes Health Checker

Requirements:

- Node Status
- Pod Status
- Failed Pods

---

## Lab 4

Build GPU Monitoring Script

Requirements:

- GPU Usage
- Memory Usage
- Temperature

---

## Lab 5

Build Automated Backup System

Requirements:

- Compress Files
- Store Backups
- Verify Success

---

# 26. Interview Questions

## Beginner

1. What is Bash?
2. Difference between Bash and Shell?
3. What is Shebang?
4. How do you create variables?
5. What is chmod?
6. What is grep?
7. What is awk?
8. What is sed?
9. What is cron?
10. What is a process?

---

## Intermediate

1. Difference between $@ and $*?
2. What is exit code?
3. Explain pipes.
4. Explain redirection.
5. Explain command substitution.
6. Difference between cron and systemd timer?
7. Explain grep, awk, sed together.
8. How do you debug Bash scripts?
9. Explain arrays.
10. Explain functions.

---

## Advanced AI Infrastructure Engineer Questions

1. How would you automate server health checks?
2. How would you monitor GPU servers?
3. How would you automate Kubernetes operations?
4. How would you automate Docker cleanup?
5. How would you build backup automation?
6. How would you automate cloud infrastructure?
7. How would you monitor AI model servers?
8. How would you automate incident response?
9. How would you build cluster health monitoring?
10. How would you design Bash automation for AI Infrastructure?

---

# Real-World Bash Projects for AI Infrastructure Engineer

### Project 1: Server Health Monitoring System

Features:

- CPU Monitoring
- Memory Monitoring
- Disk Monitoring
- Alerts

---

### Project 2: Kubernetes Health Dashboard

Features:

- Node Health
- Pod Health
- Deployment Status
- Failed Pods

---

### Project 3: GPU Monitoring Platform

Features:

- GPU Usage
- Temperature
- CUDA Status
- Utilization Reports

---

### Project 4: Automated Backup System

Features:

- Daily Backup
- Compression
- Retention Policy
- Recovery Testing

---

### Project 5: AI Model Server Monitoring

Features:

- Endpoint Health Check
- Latency Monitoring
- Error Tracking
- Availability Reports

---

# Final Outcome

After mastering Bash for AI Infrastructure Engineering:

✅ Linux Automation

✅ Server Administration

✅ Monitoring Automation

✅ Kubernetes Operations

✅ Docker Operations

✅ Cloud Automation

✅ Security Automation

✅ AI Infrastructure Operations

✅ Incident Response

✅ Production Troubleshooting

✅ SRE Automation

✅ Platform Engineering