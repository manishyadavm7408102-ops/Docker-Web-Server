# Docker Web Server

## 1. Project Overview
This project demonstrates how to deploy and run a static website inside a Docker container using the Nginx web server.

The website is containerized using Docker and accessed through a web browser.

## 2. Project Objectives
- Create a Docker-based web server.
- Deploy a static HTML website using Nginx.
- Build and manage Docker images.
- Run and monitor Docker containers.
- Perform container health checks.

## 3. Technologies Used
- Docker
- Docker Desktop
- Nginx
- HTML
- Visual Studio Code
- GitHub

## 4. Project Structure

```text
Docker-Web-Server/
│
├── website/
│   └── index.html
│
├── Dockerfile
│
└── README.md
```

## 5. Dockerfile Configuration

```dockerfile
FROM nginx:alpine

COPY website/ /usr/share/nginx/html/

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

## 6. Build Docker Image

```bash
docker build -t my-web-server .
```

## 7. Run Docker Container

```bash
docker run -d -p 8080:80 --name my-container my-web-server
```

## 8. Access Website

Open the following URL in your browser:

http://localhost:8080

## 9. Container Management

Check running containers:

```bash
docker ps
```

Stop container:

```bash
docker stop my-container
```

Start container:

```bash
docker start my-container
```

View container logs:

```bash
docker logs my-container
```

Monitor resource usage:

```bash
docker stats my-container
```

## 10. Health Check

Check Nginx configuration:

```bash
docker exec my-container nginx -t
```

Check container status:

```bash
docker inspect --format='{{.State.Status}}' my-container
```

## 11. Project Outcome

Successfully built a Docker image, deployed an Nginx web server inside a Docker container, accessed the website through a browser, and performed container management and monitoring.

## 12. Author

GitHub: https://github.com/manishyadavm7408102-ops/Docker-Web-Server
