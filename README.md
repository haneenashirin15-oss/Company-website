
# Company Landing Page

## Project Overview

Company Landing Page is a responsive business website
developed using HTML5 and CSS3.

The website provides information about company services,
business objectives, and contact information.

The application is deployed using Docker and Nginx.

Jenkins Declarative Pipeline automates the CI/CD process
using separate build and deployment servers.

## Technologies Used

- HTML5
- CSS3
- Docker
- Nginx
- Jenkins
- GitHub
- Docker Hub
- Linux

## Project Structure

company-website/

├── index.html
├── style.css
├── Dockerfile
├── Jenkinsfile
└── README.md

## Website Features

1. Responsive navigation bar
2. Hero section
3. About Us section
4. Three service cards
5. Why Choose Us section
6. Contact section
7. Professional footer

## Run Application Locally

Clone the repository:

git clone https://github.com/YOUR_GITHUB_USERNAME/company-website.git

Navigate to the project directory:

cd company-website

Open index.html in your browser.

## Docker Setup

Build Docker image:

docker build -t company-website .

Run Docker container:

docker run -d \
  --name company-website \
  -p 9090:80 \
  company-website

Access application:

http://localhost:9090

Check running containers:

docker ps

Stop container:

docker stop company-website

Remove container:

docker rm company-website

## Docker Hub

Tag the image:

docker tag company-website \
  YOUR_DOCKERHUB_USERNAME/company-website:latest

Login:

docker login

Push image:

docker push \
  YOUR_DOCKERHUB_USERNAME/company-website:latest

## Jenkins CI/CD Architecture

The project uses three main components:

1. Jenkins Controller
2. Build Server
3. Deployment Server

### Jenkins Controller

The Jenkins controller manages the pipeline
and schedules jobs on the configured agents.

It does not build Docker images or deploy containers.

### Build Server

The build server performs:

- GitHub repository checkout
- Docker image build
- Docker Hub authentication
- Docker image push

### Deployment Server

The deployment server performs:

- Docker image pull from Docker Hub
- Stop previous application container
- Remove previous application container
- Start the latest application container
- Verify application availability

## Jenkins Credentials

Configure the following Jenkins credentials:

1. dockerhub-credentials
   - Type: Username with password
   - Password: Docker Hub access token

2. deployment-ssh-key
   - Type: SSH Username with private key
   - Private key: Deployment server SSH key

Never store passwords, access tokens, or private keys
directly inside the Jenkinsfile.

## Jenkins Agent Labels

Build Server:

build-server

Deployment Server:

deployment-server

## Deployment Process

1. Push application changes to GitHub.
2. Jenkins starts the pipeline.
3. Jenkins checks out the GitHub repository.
4. Build server creates the Docker image.
5. Build server pushes the image to Docker Hub.
6. Deployment server pulls the latest image.
7. Previous application container is stopped and removed.
8. New container starts on port 9090.
9. Jenkins verifies the deployment.

## Access Deployed Application

http://YOUR_DEPLOYMENT_SERVER_IP:9090

## Security Notes

- Use Jenkins Credentials for secrets.
- Use Docker Hub access tokens.
- Use SSH keys for deployment authentication.
- Verify SSH host keys.
- Restrict access to server ports.
- Never commit private keys or passwords to GitHub.

## Project Result

The Company Landing Page is hosted using Nginx
inside a Docker container.

Jenkins automates the complete CI/CD process
with separate build and deployment servers.

## Author

Company Landing Page Project
