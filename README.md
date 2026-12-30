# Jenkins CI/CD Pipeline with SonarQube and Docker

A simple CI/CD pipeline of the type I worked on during my DevOps internship at
Hisan Labs, Pune. On every code push, GitHub sends a webhook to Jenkins, Jenkins
runs tests and a SonarQube code scan, builds a Docker image, pushes it to
Docker Hub, and deploys it on an AWS EC2 instance.

![Pipeline flow](docs/screenshots/pipeline-flow.png)

## How it works

1. Developer pushes code to GitHub.
2. GitHub webhook triggers the Jenkins pipeline automatically.
3. Jenkins installs dependencies and runs the unit tests (pytest).
4. SonarQube scans the code for bugs and code smells.
5. Jenkins builds a Docker image tagged with the build number.
6. The image is pushed to Docker Hub.
7. Jenkins connects to the EC2 instance over SSH, pulls the new image and
   restarts the container.

## Tech stack

- Jenkins (declarative pipeline)
- GitHub webhooks
- SonarQube
- Docker and Docker Hub
- AWS EC2 (Ubuntu)
- Python Flask sample application

## Setup steps

1. Install Jenkins, Docker and the SonarQube Scanner plugin on the Jenkins server.
2. Create credentials in Jenkins: `dockerhub-creds` (Docker Hub username/password)
   and `ec2-ssh-key` (SSH key for the EC2 instance).
3. Add the SonarQube server in Jenkins under Manage Jenkins > System.
4. Create a Pipeline job pointing to this repository (Pipeline script from SCM).
5. In the GitHub repository, add a webhook with payload URL
   `http://<jenkins-server>:8080/github-webhook/` and content type `application/json`.
6. Set the `EC2_HOST` environment variable in the Jenkins job to the EC2 public IP.
7. Push a commit and watch the pipeline run end to end.

## Run the app locally

```bash
pip install -r app/requirements.txt
python app/app.py
# open http://localhost:5000/health
```

## Honest note

The Flask app and its tests were run and verified locally. The Jenkinsfile,
webhook and EC2 deploy steps follow the same setup I used during my internship,
but this exact pipeline was not run against a live Jenkins server or a real
EC2 instance from this repository. No real credentials are stored in this repo;
all secrets come from Jenkins credentials.
