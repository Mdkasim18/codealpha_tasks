# CodeAlpha Docker Web Server

## Project Objective
Deploy a web server using Docker and Nginx on AWS EC2.

## Technologies Used
- AWS EC2
- Docker
- Nginx
- HTML

## Docker Commands

Build Image:
docker build -t codealpha-webserver .

Run Container:
docker run -d --name webserver -p 80:80 codealpha-webserver

List Containers:
docker ps

Stop Container:
docker stop webserver

Start Container:
docker start webserver

## Outcome
Successfully deployed a containerized web server on AWS EC2 using Docker.
EOF
