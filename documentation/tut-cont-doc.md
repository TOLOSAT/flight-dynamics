# Tutorial Container documentation

## Introduction
The `tutorial-container` is a Docker Compose application created by following the tutorial [here](https://docs.docker.com/compose/gettingstarted/). The present document will explain the purpose of each file present.


## File list

### The `.dockerignore` file
"Docker sends everything in your project directory to the daemon when it builds an image. Without .dockerignore, that includes your .env file (which may contain secrets) and any cached Python bytecode. Excluding them keeps builds fast and avoids accidentally baking sensitive values into an image layer."

You can add folder names, extension types, and any and all Regular Expressions (as in a `.gitignore` file).


### The `compose.yaml` file
"This Compose file defines two services:

- The web service uses an image that's built from the Dockerfile in the current directory. It maps port 8000 on the host to port 5000 on the container where Flask listens by default.

- The redis service uses a public Redis image pulled from the Docker Hub registry."


The YAML file contains the entire structure of the application : it manages **services**, **networks**, and **volumes**.
- A **service** is an abstract concept (according to the Docker documentation) implemented on platforms by running containers. In other word, a service is an instance of a container. For example, imagine `Core Functions` which would be a container with multiple calculation functions. You could launch multiple instances, each with the purpose of returning a particular calculation (Note this is purely an example, and not an architecture recommandation, nor is it neceessarily what the flight dynamics team implemented).

- Services *communicate* with each other through **networks**. In the Compose Specification, a network is a platform capability abstraction to establish an IP route between containers within services connected together.

- Services *store and share* persistent data into **volumes**. The Specification describes such a persistent data as a high-level filesystem mount with global options.

Lastly, note that the second line of `compose.yaml` calls for the inclusion of `infra.yaml` which contains the description of the services and volumes required for the application. 

### The `Dockerfile` file
This file was provided by Docker in the documentation. Refer to the [Docker Website](https://docs.docker.com/reference/dockerfile/) for documentation on how to redact a Dockerfile.