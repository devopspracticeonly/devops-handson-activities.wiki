<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🐳 Docker Hands-On Practice — Questions</h1><p><strong>Environment:</strong> Amazon Linux / RHEL / CentOS / Ubuntu<br><strong>Level:</strong> Basic → Intermediate → Troubleshooting<br><strong>Goal:</strong> Docker / DevOps Interview Preparation</p><hr><h2>📦 1. Basic Container Operations</h2><ol><li><p>Run an Ubuntu container in <strong>interactive mode</strong>.</p></li><li><p>Display all <strong>currently running containers</strong>.</p></li><li><p>Display <strong>all containers</strong>, including stopped containers.</p></li><li><p>Stop a container named <code inline="">web</code>.</p></li><li><p>Start the <code inline="">web</code> container.</p></li><li><p>Restart the <code inline="">web</code> container.</p></li><li><p>Rename the container <code inline="">web</code> to <code inline="">nginx-web</code>.</p></li><li><p>Delete the stopped container <code inline="">nginx-web</code>.</p></li><li><p>Force-delete a running container named <code inline="">web</code>.</p></li></ol><hr><h2>🖥️ 2. Working Inside Containers</h2><ol><li><p>Open a shell inside a running Ubuntu container.</p></li><li><p>Display the logs of the <code inline="">web</code> container.</p></li><li><p>View the logs of <code inline="">web</code> continuously.</p></li><li><p>Display detailed information about the <code inline="">web</code> container.</p></li><li><p>View CPU and memory usage of all running containers.</p></li></ol><hr><h2>⚙️ 3. Resource Limits</h2><ol><li><p>Run an Ubuntu container with a <strong>512 MB memory limit</strong>.</p></li><li><p>Run a container using <strong>only one CPU</strong>.</p></li><li><p>Verify the CPU and memory limits applied to the container.</p></li></ol><hr><h2>🌐 4. Networking &amp; Background Containers</h2><ol><li><p>Run an Nginx container in <strong>detached mode</strong>.</p></li><li><p>Run Nginx and expose container port <code inline="">80</code> as host port <code inline="">8080</code>.</p></li><li><p>Verify that the Nginx container is running.</p></li><li><p>Verify that Nginx is accessible through the exposed port.</p></li></ol><hr><h2>🔧 5. Troubleshooting &amp; Cleanup</h2><ol><li><p>A container keeps restarting. Identify which commands you would use to troubleshoot it.</p></li><li><p>Check the logs of a restarting container.</p></li><li><p>Inspect the container configuration and state.</p></li><li><p>Delete all stopped containers.</p></li><li><p>Verify that stopped containers have been removed.</p></li></ol><hr><h2>🖼️ 6. Docker Images</h2><ol><li><p>Download the latest Ubuntu image.</p></li><li><p>Display all downloaded Docker images.</p></li><li><p>Delete the Ubuntu image.</p></li><li><p>Verify that the Ubuntu image has been removed.</p></li></ol><hr><h2>📁 7. File Operations</h2><ol><li><p>Copy <code inline="">test.txt</code> from the host into <code inline="">/tmp</code> inside a container.</p></li><li><p>Copy <code inline="">/etc/hosts</code> from the container to the host.</p></li><li><p>Verify that the copied files exist at the expected locations.</p></li></ol><hr><h1>⚡ 8. Quick Interview Revision</h1>
# | Question
-- | --
1 | Command to run a container?
2 | Command to list running containers?
3 | Command to list all containers?
4 | Command to stop a container?
5 | Command to start a container?
6 | Command to restart a container?
7 | Command to delete a container?
8 | Command to force-delete a running container?
9 | Command to rename a container?
10 | Command to execute a command inside a container?
11 | Command to view container logs?
12 | Command to continuously stream container logs?
13 | Command to inspect a container?
14 | Command to check container CPU and memory usage?
15 | Command to list Docker images?
16 | Command to pull an image?
17 | Command to remove an image?
18 | Command to copy files between host and container?
19 | Command to remove stopped containers?
20 | Command to run a container in detached mode?
21 | Command to expose a container port?

<hr><h1>🧪 9. Hands-On Challenge</h1><p>Complete the following task <strong>without referring to the solutions</strong>:</p><ol><li><p>Pull the latest <code inline="">nginx</code> image.</p></li><li><p>Run an Nginx container named <code inline="">web</code>.</p></li><li><p>Run it in detached mode.</p></li><li><p>Expose container port <code inline="">80</code> on host port <code inline="">8080</code>.</p></li><li><p>Verify that the container is running.</p></li><li><p>Check the container logs.</p></li><li><p>Inspect the container.</p></li><li><p>Check CPU and memory usage.</p></li><li><p>Open a shell inside the container.</p></li><li><p>Create a test file inside <code inline="">/tmp</code>.</p></li><li><p>Copy the file from the container to the host.</p></li><li><p>Stop the container.</p></li><li><p>Start the container again.</p></li><li><p>Restart the container.</p></li><li><p>Rename <code inline="">web</code> to <code inline="">nginx-web</code>.</p></li><li><p>Stop the container.</p></li><li><p>Delete the container.</p></li><li><p>Verify that the container no longer exists.</p></li></ol><hr><h1>🧠 10. Recommended Practice Order</h1><pre><code class="language-text">Images
   ↓
Basic Containers
   ↓
Interactive Containers
   ↓
Detached Containers
   ↓
Container Lifecycle
   ↓
Logs &amp; Inspect
   ↓
Resource Limits
   ↓
Networking &amp; Port Mapping
   ↓
File Operations
   ↓
Troubleshooting
   ↓
Cleanup
   ↓
Interview Revision
</code></pre><hr><h2>🎯 Learning Outcome</h2><p>After completing these exercises, you should be comfortable with:</p><ul><li><p>Docker images</p></li><li><p>Container creation and lifecycle</p></li><li><p>Interactive and detached containers</p></li><li><p>Container logs</p></li><li><p>Container inspection</p></li><li><p>CPU and memory limits</p></li><li><p>Port mapping</p></li><li><p>File copying</p></li><li><p>Container troubleshooting</p></li><li><p>Container cleanup</p></li><li><p>Common Docker commands</p></li></ul></body></html><!--EndFragment-->
</body>
</html>