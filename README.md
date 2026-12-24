# AWS EC2 Docker Nginx Project

## Project 03 - Set Up Web App in Cloud

## What I Did
- Launched Amazon EC2 (Amazon Linux)
- Installed Docker
- Ran Nginx container on port 80
- Opened web app using Public IP

## Commands Used
sudo yum install -y docker
sudo systemctl start docker
sudo docker run -d -p 80:80 --name webapp nginx

## Result
Welcome to nginx page opened successfully in browser.
