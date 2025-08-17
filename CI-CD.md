
<img width="2160" height="1138" alt="logo" src="https://github.com/user-attachments/assets/35225eb0-58a4-46d2-9c64-b58b919f26a9" />

# CI/CD Pipeline with Docker & GitHub Actions  

--------------------------------------------------------------------------------

## What is CI/CD?  
- **CI (Continuous Integration):** every time you change your code, it is automatically tested or built.  
- **CD (Continuous Deployment):** if the tests pass successfully, the code is automatically deployed live.  

In this project, I use **GitHub Actions** as the CI/CD tool and **Docker** to build an image of my app and push it to **Docker Hub**.  

--------------------------------------------------------------------------------

## Benefits of CI/CD  
- Automatic builds  
- No need to manually create Docker builds or deployments  


## My Approach  

1. I used a simple Python **Flask** web app in Visual Studio Code  
2. Adjusted the code to my needs  
3. Created a **Dockerfile** so my app can run inside a container  
4. Created a **Docker Hub** account and linked it to my GitHub project  
5. Configured a **GitHub Actions workflow** that builds and publishes a Docker image on every push  
6. Used **Git Bash** to push my code to GitHub  

![docker-publish](https://github.com/user-attachments/assets/2931d48b-dddf-48b8-ac51-95a7e809841e)
![app](https://github.com/user-attachments/assets/e7ebb8ad-80e1-40b6-bb0d-92cdf1ca00b5)
![dockerfile](https://github.com/user-attachments/assets/81e0ec44-14d0-4064-8ca1-926d28fa2780)
![github](https://github.com/user-attachments/assets/55aea26f-45d8-4e51-a5bf-b01cb72351d5)
![docker](https://github.com/user-attachments/assets/7a885eaf-a3ca-4142-8d98-56b32f67f6f6)


