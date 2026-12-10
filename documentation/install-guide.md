# Tutorial Container Installation Guide

## Introduction
This container's purpose is to introduce how to the installation process of a Docker Compose devcontainer works.

## Before you begin
The container is able to run on any x86 architecture, regardless of the Operating System you are running. Make sure you are connected to WiFi (as you will neeed it to download dependencies, and the Docker App).

## Installation process

#### 1. Install Docker Compose
Head to the [Docker Compose Documentation](https://docs.docker.com/compose/install/) and follow the installation tutorial. Follow the recommended installation procedure.

#### 2. Get the tutorial container files
Clone the present github repository somewhere on your computer. Open the `your-path/flight-dynamics/tutorial-container` folder in your desired code editor. Open the command line (make sure it is opened within the `tutorial-container` folder). 

#### 3. Start the application
```
$ docker compose up
```
This command starts the app. You should see a bunch of logs in the command line. To verify the application is working, head on your browser and type `localhost:8000`. You should see a webpage with a small text. Each refresh should increase the number displayed.