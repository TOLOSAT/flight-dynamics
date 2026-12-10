# Tutorial Container Installation Guide

## Introduction
This container's purpose is to introduce how to the installation process of a Docker Compose devcontainer works.

## Before you begin
The container is able to run on any x86 architecture, regardless of the Operating System you are running. Make sure you are connected to WiFi (as you will neeed it to download dependencies, and the Docker App).

## Installation process

### 1. Install Docker Compose
Head to the [Docker Compose Documentation](https://docs.docker.com/compose/install/) and follow the installation tutorial. Follow the recommended installation procedure. This repository (as of writing this) works under version 4.100 of Docker Desktop.

The procedure fails to detail certain steps. If you encounter issues or have doubts refer to the rest of this subsection.
During the installation, Docker Desktop asks for a simulated Linux environment : **choose WSL2**.

You will be asked whether you wish to install locally, or globally. The latter requires an elevation of privilege. Global installation is not a requirement. **You should install it locally** (unless you plan on using Docker Desktop with multiple different users on your computer). 

You may encounter
```
Docker Desktop requires the "Virtual Machine Platform" Windows feature, which is not enabled on this machine.
(...)
```
This error is due to the absence of elevation of privilege (cf. the previous point). To solve this, run `wsl --install` in an administrative PowerShell. Restart your computer and re-run the installer.
Alternatively, you can just re-run the installer and choose "All-users installation" which enables the feature for you.

### 2. Get the tutorial container files
Clone the present github repository somewhere on your computer. Open the `your-path/flight-dynamics/tutorial-container` folder in your desired code editor. Open the command line (make sure it is opened within the `tutorial-container` folder). 

### 3. Start the application
```
$ docker compose up
```
This command starts the app. You should see a bunch of logs in the command line. To verify the application is working, open `http://localhost:8000` in a browser. You should see a webpage with a small text. Each refresh should increase the number displayed.