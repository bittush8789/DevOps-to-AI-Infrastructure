# Linux & System Administration for AI Infrastructure Engineers

> Complete Linux Administration Guide for AI Infrastructure, MLOps, Platform Engineering, DevOps, and SRE Roles

---

# Table of Contents

1. Linux Fundamentals
2. Shell Scripting
3. Process Management
4. System Performance Tuning
5. Storage Management
6. Security Hardening
7. AI Infrastructure Administration
8. Practice Labs
9. Interview Questions

---

# 1. Linux Fundamentals

## What is Linux?

Linux is an open-source Unix-like operating system kernel developed by Linus Torvalds in 1991.

Popular Distributions:

- Ubuntu
- Debian
- RHEL
- CentOS
- Rocky Linux
- AlmaLinux

---

## Linux Architecture

```text
+-----------------------+
|      Applications     |
+-----------------------+
|         Shell         |
+-----------------------+
|         Kernel        |
+-----------------------+
|       Hardware        |
+-----------------------+
```

---

## Important Directories

| Directory | Purpose |
|------------|----------|
| / | Root Directory |
| /home | User Home |
| /etc | Configuration Files |
| /var | Logs |
| /tmp | Temporary Files |
| /usr | User Programs |
| /opt | Third Party Software |
| /dev | Devices |
| /proc | Process Information |
| /sys | Kernel Information |

---

## Basic Commands

### Check Current Directory

```bash
pwd
```

### List Files

```bash
ls
ls -la
```

### Change Directory

```bash
cd /etc
```

### Create Directory

```bash
mkdir project
```

### Remove Directory

```bash
rm -rf project
```

### Create File

```bash
touch file.txt
```

### Copy File

```bash
cp file1.txt file2.txt
```

### Move File

```bash
mv file.txt backup/
```

### Delete File

```bash
rm file.txt
```

---

# Practice Task 1

Create below structure:

```text
project/
├── docs
├── scripts
└── logs
```

### Solution

```bash
mkdir -p project/{docs,scripts,logs}
```

---

# 2. Shell Scripting

## What is Shell Script?

A shell script is a file containing commands executed by Bash shell.

---

## First Script

```bash
#!/bin/bash

echo "Hello Linux"
```

Execute:

```bash
chmod +x script.sh
./script.sh
```

---

## Variables

```bash
name="Bittu"

echo $name
```

---

## User Input

```bash
#!/bin/bash

read -p "Enter Name: " name

echo "Hello $name"
```

---

## If Condition

```bash
#!/bin/bash

num=10

if [ $num -gt 5 ]
then
echo "Greater"
fi
```

---

## For Loop

```bash
for i in {1..5}
do
echo $i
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

## Functions

```bash
hello() {
 echo "Welcome"
}

hello
```

---

# Practice Task 2

Write a script that:

- Creates 5 directories
- Generates log files
- Stores current date

### Solution

```bash
#!/bin/bash

for i in {1..5}
do
mkdir dir$i
date > dir$i/log.txt
done
```

---

# 3. Process Management

## Theory

Every running application in Linux is a process.

---

## View Processes

```bash
ps -ef
```

---

## Interactive View

```bash
top
```

Install htop:

```bash
sudo apt install htop -y
```

Run:

```bash
htop
```

---

## Find Process

```bash
pgrep nginx
```

or

```bash
ps -ef | grep nginx
```

---

## Kill Process

```bash
kill PID
```

Force Kill

```bash
kill -9 PID
```

---

## Background Process

```bash
sleep 500 &
```

---

## Jobs

```bash
jobs
```

---

## Bring Process Foreground

```bash
fg
```

---

# Practice Task 3

Find process running on port 8080 and stop it.

### Solution

```bash
sudo lsof -i :8080
kill -9 PID
```

---

# 4. System Performance Tuning

## CPU Monitoring

```bash
top
```

```bash
htop
```

```bash
mpstat
```

Install:

```bash
sudo apt install sysstat -y
```

---

## Memory Monitoring

```bash
free -h
```

---

## Disk Monitoring

```bash
df -h
```

---

## I/O Monitoring

```bash
iostat
```

---

## Network Monitoring

```bash
iftop
```

Install:

```bash
sudo apt install iftop -y
```

---

## Load Average

```bash
uptime
```

Example:

```text
0.50 0.60 0.70
```

---

## AI Workload Optimization

### Increase Open Files

```bash
sudo vim /etc/security/limits.conf
```

Add:

```text
* soft nofile 65535
* hard nofile 65535
```

---

### GPU Monitoring

NVIDIA:

```bash
nvidia-smi
```

---

# Practice Task 4

Check:

- CPU usage
- RAM usage
- Disk usage

### Solution

```bash
top
free -h
df -h
```

---

# 5. Storage Management

---

## View Disks

```bash
lsblk
```

---

## Disk Usage

```bash
df -h
```

---

## File Size

```bash
du -sh *
```

---

## Create Partition

```bash
sudo fdisk /dev/sdb
```

---

## Format Disk

```bash
sudo mkfs.ext4 /dev/sdb1
```

---

## Mount Disk

```bash
sudo mount /dev/sdb1 /data
```

---

## Permanent Mount

Edit:

```bash
sudo vim /etc/fstab
```

---

## LVM

Install:

```bash
sudo apt install lvm2
```

Create PV

```bash
pvcreate /dev/sdb
```

Create VG

```bash
vgcreate data-vg /dev/sdb
```

Create LV

```bash
lvcreate -L 20G -n data-lv data-vg
```

---

# Practice Task 5

Create:

- 5GB Logical Volume
- Mount on /data

### Solution

```bash
pvcreate /dev/sdb
vgcreate data-vg /dev/sdb
lvcreate -L 5G -n data-lv data-vg
mkfs.ext4 /dev/data-vg/data-lv
mount /dev/data-vg/data-lv /data
```

---

# 6. Security Hardening

---

## Update System

```bash
sudo apt update
sudo apt upgrade -y
```

---

## Firewall

Install:

```bash
sudo apt install ufw
```

Enable:

```bash
sudo ufw enable
```

Check:

```bash
sudo ufw status
```

Allow SSH

```bash
sudo ufw allow 22
```

---

## Fail2Ban

Install:

```bash
sudo apt install fail2ban
```

Start:

```bash
sudo systemctl enable fail2ban
```

---

## Disable Root Login

```bash
sudo vim /etc/ssh/sshd_config
```

Change:

```text
PermitRootLogin no
```

Restart:

```bash
sudo systemctl restart ssh
```

---

## Check Open Ports

```bash
ss -tulpn
```

---

## Audit Logs

```bash
journalctl -xe
```

---

# Practice Task 6

Harden SSH Server

### Solution

```bash
PermitRootLogin no
PasswordAuthentication no
```

Restart:

```bash
sudo systemctl restart ssh
```

---

# 7. Linux for AI Infrastructure Engineers

---

## Install Docker

```bash
sudo apt update

sudo apt install docker.io -y
```

Start:

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

---

## Install Kubernetes Tools

```bash
sudo snap install kubectl --classic
```

---

## Python Environment

```bash
sudo apt install python3-pip python3-venv
```

Create:

```bash
python3 -m venv venv
```

Activate:

```bash
source venv/bin/activate
```

---

## GPU Drivers

```bash
ubuntu-drivers devices
```

Install:

```bash
sudo ubuntu-drivers autoinstall
```

Verify:

```bash
nvidia-smi
```

---

## AI Monitoring Stack

Install:

- Prometheus
- Grafana
- Loki
- Node Exporter

---

## AI Storage

Common Choices:

- EBS
- NFS
- Ceph
- MinIO
- S3

---

## AI Infrastructure Responsibilities

### AI Infrastructure Engineer

Responsible For:

- Linux Administration
- Kubernetes
- GPU Cluster Management
- Docker
- CI/CD
- Monitoring
- Networking
- Storage
- Security
- AI Workload Scheduling

---

# Final Hands-On Lab

Create AI Server

Requirements:

- Ubuntu 24.04
- Docker
- Kubernetes
- Python
- Monitoring
- Security

Tasks:

1. Install Docker
2. Create Python Environment
3. Deploy Flask App
4. Containerize App
5. Monitor System
6. Harden Server
7. Backup Logs

---

# Interview Questions

### What happens when Linux boots?

Answer:

```text
BIOS
→ GRUB
→ Kernel
→ systemd
→ Services
→ Login
```

### Difference between Hard Link and Soft Link?

Hard Link:

- Same inode

Soft Link:

- Different inode
- Shortcut to file

### What is Zombie Process?

Completed process waiting for parent acknowledgement.

### How to find top memory consuming process?

```bash
ps aux --sort=-%mem | head
```

### How to find top CPU process?

```bash
ps aux --sort=-%cpu | head
```

---

# Congratulations

You have completed Linux & System Administration for AI Infrastructure Engineers.

Next Topics:

- Networking
- Docker
- Kubernetes
- Terraform
- Ansible
- Monitoring
- MLOps
- AI Platform Engineering