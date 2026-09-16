<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🚀 Production-Ready Dockerized Web Application</h1><h2>📌 Story Title</h2><p><strong>Deploy, Secure, Optimize, and Troubleshoot a Production-Ready Dockerized Web Application</strong></p><hr><h2>🎯 Objective</h2><p>As a <strong>DevOps Engineer</strong>, deploy a production-ready Dockerized web application on an <strong>AWS EC2 instance</strong>.</p><p>Implement and validate:</p><ul><li><p>Docker image optimization</p></li><li><p>Container security</p></li><li><p>Networking</p></li><li><p>Persistent storage</p></li><li><p>Resource management</p></li><li><p>Logging and debugging</p></li><li><p>Docker Compose</p></li><li><p>Image management</p></li><li><p>Performance optimization</p></li><li><p>Disaster recovery</p></li><li><p>Production troubleshooting</p></li></ul><p>The objective is to simulate <strong>real-world production scenarios</strong>, rather than simply running a container.</p><hr><h1>🏗️ Project Architecture</h1><pre><code class="language-text">                         Developer
                             |
                             ↓
                       Dockerfile
                             |
                             ↓
                     Docker Image
                             |
                    ┌────────┴────────┐
                    ↓                 ↓
               Docker Hub         EC2 Instance
                                      |
                                      ↓
                              Docker Containers
                                      |
                    ┌─────────────────┼─────────────────┐
                    ↓                 ↓                 ↓
                  Web App          Database           Redis
                    │                 │                 │
                    └─────────────────┼─────────────────┘
                                      ↓
                              Docker Network
                                      |
                                      ↓
                              Persistent Storage
</code></pre><hr><h1>🐳 Subtask 1: Build an Optimized Docker Image</h1><h2>Activities</h2><ul><li><p>Create a multi-stage Dockerfile.</p></li><li><p>Use a lightweight base image such as <code inline="">alpine</code> or <code inline="">slim</code>.</p></li><li><p>Create a <code inline="">.dockerignore</code> file.</p></li><li><p>Run the application as a non-root user.</p></li><li><p>Add image labels:</p><ul><li><p>Version</p></li><li><p>Maintainer</p></li><li><p>Description</p></li></ul></li><li><p>Minimize image size.</p></li><li><p>Verify image layers.</p></li><li><p>Compare the optimized image with an unoptimized image.</p></li></ul><h2>Deliverables</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Dockerfile</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">.dockerignore</code></p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Image size comparison</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Layer analysis</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Optimization documentation</p></li></ul><hr><h1>🚀 Subtask 2: Deploy the Application</h1><h2>Activities</h2><ul><li><p>Build the Docker image.</p></li><li><p>Tag the image with multiple versions.</p></li><li><p>Use tags such as:</p><ul><li><p><code inline="">v1</code></p></li><li><p><code inline="">latest</code></p></li></ul></li><li><p>Run the container.</p></li><li><p>Configure host-to-container port mapping.</p></li><li><p>Pass environment variables.</p></li><li><p>Validate the application.</p></li></ul><h2>Deliverables</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Running application</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Container verification</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Port mapping verification</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Environment variable validation</p></li></ul><hr><h1>🌐 Subtask 3: Docker Networking</h1><h2>Activities</h2><ul><li><p>Create a custom bridge network.</p></li><li><p>Deploy two containers on the same network.</p></li><li><p>Verify container-to-container communication.</p></li><li><p>Test DNS-based communication.</p></li><li><p>Troubleshoot networking failures.</p></li><li><p>Compare:</p><ul><li><p>Default bridge network</p></li><li><p>Custom bridge network</p></li></ul></li></ul><h2>Deliverables</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Docker network</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Network diagram</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Container connectivity validation</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> DNS resolution test</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Troubleshooting documentation</p></li></ul><h3>Expected Architecture</h3><pre><code class="language-text">        Custom Docker Network
                |
       ┌────────┴────────┐
       ↓                 ↓
    Web App           Database
       │                 │
       └───────┬─────────┘
               ↓
       Container-to-Container
          Communication
</code></pre><hr><h1>💾 Subtask 4: Docker Volumes &amp; Persistent Storage</h1><h2>Activities</h2><ul><li><p>Create named volumes.</p></li><li><p>Configure bind mounts.</p></li><li><p>Mount volumes into containers.</p></li><li><p>Verify data persistence.</p></li><li><p>Recreate containers.</p></li><li><p>Confirm that data remains available.</p></li><li><p>Inspect mounted volumes.</p></li><li><p>Compare:</p><ul><li><p>Named volumes</p></li><li><p>Bind mounts</p></li></ul></li></ul><h2>Deliverables</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Named volume demonstration</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Bind mount demonstration</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Persistence test</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Volume inspection</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Named Volume vs Bind Mount comparison</p></li></ul><h3>Persistence Test</h3><pre><code class="language-text">Container
    ↓
Write Data
    ↓
Delete Container
    ↓
Create New Container
    ↓
Mount Same Volume
    ↓
Verify Data
</code></pre><hr><h1>⚙️ Subtask 5: Container Resource Management</h1><h2>Activities</h2><ul><li><p>Configure CPU limits.</p></li><li><p>Configure memory limits.</p></li><li><p>Monitor resource consumption.</p></li><li><p>Simulate high CPU utilization.</p></li><li><p>Simulate memory exhaustion.</p></li><li><p>Observe container behavior.</p></li></ul><h2>Deliverables</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> CPU limit configuration</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Memory limit configuration</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Resource monitoring output</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Resource utilization report</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Observations and findings</p></li></ul><h3>Monitoring</h3><pre><code class="language-bash">docker stats
</code></pre><hr><h1>🔍 Subtask 6: Docker Logs &amp; Debugging</h1><h2>Activities</h2><ul><li><p>Generate application logs.</p></li><li><p>View container logs.</p></li><li><p>Follow real-time logs.</p></li><li><p>Execute commands inside a running container.</p></li><li><p>Inspect the container filesystem.</p></li><li><p>Identify application failures.</p></li></ul><h2>Useful Commands</h2><pre><code class="language-bash">docker logs &lt;container&gt;
</code></pre><pre><code class="language-bash">docker logs -f &lt;container&gt;
</code></pre><pre><code class="language-bash">docker exec -it &lt;container&gt; /bin/bash
</code></pre><pre><code class="language-bash">docker inspect &lt;container&gt;
</code></pre><h2>Deliverables</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Application logs</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Debugging commands</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Failure investigation</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Troubleshooting documentation</p></li></ul><hr><h1>📦 Subtask 7: Docker Image Management</h1><h2>Activities</h2><ul><li><p>List Docker images.</p></li><li><p>Inspect images.</p></li><li><p>View image history.</p></li><li><p>Remove unused images.</p></li><li><p>Remove dangling images.</p></li><li><p>Perform Docker image cleanup.</p></li></ul><h2>Useful Commands</h2><pre><code class="language-bash">docker images
</code></pre><pre><code class="language-bash">docker inspect &lt;image&gt;
</code></pre><pre><code class="language-bash">docker history &lt;image&gt;
</code></pre><pre><code class="language-bash">docker image prune
</code></pre><h2>Deliverables</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Image inventory</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Image history analysis</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Cleanup activity</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Storage optimization report</p></li></ul><hr><h1>🔄 Subtask 8: Docker Container Management</h1><h2>Activities</h2><p>Practice the complete container lifecycle:</p><ul><li><p>Create containers</p></li><li><p>Start containers</p></li><li><p>Stop containers</p></li><li><p>Restart containers</p></li><li><p>Rename containers</p></li><li><p>Remove containers</p></li><li><p>Commit a running container to a new image</p></li><li><p>Export a container</p></li><li><p>Import the exported container</p></li><li><p>Verify application integrity</p></li></ul><h2>Useful Commands</h2><pre><code class="language-bash">docker start &lt;container&gt;
docker stop &lt;container&gt;
docker restart &lt;container&gt;
docker rename &lt;old-name&gt; &lt;new-name&gt;
docker commit &lt;container&gt; &lt;new-image&gt;
docker export &lt;container&gt; -o container.tar
docker import container.tar &lt;image-name&gt;
</code></pre><h2>Deliverables</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Container lifecycle documentation</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Commit demonstration</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Export/import demonstration</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Application integrity verification</p></li></ul><hr><h1>🔐 Subtask 9: Docker Security</h1><h2>Activities</h2><p>Harden the Docker container by:</p><ul><li><p>Running the application as a non-root user.</p></li><li><p>Removing unnecessary Linux capabilities.</p></li><li><p>Mounting the root filesystem as read-only.</p></li><li><p>Handling secrets through environment variables.</p></li><li><p>Scanning the image for vulnerabilities.</p></li><li><p>Verifying security improvements.</p></li></ul><h2>Security Checklist</h2><pre><code class="language-text">[ ] Non-root user
[ ] Minimal base image
[ ] Read-only filesystem where appropriate
[ ] Reduced Linux capabilities
[ ] No unnecessary packages
[ ] Vulnerability scanning
[ ] Secure secret handling
[ ] Minimal container privileges
</code></pre><h2>Deliverables</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Docker security configuration</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Security checklist</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Vulnerability scan results</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Security improvement report</p></li></ul><hr><h1>🧩 Subtask 10: Docker Compose Deployment</h1><h2>Objective</h2><p>Deploy a multi-container application using Docker Compose.</p><h3>Services</h3><pre><code class="language-text">Web Application
       |
       ├──────── Database
       |
       └──────── Redis Cache
</code></pre><h2>Activities</h2><ul><li><p>Create a <code inline="">docker-compose.yml</code>.</p></li><li><p>Deploy the web application.</p></li><li><p>Deploy the database.</p></li><li><p>Deploy Redis.</p></li><li><p>Configure environment variables.</p></li><li><p>Configure persistent storage.</p></li><li><p>Configure networking.</p></li><li><p>Verify inter-service communication.</p></li></ul><h2>Deliverables</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">docker-compose.yml</code></p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Web application</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Database</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Redis</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Persistent storage</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Network configuration</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Connectivity validation</p></li></ul><hr><h1>🐳 Subtask 11: Push Images to Docker Hub</h1><h2>Activities</h2><ul><li><p>Authenticate with Docker Hub.</p></li><li><p>Tag the Docker image.</p></li><li><p>Push versioned images.</p></li><li><p>Pull the image on another EC2 instance.</p></li><li><p>Verify image consistency.</p></li></ul><h2>Workflow</h2><pre><code class="language-text">Build Image
    ↓
Tag Image
    ↓
Docker Hub
    ↓
Push Image
    ↓
Another EC2 Instance
    ↓
Pull Image
    ↓
Run Container
    ↓
Verify Application
</code></pre><h2>Deliverables</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Docker Hub repository</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Versioned images</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Push verification</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Pull verification</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Image consistency validation</p></li></ul><hr><h1>🛠️ Subtask 12: Docker Troubleshooting Lab</h1><p>Perform and resolve the following production scenarios.</p>
# | Production Issue
-- | --
1 | Container continuously restarting
2 | Application works inside container but not externally
3 | Incorrect port mapping
4 | Volume mounting failure
5 | Container cannot resolve another container hostname
6 | Docker daemon stopped unexpectedly
7 | Disk full because of Docker logs
8 | Image pull failure
9 | Permission denied inside container
10 | Environment variables not loading
11 | Read-only filesystem errors
12 | Container exits immediately after startup
13 | Bind mount overwrites application files
14 | Image cache causes outdated deployment
15 | DNS resolution failure inside container

<hr><h1>🎯 Expected Skills After Completion</h1><p>After completing this project, you should be comfortable with:</p><ul><li><p>Writing production-grade Dockerfiles</p></li><li><p>Multi-stage Docker builds</p></li><li><p>Docker image optimization</p></li><li><p>Docker networking</p></li><li><p>Container-to-container communication</p></li><li><p>Persistent storage management</p></li><li><p>CPU and memory constraints</p></li><li><p>Docker logging and debugging</p></li><li><p>Docker image lifecycle management</p></li><li><p>Container lifecycle management</p></li><li><p>Docker security hardening</p></li><li><p>Docker Compose</p></li><li><p>Docker Hub workflows</p></li><li><p>Production troubleshooting</p></li><li><p>Root Cause Analysis (RCA)</p></li><li><p>Docker performance optimization</p></li><li><p>Disaster recovery</p></li><li><p>Application rollback</p></li><li><p>Production deployment best practices</p></li></ul><hr><h1>🏆 Final Goal</h1><p>The final environment should simulate a <strong>production-ready Docker deployment on AWS EC2</strong>:</p><pre><code class="language-text">                         Git Repository
                              |
                              ↓
                         Dockerfile
                              |
                              ↓
                       Optimized Image
                              |
                              ↓
                         Docker Hub
                              |
                              ↓
                         AWS EC2
                              |
                    ┌─────────┴─────────┐
                    ↓                   ↓
              Docker Compose       Monitoring
                    |
          ┌─────────┼─────────┐
          ↓         ↓         ↓
        Web App   Database   Redis
          │         │         │
          └─────────┼─────────┘
                    ↓
             Docker Network
                    |
                    ↓
            Persistent Volumes
                    |
                    ↓
             Logs &amp; Debugging
                    |
                    ↓
          Security + Monitoring
                    |
                    ↓
          Troubleshooting + RCA
                    |
                    ↓
          Disaster Recovery
                    |
                    ↓
           Production Ready
</code></pre><h2>🚀 Project Completion Criteria</h2><p>The project is considered complete when you can:</p><ol><li><p>Build an optimized Docker image.</p></li><li><p>Deploy the application on EC2.</p></li><li><p>Configure networking and persistent storage.</p></li><li><p>Apply container security controls.</p></li><li><p>Configure resource limits.</p></li><li><p>Monitor and troubleshoot containers.</p></li><li><p>Deploy a multi-container application with Compose.</p></li><li><p>Push and pull images from Docker Hub.</p></li><li><p>Resolve production-style Docker failures.</p></li><li><p>Perform disaster recovery.</p></li><li><p>Execute a rollback.</p></li><li><p>Produce complete production documentation.</p></li></ol></body></html><!--EndFragment-->
</body>
</html>