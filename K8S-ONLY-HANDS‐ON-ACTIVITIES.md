Here’s a set of Kubernetes hands-on practice questions (without solutions), structured in the same style as your Docker exercises so you can self-test:

🔹 Pod Management
Create a pod named nginx-pod running the nginx image.
List all pods in the default namespace.
Describe the pod nginx-pod.
Delete the pod nginx-pod.
Run a pod in a different namespace.
🔹 Deployment Operations
Create a deployment named web-deploy with 3 replicas of nginx.
Scale the deployment web-deploy to 5 replicas.
List all deployments.
Get detailed information about web-deploy.
Delete the deployment web-deploy.
🔹 Service & Networking
Expose the deployment web-deploy as a ClusterIP service on port 80.
Create a NodePort service for web-deploy on port 30080.
List all services in the cluster.
Describe the service web-deploy.
Delete the service web-deploy.
🔹 ConfigMaps & Secrets
Create a ConfigMap named app-config with a key ENV=prod.
Create a Secret named db-secret with key password=admin123.
List all ConfigMaps in the default namespace.
List all Secrets in the default namespace.
Mount a ConfigMap into a pod.
🔹 Namespace Management
Create a namespace named dev.
List all namespaces.
Run a pod inside the dev namespace.
Delete the namespace dev.
🔹 Resource Management
Create a pod with resource requests: CPU=100m, Memory=256Mi.
Create a pod with resource limits: CPU=500m, Memory=512Mi.
View resource usage of pods.
🔹 Logs & Debugging
View logs of a pod named nginx-pod.
Stream logs continuously from nginx-pod.
Execute a shell inside nginx-pod.
Get events from the cluster.
🔹 ReplicaSets
Create a ReplicaSet with 2 replicas of nginx.
Scale the ReplicaSet to 4 replicas.
List all ReplicaSets.
Delete the ReplicaSet.
🔹 DaemonSets & StatefulSets
Create a DaemonSet running fluentd on all nodes.
Create a StatefulSet with 3 replicas of mysql.
List all DaemonSets.
List all StatefulSets.
🔹 Quick Interview Revision
Command to list pods.
Command to list deployments.
Command to expose a deployment.
Command to scale a deployment.
Command to create a namespace.
Command to view logs.
Command to exec into a pod.
Command to delete resources.
Would you like me to also prepare a “solutions version” (like your Docker set) with the exact kubectl commands for each of these? That way you’ll have both practice-only and answer keys for revision.