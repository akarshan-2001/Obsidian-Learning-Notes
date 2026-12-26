

**Docker** is an open-source platform used to containerize applications.

Docker is a virtualisation software  that makes development & deploying applications easy

It packages an application along with its dependencies, libraries, and configurations into a lightweight, portable unit called a **container**. 

It solves the _it works on my machine_ problem.




**Key terms:**

- **Docker Image:** A blueprint used to create containers.
    
- **Docker Container:** A running instance of an image.
    
- **Dockerfile:** Instructions used to build a Docker image.
    
- **Docker Hub:** A registry used to store and share Docker images.
    
- **Docker Compose:** A tool to run multiple containers together.


-----------------------------

# Docker Images and Containers


### 1. Docker Image

A Docker Image is a **read-only template or blueprint** containing everything required to run an application, including application code, runtime, libraries, dependencies, and configurations.

- Used to create Docker containers.
- Can be shared through Docker Hub.
- Multiple containers can be created from the same image.
  
  

### 2. Docker Container

A Docker Container is a **running instance of a Docker Image** that provides an isolated environment to execute an application.

- Runs the application packaged inside the image.
- Has an isolated filesystem and process environment.
- Multiple containers can be created from the same image.

### Example for Docker Images and Containers:

### Spring Boot Application

```
**Flow: How Docker Image and Container Are Created**

	            Spring Boot Source Code
			    ↓
				Maven Build
			    ↓
				app.jar
		        ↓
				Create Dockerfile
		        ↓
				docker build -t springboot-app:v1 .
		        ↓
				Docker Image Created
		        ↓
				docker run -p 8080:8080 springboot-app:v1
			    ↓
				Docker Container Created & Started
		        ↓
				Running Spring Boot Application
```



### Commands

```bash
# Build Docker Image
docker build -t springboot-app:v1 .

# Run Docker Container
docker run -p 8080:8080 springboot-app:v1

```



----------


# Docker Port Binding


Port binding maps a port on the host machine to a port inside a Docker container.
It allows applications running inside containers to be accessed from outside the container.

Syntax:

```
docker run -p <host-port>:<container-port> <image-name>
```


Example:

```
docker run -d -p 8080:9090 springboot-app:v1
```



- First `8080` → Host machine port
- Second `9090` → Container port
- `-p` → Publishes/maps the container port to the host.

## How Port Binding Works

Example: Spring Boot application running inside a Docker container on port 8080.

    Browser
       |
       | http://localhost:8080
       |
    Host Machine
       |
       | Port 8080 (local main machine port)
       |
    Docker Port Mapping
       |
       | 8080 → 9090
       |
    Docker Container
       |
       | Port 9090 (Docker contianer's port)
       |
    Spring Boot Application
    


------


## Docker – Important Interview Key Points


- **Tag** identifies an image version (e.g., `springboot-app:v1`). 
  If omitted, Docker defaults to `latest`.
  
- One image can be used to create multiple containers.
  
- We can directly use `docker run` without manually pulling an image. Docker automatically downloads it from docker hub if unavailable locally.
  
- Containers are isolated from each other.
  
- Stopping a container does not delete it.
  
- Removing a container does not automatically remove its image.
  
- Container data is temporary by default. Use Docker Volumes for persistent storage.
  
- Docker containers share the host OS kernel, unlike VMs, which have separate Guest OS installations. 
  
  
  
  ![[Pasted image 20261128000732.png]]