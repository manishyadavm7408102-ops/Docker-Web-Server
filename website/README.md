
# Docker Web Server

## Project Overview
This project demonstrates how to deploy a static website using Docker and Nginx.

## Technologies Used
- Docker
- Nginx
- HTML
- VS Code

## Features
- Dockerized web server
- Lightweight Nginx image
- Website accessible through browser

## How to Build

docker build -t my-web-server .

## How to Run

docker run -d -p 8080:80 --name my-container my-web-server

## Browser URL

http://localhost:8080

