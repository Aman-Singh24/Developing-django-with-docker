### Django Docker Project

## Project Overview

    This project demonstrates how to containerize a Django application using Docker.
    It allows you to run the Django development server inside a Docker container with proper port mapping, ensuring your application is easily deployable and isolated from the host system environment.


## Project Structure

myproject/
├── Dockerfile
├── manage.py
├── myproject/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── app/                 # Example Django app
│   ├── models.py
│   ├── views.py
│   └── ...
└── README.md

## Prerequisites

   1. Installations.
        -- Docker Dekstop and logged in it
        -- Docker Hub
        -- Vscode

   2. Understanding of this below given topic.
        -- Django installation and project set-up
        -- Docker images and it's basic commands
        -- Docker Container and it's basic commands
        -- Port Binding, port mapping and why we need to bind the port with different container port

    

## Work Flow

    Create Dockerfile
        ↓
    docker build
        ↓
    docker run
        ↓
    Open browser


## Build the Docker image form the docker hub
    Do this being inside the main directry where the Docker file is present

    --------> docker build -t django-basic .

## Check if the image is created or not

    ------> docker images

## Run the Docker container 
   
    --------> docker run -p 8000:8000 django-basic

## Run this Port in the Browser 

    ------> http://localhost:8000   and You should see the django Welcome  page 