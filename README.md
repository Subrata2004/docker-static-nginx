Dockerized Static Website Deployment Using Nginx

A beginner-friendly DevOps project that packages a static HTML/CSS website into a lightweight **Nginx Alpine** Docker container.

## Tech Stack
- **Docker** (Containerization)
- **Nginx (Alpine)** (Lightweight web server)
- **HTML / CSS** (Static frontend)

## Project Structure
```text
docker-static-nginx/
├── index.html
├── style.css
├── Dockerfile
└── README.md
```

## How the Dockerfile Works
```dockerfile
FROM nginx:alpine                         # Lightweight base image (~40-50 MB)
RUN rm -rf /usr/share/nginx/html/*        # Remove default Nginx welcome page
COPY index.html style.css /usr/share/nginx/html/  # Copy site files into web root
EXPOSE 80                                 # Document HTTP port inside container
CMD ["nginx", "-g", "daemon off;"]        # Keep Nginx in foreground (PID 1)
```

> **Why `daemon off;`?** A Docker container stays alive only while its main process runs in the foreground. Without `daemon off;`, Nginx moves to the background and the container exits immediately.

## Build & Run Commands
```powershell
# 1. Build the Docker image (notice the lowercase name and trailing dot)
docker build -t static-nginx-site:v1 .

# 2. Run the container in the background, mapping PC port 8080 -> container port 80
docker run -d --name my-nginx-site -p 8080:80 static-nginx-site:v1

# 3. Verify the container is running
docker ps
```

Open **`http://localhost:8080`** in your browser to view the deployed website.

## Troubleshooting Notes
- **`error during connect ... dockerDesktopLinuxEngine`:** Docker Desktop is not running. Start Docker Desktop and wait for "Engine running."
- **`unknown shorthand flag: 't'`:** Check for typos like `bulid` instead of `build`.
- **Capital letters in image name:** Docker image tags must be all lowercase (`static-nginx-site:v1`).
- **Missing space before `.`:** Always put a space between the tag and the dot (`v1 .`).

## Cleanup Commands
```powershell
docker stop my-nginx-site
docker rm my-nginx-site
docker rmi static-nginx-site:v1
```
