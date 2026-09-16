<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🐳 Hands-On Docker Training Manual</h1><p><strong>Environment:</strong> Amazon Linux / RHEL / CentOS / Ubuntu<br><strong>Level:</strong> Basic → Intermediate → Advanced<br><strong>Goal:</strong> Docker / DevOps Hands-On Practice &amp; Interview Preparation</p><hr><h1>📘 Chapter 1: Setup &amp; Basics</h1><h2>🧪 Lab 1.1 — Verify Docker Installation</h2><p>Check the installed Docker version:</p><pre><code class="language-bash">docker --version
</code></pre><p>View Docker system information:</p><pre><code class="language-bash">docker info
</code></pre><hr><h2>🧪 Lab 1.2 — Run Your First Container</h2><p>Run the official Hello World container:</p><pre><code class="language-bash">docker run hello-world
</code></pre><h3>🎯 Objective</h3><p>Verify that Docker is correctly installed and able to create and run containers.</p><hr><h1>📦 Chapter 2: Docker Images</h1><h2>🧪 Lab 2.1 — Pull Docker Images</h2><p>Pull commonly used images:</p><pre><code class="language-bash">docker pull ubuntu:latest
docker pull nginx
docker pull mysql:8
</code></pre><p>List downloaded images:</p><pre><code class="language-bash">docker images
</code></pre><hr><h2>🧪 Lab 2.2 — Build a Custom Docker Image</h2><p>Create a file named <code inline="">Dockerfile</code>:</p><pre><code class="language-dockerfile">FROM ubuntu:latest

RUN apt-get update &amp;&amp; apt-get install -y curl

CMD ["curl", "--version"]
</code></pre><p>Build the image:</p><pre><code class="language-bash">docker build -t mycurl .
</code></pre><p>Run the image:</p><pre><code class="language-bash">docker run mycurl
</code></pre><h3>🎯 Objective</h3><p>Understand the basic workflow:</p><pre><code class="language-text">Dockerfile
    ↓
docker build
    ↓
Docker Image
    ↓
docker run
    ↓
Container
</code></pre><hr><h1>🚀 Chapter 3: Docker Containers</h1><h2>🧪 Lab 3.1 — Run an Interactive Ubuntu Container</h2><pre><code class="language-bash">docker run -it ubuntu /bin/bash
</code></pre><p>This starts an Ubuntu container and opens an interactive shell.</p><hr><h2>🧪 Lab 3.2 — Run Nginx in Detached Mode</h2><pre><code class="language-bash">docker run -d -p 8080:80 nginx
</code></pre><p>Verify the running container:</p><pre><code class="language-bash">docker ps
</code></pre><p>The port mapping is:</p><pre><code class="language-text">Host Port 8080 → Container Port 80
</code></pre><hr><h2>🧪 Lab 3.3 — Automatically Remove a Container</h2><p>Run a temporary container:</p><pre><code class="language-bash">docker run --rm ubuntu echo "Hello Docker"
</code></pre><p>The <code inline="">--rm</code> option automatically removes the container after it exits.</p><hr><h1>📂 Chapter 4: Docker Volumes</h1><h2>🧪 Lab 4.1 — Create and Mount a Volume</h2><p>Create a Docker volume:</p><pre><code class="language-bash">docker volume create mydata
</code></pre><p>Mount the volume into a container:</p><pre><code class="language-bash">docker run -v mydata:/app/data ubuntu ls /app/data
</code></pre><p>List Docker volumes:</p><pre><code class="language-bash">docker volume ls
</code></pre><hr><h2>🧪 Lab 4.2 — Persist MySQL Data</h2><p>Run MySQL with a persistent volume:</p><pre><code class="language-bash">docker run -d \
  -v mysql_data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=root \
  mysql:8
</code></pre><h3>🎯 Objective</h3><p>Understand that container data can be persisted outside the container's writable layer using Docker volumes.</p><hr><h1>🔍 Chapter 5: Logs &amp; Debugging</h1><h2>🧪 Lab 5.1 — View Container Logs</h2><pre><code class="language-bash">docker logs &lt;container_id&gt;
</code></pre><p>Follow logs continuously:</p><pre><code class="language-bash">docker logs -f &lt;container_id&gt;
</code></pre><hr><h2>🧪 Lab 5.2 — Execute a Command Inside a Container</h2><pre><code class="language-bash">docker exec -it &lt;container_id&gt; /bin/bash
</code></pre><p>If Bash is unavailable, use:</p><pre><code class="language-bash">docker exec -it &lt;container_id&gt; /bin/sh
</code></pre><hr><h2>🧪 Lab 5.3 — Inspect Container Metadata</h2><pre><code class="language-bash">docker inspect &lt;container_id&gt;
</code></pre><p>Use <code inline="">docker inspect</code> to investigate configuration and runtime information.</p><hr><h1>🌐 Chapter 6: Docker Networking</h1><h2>🧪 Lab 6.1 — Create a Docker Network</h2><pre><code class="language-bash">docker network create mynet
</code></pre><p>List Docker networks:</p><pre><code class="language-bash">docker network ls
</code></pre><hr><h2>🧪 Lab 6.2 — Connect Containers Using a Custom Network</h2><p>Run an Nginx container:</p><pre><code class="language-bash">docker run -d \
  --network=mynet \
  --name web \
  nginx
</code></pre><p>Run an Ubuntu container on the same network:</p><pre><code class="language-bash">docker run -it \
  --network=mynet \
  ubuntu ping web
</code></pre><h3>🎯 Objective</h3><p>Understand container-to-container communication using a user-defined Docker network.</p><pre><code class="language-text">Ubuntu Container
       │
       │  ping web
       ↓
   Docker Network
       │
       ↓
 Nginx Container
     (web)
</code></pre><hr><h1>🧹 Chapter 7: Docker Cleanup</h1><h2>🧪 Lab 7.1 — Remove Stopped Containers</h2><pre><code class="language-bash">docker container prune -f
</code></pre><hr><h2>🧪 Lab 7.2 — Remove Dangling Images</h2><pre><code class="language-bash">docker image prune -f
</code></pre><hr><h2>🧪 Lab 7.3 — Full Docker Cleanup</h2><pre><code class="language-bash">docker system prune -a -f
</code></pre><p>⚠️ <strong>Warning:</strong> This can remove unused Docker resources, including unused images, containers, networks, and build cache. Use it carefully, especially on shared or production systems.</p><hr><h1>🧪 Chapter 8: Hands-On Challenges</h1><h2>Challenge 8.1 — Run Nginx on Port 8080</h2><p>Run Nginx so that:</p><pre><code class="language-text">Host Port     → 8080
Container Port → 80
</code></pre><p>Command:</p><pre><code class="language-bash">docker run -d -p 8080:80 nginx
</code></pre><p>Verify:</p><pre><code class="language-bash">docker ps
</code></pre><hr><h2>Challenge 8.2 — Build and Run a Custom Image</h2><p>Create a Dockerfile that:</p><ol><li><p>Uses a Linux base image.</p></li><li><p>Installs a required package.</p></li><li><p>Defines a default command.</p></li><li><p>Builds a custom Docker image.</p></li><li><p>Runs the image as a container.</p></li><li><p>Verifies the container output.</p></li></ol><hr><h2>Challenge 8.3 — Multi-Container Networking</h2><p>Create two containers:</p><pre><code class="language-text">Container 1 → Web Application
Container 2 → Database
</code></pre><p>Requirements:</p><ol><li><p>Create a custom Docker network.</p></li><li><p>Connect both containers to the network.</p></li><li><p>Verify container-to-container communication.</p></li><li><p>Inspect the network.</p></li><li><p>Verify the connected containers.</p></li></ol><hr><h1>🐳 Chapter 9: Docker Compose</h1><h2>🧪 Lab 9.1 — Create a Simple Compose Application</h2><p>Create a file named:</p><pre><code class="language-text">docker-compose.yml
</code></pre><p>Add:</p><pre><code class="language-yaml">services:
  web:
    image: nginx
    ports:
      - "8080:80"

  db:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: root
    volumes:
      - db_data:/var/lib/mysql

volumes:
  db_data:
</code></pre><p>Start the application:</p><pre><code class="language-bash">docker compose up -d
</code></pre><p>Check the running services:</p><pre><code class="language-bash">docker compose ps
</code></pre><p>View logs:</p><pre><code class="language-bash">docker compose logs
</code></pre><p>Stop and remove the application:</p><pre><code class="language-bash">docker compose down
</code></pre><h3>🎯 Architecture</h3><pre><code class="language-text">             Docker Compose
                   │
          ┌────────┴────────┐
          ↓                 ↓
     Web Container      DB Container
        Nginx               MySQL
          │                  │
       :8080              db_data
</code></pre><hr><h1>⚙️ Chapter 10: Advanced Docker Topics</h1><h2>🧪 Lab 10.1 — Configure Resource Limits</h2><p>Run Nginx with CPU and memory limits:</p><pre><code class="language-bash">docker run -d \
  --cpus="1.0" \
  --memory="512m" \
  nginx
</code></pre><p>Check resource usage:</p><pre><code class="language-bash">docker stats
</code></pre><hr><h2>🧪 Lab 10.2 — Multi-Stage Docker Build</h2><h3>Stage 1 — Build Application</h3><pre><code class="language-dockerfile">FROM golang:1.20 AS builder

WORKDIR /app

COPY . .

RUN go build -o myapp
</code></pre><h3>Stage 2 — Runtime Image</h3><pre><code class="language-dockerfile">FROM alpine:latest

COPY --from=builder /app/myapp /myapp

CMD ["/myapp"]
</code></pre><h3>Build the Image</h3><pre><code class="language-bash">docker build -t myapp .
</code></pre><h3>Run the Container</h3><pre><code class="language-bash">docker run myapp
</code></pre><h3>🎯 Objective</h3><p>Understand how multi-stage builds separate the <strong>build environment</strong> from the <strong>runtime environment</strong>.</p><pre><code class="language-text">Source Code
     ↓
Builder Image
     ↓
Compile Application
     ↓
Runtime Image
     ↓
Small Production Container
</code></pre><hr><h1>🛠️ Chapter 11: Docker Troubleshooting</h1><h2>❌ Problem 1 — Container Won't Start</h2><p>Check all containers:</p><pre><code class="language-bash">docker ps -a
</code></pre><p>Check logs:</p><pre><code class="language-bash">docker logs &lt;container_id&gt;
</code></pre><p>Inspect the container:</p><pre><code class="language-bash">docker inspect &lt;container_id&gt;
</code></pre><hr><h2>❌ Problem 2 — Port Conflict</h2><p>Check the port mapping:</p><pre><code class="language-bash">docker ps
</code></pre><p>If the host port is already in use, change the host-side port:</p><pre><code class="language-bash">docker run -d -p 8081:80 nginx
</code></pre><hr><h2>❌ Problem 3 — Image Is Too Large</h2><p>Possible approaches:</p><ul><li><p>Use a smaller base image.</p></li><li><p>Use multi-stage builds.</p></li><li><p>Remove unnecessary packages.</p></li><li><p>Create a <code inline="">.dockerignore</code> file.</p></li><li><p>Reduce unnecessary files copied into the image.</p></li></ul><hr><h2>❌ Problem 4 — Container Network Issue</h2><p>Inspect the Docker network:</p><pre><code class="language-bash">docker network inspect mynet
</code></pre><p>Check running containers:</p><pre><code class="language-bash">docker ps
</code></pre><p>Test connectivity between containers:</p><pre><code class="language-bash">docker exec -it &lt;container&gt; ping &lt;target-container&gt;
</code></pre><hr><h1>📝 Chapter 12: Practice Quiz</h1><p>Test yourself before checking the answers.</p><h3>Question 1</h3><p>What command removes all stopped containers?</p><hr><h3>Question 2</h3><p>How do you run a container that automatically deletes itself after exiting?</p><hr><h3>Question 3</h3><p>Which Docker flag is used to limit CPU usage?</p><hr><h3>Question 4</h3><p>Which command displays container logs?</p><hr><h3>Question 5</h3><p>Which command displays detailed container information?</p><hr><h3>Question 6</h3><p>Which command shows CPU and memory usage of running containers?</p><hr><h3>Question 7</h3><p>Which option maps a host port to a container port?</p><hr><h3>Question 8</h3><p>Which Docker command creates a custom network?</p><hr><h3>Question 9</h3><p>Which Docker command creates a named volume?</p><hr><h3>Question 10</h3><p>Which Docker command is used to remove unused Docker resources?</p><hr><h1>🎯 Chapter 13: Recommended Learning Path</h1><pre><code class="language-text">Docker Installation
        ↓
Docker Images
        ↓
Docker Containers
        ↓
Container Lifecycle
        ↓
Dockerfile
        ↓
Volumes
        ↓
Logs &amp; Debugging
        ↓
Networking
        ↓
Resource Limits
        ↓
Docker Compose
        ↓
Multi-Stage Builds
        ↓
Troubleshooting
        ↓
Real-World Docker Project
</code></pre><hr><h1>🧠 Docker Command Quick Reference</h1>
Command | Purpose
-- | --
docker --version | Check Docker version
docker info | Display Docker system information
docker pull | Download an image
docker images | List images
docker build | Build an image
docker run | Create and start a container
docker ps | List running containers
docker ps -a | List all containers
docker stop | Stop a container
docker start | Start a container
docker restart | Restart a container
docker rm | Remove a container
docker rmi | Remove an image
docker logs | View container logs
docker exec | Execute a command inside a container
docker inspect | Display detailed information
docker stats | View resource usage
docker volume | Manage volumes
docker network | Manage networks
docker compose | Manage multi-container applications
docker system prune | Remove unused Docker resources

<hr><h1>🏆 Final Hands-On Challenge</h1><p>Build a small application environment using Docker.</p><h3>Requirements</h3><pre><code class="language-text">             Docker Environment
                    │
          ┌─────────┴─────────┐
          ↓                   ↓
      Web Container       Database
        Nginx              MySQL
          │                   │
          └─────────┬─────────┘
                    ↓
             Custom Network
                    │
              Persistent Volume
</code></pre><h3>Tasks</h3><ol><li><p>Create a custom Docker network.</p></li><li><p>Create a persistent Docker volume.</p></li><li><p>Run an Nginx container.</p></li><li><p>Run a MySQL container.</p></li><li><p>Connect both containers to the custom network.</p></li><li><p>Configure MySQL using environment variables.</p></li><li><p>Persist MySQL data using the volume.</p></li><li><p>Expose Nginx on host port <code inline="">8080</code>.</p></li><li><p>Check container status.</p></li><li><p>Check container logs.</p></li><li><p>Inspect the containers.</p></li><li><p>Check resource usage.</p></li><li><p>Test network connectivity.</p></li><li><p>Stop and restart the containers.</p></li><li><p>Verify that MySQL data persists.</p></li><li><p>Clean up the environment after completing the lab.</p></li></ol><hr><h2>🎓 Learning Outcome</h2><p>After completing this manual, you should be comfortable with:</p><ul><li><p>Docker installation and basic commands</p></li><li><p>Images and Dockerfiles</p></li><li><p>Container lifecycle management</p></li><li><p>Interactive and detached containers</p></li><li><p>Docker volumes</p></li><li><p>Container logs and debugging</p></li><li><p>Docker networking</p></li><li><p>Resource limits</p></li><li><p>Docker Compose</p></li><li><p>Multi-stage builds</p></li><li><p>Container troubleshooting</p></li><li><p>Docker cleanup</p></li><li><p>Basic real-world container deployment</p></li></ul></body></html><!--EndFragment-->
</body>
</html>