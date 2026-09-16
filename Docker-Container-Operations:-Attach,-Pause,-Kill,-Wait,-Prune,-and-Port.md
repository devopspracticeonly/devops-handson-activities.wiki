<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🐳 Docker Container Management — Notes</h1><p>This page covers three important Docker container management commands:</p><ul><li><p><code inline="">docker attach</code></p></li><li><p><code inline="">docker kill</code></p></li><li><p><code inline="">docker pause</code></p></li></ul><p>These commands are commonly discussed in <strong>Docker administration, troubleshooting, and DevOps interviews</strong>.</p><hr><h1>1. <code inline="">docker attach</code></h1><h2>📌 Purpose</h2><p><code inline="">docker attach</code> connects your terminal to the <strong>main process (PID 1)</strong> of a running container.</p><h3>Syntax</h3><pre><code class="language-bash">docker attach &lt;container-name&gt;
</code></pre><h3>Example</h3><pre><code class="language-bash">docker attach html-container
</code></pre><hr><h2>🔌 Detach Without Stopping the Container</h2><p>To detach from the container <strong>without stopping it</strong>, press:</p><pre><code class="language-text">Ctrl + P
Ctrl + Q
</code></pre><p>The container continues running in the background.</p><hr><h2>🆚 <code inline="">docker attach</code> vs <code inline="">docker exec</code></h2>
Command | Purpose
-- | --
docker attach | Connects to the existing main process of a running container
docker exec | Starts a new process inside a running container
docker attach | Uses the container's existing process/streams
docker exec | Commonly used to run commands or open a shell

<hr><h1>⚡ Quick Revision</h1><pre><code class="language-bash"># Attach to main process
docker attach &lt;container&gt;

# Detach without stopping
Ctrl + P
Ctrl + Q

# Execute a new process
docker exec -it &lt;container&gt; /bin/bash

# Gracefully stop
docker stop &lt;container&gt;

# Immediately terminate
docker kill &lt;container&gt;

# Pause container processes
docker pause &lt;container&gt;

# Resume paused processes
docker unpause &lt;container&gt;
</code></pre><hr><h1>🧠 Interview Memory Trick</h1><pre><code class="language-text">ATTACH  → Connect to existing process
EXEC    → Start a new process
STOP    → Graceful shutdown
KILL    → Immediate termination
PAUSE   → Freeze processes
UNPAUSE → Resume processes
</code></pre><blockquote><p><strong>Key difference:</strong> <code inline="">stop</code> ends the container, <code inline="">kill</code> forcefully ends it, <code inline="">pause</code> freezes its processes, <code inline="">attach</code> connects to its existing main process, and <code inline="">exec</code> starts a new process inside it.</p></blockquote></body></html><!--EndFragment-->
</body>
</html>