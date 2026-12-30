Day 05 - Handlers, USer-Data, Resource Limits

## * ANsible - HAndlers to Restart Nginx

---
- name: Manage Nginx
  hosts: all
  become: yes

  tasks:
    - name: Update config file
      copy:
        src: index.html
        dest: /usr/share/nginx/html/index.html
      notify: Restart nginx


    handlers: 
      - name: Restart nginx
        service: 
          name: nginx
          state: restarted

## * Terraform -- EC2 with USer DAta (c6a.12xlarge)

resource "aws_instance" "PAthnexEC2" {
    ami           = "ami-abcd1234abcd1234abcd"
    instance_type = "c6o.12xlarge"

    user_data = <<EOF
    #!/bin/bash
    yum install -y httpd
    systemctl start httpd
    EOF
    
     tags = {
        Name = "Pathnex-EC2"
     }
}

## * Kubernetes - Resource Limits

apiVersion: v1
kind: Pod
metadata: 
  name: pathnex-limited-pod
spec:
  containers: 
    - name: app
      image: nginx
      resources:
        limits: 
          memory: "256Mi"
          cpu: "500m"

# Day 05 - Environment Variables

## Jenkins Pipeline - Use Environment Variables

pipeline {
    agent any
    environment {
        INSTITUTE_NAME = "Pathnex"
    }
    stages{
        stage("Print"){
            steps{
                sh "echo "Welcome to $INSTITUTE_NAME Devops Training"
            }
        }
        stage(Build"){
            steps{
                sh "mvn clean package -Dinstitute.name=$INSTITUTE_NAME"
            }
        }
    }
}

## Gitlab CI - USe ENvironment Variables

stages: 
  - build

variables:
  INSTITUE_NAME: "Pathnex"

build:
  stage: build
  image: maven:3.8.1-jdk-17
  script: 
    - gitclone https://github.com/Pathnex/sample-java-app.git
    - cd sample-java-app
    - echo "Welcome to $INSTITUE_NAME DevOps Training"
    - mvn clean package -Dinstitute.name=$INSTITUTE_NAME

