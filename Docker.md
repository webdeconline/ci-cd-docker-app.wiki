
<img width="938" height="246" alt="LOGO" src="https://github.com/user-attachments/assets/1e6c6e58-ce5d-4d33-992b-5f4c655d79cd" />

# Docker Basics

## Introduction
Docker is a platform that allowss you to run applications inside 'containers'.

- Containers are lightweight and portable.  
- They always run the same, no matter where.  
- Docker exists since 2013 and is used by Netflix, PayPal...  
- Advantages: fast, reliable, reproducible, widely used in DevOps and cloud.

--------------------------------------------------------------------------------

# Installation

## Download LINK  Desktop version of Docker : https://www.docker.com/products/docker-desktop/
<img width="600" alt="paginadownload" src="https://github.com/user-attachments/assets/81756e13-6345-455c-b9da-f7cd4a1c5e63" />

<img width="400" alt="downloadknop" src="https://github.com/user-attachments/assets/396b5090-40b6-4f85-8de3-cb1cf8944df0" />


## To check the installation I used:

- docker --version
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


--------------------------------------------------------------------------------
## Dockerfile

A dockerfile is a text file with instructions to build your own Docker image.

## Example Dockerfile

- FROM nginx:alpine   (small nginx server)
- COPY index.html /usr/share/nginx/html    (copy my HTML file to the container)

## Build and run 

- docker build -t mynginx .
- docker run -d -p 8080:80 mynginx
<img width="1357" height="594" alt="build" src="https://github.com/user-attachments/assets/1eed9ad9-903f-4a38-8ef3-2215cab9d6de" />
<img width="1136" height="55" alt="run" src="https://github.com/user-attachments/assets/37c1687e-b3a4-4a9c-8fc8-40d373fa72e9" />

## Stop a container

- docker ps  (shows active containers)
- docker stop   (stops the container by using the container_id '968778ed02ff')
<img width="1301" height="112" alt="activecotnainer" src="https://github.com/user-attachments/assets/9f400bb6-4a01-4411-86f6-a667f3ed3d16" />
<img width="1132" height="127" alt="stopcontainer" src="https://github.com/user-attachments/assets/830773cc-caf3-4ce6-a5eb-4f1099afc32f" />

--------------------------------------------------------------------------------
## Docker Compose
- Docker Compose allows you to run multiple applications using a single file

## Run
- docker-compose up -d  (starts all the defined containers in the file)
- docker ps (shows the running containers)
<img width="1378" height="553" alt="dockercompose" src="https://github.com/user-attachments/assets/e10b0845-4d20-4cc5-9340-a6ed76dcacf0" />
<img width="1356" height="96" alt="composeps" src="https://github.com/user-attachments/assets/95dd202e-0928-4d6c-b4c9-e2b1b84a39d5" />

--------------------------------------------------------------------------------

# Extra
<img width="1217" alt="kubernetes" src="https://github.com/user-attachments/assets/5c604f5d-cdfb-44b8-b600-641fd8759d25" />

## Kubernetes

Kubernetes is an open source platform used to manage containers like Docker and it helps applications sale automatically, stay reliable and distribute workloads across servers.

- Key features:
  - scaling => automatically start more containers when there is high traffic
  - load balancing => spreads traffic across all containers
  - self healing => if a container crashes, Kubernetes will restart it automatically


<img width="927" height="524" alt="kuberinfo" src="https://github.com/user-attachments/assets/72765555-331b-4178-99af-dae40612cd64" />
