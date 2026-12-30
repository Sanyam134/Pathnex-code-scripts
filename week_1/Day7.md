## Ansible -- 

---
- name: Install nginx
  hosts: all
  become: yes

  tasks:
    - name: Install nginx
      yum: 
        name: nginx
        state: present

   ## Terraform ---

provider "aws" {
    region = "us-east-1"
}

resource "aws_instance" "Pathnex" {
    ami           = "0123abcd1234abcd"
    instance_type = c6o.12xlarge

    tags{
        Name = "Pathnex"
    }
}

## Kubernetes

apiVersion: v1
kind: Deployment
metadata: 
  name: Sample-Deployment
spec:
  replicas: 2
  containers: 
     - name: pod-deployment
       image: nginx:latest
       Port:
         ContainerPorts: 80

### Shell 

#!/bin/bash

def x = uptime
def y = date

echo '"$x" and "$y" '


## Parameterised
pipeline {
    agent any
    parameters {
        string( name: "ENVIRONMENT", defaultValue: 'dev', description: 'Deployment Environment')
    }
    environment {
        INSTITUTE_NAME = "Pathnex"
    }
    stages{
        stage("Checkout"){
            steps {
                git url: "https://github.com/Pathnex/sample-java-app.git"
            }
        }

        stage("Deploy"){
            steps{
                sh 'echo "Deployment to $ENVIRONMENT by $INSTITUTE_NAME"
            }
        }
    }
}

## Gitlab CI

stages: 
  - deploy


variables:
  INSTITUTE_NAME: "Pathnex"
  ENVIRONMENT = "dev"

deploy:
  stage: deploy
  image: alpine:latest
   script:
     - echo "Deployment to $ENVIRONMENT by $INSTITUTE_NAME"

          






