In mature production environments, especially those running multiple AWS accounts, EKS clusters and hundreds of microservices, incidents are often more complicated than CrashLoopBackOff, incorrect image tags or missing environment variables.

The challenging incidents are those where **everything appears healthy, CPU and memory utilization are normal, monitoring dashboards are green, but customers are still experiencing failures.**

Below are advanced, realistic production scenarios covering distributed systems, AWS networking, Kubernetes internals, observability, database performance and infrastructure automation.

These are representative engineering scenarios rather than verified incidents from a particular company. The numerical values are illustrative.

# **1. Advanced production incidents – overview**

| Production issue                                  | Actual root cause                       | Advanced concept         |
| ------------------------------------------------- | --------------------------------------- | ------------------------ |
| Application fails randomly during peak hours      | NAT Gateway port exhaustion             | SNAT                     |
| CPU is normal but application is slow             | Thread pool exhaustion                  | Concurrency              |
| Small API requests work but large requests fail   | MTU mismatch                            | Packet fragmentation     |
| Application fails after database failover         | Stale DNS cache                         | DNS TTL                  |
| Application becomes slower after scaling          | Database connection amplification       | Connection pooling       |
| Multiple microservices fail simultaneously        | Uncontrolled retry requests             | Retry storm              |
| ALB returns intermittent 502                      | Backend connection closed prematurely   | TCP keep-alive           |
| Application fails during rolling deployment       | Connections terminated before draining  | Graceful shutdown        |
| Kubernetes commands become extremely slow         | Excessive API requests from controllers | API server throttling    |
| Pods running but network connections fail         | Conntrack table exhaustion              | Linux networking         |
| HPA scales unnecessarily                          | Service mesh sidecar CPU consumption    | Container-level metrics  |
| Database CPU is normal but transactions fail      | Database locks                          | Lock contention          |
| SQS messages processed multiple times             | Visibility timeout too short            | Idempotency              |
| Application loses AWS access intermittently       | Temporary credentials not refreshed     | STS credential lifecycle |
| Application works in two AZs but fails in another | AZ-specific networking failure          | Failure domains          |
| Monitoring platform crashes                       | Excessive metric cardinality            | Time-series management   |
| Disk space available but files cannot be created  | Inode exhaustion                        | Linux filesystem         |
| Application latency increases at fixed intervals  | JVM garbage collection                  | Runtime performance      |
| Kubernetes deployment stuck during maintenance    | PodDisruptionBudget restrictions        | Eviction management      |
| Terraform unexpectedly modifies resources         | Infrastructure drift                    | State reconciliation     |

# **2. Advanced AWS networking incidents**

## **Incident 1: NAT Gateway port exhaustion**

**Production scenario:** Multiple applications running in private EKS subnets access the same external third-party API. During peak business hours, applications start receiving connection timeout errors.

CPU, memory, pod health and application configurations are all normal.

**How the issue occurs:**

- Hundreds of pods establish outbound connections through the same NAT Gateway.
- Applications repeatedly create new TCP connections instead of reusing existing connections.
- Connections are translated using the NAT Gateway's public IP address and source ports.
- A NAT Gateway supports approximately 55,000 simultaneous connections per associated IPv4 address to each unique destination.
- Once the available ports for that destination are exhausted, new connections fail.

**Troubleshooting:**

Check NAT Gateway CloudWatch metrics:

- `ErrorPortAllocation`
- `ActiveConnectionCount`
- `ConnectionAttemptCount`
- `PacketsDropCount`

```
ss -s
ss -ant
```

**Immediate solution:** Distribute outbound connections across additional NAT capacity or associate additional IP addresses where supported.

**Permanent solution:** Implement HTTP connection pooling, connection reuse and appropriate connection timeouts. Use VPC endpoints for supported AWS services to avoid unnecessary NAT traffic.

**Advanced concepts:** SNAT, ephemeral ports, TCP connection pooling, NAT Gateway capacity.

## **Incident 2: Linux conntrack table exhaustion**

**Production scenario:** All EKS worker nodes are Ready, and pods are Running. However, applications on particular worker nodes experience random network timeouts.

**How the issue occurs:**

Linux maintains a connection tracking table to track network connections.

When a worker node handles thousands of short-lived connections, the connection tracking table may become full. New connections can then be dropped even though CPU and memory utilization are normal.

**Troubleshooting:**

```
sysctl net.netfilter.nf_conntrack_count

sysctl net.netfilter.nf_conntrack_max

conntrack -S

dmesg -T | grep -i conntrack
```

Example error:

```
nf_conntrack: table full, dropping packet
```

**Immediate solution:** Reduce traffic pressure on affected nodes and safely redistribute workloads.

**Permanent solution:** Optimize connection reuse, review conntrack capacity, configure appropriate kernel parameters and distribute network-intensive workloads.

**Advanced concepts:** Netfilter, connection tracking, kube-proxy, kernel networking.

## **Incident 3: MTU mismatch between networks**

**Production scenario:** An application communicates successfully with an on-premises server through AWS VPN. Small API requests work, but large file uploads and larger responses fail.

**How the issue occurs:**

- EC2 networking may support jumbo frames.
- VPN tunnels introduce additional packet overhead.
- The network path supports a smaller MTU.
- Large packets require fragmentation or Path MTU Discovery.
- If necessary ICMP messages are blocked, large packets may be silently dropped.

**Troubleshooting:**

```
ip link show

tracepath <destination>

ping -M do -s 1400 <destination>

tcpdump -i any host <destination>
```

**Immediate solution:** Configure a suitable MTU or TCP MSS for the affected network path.

**Permanent solution:** Standardize MTU configuration and ensure Path MTU Discovery works across VPN and hybrid network connections.

**Advanced concepts:** MTU, MSS, packet fragmentation, PMTUD, TCP retransmission.

## **Incident 4: Application fails only in one Availability Zone**

**Production scenario:** An application has 30 replicas distributed across three Availability Zones. Approximately one-third of requests fail, but all pods are healthy.

**How the issue occurs:**

A route table associated with one AZ's private subnet was modified during infrastructure maintenance.

Pods in that subnet cannot access an external dependency, while pods in other AZs continue working.

**Troubleshooting:**

```
kubectl get pods -o wide

kubectl get nodes \
  -L topology.kubernetes.io/zone
```

Compare:

- Subnet route tables and NACLs.
- NAT Gateway connectivity.
- VPC Flow Logs.
- Application error rates grouped by AZ.

**Immediate solution:** Safely remove affected workloads from traffic or shift traffic away from the affected AZ.

**Permanent solution:** Correct routing through Terraform and implement AZ-specific synthetic monitoring.

**Advanced concepts:** Failure domains, multi-AZ architecture, zonal isolation, topology spread constraints.

# **3. Advanced microservices and distributed system incidents**

## **Incident 5: Retry storm causes cascading failure**

**Production scenario:** A payment microservice becomes slow for a few minutes. Shortly afterwards, the order service, frontend and other unrelated services start failing.

**How the issue occurs:**

Each microservice is configured to retry failed requests three times.

Worst-case example: three retries plus the original attempt at each of three calling layers.

One customer request can generate up to 64 downstream attempts under this retry configuration.

The struggling service receives even more traffic, making recovery difficult.

**Troubleshooting:** Check request rate, retry count, distributed traces, downstream latency, thread pool utilization and connection pool utilization.

**Immediate solution:** Reduce retry traffic, apply rate limiting and isolate the failing dependency.

**Permanent solution:** Implement exponential backoff with jitter, circuit breakers, retry budgets and bounded timeouts.

**Advanced concepts:** Retry amplification, cascading failure, circuit breaker, backpressure.

## **Incident 6: Thread pool exhaustion despite normal CPU**

**Production scenario:** Application CPU utilization is only 25% and memory utilization is 40%, but requests take 20–30 seconds to complete.

**How the issue occurs:**

The application has a thread pool of 200 threads. An external API becomes slow, and all 200 threads are occupied waiting for responses.

New requests cannot obtain a free thread and start queuing.

#### **Application resource utilization**

CPU

25%

Memory

40%

Thread pool

100%

CPU and memory dashboards appear healthy, but application concurrency is exhausted.

**Troubleshooting:**

For Java applications:

```
jcmd <PID> Thread.print

top -H -p <PID>
```

Check active threads, waiting threads, request queue size and external API latency using Dynatrace, AppDynamics or distributed tracing.

**Immediate solution:** Reduce incoming load and configure appropriate dependency timeouts.

**Permanent solution:** Optimize thread pools, introduce bulkheads, use asynchronous processing where appropriate and isolate slow dependencies.

**Advanced concepts:** Thread pools, concurrency, bulkhead pattern, blocking I/O.

## **Incident 7: Cache stampede after Redis key expiration**

**Production scenario:** Every day at approximately midnight, database CPU suddenly reaches 95%, although customer traffic remains unchanged.

**How the issue occurs:**

Thousands of frequently accessed Redis keys have the same expiration time.

When they expire simultaneously, application requests cannot retrieve cached data and directly query the database.

This creates a sudden database traffic spike.

**Troubleshooting:**

```
redis-cli INFO stats

redis-cli INFO memory
```

Check cache hit ratio, expired keys, database query rate and database CPU utilization.

**Immediate solution:** Restore frequently accessed cache entries and temporarily control expensive requests.

**Permanent solution:** Add randomized TTL values, implement request coalescing, cache prewarming and controlled background refresh.

**Advanced concepts:** Cache stampede, cache penetration, thundering herd, TTL jitter.

## **Incident 8: Duplicate orders or payments from SQS**

**Production scenario:** Customers report duplicate orders even though they submitted the order only once.

**How the issue occurs:**

| Configuration           | Value      |
| ----------------------- | ---------- |
| SQS visibility timeout  | 30 seconds |
| Message processing time | 60 seconds |
| Number of consumers     | 5          |

The first consumer receives a message and starts processing it. After 30 seconds, the visibility timeout expires, making the message available to another consumer.

The second consumer processes the same order.

**Troubleshooting:** Check message IDs, receive counts, consumer processing duration and application transaction logs.

**Immediate solution:** Adjust the visibility timeout and safely reconcile duplicate transactions.

**Permanent solution:** Implement idempotency keys, transaction deduplication, visibility timeout extensions and dead-letter queues.

**Advanced concepts:** At-least-once delivery, idempotency, message acknowledgment, distributed transactions.

# **4. Advanced Kubernetes and EKS incidents**

## **Incident 9: Intermittent ALB 502 during rolling deployment**

**Production scenario:** Every application deployment causes HTTP 502 errors for a few seconds, even though the deployment completes successfully.

**How the issue occurs:**

Kubernetes starts terminating an old pod, but the ALB may still have active connections or may not yet have completed target deregistration.

The application process exits before those connections finish.

**Troubleshooting:**

```
kubectl describe pod <pod-name>

kubectl get events --sort-by=.lastTimestamp

kubectl rollout status deployment/<deployment>
```

Compare pod termination timestamps with ALB access logs and target deregistration events.

**Immediate solution:** Pause problematic rollouts and adjust termination behavior.

**Permanent solution:** Implement graceful SIGTERM handling, suitable preStop hooks, terminationGracePeriodSeconds, ALB deregistration delay and pod readiness gates where applicable.

**Advanced concepts:** Connection draining, graceful shutdown, lifecycle hooks, zero-downtime deployment.

## **Incident 10: Kubernetes API server becomes slow**

**Production scenario:** Existing applications continue running normally, but Jenkins deployments, Argo CD synchronization and kubectl commands become extremely slow.

**How the issue occurs:**

A custom Kubernetes operator continuously sends LIST or UPDATE requests to the API server.

The controller creates excessive API traffic, affecting other Kubernetes management operations.

**Troubleshooting:**

```
kubectl get --raw='/readyz?verbose'

kubectl get flowschemas

kubectl get prioritylevelconfigurations
```

Review API server metrics:

- `apiserver_request_total`
- `apiserver_request_duration_seconds`
- `apiserver_flowcontrol_rejected_requests_total`

Also review EKS control-plane audit logs to identify the client generating excessive requests.

**Immediate solution:** Safely reduce or suspend the problematic controller's activity.

**Permanent solution:** Implement Kubernetes informers, efficient watch mechanisms, controller rate limiting and exponential backoff.

**Advanced concepts:** Control plane saturation, API Priority and Fairness, Kubernetes controllers, reconciliation loops.

## **Incident 11: HPA scales pods unnecessarily because of sidecars**

**Production scenario:** Application traffic remains stable, but HPA increases replicas from 5 to 20. Infrastructure cost increases without any business benefit.

**How the issue occurs:**

An application pod contains an application container and an Envoy service mesh sidecar.

| Container     | CPU request | CPU usage |
| ------------- | ----------- | --------- |
| Application   | 500m        | 200m      |
| Envoy sidecar | 100m        | 400m      |
| Total         | 600m        | 600m      |

Application CPU utilization is 40%, but overall pod CPU utilization is 100%.

If HPA uses pod-level CPU utilization, the sidecar consumption can trigger unnecessary scaling.

**Troubleshooting:**

```
kubectl top pods --containers

kubectl describe hpa <hpa-name>
```

**Solution:** Use container-level HPA metrics to scale based on the application container when appropriate. Investigate excessive sidecar CPU consumption separately.

**Advanced concepts:** Service mesh, Envoy, container resource metrics, HPA v2.

## **Incident 12: EKS node upgrade stuck because of PDB**

**Production scenario:** An EKS managed node group upgrade fails even though all worker nodes and application pods are healthy.

**How the issue occurs:**

An application has three replicas and a PodDisruptionBudget configured with `minAvailable: 3`.

Kubernetes cannot voluntarily evict any replica without violating the PDB.

During node maintenance, the eviction requests are rejected.

**Troubleshooting:**

```
kubectl get pdb -A

kubectl describe pdb <pdb-name>

kubectl get pods -o wide
```

Possible error:

```
Cannot evict pod as it would violate
the pod's disruption budget.
```

**Immediate solution:** Provision additional healthy replicas where feasible, or coordinate an approved adjustment to the PDB.

**Permanent solution:** Design disruption budgets based on application availability requirements and test maintenance procedures before production upgrades.

**Advanced concepts:** PDB, eviction API, managed node group upgrades, voluntary disruptions.

# **5. Advanced database production incidents**

## **Incident 13: Database failover succeeds but application remains unavailable**

**Production scenario:** Amazon RDS performs an automatic failover. AWS reports that the database is available, but application pods still cannot connect.

**How the issue occurs:**

After failover, the database endpoint resolves to a different IP address.

Some applications cache the previous DNS result for an extended period or maintain stale database connections.

They continue trying to connect to the previous database instance.

**Troubleshooting:**

```
dig <rds-endpoint>

getent hosts <rds-endpoint>

ss -ant
```

Compare DNS resolution from affected and healthy pods. Check RDS events and application connection pool logs.

**Immediate solution:** Refresh stale database connections and restart affected application instances only if necessary.

**Permanent solution:** Configure appropriate DNS caching, connection validation, connection pool recovery and failover testing.

**Advanced concepts:** DNS TTL, RDS failover, JVM DNS caching, connection lifecycle.

## **Incident 14: Database transactions fail due to lock contention**

**Production scenario:** Database CPU utilization is 30%, available memory is sufficient and connections are within limits. However, application transactions are timing out.

**How the issue occurs:**

A long-running transaction acquires a database lock and does not commit promptly.

Other transactions attempting to modify the same records must wait until the lock is released.

**Troubleshooting for PostgreSQL:**

```
SELECT pid,
       wait_event_type,
       wait_event,
       pg_blocking_pids(pid),
       query
FROM pg_stat_activity
WHERE wait_event_type = 'Lock';
```

Check transaction age, blocking sessions and RDS Database Insights.

**Immediate solution:** Identify the blocking transaction and coordinate safe cancellation or termination with the database team.

**Permanent solution:** Optimize transaction duration, indexing, query design and lock timeout configuration.

**Advanced concepts:** Lock contention, transaction isolation, deadlocks, blocking sessions.

## **Incident 15: Database replica lag causes inconsistent application data**

**Production scenario:** A customer updates their profile successfully, but immediately after refreshing the page, the old information is displayed.

**How the issue occurs:**

Write requests go to the primary database, while read requests go to a read replica.

During heavy database activity, the read replica falls behind the primary database.

The application reads outdated information.

**Troubleshooting:** Check RDS `ReplicaLag`, replication status, write transaction volume and read/write routing configuration.

**Immediate solution:** Route consistency-sensitive reads to the primary database.

**Permanent solution:** Implement read-after-write consistency, replication lag monitoring and appropriate database routing policies.

**Advanced concepts:** Eventual consistency, replication lag, read replicas, read-after-write consistency.

# **6. Advanced Linux and runtime incidents**

## **Incident 16: Disk space available but application cannot create files**

**Production scenario:** An application reports `No space left on device`, but the server has 40 GB of free disk space.

**How the issue occurs:**

The filesystem has exhausted its available inodes because the application created millions of small temporary files.

Each file requires an inode, irrespective of its size.

**Troubleshooting:**

```
df -h

df -i

du --inodes -x /var | sort -nr | head -20
```

Example:

```
Filesystem    Size  Used  Avail  Use%
/dev/xvda1    100G   60G    40G   60%

Filesystem    Inodes   IUsed   IFree  IUse%
/dev/xvda1    1000000  1000000     0   100%
```

**Solution:** Safely remove obsolete files and correct application file retention policies. Review filesystem capacity and inode provisioning.

**Advanced concepts:** Inodes, filesystem metadata, file lifecycle management.

## **Incident 17: Application becomes slow at regular intervals**

**Production scenario:** A Java application experiences latency spikes every 10–15 minutes. Between these intervals, performance is normal.

**How the issue occurs:**

The JVM accumulates objects in heap memory. During certain garbage collection operations, application threads may temporarily pause.

Long garbage collection pauses delay request processing.

**Troubleshooting:**

```
jstat -gcutil <PID> 1000

jcmd <PID> GC.heap_info
```

Check JVM heap usage, garbage collection duration, allocation rate and application latency.

**Immediate solution:** Reduce workload pressure or roll back a problematic application version.

**Permanent solution:** Investigate excessive object allocation, optimize JVM heap configuration and tune the garbage collector based on profiling.

**Advanced concepts:** JVM heap, garbage collection, stop-the-world pauses, memory allocation.

## **Incident 18: EC2 performance degrades despite low CPU utilization**

**Production scenario:** Application response time increases, but CPU utilization remains below 30%.

**How the issue occurs:**

The EBS volume or EC2 instance reaches its storage IOPS or throughput limit.

Application processes spend most of their time waiting for disk operations.

**Troubleshooting:**

```
iostat -xz 1

vmstat 1

top
```

Check EBS metrics such as volume queue length, read/write operations, throughput and applicable burst balance metrics.

**Immediate solution:** Reduce unnecessary disk operations or increase provisioned storage performance.

**Permanent solution:** Configure appropriate gp3 IOPS and throughput, optimize disk-intensive operations and select suitable EC2 instance capacity.

**Advanced concepts:** IOPS, throughput, I/O wait, EBS performance limits.

# **7. Advanced IAM and security incidents**

## **Incident 19: EKS application loses AWS permissions after running for one hour**

**Production scenario:** An application accesses S3 successfully after startup, but after some time it starts receiving `ExpiredToken` errors. Restarting the pod temporarily fixes the problem.

**How the issue occurs:**

The application obtains temporary AWS STS credentials during startup and stores them in memory.

When the credentials expire, the application continues using the expired credentials instead of refreshing them.

**Troubleshooting:**

```
kubectl logs <pod-name>

kubectl describe serviceaccount <sa-name>
```

Check CloudTrail events, STS errors and AWS SDK credential-provider configuration.

**Immediate solution:** Refresh the credentials or safely restart affected instances.

**Permanent solution:** Use the standard AWS SDK credential-provider chain with IRSA or EKS Pod Identity and automatic credential refresh.

**Advanced concepts:** STS, IRSA, EKS Pod Identity, temporary credentials, credential-provider chain.

## **Incident 20: Application receives Access Denied despite AdministratorAccess**

**Production scenario:** An IAM role has AdministratorAccess, but an application cannot access a particular S3 bucket or KMS key.

**How the issue occurs:**

AWS authorization involves multiple policy layers. AdministratorAccess does not override an applicable explicit deny or restrictions imposed by other policy layers.

Possible restrictions include an AWS Organizations SCP, permissions boundary, resource policy, session policy, VPC endpoint policy or KMS key policy.

**Troubleshooting:**

```
aws sts get-caller-identity

aws iam simulate-principal-policy \
  --policy-source-arn <role-arn> \
  --action-names s3:GetObject \
  --resource-arns <object-arn>
```

Review CloudTrail and the relevant policies directly because IAM simulation does not cover every authorization scenario.

**Solution:** Identify the exact policy restriction and coordinate an approved least-privilege correction.

**Advanced concepts:** AWS policy evaluation, SCP, explicit deny, resource-based policies, KMS authorization.

# **8. Advanced observability incidents**

## **Incident 21: Prometheus crashes because of high cardinality**

**Production scenario:** After onboarding a new microservice, Prometheus memory utilization increases rapidly and eventually the monitoring platform becomes unavailable.

**How the issue occurs:**

The application exposes metrics containing unique user IDs, request IDs or session IDs as labels.

For example:

```
http_requests_total{
  user_id="123456",
  request_id="abc123"
}
```

Every unique label combination creates a separate time series.

If the application handles millions of unique requests, Prometheus may need to maintain millions of time series.

**Troubleshooting:**

```
prometheus_tsdb_head_series
```

```
topk(10, count by (__name__) ({__name__=~".+"}))
```

The second query can itself be expensive on an overloaded Prometheus server; use TSDB status information where possible.

**Immediate solution:** Drop problematic metrics or labels through metric relabeling.

**Permanent solution:** Use bounded metric labels, enforce instrumentation standards and store request-level information in logs or traces instead.

**Advanced concepts:** Metric cardinality, TSDB, metric relabeling, observability cost management.

## **Incident 22: Monitoring dashboard is green but customers report failures**

**Production scenario:** Grafana shows normal CPU, memory, average latency and application availability. However, a percentage of customers experience very slow responses.

**How the issue occurs:**

The monitoring dashboard tracks average response time rather than tail latency.

### **Average latency vs customer experience**

Example: 100 requests, with normal requests taking 100 ms and slow requests taking 10 seconds.

Number of slow requests

**5 out of 100**

Normal requests: 95

Slow requests: 5

Average latency

# **595 ms**

Affected customer requests

# **5%**

**Solution:** Monitor P95 and P99 latency, error rates, request success rates, business transaction success and synthetic availability checks.

**Advanced concepts:** Tail latency, SLI, SLO, error budgets, RED metrics, golden signals.

# **9. Advanced CI/CD and infrastructure incidents**

## **Incident 23: Argo CD continuously overwrites production configuration**

**Production scenario:** During an incident, an SRE manually increases deployment replicas from 5 to 15. After some time, the replica count returns to 5.

**How the issue occurs:**

Argo CD self-healing is enabled, and Git defines five replicas as the desired state.

Argo CD detects the manual change as configuration drift and reconciles the deployment back to Git.

A similar conflict can occur when GitOps manages the replica field while HPA is also modifying it.

**Troubleshooting:**

```
argocd app diff <application>

argocd app get <application>

kubectl get deployment <deployment> -o yaml
```

**Immediate solution:** Update the approved desired configuration in Git or follow the documented emergency change process.

**Permanent solution:** Define clear resource ownership between HPA, Argo CD and other controllers. Configure appropriate diff and synchronization behavior.

**Advanced concepts:** Reconciliation loops, declarative infrastructure, GitOps drift, field ownership.

## **Incident 24: Terraform plan shows unexpected resource replacement**

**Production scenario:** An engineer modifies an unrelated Terraform module, but the plan shows that an existing production resource will be destroyed and recreated.

**How the issue occurs:**

A module refactoring changes the Terraform resource address. Terraform interprets the new address as a different resource even though the intended infrastructure is unchanged.

Other possible reasons include provider changes, immutable resource attributes or incorrect state mapping.

**Troubleshooting:**

```
terraform plan

terraform state list

terraform state show <resource-address>

terraform providers
```

**Immediate solution:** Stop the deployment and investigate the replacement before approving the plan.

**Permanent solution:** Use Terraform `moved` blocks for resource address changes, pin provider versions and implement infrastructure plan approval and policy checks.

**Advanced concepts:** Terraform state mapping, immutable attributes, resource lifecycle, module refactoring.

# **10. Advanced concepts every experienced SRE should know**

| Concept                | Production relevance                                             |
| ---------------------- | ---------------------------------------------------------------- |
| Connection pooling     | Prevents excessive TCP and database connections                  |
| Circuit breaker        | Stops repeated calls to failing dependencies                     |
| Exponential backoff    | Reduces retry pressure during failures                           |
| Jitter                 | Prevents simultaneous retries and cache expiration               |
| Backpressure           | Prevents services from accepting more work than they can process |
| Bulkhead pattern       | Isolates failures between workloads                              |
| Idempotency            | Prevents duplicate transactions                                  |
| Graceful shutdown      | Prevents request failures during deployments                     |
| Connection draining    | Allows active connections to complete                            |
| DNS TTL                | Controls DNS caching and failover behavior                       |
| SNAT                   | Translates outbound network connections                          |
| Conntrack              | Tracks active network connections                                |
| MTU and MSS            | Controls packet and TCP segment sizes                            |
| TCP retransmission     | Helps identify network packet loss                               |
| Thread pool exhaustion | Explains latency despite low CPU                                 |
| Lock contention        | Explains blocked database transactions                           |
| Eventual consistency   | Explains temporarily inconsistent data                           |
| Metric cardinality     | Controls monitoring resource consumption                         |
| P95 and P99 latency    | Identifies slow customer experiences                             |
| SLI and SLO            | Measures service reliability                                     |
| Error budget           | Balances reliability and release velocity                        |
| Failure domain         | Limits infrastructure failure impact                             |
| Reconciliation loop    | Explains Kubernetes and GitOps behavior                          |
| Distributed tracing    | Identifies bottlenecks across microservices                      |
| Load shedding          | Protects critical services during overload                       |
| Cache stampede         | Explains sudden database overload                                |
| Noisy neighbor         | Explains resource contention between workloads                   |
| Chaos engineering      | Tests system resilience against failures                         |
| Split brain            | Explains conflicting active instances in distributed systems     |
| Thundering herd        | Explains simultaneous requests overwhelming a resource           |

# **11. Most valuable advanced scenarios for SRE interviews**

For your AWS, EKS, Terraform, Argo CD and observability background, I would prioritize these ten scenarios.

| Priority | Production scenario                     | Difficulty            |
| -------- | --------------------------------------- | --------------------- |
| 1        | ALB 502 during rolling deployment       | Advanced              |
| 2        | NAT Gateway port exhaustion             | Advanced              |
| 3        | Retry storm and cascading failure       | Advanced              |
| 4        | Thread pool exhaustion with normal CPU  | Advanced              |
| 5        | RDS failover with stale DNS             | Advanced              |
| 6        | Linux conntrack exhaustion              | Advanced              |
| 7        | Database lock contention                | Advanced              |
| 8        | Prometheus high cardinality             | Advanced              |
| 9        | Argo CD and HPA reconciliation conflict | Intermediate–Advanced |
| 10       | MTU mismatch and packet loss            | Advanced              |

## **How advanced SRE troubleshooting differs**

| Basic troubleshooting      | Advanced SRE troubleshooting                            |
| -------------------------- | ------------------------------------------------------- |
| Check CPU and memory       | Check saturation, throttling, I/O wait and concurrency  |
| Restart application        | Investigate thread dumps, traces and runtime behavior   |
| Increase pod replicas      | Identify downstream capacity and scaling consequences   |
| Check pod status           | Validate complete business transactions                 |
| Check network connectivity | Investigate TCP, DNS, MTU, SNAT and conntrack           |
| Check database CPU         | Investigate locks, replication lag and connection pools |
| Check average latency      | Analyze P95, P99 and latency distribution               |
| Check deployment status    | Validate graceful shutdown and connection draining      |
| Resolve immediate failure  | Investigate contributing factors and prevent recurrence |

**An experienced SRE understands not only Kubernetes and AWS components individually, but also how those components interact and how a small failure in one component can cause a much larger distributed system failure.**