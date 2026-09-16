<html>
<body>
<!--StartFragment--><html><head></head><body><h1>☸️ Kubernetes Hands-On Practice — Questions</h1><p><strong>Environment:</strong> Amazon Linux / RHEL / CentOS / Ubuntu<br><strong>Level:</strong> Basic → Intermediate<br><strong>Goal:</strong> Kubernetes / AWS / DevOps Interview Preparation</p><hr><h2>📌 1. Pod Management</h2><ol><li><p>Create a Pod named <code inline="">nginx-pod</code> using the <code inline="">nginx</code> image.</p></li><li><p>List all Pods in the <code inline="">default</code> namespace.</p></li><li><p>Describe the Pod <code inline="">nginx-pod</code>.</p></li><li><p>Delete the Pod <code inline="">nginx-pod</code>.</p></li><li><p>Create and run a Pod in a different namespace.</p></li></ol><hr><h2>🚀 2. Deployment Operations</h2><ol><li><p>Create a Deployment named <code inline="">web-deploy</code> with <strong>3 replicas</strong> using the <code inline="">nginx</code> image.</p></li><li><p>Scale the Deployment <code inline="">web-deploy</code> from <strong>3 to 5 replicas</strong>.</p></li><li><p>List all Deployments.</p></li><li><p>Get detailed information about <code inline="">web-deploy</code>.</p></li><li><p>Delete the Deployment <code inline="">web-deploy</code>.</p></li></ol><hr><h2>🌐 3. Service &amp; Networking</h2><ol><li><p>Expose the Deployment <code inline="">web-deploy</code> as a <strong>ClusterIP Service</strong> on port <code inline="">80</code>.</p></li><li><p>Create a <strong>NodePort Service</strong> for <code inline="">web-deploy</code> using NodePort <code inline="">30080</code>.</p></li><li><p>List all Services in the cluster.</p></li><li><p>Describe the Service associated with <code inline="">web-deploy</code>.</p></li><li><p>Delete the Service associated with <code inline="">web-deploy</code>.</p></li></ol><hr><h2>🔐 4. ConfigMaps &amp; Secrets</h2><ol><li><p>Create a ConfigMap named <code inline="">app-config</code> with:</p><ul><li><p>Key: <code inline="">ENV</code></p></li><li><p>Value: <code inline="">prod</code></p></li></ul></li><li><p>Create a Secret named <code inline="">db-secret</code> with:</p><ul><li><p>Key: <code inline="">password</code></p></li><li><p>Value: <code inline="">admin123</code></p></li></ul></li><li><p>List all ConfigMaps in the <code inline="">default</code> namespace.</p></li><li><p>List all Secrets in the <code inline="">default</code> namespace.</p></li><li><p>Mount the ConfigMap <code inline="">app-config</code> into a Pod.</p></li></ol><hr><h2>📦 5. Namespace Management</h2><ol><li><p>Create a namespace named <code inline="">dev</code>.</p></li><li><p>List all namespaces in the cluster.</p></li><li><p>Run a Pod inside the <code inline="">dev</code> namespace.</p></li><li><p>Verify that the Pod is running inside the <code inline="">dev</code> namespace.</p></li><li><p>Delete the namespace <code inline="">dev</code>.</p></li></ol><hr><h2>⚙️ 6. Resource Management</h2><ol><li><p>Create a Pod with the following <strong>resource requests</strong>:</p><ul><li><p>CPU: <code inline="">100m</code></p></li><li><p>Memory: <code inline="">256Mi</code></p></li></ul></li><li><p>Create a Pod with the following <strong>resource limits</strong>:</p><ul><li><p>CPU: <code inline="">500m</code></p></li><li><p>Memory: <code inline="">512Mi</code></p></li></ul></li><li><p>Create a Pod with both CPU and memory requests and limits.</p></li><li><p>View the resource usage of Pods.</p></li><li><p>Identify a Pod consuming high CPU or memory.</p></li></ol><hr><h2>📋 7. Logs &amp; Debugging</h2><ol><li><p>View the logs of <code inline="">nginx-pod</code>.</p></li><li><p>Stream the logs of <code inline="">nginx-pod</code> continuously.</p></li><li><p>Execute a shell inside <code inline="">nginx-pod</code>.</p></li><li><p>Check the events generated in the cluster.</p></li><li><p>Check why a Pod is stuck in <code inline="">Pending</code> state.</p></li><li><p>Check why a Pod is stuck in <code inline="">CrashLoopBackOff</code>.</p></li><li><p>Check why a Pod is stuck in <code inline="">ImagePullBackOff</code>.</p></li></ol><hr><h2>🔄 8. ReplicaSets</h2><ol><li><p>Create a ReplicaSet with <strong>2 replicas</strong> using the <code inline="">nginx</code> image.</p></li><li><p>Scale the ReplicaSet from <strong>2 to 4 replicas</strong>.</p></li><li><p>List all ReplicaSets.</p></li><li><p>Describe the ReplicaSet.</p></li><li><p>Delete the ReplicaSet.</p></li></ol><hr><h2>🔁 9. DaemonSets &amp; StatefulSets</h2><h3>DaemonSet</h3><ol><li><p>Create a DaemonSet running <code inline="">fluentd</code> on all nodes.</p></li><li><p>List all DaemonSets.</p></li><li><p>Describe the DaemonSet.</p></li><li><p>Verify that one Pod is running on each eligible node.</p></li></ol><h3>StatefulSet</h3><ol><li><p>Create a StatefulSet with <strong>3 replicas</strong> using the <code inline="">mysql</code> image.</p></li><li><p>List all StatefulSets.</p></li><li><p>Describe the StatefulSet.</p></li><li><p>Verify the StatefulSet Pods and their stable names.</p></li></ol><hr><h1>⚡ 10. Quick Interview Revision</h1>
# | Question
-- | --
1 | Command to list Pods?
2 | Command to list Deployments?
3 | Command to expose a Deployment?
4 | Command to scale a Deployment?
5 | Command to create a namespace?
6 | Command to view Pod logs?
7 | Command to stream Pod logs?
8 | Command to execute a shell inside a Pod?
9 | Command to view cluster events?
10 | Command to delete a Kubernetes resource?
11 | Command to describe a Kubernetes resource?
12 | Command to view Pod resource usage?

<hr><h1>🧪 11. Practice Challenge</h1><p>Complete the following task without referring to solutions:</p><ol><li><p>Create a namespace called <code inline="">dev</code>.</p></li><li><p>Deploy <code inline="">nginx</code> with <strong>3 replicas</strong> inside <code inline="">dev</code>.</p></li><li><p>Expose the Deployment using a <strong>ClusterIP Service</strong>.</p></li><li><p>Verify that all 3 Pods are running.</p></li><li><p>Check the Service and its endpoints.</p></li><li><p>Scale the Deployment to <strong>5 replicas</strong>.</p></li><li><p>Check the Pods again.</p></li><li><p>View the logs of one Pod.</p></li><li><p>Execute a shell inside the Pod.</p></li><li><p>Check Kubernetes events.</p></li><li><p>Delete the Deployment.</p></li><li><p>Delete the Service.</p></li><li><p>Delete the namespace.</p></li></ol><hr><h1>🧠 Recommended Practice Order</h1><pre><code class="language-text">Pods
  ↓
Namespaces
  ↓
Deployments
  ↓
ReplicaSets
  ↓
Services
  ↓
ConfigMaps &amp; Secrets
  ↓
Resources
  ↓
Logs &amp; Debugging
  ↓
DaemonSets
  ↓
StatefulSets
  ↓
Troubleshooting
</code></pre><hr><h2>🎯 Goal</h2><p>By completing these exercises, you should be comfortable with:</p><ul><li><p>Pod management</p></li><li><p>Deployments and scaling</p></li><li><p>ReplicaSets</p></li><li><p>Services and networking</p></li><li><p>Namespaces</p></li><li><p>ConfigMaps and Secrets</p></li><li><p>CPU and memory resources</p></li><li><p>Logs and debugging</p></li><li><p>DaemonSets</p></li><li><p>StatefulSets</p></li><li><p>Basic Kubernetes troubleshooting</p></li><li><p>Common <code inline="">kubectl</code> commands</p></li></ul></body></html><!--EndFragment-->
</body>
</html>