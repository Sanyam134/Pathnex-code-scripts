## Mini Project

# Terraform - EC2 Instance

provide "aws" {
    region = "ap-south-1"
}

variable "instance_type" {
    default = "c5.xlarge
}

resource "aws_vpc" "VPC" {
    cidr_block = "10.0.0.0/16"
    tags       = {Name = "my-vpc"}
}
resource "aws_subnet" "Subnet" {
    vpc_id     = aws_vpc.VPC.id
    cidr_block = "10.0.1.0/24"
    tags       = {Name = "my-subnet}
}
resource "aws_internet_gateway" "IGW" {
    vpc_id = aws_vpc.VPC.id
    tags   = { Name = "my-igw"}
}
resource "aws_route_table" "RT" {
    vpc_id = aws_vpc.VPC.id
    route {
        cidr_block = "0.0.0.0/0"
        gateway_id = aws_internet_gateway.IGW.id
    }
    tags  = { Name = "RT" }
}
resource "aws_route_table_association" "RTAssoc" {
    subnet_id      = aws_subnet.Subnet.id
    route_table_id = aws_route_table.RT.id
}

data "aws_ami" "al2023" {
    most_recent = true
    owners      = ["amazon"]
    filter {
        name   = "name"
        values = ["al2023-ami-2023.*-x86_64"]
    }
}

resource "aws_instance" "EC2" {
    ami           = data.aws_ami.al2023.id
    instance_type = var.instance_type
    subnet.id     = aws_subnet.public.id
    tags          = { Name = "my-ec2"}
}

output "public_ip" {
    value = aws_instance.EC2.public_ip
}

## Ansible - Install Nginx and Deploy HTML 

---
 - name: Install Nginx
   hosts: all
   become: yes

   tasks: 
     - name: install
       yum: 
        name: nginx
        state: present
     - name: start and enable
       service: 
        name: nginx
        state: started
        enabled: yes
     - name: Deploy
      copy: 
       content: <h1>Hello from Ansible Nginx is Running<h1>
       dest: /var/www/html/index.html
       mode: 0644

## Kubernetes - Create Deployment and Services

apiVersion: apps/v1
kind: Deployment
metadata: 
  name: Deployments
  spec:
   replicas: 2
   selector: 
     matchLAbles:
      app: nginx
   template:
     metadata:
      labels:
        app: nginx
     spec:
       containers:
         - name: nginx
           image: nginx:latest
           ports:
             - containerPort: 80  

 ---
 apiVersion: v1
 kind: Service
 metadata: 
   name: nginx-service
 spec: 
   type: NodePort
   selector: 
     app: nginx
   ports: 
     - protocol: TCP
       port: 80
       targetPort: 80
       nodePort:30000   

## Shell Script -- CPU, Memory, Disk

#!/bin/bash
echo "CPU USage"
top | grep -i cpu | aws '{print " Used: " 100 - $8 "%"}
echo "Memory usage"
free -h 
df -h

## Scheduled Pipelines

## Jenkins
pipeline {
    agent any
    environment {
        INSTITUTE_NAME = "Pathnex
    }
    triggers {
        cron('H 2 * * *') // every day at 2 AM
    }
    stages {
        stage('Checkout'){
            steps {
                git url: 'https://github.com/Pathnex/sample-java-app.git"
            }
        }
        stage ('Build'){
            sh 'mvn clean package'
        }
    }
}

## Gitlab CI - Scheduled Pipeline

stages: 
 - build

build: 
  stage: build
  image: maven:3.8.1-jdk-17
  script:
    - git clone https:github.com/Pathnex/sample-java-app.git
    - cd sample-java-app
    - mvn clean package
