# DevOps Lab 2 — Containerising a Node.js App 🐳

A hands-on DevOps lab where I created a small Node.js application, packaged it into a Docker image, ran it as a container, and practised repeatable build and run commands with a Makefile.

The exercise focuses on the fundamentals of taking application code and turning it into a portable container image that can be built and run consistently.

## Project goals

- Create a simple Node.js application.
- Define its container environment with a Dockerfile.
- Build a Docker image locally.
- Run the application inside a Docker container.
- Use Makefile targets to simplify common Docker commands.
- Practise tracking project changes and a versioned `v1.0.0` release in Git.

## Technology stack

| Tool | Purpose |
|---|---|
| Node.js 18 | JavaScript runtime for the application |
| Docker | Builds and runs the application container |
| Dockerfile | Defines the image base and startup command |
| Make | Provides shortcuts for build, run, and cleanup tasks |
| Git and GitHub | Version control and project hosting |

## How it works

```mermaid
flowchart TD
    A[Node.js source: app.js] --> B[Dockerfile]
    B --> C[Docker build]
    C --> D[devops-hello image]
    D --> E[Docker run]
    E --> F[Node.js app runs in container]
    G[Makefile] --> C
    G --> E
    G --> H[Remove image]
```

## Project structure

```text
devops-lab2/
├── app.js       # Small Node.js application
├── Dockerfile   # Instructions for building the Docker image
├── Makefile     # Shortcuts for Docker build, run, and cleanup
└── README.md    # Project documentation
```

## Implementation walkthrough

### 1. Created the Node.js application

The application source is in `app.js`. It uses Node.js' built-in console output and prints a simple DevOps greeting.

### 2. Wrote the Dockerfile

The Dockerfile uses the lightweight `node:18-alpine` base image, copies `app.js` into the image, and configures Node.js to execute the file when the container starts.

```dockerfile
FROM node:18-alpine
COPY app.js .
CMD ["node","app.js"]
```

This keeps the container definition small and makes the application start automatically when the image is run.

### 3. Built the Docker image

The Makefile defines a `build` target that runs:

```bash
docker build -t devops-hello .
```

This builds an image from the Dockerfile in the current directory and tags it as `devops-hello`.

### 4. Ran the container

The `run` target executes:

```bash
docker run --rm devops-hello
```

Docker creates a container from the image, runs the Node.js application, and removes the stopped container afterwards because of `--rm`.

### 5. Cleaned up the image

The `clean` target runs:

```bash
docker rmi devops-hello
```

This removes the local image when it is no longer needed (provided no remaining container is using it).

## Run the project locally

### Prerequisites

- Git
- Docker Engine or Docker Desktop
- Make (optional, if you want to use the Makefile shortcuts)

Clone the repository:

```bash
git clone https://github.com/oluwaloseyiT/devops-lab2.git
cd devops-lab2
```

Build the image:

```bash
make build
```

Run the container:

```bash
make run
```

Remove the image:

```bash
make clean
```

### Run Docker commands without Make

You can also run each command directly:

```bash
docker build -t devops-hello .
docker run --rm devops-hello
docker rmi devops-hello
```

## Makefile reference

| Target | Command | Description |
|---|---|---|
| `make build` | `docker build -t devops-hello .` | Builds the Docker image |
| `make run` | `docker run --rm devops-hello` | Runs a temporary container |
| `make clean` | `docker rmi devops-hello` | Removes the local image |

## Version control and release practice

As part of the lab, I practised saving the work in Git history, linking the project to GitHub, and creating a tagged `v1.0.0` release. Version tags make it easier to identify a known project state and refer back to a specific release.

## What I learned

This project gave me practical experience with:

- The relationship between application source code and a container image.
- Choosing a base image and defining a container startup command.
- Building Docker images with custom tags.
- Running containers and understanding automatic cleanup with `--rm`.
- Using Makefile targets to make repetitive operations easier.
- Removing local Docker images after use.
- Tracking project changes with Git and publishing work on GitHub.
- Applying the basic containerisation workflow used in DevOps environments.

## Possible next improvements

- Add a `.dockerignore` file to control which files enter the build context.
- Add a non-root user to the image.
- Pin the base image to a specific patch version or digest.
- Add automated tests and a CI workflow to build the image on each push.
- Publish versioned images to a container registry.
- Add a health check if the application evolves into a long-running service.

---

**Author:** [Oluwatofunmi Emmanuel Oluwaloseyi](https://github.com/oluwaloseyiT)  
**Repository:** [devops-lab2](https://github.com/oluwaloseyiT/devops-lab2)
