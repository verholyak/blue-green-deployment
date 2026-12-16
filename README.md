# Zero-Downtime Blue/Green Deployment on AWS with Terraform

Highly available web server on AWS that is updated with zero downtime using a blue/green approach.

## What it builds

- **Security group** with dynamic ingress rules (HTTP, HTTPS)
- **Launch configuration** with automatic lookup of the latest Amazon Linux 2 AMI
- **Auto Scaling Group** across 2 Availability Zones (2 instances, ELB health checks)
- **Classic Load Balancer** in front of the ASG
- **Output** with the load balancer URL

## How zero downtime works

Launch configuration and ASG use `name_prefix` together with `create_before_destroy`.
On every change (new AMI or new `user-data.sh`) Terraform creates a **new** ASG, waits until its instances pass ELB health checks (`min_elb_capacity`), and only then destroys the old one. Traffic is never dropped.

## Tech stack

Terraform · AWS (EC2, Auto Scaling, ELB, Security Groups) · Bash

## Usage

```bash
terraform init
terraform plan
terraform apply
terraform destroy
```

> Learning project (2020).
