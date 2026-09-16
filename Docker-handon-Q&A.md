<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📘 Docker Hands-On Training Manual</h1><p><strong>Environment:</strong> Linux / Windows / Mac<br><strong>Level:</strong> Basic → Intermediate → Advanced → Troubleshooting<br><strong>Goal:</strong> Docker Hands-on Practice + DevOps Interview Preparation</p><hr><h1>🐳 Chapter 1: Getting Started</h1><h2>1.1 Docker Version</h2><h3>Question</h3><p>How do you check the installed Docker version?</p><h3>Answer</h3><pre><code class="language-bash">docker --version
</code></pre><h3>Practice</h3><p>Run the command and verify the installed Docker version.</p><hr><h2>1.2 Docker System Information</h2><h3>Question</h3><p>How do you view system-wide Docker information?</p><h3>Answer</h3><pre><code class="language-bash">docker info
</code></pre><h3>Practice</h3><p>Check:</p><ul><li><p>Number of containers</p></li><li><p>Number of images</p></li><li><p>Docker version</p></li><li><p>Storage driver</p></li><li><p>Operating system</p></li><li><p>CPU and memory information</p></li></ul><h3>Quiz</h3><p><strong>Q:</strong> Which command displays system-wide Docker information?</p><p><strong>Answer:</strong> <code inline="">docker info</code></p><hr><h1>📦 Chapter 2: Docker Images</h1><h2>2.1 Pull an Ubuntu Image</h2><h3>Question</h3><p>How do you pull the latest Ubuntu image?</p><h3>Answer</h3><pre><code class="language-bash">docker pull ubuntu:latest
</code></pre><hr><h2>2.2 List Docker Images</h2><h3>Question</h3><p>How do you list all Docker images?</p><h3>Answer</h3><pre><code class="language-bash">docker images
</code></pre><hr><h2>2.3 Remove an Image</h2><h3>Question</h3><p>How do you remove an image by ID?</p><h3>Answer</h3><pre><code class="language-bash">docker rmi &lt;image_id&gt;
</code></pre><hr><h2>2.4 Image Practice Lab</h2><h3>Lab</h3><p>Perform the following:</p><pre><code class="language-bash">docker pull ubuntu:latest
docker pull nginx:latest
docker images
</code></pre><p>Then remove one image:</p><pre><code class="language-bash">docker rmi &lt;image_id&gt;
</code></pre><h3>Challenge</h3><p>Build a custom image and tag it as:</p><pre><code class="language-text">myapp:v1
</code></pre><hr><h1>🚀 Chapter 3: Docker Containers</h1><h2>3.1 Run an Interactive Ubuntu Container</h2><h3>Question</h3><p>How do you run Ubuntu interactively?</p><h3>Answer</h3><pre><code class="language-bash">docker run -it ubuntu /bin/bash
</code></pre><hr><h2>3.2 List All Containers</h2><h3>Question</h3><p>How do you list running and stopped containers?</p><h3>Answer</h3><pre><code class="language-bash">docker ps -a
</code></pre><hr><h2>3.3 Stop a Container</h2><h3>Question</h3><p>How do you stop a running container?</p><h3>Answer</h3><pre><code class="language-bash">docker stop &lt;container_id&gt;
</code></pre><hr><h2>3.4 Container Lifecycle Practice</h2><p>Practice the following commands:</p><pre><code class="language-bash">docker run -d --name my-nginx nginx
docker ps
docker stop my-nginx
docker start my-nginx
docker restart my-nginx
docker rm -f my-nginx
</code></pre><hr><h2>3.5 Auto-Remove Container</h2><h3>Question</h3><p>How do you automatically remove a container after it exits?</p><h3>Answer</h3><pre><code class="language-bash">docker run --rm ubuntu echo "Hello Docker"
</code></pre><h3>Expected Output</h3><pre><code class="language-text">Hello Docker
</code></pre><p>The container is automatically removed after execution.</p><hr><h2>3.6 Detached Mode</h2><h3>Question</h3><p>Which flag runs a container in detached/background mode?</p><h3>Answer</h3><pre><code class="language-bash">-d
</code></pre><h3>Example</h3><pre><code class="language-bash">docker run -d nginx
</code></pre><hr><h1>📂 Chapter 4: Docker Volumes &amp; Data</h1><h2>4.1 Create a Volume</h2><h3>Question</h3><p>How do you create a Docker volume named <code inline="">mydata</code>?</p><h3>Answer</h3><pre><code class="language-bash">docker volume create mydata
</code></pre><hr><h2>4.2 List Volumes</h2><h3>Question</h3><p>How do you list Docker volumes?</p><h3>Answer</h3><pre><code class="language-bash">docker volume ls
</code></pre><hr><h2>4.3 Mount a Volume</h2><h3>Question</h3><p>How do you mount a Docker volume into a container?</p><h3>Answer</h3><pre><code class="language-bash">docker run -v mydata:/app/data ubuntu
</code></pre><hr><h2>4.4 Volume Practice Lab</h2><h3>Task</h3><p>Create a volume:</p><pre><code class="language-bash">docker volume create mydata
</code></pre><p>Run a container:</p><pre><code class="language-bash">docker run -it --name volume-test -v mydata:/app/data ubuntu /bin/bash
</code></pre><p>Inside the container:</p><pre><code class="language-bash">echo "Docker Volume Test" &gt; /app/data/test.txt
cat /app/data/test.txt
</code></pre><p>Exit:</p><pre><code class="language-bash">exit
</code></pre><p>Run another container using the same volume and verify the data.</p><hr><h2>4.5 Challenge</h2><p>Run MySQL with persistent storage using a Docker volume.</p><hr><h1>🔍 Chapter 5: Docker Logs &amp; Debugging</h1><h2>5.1 View Container Logs</h2><h3>Question</h3><p>How do you view container logs?</p><h3>Answer</h3><pre><code class="language-bash">docker logs &lt;container_id&gt;
</code></pre><hr><h2>5.2 Execute Commands Inside a Container</h2><h3>Question</h3><p>How do you execute a command inside a running container?</p><h3>Answer</h3><pre><code class="language-bash">docker exec -it &lt;container_id&gt; /bin/bash
</code></pre><hr><h2>5.3 Debugging Practice</h2><p>Run:</p><pre><code class="language-bash">docker run -d --name debug-nginx nginx
</code></pre><p>Check the container:</p><pre><code class="language-bash">docker ps
</code></pre><p>View logs:</p><pre><code class="language-bash">docker logs debug-nginx
</code></pre><p>Enter the container:</p><pre><code class="language-bash">docker exec -it debug-nginx /bin/bash
</code></pre><hr><h2>5.4 Inspect a Container</h2><h3>Challenge</h3><p>Inspect container metadata:</p><pre><code class="language-bash">docker inspect &lt;container_id&gt;
</code></pre><p>Use it to investigate:</p><ul><li><p>Container IP</p></li><li><p>Environment variables</p></li><li><p>Mounts</p></li><li><p>Network</p></li><li><p>Container state</p></li><li><p>Port mappings</p></li></ul><hr><h1>🛠️ Chapter 6: Docker Networking</h1><h2>6.1 List Docker Networks</h2><h3>Question</h3><p>How do you list Docker networks?</p><h3>Answer</h3><pre><code class="language-bash">docker network ls
</code></pre><hr><h2>6.2 Create a Custom Network</h2><h3>Question</h3><p>How do you create a custom bridge network?</p><h3>Answer</h3><pre><code class="language-bash">docker network create mynet
</code></pre><hr><h2>6.3 Run a Container on a Network</h2><h3>Question</h3><p>How do you run a container attached to <code inline="">mynet</code>?</p><h3>Answer</h3><pre><code class="language-bash">docker run --network=mynet ubuntu
</code></pre><hr><h2>6.4 Networking Practice Lab</h2><p>Create a network:</p><pre><code class="language-bash">docker network create mynet
</code></pre><p>Run two containers:</p><pre><code class="language-bash">docker run -d --name app1 --network=mynet nginx
</code></pre><pre><code class="language-bash">docker run -it --name app2 --network=mynet ubuntu /bin/bash
</code></pre><p>Inspect the network:</p><pre><code class="language-bash">docker network inspect mynet
</code></pre><h3>Challenge</h3><p>Create a multi-container setup where:</p><pre><code class="language-text">Web Application
       |
       ↓
Docker Network
       |
       ↓
Database Container
</code></pre><hr><h1>🧹 Chapter 7: Docker Cleanup</h1><h2>7.1 Remove Stopped Containers</h2><h3>Question</h3><p>How do you remove all stopped containers?</p><h3>Answer</h3><pre><code class="language-bash">docker container prune -f
</code></pre><hr><h2>7.2 Remove Unused Docker Resources</h2><h3>Question</h3><p>How do you remove unused images, containers, networks, and other unused resources?</p><h3>Answer</h3><pre><code class="language-bash">docker system prune -a -f
</code></pre><blockquote><p>⚠️ <strong>Warning:</strong> Cleanup commands can delete resources you may still need. Use them carefully, especially on shared or production systems.</p></blockquote><hr><h2>7.3 Cleanup Practice</h2><p>Check resources first:</p><pre><code class="language-bash">docker ps -a
docker images
docker volume ls
docker network ls
</code></pre><p>Then clean unused resources as required.</p><hr><h1>🧪 Chapter 8: Hands-On Challenges</h1><h2>Challenge 1 — Run Nginx on Port 8080</h2><h3>Task</h3><p>Run an Nginx container and expose it on port <code inline="">8080</code>.</p><h3>Answer</h3><pre><code class="language-bash">docker run -d -p 8080:80 nginx
</code></pre><h3>Verify</h3><pre><code class="language-bash">docker ps
</code></pre><p>Access:</p><pre><code class="language-text">http://localhost:8080
</code></pre><hr><h2>Challenge 2 — Build a Custom Docker Image</h2><h3>Task</h3><p>Build a Docker image from a Dockerfile in the current directory.</p><h3>Answer</h3><pre><code class="language-bash">docker build -t myapp .
</code></pre><h3>Verify</h3><pre><code class="language-bash">docker images
</code></pre><hr><h2>Challenge 3 — Run a Temporary Container</h2><h3>Task</h3><p>Run a container that prints <code inline="">Hello Docker</code> and automatically removes itself.</p><h3>Answer</h3><pre><code class="language-bash">docker run --rm ubuntu echo "Hello Docker"
</code></pre><hr><h2>Challenge 4 — Multi-Container Networking</h2><h3>Task</h3><p>Create:</p><ul><li><p>One application container</p></li><li><p>One database container</p></li><li><p>One custom Docker network</p></li></ul><h3>Goal</h3><p>Both containers should communicate using the custom network.</p><hr><h1>🧩 Chapter 9: Docker Compose</h1><h2>9.1 Compose Lab</h2><p>Create a Compose configuration containing:</p><pre><code class="language-text">Nginx
  +
MySQL
</code></pre><h3>Tasks</h3><ol><li><p>Create a Compose file.</p></li><li><p>Define both services.</p></li><li><p>Configure networking.</p></li><li><p>Configure persistent storage.</p></li><li><p>Start the services.</p></li><li><p>Stop the services.</p></li></ol><h3>Commands</h3><pre><code class="language-bash">docker compose up -d
</code></pre><p>Check services:</p><pre><code class="language-bash">docker compose ps
</code></pre><p>View logs:</p><pre><code class="language-bash">docker compose logs
</code></pre><p>Stop services:</p><pre><code class="language-bash">docker compose down
</code></pre><hr><h2>9.2 Compose Challenge</h2><p>Create a multi-container application with:</p><pre><code class="language-text">Frontend
   |
   ↓
Backend
   |
   ↓
Database
</code></pre><p>Use Docker Compose to manage all services.</p><hr><h1>⚙️ Chapter 10: Advanced Docker Topics</h1><h2>10.1 CPU Limit</h2><h3>Question</h3><p>Which option can be used to limit CPU usage?</p><h3>Answer</h3><pre><code class="language-bash">--cpus
</code></pre><h3>Example</h3><pre><code class="language-bash">docker run -d --cpus="1.0" nginx
</code></pre><hr><h2>10.2 Memory Limit</h2><h3>Example</h3><pre><code class="language-bash">docker run -d --memory="512m" nginx
</code></pre><hr><h2>10.3 Resource Monitoring</h2><h3>Question</h3><p>How do you monitor CPU and memory usage of containers?</p><h3>Answer</h3><pre><code class="language-bash">docker stats
</code></pre><h3>Practice</h3><p>Start a container:</p><pre><code class="language-bash">docker run -d --name resource-test nginx
</code></pre><p>Then:</p><pre><code class="language-bash">docker stats
</code></pre><hr><h2>10.4 Health Checks</h2><h3>Lab</h3><p>Practice configuring a Docker container health check.</p><h3>Goal</h3><p>Understand:</p><pre><code class="language-text">Container
   ↓
Health Check
   ↓
Healthy / Unhealthy
</code></pre><hr><h2>10.5 Multi-Stage Dockerfile</h2><h3>Challenge</h3><p>Create a multi-stage Dockerfile that:</p><ol><li><p>Builds the application in a builder stage.</p></li><li><p>Copies only required artifacts.</p></li><li><p>Runs the application in a smaller final image.</p></li></ol><h3>Goal</h3><p>Reduce the final Docker image size.</p><hr><h1>🛠️ Chapter 11: Docker Troubleshooting Scenarios</h1><h2>Scenario 1 — Container Is Not Starting</h2><h3>Problem</h3><p>A container starts and immediately exits.</p><h3>Troubleshooting</h3><pre><code class="language-bash">docker ps -a
</code></pre><p>Check logs:</p><pre><code class="language-bash">docker logs &lt;container_id&gt;
</code></pre><p>Inspect the container:</p><pre><code class="language-bash">docker inspect &lt;container_id&gt;
</code></pre><h3>Interview Approach</h3><pre><code class="language-text">Check container status
        ↓
Check logs
        ↓
Inspect configuration
        ↓
Check command / entrypoint
        ↓
Fix the issue
        ↓
Restart container
</code></pre><hr><h2>Scenario 2 — Port Conflict</h2><h3>Problem</h3><p>Docker reports that the requested port is already in use.</p><h3>Troubleshooting</h3><p>Check running containers:</p><pre><code class="language-bash">docker ps
</code></pre><p>Check port mappings:</p><pre><code class="language-bash">docker port &lt;container_id&gt;
</code></pre><p>Use another host port:</p><pre><code class="language-bash">docker run -d -p 8081:80 nginx
</code></pre><hr><h2>Scenario 3 — Image Is Too Large</h2><h3>Problem</h3><p>The Docker image size is very large.</p><h3>Investigation</h3><pre><code class="language-bash">docker images
</code></pre><h3>Possible Areas to Review</h3><ul><li><p>Base image</p></li><li><p>Unnecessary packages</p></li><li><p>Unnecessary files</p></li><li><p>Build artifacts</p></li><li><p>Dockerfile layers</p></li><li><p>Multi-stage builds</p></li></ul><h3>Challenge</h3><p>Optimize the Dockerfile and reduce the final image size.</p><hr><h2>Scenario 4 — Container Network Issue</h2><h3>Problem</h3><p>Two containers cannot communicate.</p><h3>Troubleshooting</h3><p>List networks:</p><pre><code class="language-bash">docker network ls
</code></pre><p>Inspect the network:</p><pre><code class="language-bash">docker network inspect &lt;network_name&gt;
</code></pre><p>Check the containers:</p><pre><code class="language-bash">docker inspect &lt;container_id&gt;
</code></pre><p>Verify that both containers are connected to the expected network.</p><hr><h1>📝 Chapter 12: Docker Quizzes &amp; Practice Tests</h1><h2>Quiz 1 — Basic Commands</h2><h3>Q1</h3><p>Which command shows running containers?</p><pre><code class="language-text">A. docker images
B. docker ps
C. docker network ls
D. docker volume ls
</code></pre><p><strong>Answer:</strong> B</p><hr><h3>Q2</h3><p>Which command shows all containers, including stopped containers?</p><pre><code class="language-text">A. docker ps
B. docker ps -a
C. docker images
D. docker info
</code></pre><p><strong>Answer:</strong> B</p><hr><h3>Q3</h3><p>Which command pulls an image?</p><pre><code class="language-text">A. docker get
B. docker download
C. docker pull
D. docker fetch
</code></pre><p><strong>Answer:</strong> C</p><hr><h3>Q4</h3><p>Which command creates a Docker network?</p><pre><code class="language-text">A. docker network create
B. docker create network
C. docker net add
D. docker network new
</code></pre><p><strong>Answer:</strong> A</p><hr><h3>Q5</h3><p>Which command displays container logs?</p><pre><code class="language-text">A. docker output
B. docker logs
C. docker show
D. docker history
</code></pre><p><strong>Answer:</strong> B</p><hr><h2>Quiz 2 — Troubleshooting</h2><h3>Q1</h3><p>A container exits immediately after starting. What would you check first?</p><p><strong>Answer:</strong></p><pre><code class="language-bash">docker ps -a
docker logs &lt;container_id&gt;
</code></pre><hr><h3>Q2</h3><p>A container cannot be accessed from the host. What should you verify?</p><p><strong>Answer:</strong></p><ul><li><p>Container status</p></li><li><p>Port mapping</p></li><li><p>Application listening port</p></li><li><p>Network configuration</p></li><li><p>Container logs</p></li></ul><p>Useful commands:</p><pre><code class="language-bash">docker ps
docker port &lt;container_id&gt;
docker logs &lt;container_id&gt;
docker inspect &lt;container_id&gt;
</code></pre><hr><h3>Q3</h3><p>Two containers cannot communicate. What should you check?</p><p><strong>Answer:</strong></p><pre><code class="language-bash">docker network ls
docker network inspect &lt;network_name&gt;
docker inspect &lt;container_id&gt;
</code></pre><hr><h1>🎯 Docker Interview Quick Revision</h1>
Topic | Command / Concept
-- | --
Docker Version | docker --version
Docker Information | docker info
Pull Image | docker pull
List Images | docker images
Remove Image | docker rmi
Run Container | docker run
Running Containers | docker ps
All Containers | docker ps -a
Stop Container | docker stop
Start Container | docker start
Restart Container | docker restart
Remove Container | docker rm
Container Logs | docker logs
Enter Container | docker exec -it
Inspect Container | docker inspect
Create Volume | docker volume create
List Volumes | docker volume ls
List Networks | docker network ls
Create Network | docker network create
Network Details | docker network inspect
Resource Usage | docker stats
Remove Stopped Containers | docker container prune
System Cleanup | docker system prune
Build Image | docker build
Docker Compose Start | docker compose up
Docker Compose Stop | docker compose down
CPU Limit | --cpus
Memory Limit | --memory
Detached Mode | -d
Interactive Mode | -it
Auto Remove | --rm
Port Mapping | -p
Volume Mount | -v

<hr><h1>🏆 Final Docker Hands-On Project</h1><p>Build the following environment:</p><pre><code class="language-text">                    Developer
                        |
                        ↓
                    Dockerfile
                        |
                        ↓
                  Docker Image
                        |
                        ↓
                Docker Container
                        |
             ┌──────────┴──────────┐
             ↓                     ↓
          Web App              Database
             |                     |
             └──────────┬──────────┘
                        ↓
                  Docker Network
                        |
                        ↓
                   Docker Volume
</code></pre><h2>Project Requirements</h2><h3>Step 1 — Image</h3><p>Create a custom Docker image.</p><pre><code class="language-bash">docker build -t myapp:v1 .
</code></pre><h3>Step 2 — Network</h3><p>Create a custom network.</p><pre><code class="language-bash">docker network create mynet
</code></pre><h3>Step 3 — Volume</h3><p>Create persistent storage.</p><pre><code class="language-bash">docker volume create mydata
</code></pre><h3>Step 4 — Application</h3><p>Run the application container:</p><pre><code class="language-bash">docker run -d \
  --name myapp \
  --network=mynet \
  -p 8080:80 \
  myapp:v1
</code></pre><h3>Step 5 — Verify</h3><pre><code class="language-bash">docker ps
docker images
docker network ls
docker volume ls
</code></pre><h3>Step 6 — Troubleshoot</h3><p>Practice:</p><pre><code class="language-bash">docker logs myapp
docker inspect myapp
docker stats
</code></pre><h3>Step 7 — Cleanup</h3><pre><code class="language-bash">docker stop myapp
docker rm myapp
</code></pre><hr><h1>📚 Recommended Practice Order</h1><p>Follow this sequence:</p><pre><code class="language-text">1. Docker Basics
       ↓
2. Images
       ↓
3. Containers
       ↓
4. Volumes
       ↓
5. Logs &amp; Debugging
       ↓
6. Networking
       ↓
7. Cleanup
       ↓
8. Docker Compose
       ↓
9. Resource Limits
       ↓
10. Health Checks
       ↓
11. Multi-Stage Builds
       ↓
12. Troubleshooting
       ↓
13. Final Project
</code></pre><h1>🎯 Learning Outcome</h1><p>After completing this workbook, you should be able to:</p><ul><li><p>Understand Docker fundamentals</p></li><li><p>Work with Docker images</p></li><li><p>Create and manage containers</p></li><li><p>Manage persistent container data</p></li><li><p>Configure Docker networking</p></li><li><p>Read and troubleshoot container logs</p></li><li><p>Inspect containers</p></li><li><p>Monitor container resources</p></li><li><p>Build custom Docker images</p></li><li><p>Use Docker Compose</p></li><li><p>Troubleshoot common Docker problems</p></li><li><p>Perform Docker cleanup</p></li><li><p>Explain Docker concepts in DevOps interviews</p></li><li><p>Build a basic multi-container application</p></li></ul></body></html><!--EndFragment-->
</body>
</html>