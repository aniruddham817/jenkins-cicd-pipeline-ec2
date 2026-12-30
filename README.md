# Jenkins CI/CD Pipeline with SonarQube and Docker

![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D24939) ![Docker](https://img.shields.io/badge/Docker-Container-2496ED) ![SonarQube](https://img.shields.io/badge/SonarQube-Code%20Quality-4E9BCD) ![AWS EC2](https://img.shields.io/badge/AWS-EC2-FF9900) ![Python](https://img.shields.io/badge/Python-Flask-3776AB)

A complete CI/CD pipeline of the type I worked on during my DevOps internship at Hisan Labs, Pune. Every code push triggers Jenkins through a GitHub webhook. Jenkins runs the unit tests, scans the code with SonarQube, builds and pushes a Docker image, and deploys the new version on an AWS EC2 instance — no manual deployment steps.

![Pipeline flow](docs/screenshots/pipeline-flow.png)

## Features

- Automatic build trigger through GitHub webhooks on every push
- Unit tests with pytest as the first quality gate
- SonarQube static code analysis inside the pipeline
- Docker image build with build-number tagging, pushed to Docker Hub
- Automated deployment to AWS EC2 over SSH with container restart
- All secrets managed through Jenkins credentials, nothing stored in the repo

## Tech Stack

| Area | Tools |
| --- | --- |
| CI/CD | Jenkins (declarative pipeline), GitHub webhooks |
| Code quality | SonarQube |
| Containers | Docker, Docker Hub |
| Cloud | AWS EC2 (Ubuntu) |
| Application | Python, Flask, pytest |

## How It Works

1. Developer pushes code to GitHub.
2. GitHub webhook triggers the Jenkins pipeline automatically.
3. Jenkins installs dependencies and runs the unit tests (pytest).
4. SonarQube scans the code for bugs and code smells.
5. Jenkins builds a Docker image tagged with the build number.
6. The image is pushed to Docker Hub.
7. Jenkins connects to the EC2 instance over SSH, pulls the new image and restarts the container.

## Screenshots

Application running locally, verified with curl:

![App running](docs/screenshots/app-running.png)

Unit tests passing:

![Pytest output](docs/screenshots/pytest-output.png)

## Prerequisites

- Jenkins server with Docker and the SonarQube Scanner plugin installed
- SonarQube server reachable from Jenkins
- Docker Hub account
- AWS EC2 Ubuntu instance with Docker installed and SSH access

## Setup

1. Create credentials in Jenkins: `dockerhub-creds` (Docker Hub username/password) and `ec2-ssh-key` (SSH key for the EC2 instance).
2. Add the SonarQube server under Manage Jenkins > System.
3. Create a Pipeline job pointing to this repository (Pipeline script from SCM).
4. In the GitHub repository, add a webhook with payload URL `http://<jenkins-server>:8080/github-webhook/` and content type `application/json`.
5. Set the `EC2_HOST` environment variable in the Jenkins job to the EC2 public IP.
6. Push a commit and watch the pipeline run end to end.

## Run the App Locally

```bash
pip install -r app/requirements.txt
python app/app.py
# open http://localhost:5000/health

python -m pytest app/test_app.py -v
```

## Project Structure

```text
.
├── Jenkinsfile               # Declarative pipeline definition
├── Dockerfile                # Application image build
├── sonar-project.properties  # SonarQube project settings
├── app/
│   ├── app.py                # Flask sample application
│   ├── test_app.py           # Unit tests
│   └── requirements.txt
└── docs/screenshots/         # Pipeline diagram and run screenshots
```

## Honest Note

The Flask app and its tests were run and verified locally, as shown in the screenshots above. The Jenkinsfile, webhook and EC2 deploy steps follow the same setup I used during my internship, but this exact pipeline was not run against a live Jenkins server or a real EC2 instance from this repository. No real credentials are stored in this repo; all secrets come from Jenkins credentials.

## Author

**Aniruddha Mule** — DevOps Engineer

- LinkedIn: https://www.linkedin.com/in/aniruddha9/
- GitHub: https://github.com/aniruddham817
- Portfolio: https://aniruddha.online
- Blog: https://devopswithaniruddha.hashnode.dev/
