## Day 17 -- Loops, ALB, NAmespace, Top Processes

### - Ansible - Create Multiple users in loop

---
 - name: Create multiple PAthnex users
   hosts: all
   become: yes

   vars: 
     users:
      - dev1
      - dev2
      - dev3

   tasks:
    - name: Create users
      user:
        name: "{{ item }}"
        state: present
      loop: "{{ users }}"

## Terraform - Application Load Balancer

resource "aws_lb" "PathnexALB" {
    name               = "pathnex-alb"
    load_balancer_type = "application"
    subnets            = [aws_subnet.PathnexSubnet.id]

    tags = {
         Name = "Pathnex-ALB"
    }
}


## kubernetes -- Namespaces + Deployment

apiVersion: v1
kind: Namespace
metadata:
 name: pathnex-namespace

---
apiVersion: apps/v1
kind: Deployment
metadata: 
 name: pathnex-deployment
 namespace: pathnex-namespace
spec: 
 replicas: 2
 selector:
   matchLabels:
    app: pathnex
 template:
  metadata:
    labels:
      apps: pathnex
  spec:
    containers:
      - name: app
        image: nginx


## Shell Script - Top 5 memory processes

ps aux --sort=%mem | head -n 6


## Deployment Simulation

pipeline {
    agent any 
    parameters {
        choice(name: 'ENVIRONMENT", choices: ['dev', 'staging', 'prod,], description: 'Deployment Environment' )
    }
    environment {
        INSTITUTE_NAME = "Pathnex"
    }
    stages {
        stage('Deploy'){
            steps{
                sh 'echo "Deploying $INSTITUTE_NAME application to $ENVIRONMENT" '
            }
        }
    }
}

## Gitlab CI -- Deployment Simulation

stages: 
 - deploy

variables: 
  INSTITUTE_NAME: "Pathnex"
  ENVIRONMENT: "staging"

deploy:
   stage: deploy
   image: alpine:latest
   script: 
     - echo "Deploying g $INSTITUTE_NAME application to $ENVIRONMENT"