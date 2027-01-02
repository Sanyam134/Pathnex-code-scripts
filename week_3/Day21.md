## Day 21 -- Speed Typing

### Ansoble --

---
 - name: nginx
   hosts: all
   become: yes

   tasks:
      - name: nginx installation
        yum:
         name: nginx
         state: present

      - name: ENable and start nginx
        service: 
          name: nginx
          state: started
          enabled: yes


## Terraform

provider "aws" {
    region    = ap-south-1
}

resource "aws_instance" "Pathnex" {
    ami_id        = "ami-1234abcd1234qbcd"
    instance_type = "t2.micro"

    tags = {
        Name = "PAthnex"
        Owner = PAthnexStudent"
    }
}
output "instance_id" {
    value = aws_instance.PAthnex.id
}

output "public_ip" {
    value = aws_instance.pathnex.public_ip
}

## Kubernetes

apiVersion: apps/v1
kind: Deployment
 metadata: 
   name: DeployPods
 spec:
   replicas: 3
   selector:
    matchLabels:
     app: nginx
   template:
     metadata: 
       labels:
        app: nginx
     spec:
       containers: nginx
       image: nginx:latest
       ports:
        containerPort: 80

## Shell script

 #!/bin/bash

 echo " Today is $(date) , Machine up for $(uptime) and disk utilised is $(df -h)"

 ## Jenkins - Pipeline (Deploying to multiple environemnts)

 pioeline{
    agent any
    environment{
        INSTITUTUE_NAme = "Pathnex"
    }
    stages{
        stage(Deploying to Dev){
            steps{
                sh "echo "Deploying to $INSTITUE_NAME to dev" "
            }
        }
        stage(Deploying to staging){
            steps {
                message: "Approve to staging"
                sh ' echo "Deploying to Staging"
            }
        }
        stage(Deploy to Prod){
            steps{
                message: Approve to Deploy on staging"
                sh 'echo "Deploying on Prod" 
            }
        }
    }
 }

## Gitlab CI  - Multi Environment

stages:
 - deploy

variables:
 INSTITUTE_NAME: 'Pathnex'

deploy-dev:
 stage: deploy
 image: alpine:latest
 script:
  - echo "Deploying on Dev"

deploy-staging:
 stage: deploy
 image: alpine:latest
 script:
  - echo "Deploying on staging"
 when: manual

deploy-prod:
 stage: deploy
 image: alpine:latest
 script:
  - echo "Deploying on Prod"
 when: manual
