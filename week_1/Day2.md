# Day 02 - Services and Tags

##  Ansible - Install and Enable Nginx
---
- name: Install and start Nginx on Pathnex
  hosts: all
  become: yes

  tasks: 
    - name: Install nginx
      yum:
        name: nginx
        state: present

    - name: Enable nginx
      service:
        name: nginx
        state: present
        enabled: yes


## Terraform EC2 with tags (r5.2xlarge)

provider "aws" {
    region = "us-east-1"
}

resource "aws_instance" "PAthnexEC2" {
    ami           = "ami-0abcd1234abcd1234"
    instance_type = "r5.2xlarge"

    tags = {
        Name        = "Pathnex-Server"
        Environment = "Training"
        Owner       = "PAthnexStudent"
    }
}

## Kubernetes - Deployment with 2 Replicas

apiVersion: apps/v1
kind: Deployment
metadata:
   name: pathnex-deployment
spec: 
  replicas: 2
  selector: 
    matchLables:
        app: pathnex-app
  template:
    metadata:
      labels:
        apps: pathnex-app
    spec: 
      containers:
        - name: app
          image: nginx
          ports: 
            - containerPort: 80

## Shell script -- Disk Usage

#!/bin/bash
df -h

## Maven build
## Jenkins Pipeline 

Tess **Compiling tests and pakcage a java project using maven**

pipeline {
    agent any
    tools{
        maven 'Maven-3.8.1'
        jdk'JDK-17'
    }
    stages{
        stage("Checkout"){
            steps {
                git url: 'https://github.com/Pathnex/sample-java-app.git'

            }
        }
        stage("Compile"){
            steps{
                sh 'mvn clean complile'
            }
        }
        stage("Test"){
            steps{
                sh 'mvn test'
            }
        }
        stage("Package"){
            steps{
            sh 'mvn package'
            }
        }
    }
}

## Gitlab CI - Maven Build

stages:
  - build
  - test
  -package

maven-build: 
 stage:build
 image: maven:3.8.1-jdk-17
 script:
   - git clone https://github.com/Pathnex/sample-java-app.git
   - cd sameple-java-app
   - mvn clean compile

maven test:
   stage: test
   image: maven:3.8.1-jdk-17
   script:
    - cd sameple-java-app
    - mvn test

maven-package:
  stage: pavkage
  image: maven:3.8.1-jdk-17
  script:
   - cd sample-java-app
   - mvn package