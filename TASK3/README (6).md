
AWS EC2 Docker Deployment Project
Project Overview

This project demonstrates deploying Docker containers on an AWS EC2 instance. It covers launching a cost-optimized EC2 instance, installing Docker, and running containers.

Table of Contents:

Prerequisites

Step 1: Launch EC2 Instance

Step 2: Connect to EC2

Step 3: Install Docker

Step 4: Run Docker Containers

Step 5: Verify Deployment


Step 1: Launch EC2 Instance

Login to AWS Management Console.

Navigate to EC2 → Instances → Launch Instances.

Configure the instance:

AMI: ubuntu 

Instance type: t2.micro free tier eligible)=

Key Pair: Create or select an existing key pair for SSH access

Network Settings: Allow SSH (port 22) and HTTP (port 80) in security groups

Launch the instance and note the public IP.

Step 2: Connect to EC2

Open terminal or SSH client.

Connect using the key pair:

ssh -i "your-key.pem" ec2-user@<EC2_PUBLIC_IP>


Ensure you have permissions for your key:

chmod 400 your-key.pem

Step 3: Install Docker

Update the package manager:

sudo yum update -y
Install Docker:

sudo amazon-linux-extras install docker -y


Start Docker service:

sudo service docker start


Add the EC2 user to the Docker group (optional, for running Docker without sudo):

sudo usermod -a -G docker ec2-user


Verify Docker installation:

docker --version

ste:4 Run Docker Containers

Pull a Docker image (example: Nginx):

docker pull nginx


Run a container:

docker run -d -p 80:80 --name my-nginx nginx


-d → run container in detached mode

-p 80:80 → map EC2 port 80 to container port 80

--name my-nginx → container name

Verify container is running:

docker ps

Step 5: Verify Deployment

Open a browser and visit:

http://<EC2_PUBLIC_IP>


 Nginx welcome page.

Optional: Manage Containers

Stop a container:

docker stop my-nginx

Start a container:

docker start my-nginx


Remove a container:

docker rm my-nginx

Author

Rutuja Patil

AWS EC2 & Docker Deployment






