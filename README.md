# Simple Web App Deployment with Jenkins and Docker

A small static page served by Nginx, built and deployed through two Jenkins pipelines. The page itself is very basic on purpose. The point of this project is the path from a `git push` to a running container.

## Architecture

```mermaid
flowchart LR
    Dev[Developer] -->|git push| GH[GitHub repository]
    GH -->|webhook| CI

    subgraph Server[Jenkins and Docker on the same host]
        CI[CI job<br>clone, check, build] -->|creates| IMG[(Image<br>linux-webapp:v1)]
        CI -->|triggers| CD[CD job: web-app-cd]
        IMG --> CD
        CD -->|replaces| C[Container: simple-webapp<br>Nginx on port 80]
    end

    User[Browser] -->|port 8082| C
```

## How it works

**CI pipeline** (`ci-cd/ci/jenkinsfile`)

1. Clones the `main` branch.
2. Checks that Docker is available and the `Dockerfile` exists.
3. Builds the image `linux-webapp:v1`.
4. Triggers the CD job.

**CD pipeline** (`ci-cd/cd/jenkinsfile`)

1. Checks that the image exists locally.
2. Stops and removes the old container, if there is one.
3. Starts a new container on port `8082`.

The image is not pushed to a registry, so both jobs have to run on the same Docker host.

## Tech used

- Jenkins (declarative pipelines)
- Docker
- Nginx (`nginx:alpine`)
- GitHub webhooks
- HTML and CSS

## Project structure

```
.
├── ci-cd/
│   ├── ci/jenkinsfile    # build pipeline
│   └── cd/jenkinsfile    # deploy pipeline
├── Dockerfile
└── index.html
```

## Run it locally

You need Git and Docker. If you don't have them, install them first.

**Ubuntu**

```bash
sudo apt update
sudo apt install -y git docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
```

**Amazon Linux 2023**

```bash
sudo dnf install -y git docker
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
```

Refresh your group membership so you can run Docker without `sudo` (or log out and log back in), then check it works:

```bash
newgrp docker
docker run hello-world
```

On Windows or macOS, install [Docker Desktop](https://docs.docker.com/get-started/get-docker/) instead.

Now build and run the app:

```bash
git clone https://github.com/NayefAhmed-23/simple-webapp-deployment.git
cd simple-webapp-deployment
docker build -t linux-webapp:v1 .
docker run -d --name simple-webapp -p 8082:80 linux-webapp:v1
```

Then open `http://localhost:8082`.

## Set up the pipelines

Install Jenkins first by following the [official Jenkins installation guide](https://www.jenkins.io/doc/book/installing/linux/).

1. Make sure Jenkins and Docker are on the same machine, and give the `jenkins` user permission to run Docker:
   ```bash
   sudo usermod -aG docker jenkins
   sudo systemctl restart jenkins
   ```
2. Create a pipeline job named `web-app-ci` for CI using the script path `ci-cd/ci/jenkinsfile`.
3. Create a second pipeline job named `web-app-cd` using the script path `ci-cd/cd/jenkinsfile`. Keep this name exactly, because the CI pipeline triggers it by name.
4. In GitHub, add a webhook pointing to `http://<your-jenkins-url>/github-webhook/`.
5. Run the CI job once by hand. After that, pushes should trigger it.

## What I'd improve next

- Tag images with the build number instead of always using `v1`, so rollback is possible.
- Push images to Docker Hub or Amazon ECR.
- Add a health check after deployment.
