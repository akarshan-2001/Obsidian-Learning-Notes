

## 1. Image Commands

| Command                                        | Purpose                           |
| ---------------------------------------------- | --------------------------------- |
| `docker pull nginx  / docker pull nginx:3.1.2` | Download an image from Docker Hub |
| `docker images`                                | List all images                   |
| `docker build -t app:v1 .`                     | Build an image from Dockerfile    |

## 2. Container Commands

| Command                             | Purpose                                       |
| ----------------------------------- | --------------------------------------------- |
| `docker run app:v1`                 | Create and start a new container              |
| `docker run -d -p 8080:8080 app:v1` | Run container in background with port mapping |
| `docker ps`                         | List running containers                       |
| `docker ps -a`                      | List all containers                           |
| `docker stop <container_id>`        | Stop a container                              |
| `docker start <container_id>`       | Start a stopped container                     |
| `docker restart <container_id>`     | Restart a container                           |
| `docker rm <container_id>`          | Remove a container                            |

## 3. Monitoring & Debugging Commands

| Command | Purpose |
|---|---|
| `docker logs <container_id>` | View container logs |
| `docker logs -f <container_id>` | Follow live logs |
| `docker exec -it <container_id> bash` | Access container terminal |
| `docker inspect <container_id>` | View container details |
| `docker stats` | View container resource usage |

## 4. System Commands

| Command               | Purpose                        |
| --------------------- | ------------------------------ |
| `docker --version`    | Check Docker version           |
| `docker info`         | View Docker system information |
