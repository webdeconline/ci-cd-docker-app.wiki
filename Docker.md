# Docker Basics

## Introduction
Docker is a platform that allowss you to run applications inside 'containers'.

- Containers are lightweight and portable.  
- They always run the same, no matter where.  
- Docker exists since 2013 and is used by Netflix, PayPal...  
- Advantages: fast, reliable, reproducible, widely used in DevOps and cloud.

--------------------------------------------------------------------------------

## Installation
I installed Docker Desktop on my computer.
<img width="1909" height="1014" alt="docker" src="https://github.com/user-attachments/assets/d49101ed-6b5b-4b28-8af0-98acc0463683" />


To check the installation I used:

   docker --version
<img width="1248" height="320" alt="version" src="https://github.com/user-attachments/assets/0b0cce01-0dff-43e1-9edb-097cd47b950b" />

--------------------------------------------------------------------------------
## Basic Commands

- docker run hello-world      (runs a test container)
- docker ps -a                (list of al the containers)
- docker image                (list of downloaded images)
- docker stop < >             (stop a container by using the container ID '<id>' )
- docker rm < >               (removes a container by using the container ID '<id>')
<img width="1301" height="585" alt="helloworld" src="https://github.com/user-attachments/assets/0ed7a172-7b2c-4956-a049-7864b24e183a" />
<img width="1206" height="236" alt="listcontainers" src="https://github.com/user-attachments/assets/fc2c9168-150e-4cec-8207-959ecb35fffa" />