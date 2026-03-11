# AWS VPC Flow Logs Monitoring Project

## Project Overview
This project demonstrates a secure AWS networking architecture using Amazon VPC with public and private subnets. The project also implements network monitoring using VPC Flow Logs and Amazon CloudWatch.

The main goal of this project is to monitor network traffic between EC2 instances and store logs in CloudWatch for analysis.

---

## Architecture

Internet
   |
Internet Gateway
   |
Public Subnet -------------------
   |                              |
EC2 (Ubuntu)                 NAT Gateway
                                  |
                            Private Subnet
                                  |
                             EC2 (Ubuntu)

Network Logs
     |
VPC Flow Logs
     |
CloudWatch Log Group

---

## AWS Services Used

- Amazon VPC
- Subnets (Public and Private)
- Internet Gateway
- NAT Gateway
- Amazon EC2 (Ubuntu)
- AWS IAM
- VPC Flow Logs
- Amazon CloudWatch

---

## Project Steps

### 1 Create VPC
Create a custom VPC to isolate the network.

### 2 Create Subnets
Create two subnets:
- Public Subnet
- Private Subnet

### 3 Configure Internet Gateway
Attach Internet Gateway to the VPC and configure route table for the public subnet.

### 4 Create NAT Gateway
Create NAT Gateway in the public subnet to allow private subnet instances to access the internet.

### 5 Launch EC2 Instances
Launch Ubuntu EC2 instances:
- One in public subnet
- One in private subnet

### 6 Create IAM Role
Create IAM role with permissions to send logs to CloudWatch.

### 7 Create CloudWatch Log Group
Create a log group to store VPC Flow Logs.

### 8 Enable VPC Flow Logs
Enable VPC Flow Logs for the VPC and send logs to CloudWatch.

---

## Output

Network traffic logs from EC2 instances are stored in CloudWatch Log Groups using VPC Flow Logs.

---

## Learning Outcomes

- AWS Networking Architecture
- Public vs Private Subnets
- Internet Gateway vs NAT Gateway
- IAM Role and Policies
- Network Monitoring using VPC Flow Logs
- Log storage in CloudWatch

---

## Author

AWS Networking Project for DevOps Practice