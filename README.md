# AWS Auto Scaling Infrastructure

Production-grade auto scaling infrastructure on AWS built with Terraform.

## What it does
- Launch Template defines the server blueprint
- Auto Scaling Group maintains between 1 and 3 EC2 instances
- Application Load Balancer distributes traffic across all instances
- CloudWatch alarms trigger scale up when CPU exceeds 70%
- CloudWatch alarms trigger scale down when CPU drops below 30%
- Each server installs nginx automatically on boot via user_data

## Architecture
Internet → Load Balancer → Auto Scaling Group → EC2 Instances

## Stack
- Terraform
- AWS EC2
- AWS Auto Scaling
- AWS Application Load Balancer
- AWS CloudWatch

## Usage
terraform init
terraform plan
terraform apply

Test it:
curl http://<load_balancer_dns>

Destroy when done:
terraform destroy

## Key concepts
- Servers scale automatically based on CPU load
- Load balancer health checks remove unhealthy instances
- Each instance shows its own ID proving load balancing works
- No single point of failure# aws-autoscaling-terraform
