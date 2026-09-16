<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🐳 Docker Inspect — Notes</h1><h2>📌 What is <code inline="">docker inspect</code>?</h2><p><code inline="">docker inspect</code> is used to <strong>display detailed information in JSON format</strong> about Docker objects such as:</p><ul><li><p>Containers</p></li><li><p>Images</p></li><li><p>Volumes</p></li><li><p>Networks</p></li><li><p>Services</p></li></ul><p>It is commonly used for <strong>troubleshooting, configuration verification, and understanding runtime details</strong>.</p><hr><h1>📝 Syntax</h1><pre><code class="language-bash">docker inspect &lt;object-name-or-id&gt;
</code></pre><hr><h1>🔹 1. Inspect a Container</h1><pre><code class="language-bash">docker inspect html-container
</code></pre><h3>Example Output</h3><pre><code class="language-json">[
  {
    "Id": "7d4b...",
    "Name": "/html-container",
    "State": {
      "Status": "running"
    },
    "NetworkSettings": {
      "IPAddress": "172.17.0.2"
    },
    "Mounts": [],
    "Config": {
      "Image": "html-demo"
    }
  }
]
</code></pre><h3>Information Available</h3><p><code inline="">docker inspect</code> can provide details such as:</p><ul><li><p>Container ID</p></li><li><p>Container name</p></li><li><p>Container status</p></li><li><p>IP address</p></li><li><p>Mounted volumes</p></li><li><p>Environment variables</p></li><li><p>Port mappings</p></li><li><p>Restart policy</p></li><li><p>Image used</p></li><li><p>Resource configuration</p></li></ul><hr><h1>🔹 2. Inspect an Image</h1><pre><code class="language-bash">docker inspect html-demo
</code></pre><h3>Displays Information Such As</h3><ul><li><p>Image ID</p></li><li><p>Creation date</p></li><li><p>Labels</p></li><li><p>Layers</p></li><li><p>Architecture</p></li><li><p>Operating system</p></li><li><p>Environment variables</p></li><li><p>Image configuration</p></li></ul><hr><h1>🔹 3. Inspect a Volume</h1><pre><code class="language-bash">docker inspect my-volume
</code></pre><h3>Displays Information Such As</h3><ul><li><p>Volume name</p></li><li><p>Mount point</p></li><li><p>Driver</p></li><li><p>Labels</p></li><li><p>Volume configuration</p></li></ul><hr><h1>🔹 4. Inspect a Network</h1><pre><code class="language-bash">docker inspect my-network
</code></pre><h3>Displays Information Such As</h3><ul><li><p>Network name</p></li><li><p>Network driver</p></li><li><p>Subnet</p></li><li><p>Gateway</p></li><li><p>Connected containers</p></li><li><p>Network configuration</p></li></ul><hr><h1>⚡ Useful <code inline="">docker inspect</code> Commands</h1><h2>1. Get Container IP Address</h2><pre><code class="language-bash">docker inspect -f '{{.NetworkSettings.IPAddress}}' html-container
</code></pre><h3>Output</h3><pre><code class="language-text">172.17.0.2
</code></pre><hr><h2>2. Check Container Status</h2><pre><code class="language-bash">docker inspect -f '{{.State.Status}}' html-container
</code></pre><h3>Output</h3><pre><code class="language-text">running
</code></pre><hr><h2>3. Get the Image Used by a Container</h2><pre><code class="language-bash">docker inspect -f '{{.Config.Image}}' html-container
</code></pre><h3>Output</h3><pre><code class="language-text">html-demo
</code></pre><hr><h2>4. View Port Mappings</h2><pre><code class="language-bash">docker inspect -f '{{json .NetworkSettings.Ports}}' html-container
</code></pre><h3>Example Output</h3><pre><code class="language-json">{
  "80/tcp": [
    {
      "HostIp": "0.0.0.0",
      "HostPort": "8080"
    }
  ]
}
</code></pre><p>This shows that:</p><pre><code class="language-text">Container Port → 80
Host Port      → 8080
</code></pre><hr><h2>5. View Mounted Volumes</h2><pre><code class="language-bash">docker inspect -f '{{json .Mounts}}' html-container
</code></pre><p>Displays information about volumes and bind mounts attached to the container.</p><hr><h2>6. View Environment Variables</h2><pre><code class="language-bash">docker inspect -f '{{json .Config.Env}}' html-container
</code></pre><p>Displays the environment variables configured for the container.</p><hr><h1>🆚 <code inline="">docker inspect</code> vs <code inline="">docker ps</code></h1>
Command | Purpose
-- | --
docker ps | Lists running containers with basic information
docker ps -a | Lists all containers, including stopped containers
docker inspect | Displays detailed configuration and runtime information

<h3>Simple Difference</h3><pre><code class="language-text">docker ps
   ↓
Basic information

docker inspect
   ↓
Detailed configuration + runtime information
</code></pre><hr><h1>🎯 Common Interview Questions</h1><h2>Q1. What is <code inline="">docker inspect</code> used for?</h2><h3>Answer</h3><p><code inline="">docker inspect</code> retrieves <strong>detailed low-level information</strong> about Docker objects such as containers, images, networks, and volumes in JSON format.</p><p>It is commonly used for <strong>troubleshooting and verifying configuration</strong>.</p><hr><h2>Q2. How do you find the IP address of a running container?</h2><h3>Answer</h3><pre><code class="language-bash">docker inspect -f '{{.NetworkSettings.IPAddress}}' &lt;container-name&gt;
</code></pre><hr><h2>Q3. How do you check which image a container is using?</h2><h3>Answer</h3><pre><code class="language-bash">docker inspect -f '{{.Config.Image}}' &lt;container-name&gt;
</code></pre><hr><h2>Q4. Why is <code inline="">docker inspect</code> useful in production?</h2><h3>Answer</h3><p>It helps troubleshoot issues by providing detailed information about:</p><ul><li><p>Container status</p></li><li><p>Network configuration</p></li><li><p>Port mappings</p></li><li><p>Environment variables</p></li><li><p>Mounted volumes</p></li><li><p>Restart policies</p></li><li><p>CPU and memory configuration</p></li><li><p>Image details and metadata</p></li></ul><p>It is often one of the <strong>first commands used to investigate why a container is not behaving as expected</strong>.</p><hr><h1>🔧 Production Troubleshooting Flow</h1><p>When a Docker container is not behaving as expected:</p><pre><code class="language-text">Container Issue
      ↓
docker ps -a
      ↓
Check Container Status
      ↓
docker logs &lt;container&gt;
      ↓
docker inspect &lt;container&gt;
      ↓
Check Network / Ports
      ↓
Check Volumes / Mounts
      ↓
Check Environment Variables
      ↓
Check Resource Configuration
      ↓
Identify Root Cause
</code></pre><hr><h1>🧠 Quick Revision</h1><pre><code class="language-bash"># Inspect container
docker inspect &lt;container&gt;

# Get container IP
docker inspect -f '{{.NetworkSettings.IPAddress}}' &lt;container&gt;

# Get container status
docker inspect -f '{{.State.Status}}' &lt;container&gt;

# Get image used by container
docker inspect -f '{{.Config.Image}}' &lt;container&gt;

# Get port mappings
docker inspect -f '{{json .NetworkSettings.Ports}}' &lt;container&gt;

# Get mounts
docker inspect -f '{{json .Mounts}}' &lt;container&gt;

# Get environment variables
docker inspect -f '{{json .Config.Env}}' &lt;container&gt;
</code></pre><hr><h2>🎯 Key Point</h2><blockquote><p><strong><code inline="">docker ps</code> tells you what is running; <code inline="">docker inspect</code> tells you how it is configured and what is happening internally.</strong></p></blockquote></body></html><!--EndFragment-->
</body>
</html>