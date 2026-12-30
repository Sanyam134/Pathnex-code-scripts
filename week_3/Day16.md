# Day 16 - Ansible Roles, DynamoDB, Statefulset, Service Check

## * Ansible- Create Role Structure

mkdir -p roles/pathnex/{tasks, handlers, templates, vars}

vi roles/pathnex/vars/main.yml
---
 - package_name: httpd
   service_name: httpd
   html_heading: "Welcome to Pathnex"

vi roles/pathnex/tasks/main.yml

---
 - name: Install httpd
   yum:
     name: {{ package_name }}
     state: present

 - name: Deploy HTML template
   template: 
     src: index.html.j2
     dest: /var/www/html/index.html 
     mode: 0644
    notify: Restart httpd
 - name: Start and enable httpd
   service: 
     name: {{ service_name }}
     state: started
     enabled: yes

vi roles/pathnex/handlers/main.yml

name: Restart httpd
service: 
   name: {{ service_name }}
   state: restarted

vi roles/pathnex/templates/index.html.j2

<h1>{{ html_heading }}</h1>
<p>Deployed via Ansible Role on {{ inventory_hostname }}</p>

site.yml

name: Run PAthnex Role
hosts: all
become: yes

roles:
 - pathnex


## Terraform - DynamoDB

resource "aws_dynamodb_table" "Pathnextable" {
    name         = "PathnexDynamoDBTable"
    billing_mode = "PAY_PER_REQUEST"
    hash_key     = "ID"

    attribute {
        name = "ID"
        type = "S"
    }

    tags = {
        Name = "PathnexDynamoDBTable"
    }
}

## Kubernetes - StatefulSet

apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: pathnex-db
spec:
  serviceNAme: 'pathnex"
  replicas:2
  selector:
    matchLabels:
      app: pathnex-db
  template:
    metadata:
      labels:
        app: pathnex-db
    spec: 
      containers: 
        - name: db
          image: mysql
          env: 
           - name: MYSQL_ROOT_PASSWORD
             value: "Pathnex123"

## * Shell Script - Check Service Running

#!/bin/bash

SERVICE = "sshd"

if systemctl is-active --quiet $SERVICE; then
  echo "$SERVICE is running"
else 
  echo "$SERVICE is not running"

## Artifacts Promotion

### * Jenkins Pipeline - Promote Artifacts

pipeline{
    agent any
    environemnt {
        INSTITUTE_Name = "Pathnex"
    }
    stages{
        stage('checkout'){
            steps{
                git url: github.com/Pathnex/sample-java-app.git
            }
        }
        stage('Build'){
            steps{
                sh "mvn clean package"
            }
        }
        stage('Promote'){
            steps{
                input message: "Promote artifacts to staging?"
                sh "echo "Promoting artifacts for $INSTITUTE_NAME" "
            }
        }
    }
}

## Gutlab CI -- Artifacts Promotion

stages:
 - build
 - promote

build:
 stage: build
 image: maven:3.8.1-jdk-17
 script:
  - mvn clean package
 artifacts: 
   paths: 
     - target/*.jar
    expire_in: 1 week

promote:
 stage: promote
 image: alpine:latest
 script:
  - echo "Promoting artifacts for pathnex"
 when: manual