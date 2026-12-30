# Day19 - Git Deploy, RDS Skeleton, Rolling Strategy , Ping Check

## * Ansible - Deploy app from Git for Pathnex

---
 - name: Deploy app from Git for Pathnex
   hosts: all
   become: yes

   tasks: 
     - name: Install git
       yum:
         name: git 
         state: present
       
     - name: Clone repo
       git:
        repo: "https://github.com/pathnex/app.git"
        dest: "/opt/pathnex-app"
      
## Terraform - RDS Skeleton (MySQL)

resource "aws_db_instance" "PathnexDB" {
    allocated_storage     = 20
    engine                = "mysql"
    instance_class        = "db.t3.micro"
    username              = "admin"
    password              = "Pathnex123"
    skip_final_snapshot   = true
}

## * Kubernetes  --- Deployment Rolling Update (Detailed)

apiVersion: v1
kind: Deployment
metadata:
  name: pathnex-rollout
spec:
  replicas: 3
  strategy: RollingUpdate
  rollingUpdate:
      maxSurge: 2
      maxUnavailable: 1
  selector:
    matchLabels:
      app: rollout
  template:
    metadata:
      labels:
        app: rollout 
    spec:
      containers:
        - name: app
          image: mnginx

## Shell Script -- Check Internet Connectivity

#!/bin/bash

ping -c 2 google.com &> /dev/null

if [ $2 -eq 0 ]; then
 echo "Internet is available"
else
 echo "Internet unavailable"
fi


## Approvals

## Jenkins - MAnual Aprroval

pipeline {
    agent any
    environment {
        INSTITUTE_NAME = "Pathnex"
    }
    stages{
        stage('Deploy'){
            steps{
                input message: "Approve deployment for $INSTITUTE_NAME?"
                sh 'echo "Deployment approved and execute"
            }
        }
    }
}

## GItlab CI

stage: 
 - deploy

variables:
 INSTITUTE_NAME: "Pathnex"

deploy
 stage: deploy
 image: alpine:latest
 script: 
   - echo "Ready to deploy $INSTITUTE_NAME"
 when: manual

 