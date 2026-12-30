Basic - Ansible 

---
- name: Install Nginx on Pathnex server
  hosts: all
  become: yes


  tasks: 
    - name: Install nginx
      yum: 
        name: nginx
        state: present
     

 ### Terraform create EC2


  provider "aws" {
    region = "us-east-1"
  }

  resource "aws_instance" "PAthnexEC2" {
    ami           = "ami-"abcd1234abcd1234"
    instance_type = "c5.xlarge"

    tags = {
      Name = "Pathnex-EC2"
    }
  }

### Kubernetes 

   apiVersion: v1
   kind: Pod
   metadata: 
      name: pathnex-pod
   spec: 
      containers: 
        - name: web
          image: nginx:latest
          ports: 
            - containerPort: 80


### Shell Script 

  #!/bin/bash

  echo "Date: $(date)"
  echo "Hostname: $(hostname)"


### Git integration
  ## Jenkins Pipeline

pipeline{
   agent any
   stages {
      stage("checkout") {
          steps {
            git branch: 'main', url: 'https://github.com/Pathnex/sample-java-app.git'
}
}
      stage("List file") {
         steps {
          sh 'ls -la'
}
}
}

}

  ## Gitlab CI - 

   stages: 
     - checkout 

   git-checkout:
     stage: checkout
     script: 
       - git clone  'https://github.com/Pathnex/sample-java
-app.git'
       - cd sample-java-app
       - ls -la


