
<img width="1200" height="350" alt="logo" src="https://github.com/user-attachments/assets/66fe8fb4-b5d5-4ec1-ba3e-592d3f7aec7d" />

# CMS (Content Management System)


## What is a CMS?
A CMS (Content Management System) is basically a tool that makes it easier to create and manage websites. Instead of coding everything by hand in HTML, CSS or PHP, you get a kind of dashboard where you can quickly add and update content.

With a CMS you can do things like:
- Add new pages or edit existing ones
- Change text whenever you want without digging into the code
- Upload pictures, videos, or documents
- Manage different users and their roles (for example: admin, editor, or just a visitor account)
- ...

## Who uses a CMS?:
- Companies => they use it to manage their website, news, product pages....
- School => for student portals and course material
- Bloggers => they use it to easily publish articles, pictures, videos....
-...



**Popular CMS examples**:  
- WordPress => very popular for blogs and small websites 
- Joomla    => a bit more technical, but flexible if you know how to use it 
- Drupal    => powerful, secure, and often chosen for larger projects (fun fact: it was originally developed in Belgium)


## Installation
- create a workfolder
- create docker-compose.yml file
- add code to docker-compose.yml file 
<img width="400"  alt="folder" src="https://github.com/user-attachments/assets/3676a6d9-2b4d-4f9c-ac3f-eafc1b73575d" />
<img width="300"  alt="file" src="https://github.com/user-attachments/assets/1f0f8852-252c-4859-a576-35c13d38b6d3" />
<img width="800"  alt="codeyml" src="https://github.com/user-attachments/assets/e9145e1e-6f5f-4769-8669-1a8d0bc1a216" />
 

----------------------------------------------------------------------------
## Start the  containers

- docker compose up -d  (you start the container)

- docker ps  (check active containers

<img width="1374" height="560" alt="startcontainer" src="https://github.com/user-attachments/assets/0e3b490a-47b8-4456-816e-f3d5b426da9c" />

<img width="1322" height="288" alt="livecontainers" src="https://github.com/user-attachments/assets/9e631d06-12b0-405b-bd78-bfef26e680c5" />


----------------------------------------------------------------------------
## Config  Drupal

- Choose language
- Choose profile
- Verify requirements
  - Database type
  - Database name
  - Database username
  - Database password
- Setup database
- Install site
- Configure site

- With Docker and Drupal, I was able to get a fullu working CMS environment!

<img width="1058" height="861" alt="setupdatabase" src="https://github.com/user-attachments/assets/5f45da85-3f0e-47ef-a9e4-9f233b9d603c" />
<img width="1211" height="722" alt="installing" src="https://github.com/user-attachments/assets/7c7de897-b168-44ea-bd29-fb15d36e6768" />
<img width="1075" height="921" alt="configsite1" src="https://github.com/user-attachments/assets/a5dee34b-2c67-46a3-b7d0-c0b6bf53383e" />
<img width="614" height="513" alt="configsite2" src="https://github.com/user-attachments/assets/66a2819f-4ea0-4e44-805c-63214119012a" />
<img width="1887" height="924" alt="image" src="https://github.com/user-attachments/assets/ce8fa9e1-c93d-44ce-b36b-0faf568197d6" />


-------------------------------------------------------------------------

## Sources
- https://hub.docker.com/_/drupal
- https://hub.docker.com/_/mariadb


