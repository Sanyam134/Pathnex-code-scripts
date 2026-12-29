# Day 15 - Java, S3 Bucket, CronTab, File Reader

## * Ansible - Install JAva & Set JAVA_HOME

---
 - name: Install Java on Pathnex server
   hosts: all
   become: yes

   tasks: 
     - name: Install OpenJDK
     yum:
       name: java-11-openjdk
       state: present

     - name: Set JAVA_HOME
       lineinfile:
         path: /etc/profile
         line: 'export JAVA_HOME= /usr/lib/jvm/java-11-openjdk


## * Terraform - Create S3 Bucket

provider "aws" {
    region  = "ap-south-1"
}

resource "aws_s3_bucket" "S3" {
    bucket = "pathnex-s3-bucket"

    tags = { Name = "S3"}
}

# Kubernetes - CronTab

apiVersion: batch/v1
kind: CronJob
metadata: 
  name: pathnex-cron
spec: 
  schedule: "*/5 * * * *"
  jobTemplate: 
     spec:
       template: 
         spec: 
           containers:
             - name: job
               image: busybox
               command: ["sh", "-c", "echo Pathnex Cronjob running"] 
           restartPolicy: OnFailure

## * Shell Script - Read File Line-by-line

#!/bin/bash

FILE="/etc/passwd"

while read line; do
  echo "Line: $line"
done < $FILE


# Advanced Notifications

## * JEnkins Pipeline - Slack Notifications

pipeline {
    agent any
    environment {
        INSTITUTE_NAME = "Pathnex"
        SLACK_NAME = "#devops"
    }
    stages {
        stage("Checkout"){
            steps {
                git url: "https://github.com/Pathnex/sample-java-app.git"
            }
        }
        stage("Build"){
            steps {
                sh "mvn clean package"
            }
        }
    }
}
    post {
        success {
            slackSend(channel : "$SLACK_CHANNEL", message: "SUCCESS: $INSTITUTE_NAME Build #${env.BUILD_NUMBER}")
        }
        failure {
            slackSend(channel: "$SLACK_CHANNEL", message: "FAILURE: $INSTITUTE_NAME Build #${env.BUILD_NUMBER}")
        }
    }


## Gitlab CI - SLack Notification

stages: 
 - build

variables: 
  INSTITUTE_NAME: "Pathnex"
  SLACK_WEBHOOK: "https://hooks.slack.com/services/xxxx//yyyy/zzzz"

build:
 stage: build
 image: maven:3.8.1-jdk-17
 script:
  - git clone https://github.com/Pathnex/sample-java-app.git
  - cd sample-java-app
  - mvn clean package
  - curl -X POST -H "Content-type: application/json" --data '{'text': "Build Success for Pathnex"}" $SLACK_WEBHOOK