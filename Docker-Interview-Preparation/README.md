# Docker Interview Questions and Answers

## 1. What is Docker and why is it used in DevOps?

Docker is an **open-source containerization platform** used for building, running, and shipping applications.

Docker packages an application along with its dependencies, libraries, and runtime into a container so that it runs consistently across different environments.

### Why is Docker used in DevOps?

DevOps focuses on:
- Faster application delivery
- Automation
- CI/CD pipelines
- Environment consistency
- Easy deployment and scalability

Docker helps achieve these goals by providing lightweight and portable application environments.

---

## 2. How does Docker differ from traditional Virtual Machines?

### Docker Container
•	Uses containerization
•	Shares the host OS kernel
•	Runs via Docker Engine
•	Lightweight
•	Fast startup

### Virtual Machine (VM)
•	Uses virtualization 
•	Each VM has its own OS
•	Runs via Hypervisor (VMware, VirtualBox, etc.)
•	Heavy 
•	Slower

### Difference between Docker and VM

| Docker Container | Virtual Machine |
|---|---|
| Shares host OS kernel | Has its own guest OS |
| Lightweight | Heavier |
| Fast startup | Slower startup |
| Uses Docker Engine | Uses Hypervisor |
| Requires fewer resources | Requires more resources |

---

## 3. Explain the main components of Docker architecture.

Docker is a **client-server architecture**.
The docker client is a service which runs the command, the command is translated using **REST API** and sent to Docker **Daemon Server**. 
Docker Daemon accept the request and interacts with the **operating systems** in order to build **docker images** and **docker containers.**
A **docker images** is used to create a **containers**.
**Docker Registry** is used to store and **distribute Docker images**.

```text
        Docker Client
              |
              | Docker API
              |
        Docker Daemon
              |
       -----------------
       |       |       |
     Images Containers Networks
       |
   Docker Registry
   (Docker Hub / ECR)
```

---

## 4. What is the difference between a Docker image and a container?

### Docker Image

A Docker image is a read-only template that contains application code and dependencies, libraries.

It contains:
- Application code
- Dependencies
- Libraries
- Runtime
- Configuration

### Docker Container

Docker container is a lightweight, standalone executable packages that includes application code, runtime, libraires and configuration.

It provides an isolated environment to run an application.

| Docker Image | Docker Container |
|---|---|
| Read-only template | Instance of an image |
| Used to create containers | Runs the application |
| Stored as image layers | Has a writable container layer |
| Can create multiple containers | Created from an image |
---

## 5. What is a Dockerfile and why is it important?

A Dockerfile is a text file that contains instructions to build a Docker image.

It defines the
- Base image
- Working directory
- Application dependencies
- Application files
- Environment variables
- Startup commands

### Why is it important?

- Automates image creation.
- Maintains consistency across environments.
- Supports CI/CD integration.
- Can be maintained in version control.
- Helps create reproducible builds.

---

## 6. List commonly used Dockerfile instructions.

| Instruction | Description |
|---|---|
| `FROM` | Defines the base image. |
| `WORKDIR` | Sets the working directory. |
| `COPY` | Copies files from the host into the image. |
| `ADD` | Copies files and can extract local tar archives or fetch remote URLs. |
| `RUN` | Executes commands while building the image. |
| `EXPOSE` | Documents the port the application listens on. |
| `ENV` | Sets environment variables. |
| `CMD` | Provides the default command or arguments when a container starts. |
| `ENTRYPOINT` | Defines the main executable for the container. |
| `VOLUME` | Declares a mount point for persistent or external storage. |

---

## 7. How do you optimize a Docker image for smaller size?

To optimize Docker image size, we can:

1. Use lightweight base images such as Alpine when suitable.
2. Use multi-stage builds.
3. Combine related commands to reduce unnecessary layers.
4. Remove unnecessary packages and temporary files.
5. Use a `.dockerignore` file to exclude unnecessary files.
6. Avoid copying unnecessary files into the image.

This improves image size, deployment speed, and security.

---

## 8. Explain the difference between COPY vs ADD, and CMD vs ENTRYPOINT.

### COPY vs ADD

**COPY**
- To copy the files and directories from your local systems into the container image

**ADD**
- Can extract tar files and download URL’s.
- Can automatically extract local tar archives.
- Can fetch files from remote URLs, although `curl` or `wget` in a `RUN` instruction is often preferred.

### CMD vs ENTRYPOINT

**CMD**
- Provides the default command or arguments.
- It Can be overridden when running a container.

**ENTRYPOINT**
- It always executes the main process
- Can not be overridden easily,using `--entrypoint`.
---

## 9. How do you build and run a Docker container from an image?

First, we create a Dockerfile that defines the base image and application setup.

**Step 1: Build the Docker image**

```bash
docker build -t myapp:1.0 .
```

**Step 2: Run the container**

```bash
docker run -d -p 8080:80 myapp:1.0
```

Here:
- `-d` runs the container in the background.
- `-p` maps the host port to the container port.
- `myapp:1.0` is the image name and tag.

---

## 10. What command lists running and all containers?

**List running containers:**

```bash
docker ps
```

**List all containers, including stopped containers:**

```bash
docker ps -a
```
---

## 11. How do you remove containers and images?

We use `docker rm` to remove containers and `docker rmi` to remove images.

**Remove a container:**

```bash
docker rm <container_id>
```

**Remove a container by name:**

```bash
docker rm mycontainer
```

**Forcefully remove a running container:**

```bash
docker rm -f <container_id>
```

**Remove an image:**

```bash
docker rmi <image_id>
```

If a container is running, we can stop it first:

```bash
docker stop <container_id>
docker rm <container_id>
```
---

## 12. How do you check the logs of a running container?

We use the `docker logs` command to check container logs.

**Display container logs:**

```bash
docker logs <container_id>
```

**Follow logs in real time:**

```bash
docker logs -f <container_id>
```

**Display the latest 100 lines:**

```bash
docker logs --tail 100 <container_id>
```

---

## 13. Explain the difference between docker run and docker start.

### docker run

- Creates a new container from an image.
- Starts the newly created container.

Example:

```bash
docker run -d nginx
```

### docker start

- Starts an existing stopped container.
- Does not create a new container.

Example:

```bash
docker start <container_id>
```

---

## 14. What is Docker networking and what types of network drivers are there?

Docker networking allows containers to communicate with each other, the host machine, and external networks.

### Main Docker network drivers

**1. Bridge**
- Default network driver for standalone containers.
- default network type in docker. when we install docker creates virtual network interface by default. containers get IP from this. this is default. containers can communicate only through IP address but no through names. each time container restart we get diff IP. So docker recommends to create user defined bridge network where container_name is used as DNS. 
- Allows containers on the same bridge network to communicate.

**2. Host**
- Shares the host machine's network namespace.
- docker uses host network directly. there is no seperate network for docker. containers directly uses host ports and network

**3. None**
- Disables normal container networking.

**4. Overlay**
- Allows communication between containers running on different Docker hosts.
- Commonly used with Docker Swarm.
---

## 15. What are Docker volumes, and how do they differ from bind mounts?

Docker volumes are used for persistent data storage outside the container's writable layer.

The data remains available even if the container is stopped or deleted, as long as the volume is retained.

### Docker Volume

- Managed by Docker.
- Stored in Docker-managed storage.
- Useful for persistent application data.

Example:

```bash
docker volume create myvolume
docker run -d -v myvolume:/data nginx
```

### Bind Mount

- Maps a specific directory or file from the host machine into a container.
- Useful during development when files need to be shared between the host and container.

Example:

```bash
docker run -d -v /home/ec2-user/app:/app nginx
```

| Docker Volume | Bind Mount |
|---|---|
| Managed by Docker | Managed using host filesystem paths |
| Uses Docker-managed storage | Uses a specific host directory |
| Useful for persistent data | Useful for development and file sharing |

---

## 16. How do you expose ports to the host when running a container?

We use the `-p` option in the `docker run` command to publish a container port to a host port.

Syntax:

```bash
docker run -d -p hostPort:containerPort nginx
```

Example:

```bash
docker run -d -p 8080:80 nginx
```

Here:
- `8080` is the host port.
- `80` is the container port.

We can also use `-P` to publish ports declared using `EXPOSE` to dynamically assigned host ports.

Example:

```bash
docker run -d -P nginx
```

---

## 17. What is Docker Compose and why is it useful?

Docker Compose is a tool used to define and manage multi-container Docker applications using a YAML configuration file. (or)
It is useful to define several containers inside YAML file. instead of multiple commands for building, running, creation of networks, volumes, etc..
declaravtive way of defining the container as services, we can mention dependency also here.. we can build all images at a time, run the containers and stop the containers, restart containers, etc.

The configuration file is generally named:

```text
docker-compose.yml
```

### Why is Docker Compose useful?

**1. Manages multiple containers**

Example application:
- Frontend
- Backend
- MySQL database
- MongoDB database

**2. Simplifies local development**

Developers can start multiple services using a single command.

**3. Automatic networking**

Docker Compose creates a default network so services can communicate with each other by service name.

**4. Easy configuration management**

We can define:
- Images
- Ports
- Environment variables
- Volumes
- Networks
- Dependencies

**Common commands:**

Start services:

```bash
docker compose up -d
```

Stop services:

```bash
docker compose down
```

Check services:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs
```

---

## 18. How do you define services in a docker-compose.yml file?

Services are defined under the `services:` section.

Each service represents a container configuration.

Example:

```yaml
services:
  frontend:
    image: nginx
    ports:
      - "8080:80"

  mysql:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: example
```

Each service can include:
- Image
- Ports
- Environment variables
- Volumes
- Networks
- Dependencies

For real projects, use secure secret management rather than hardcoding passwords in the Compose file.

---

## 19. How can you scale services using Docker Compose?

We can scale services using the `--scale` option.

Example:

```bash
docker compose up -d --scale app=3
```

This starts three instances of the `app` service, provided the service configuration supports multiple instances.

In Docker Swarm, we can define the desired number of replicas using `deploy.replicas`.

---

## 20. How would you troubleshoot a container that fails to start?

First, I check the container status and then investigate the logs and configuration.

**Step 1: Check container status**

```bash
docker ps -a
```

**Step 2: Check container logs**

```bash
docker logs <container_id>
```

**Step 3: Inspect container configuration**

```bash
docker inspect <container_id>
```

**Step 4: Check resource usage**

```bash
docker stats
```

**Step 5: Check port conflicts**

```bash
ss -tulnp
```

I also verify environment variables, volume mounts, network connectivity, and application configuration.

After identifying the root cause, I fix the issue and restart the container if required.

---

## 21. How do you implement Docker in a CI/CD pipeline?

In a CI/CD pipeline, Docker is used to package applications into images and deploy them consistently.

### Typical CI/CD flow

1. Developer pushes code to Git.
2. CI/CD pipeline gets the latest source code.
3. Build the application.
4. Build the Docker image.
5. Tag the image with a version.
6. Push the image to a Docker registry such as Docker Hub or Amazon ECR.
7. Deploy the image to the target environment.

Example commands:

```bash
docker build -t myapp:1.0 .
docker tag myapp:1.0 username/myapp:1.0
docker push username/myapp:1.0
```

This provides consistent application packaging across development, testing, and production environments.

---

## 22. How would you manage secrets in Dockerized applications?

Secrets should never be hardcoded in Dockerfiles or included in Docker images.

We can manage secrets using:
- Docker Secrets in Docker Swarm.
- AWS Secrets Manager.
- HashiCorp Vault.
- Secure CI/CD secret variables.

Secrets should be provided securely at runtime with appropriate access controls.

---

## 23. What are multi-stage builds and why are they useful?

A multi-stage build allows us to use multiple `FROM` instructions in a Dockerfile.
use multi stage builds
multi stage builds contains multiple FROM insstructions in a single Dockerfile. Each FROM insstruction is considered as one stage. usually first stage will have heavy tools for development, cache, compilers, dev only dependencies, etc. we need only output to run the application. we dont need others. we can copy the required output to next stage. so that we can reduce size and improve security

It separates the build environment from the final runtime environment.

### Example

```dockerfile
# Build stage
FROM maven:3.9-eclipse-temurin-17 AS build

WORKDIR /app

COPY pom.xml .
COPY src ./src

RUN mvn package -DskipTests

# Runtime stage
FROM eclipse-temurin:17-jre

WORKDIR /app

COPY --from=build /app/target/*.jar
