## Day 06 -- Debug sort of

### * Ansible 

---
- name: Install Nginx
  hosts: all
  become: yes
  tasks:
   - name: install nginx
   yum: 
    name: nginx
    state: present

## * Terraform 

provider "aws" {
    region = "us-east-1"
}

resource "aws_instance" "BrokenEC2" {
    ami           = "ami-abcd1234abcd1234"
    instance_type = "t2.micro"

    tags {
        Name = "Broken"
    }
}

## Kubernetes 

apiVersion: v1
kind: Pod
metadata:
  name: pathnex
spec:
 containers:
   - name: app
     image: nginx


## Debugging Pipeline 

### Jenkins Pipeline - Debugging

pipeline{
    agent any

    tools {
        maven "Maven"
        jdk "JDK17"
    }
    options {
        timestamp()
        timeout(time:15, unit: "MINUTES")
        disableCOncurrentBuilds()
    }
    stages{
        stage("Checkout"){
            staps{
                git branch: main, url: 'https://github.com/Pathnex/sample-java-app
            }
        }
        stage("Build"){
            steps{
                sh '''
                  set -r
                  mvn -B clean compile
                '''
            }
        }
        stage("Test"){
            steps{
                sh '''
                  set -e
                  mvn -B test
                '''
            }
            post {
                always{
                    junit allowEmptyResults: true, testResults: '**/target/surefire-reports/*.xml'
                }
            }
        }
    }
    post {
        success {
            echo "Pipeline succeeded"
        }
        failure {
            echo "Pipeline failed"
        }
    }
}

### Gitlab CI 

stages:
  - build
  - test

build:
 stage: build
 image: maven:3.8.1-jdk-17
 script:
   - git clone https://github.com/Pathnex/sample-java-app.git
   - cd sample-java-app
   - mvn clean compile || { echo "Compile failed"; exit 1; }

test:
 stage: test
 image: maven:3.8.1-jdk-17
  script:
    - cd sample-java-app
    - mvn test || { echo "Tests failed"; exit 1; }
