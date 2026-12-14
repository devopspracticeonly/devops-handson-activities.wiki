# SRE – Real-World Production Issues, Root Causes and Solutions

Production incidents generally occur due to:

- Recent application deployments
- Infrastructure configuration changes
- Increased customer traffic
- Resource exhaustion
- Application code defects
- Dependency failures
- Certificate and credential expiration
- Human errors

CrashLoopBackOff, OOMKilled and HTTP 503 are symptoms. An SRE must investigate the actual reason behind these failures.

## 1. Issues Caused by Recent Production Changes

| What happened | How the issue occurs | Result |
|---|---|---|
| Developer introduced new code | Code contains an unhandled exception | HTTP 500 |
| Developer added an environment variable | Deployment configuration was not updated | CrashLoopBackOff |
| Application port changed | Service still points to the old port | Application inaccessible |
| New Docker image deployed | Incorrect image tag in Helm values | ImagePullBackOff |
| New application requires more memory | Existing memory limit is insufficient | OOMKilled |
| Database schema changed | Existing queries become incompatible | Application failure |
| Terraform configuration modified | Required security group rule removed | Connectivity failure |
| NetworkPolicy introduced | Communication between services blocked | Connection timeout |
| Health check endpoint changed | ALB checks the old endpoint | Unhealthy targets |
| IAM policy modified | Application loses AWS permissions | Access Denied |

**Solution:** Identify recent changes, compare configurations, correct the issue or roll back to the previous stable version.

## 2. Issues Caused by Increased Application Traffic

| Real-world reason | How the issue occurs | Result |
|---|---|---|
| Festival sale or promotional campaign | Requests exceed application capacity | High latency |
| Business users generate large reports | Heavy queries consume database resources | Database slowdown |
| Multiple scheduled jobs execute simultaneously | Processes compete for CPU and memory | Resource exhaustion |
| Sudden traffic increase | HPA reaches maximum replica count | Application overload |
| Application scales from 10 to 50 pods | Subnet runs out of IP addresses | Pod creation failure |
| Too many simultaneous requests | Database connection pool exhausted | HTTP 500 |
| Applications continuously retry failed requests | Additional traffic overloads services | Cascading failure |

**Solution:** Scale the affected component, optimize resources, implement caching, rate limiting and controlled retries.

## 3. Issues That Develop Gradually Over Time

| Real-world reason | How the issue occurs | Result |
|---|---|---|
| Continuous application logging | Logs consume available disk space | Disk full |
| Memory leak in application code | Memory consumption continuously increases | OOMKilled |
| Database connections are not closed | Available connections become exhausted | Database connection failure |
| Database records continuously increase | Queries become slower without proper indexing | High latency |
| Unused Docker images accumulate | Images consume storage | Disk pressure |
| Kubernetes workloads continuously increase | Available subnet IP addresses decrease | Pod creation failure |
| Temporary files are not cleaned up | Files consume available storage | Storage exhaustion |
| Prometheus collects excessive unique metrics | Memory and storage consumption increases | Monitoring failure |
| Message queue consumers process slowly | Unprocessed messages accumulate | Queue backlog |

**Solution:** Analyze historical metrics, identify resource consumption patterns, restore capacity and fix the underlying issue.

## 4. Issues Caused by Certificate and Credential Expiration

| Real-world reason | How the issue occurs | Result |
|---|---|---|
| SSL certificate expires | Certificate renewal fails | HTTPS failure |
| Database password rotated | Application uses the old password | Authentication failure |
| Third-party API key expires | External API rejects requests | API failure |
| IAM access key deactivated | Application uses old credentials | AWS Access Denied |
| Registry credentials expire | Kubernetes cannot authenticate with registry | ImagePullBackOff |
| Authentication signing key changed | Services validate tokens using the old key | HTTP 401 |

**Solution:** Renew credentials, update AWS Secrets Manager or Kubernetes Secrets, and ensure applications reload the updated credentials.

## 5. Issues Caused by Dependency Failures

| Real-world reason | How the issue occurs | Result |
|---|---|---|
| Payment API unavailable | Order service waits for payment response | Checkout failure |
| RDS failover occurs | Existing database connections are interrupted | Temporary application failure |
| Redis unavailable | Cache requests fail and database load increases | High latency |
| Backend microservice crashes | Frontend cannot retrieve data | HTTP 500 or 503 |
| External API becomes slow | Application waits for external response | HTTP 504 |
| CoreDNS fails | Services cannot resolve DNS names | Communication failure |
| Message broker unavailable | Applications cannot publish or consume messages | Processing failure |

**Solution:** Identify the unhealthy dependency, coordinate with the responsible team and implement timeouts, circuit breakers and fallback mechanisms.

## 6. Issues Caused by Infrastructure Failures

| Real-world reason | How the issue occurs | Result |
|---|---|---|
| EC2 hardware failure | Worker node becomes unavailable | Node NotReady |
| Availability Zone disruption | Multiple resources become unavailable | Application outage |
| Spot instance interruption | AWS reclaims worker node capacity | Pod disruption |
| Operating system patching | Server or service restarts | Temporary downtime |
| Container runtime crashes | Kubelet cannot manage containers | Pod creation failure |
| EBS throughput limit reached | Disk operations become slow | Application latency |
| NAT Gateway routing issue | Private workloads cannot access external services | Connectivity failure |
| AWS service quota reached | New infrastructure cannot be provisioned | Scaling failure |

**Solution:** Replace unhealthy infrastructure, fail over to healthy resources, restore capacity and validate application availability.

## 7. Issues Caused by Human Error

| Real-world reason | How the issue occurs | Result |
|---|---|---|
| Engineer manually modifies Service | Incorrect selector configured | Application inaccessible |
| Engineer deletes Kubernetes Secret | Required configuration becomes unavailable | Container startup failure |
| Terraform executed against wrong environment | Production infrastructure modified | Infrastructure outage |
| Security group manually modified | Required application port blocked | Connection timeout |
| HPA maximum replicas reduced | Application cannot scale | High latency |
| Multiple worker nodes drained simultaneously | Remaining capacity becomes insufficient | Application disruption |
| Argo CD-managed resources manually modified | Live configuration differs from Git | OutOfSync |
| Incorrect application version deployed | Incompatible changes reach production | Application failure |

**Solution:** Restore the previous working configuration and implement RBAC, GitOps, approval mechanisms and automated validation.

---

# 8. Real-World Production Incident Scenarios

## Incident 1: Pod Running but Application Not Accessible

**Reason:** Developer changed the application listening port from 8080 to 9090.

**How it occurred:** The new application version was deployed, but the Kubernetes Service targetPort remained 8080.

**Impact:** Pods were running, but application requests failed because traffic was forwarded to the wrong port.

**Solution:** Updated the Service targetPort to 9090 and validated application connectivity.

**Prevention:** Automated smoke testing after every deployment.

## Incident 2: Application Pods Restarting Frequently

**Reason:** New application code introduced a memory leak.

**How it occurred:** Memory allocated during request processing was not released. Memory consumption gradually increased until it exceeded the container memory limit.

**Impact:** Containers were OOMKilled and continuously restarted.

**Solution:** Rolled back to the previous stable version and coordinated with developers to fix the memory leak.

**Prevention:** Memory profiling, resource monitoring and long-duration load testing.

## Incident 3: Application Suddenly Becomes Slow

**Reason:** Business team scheduled a large reporting job during peak hours.

**How it occurred:** Reporting queries consumed database CPU and I/O resources, leaving insufficient capacity for normal application requests.

**Impact:** Application response time increased and users experienced timeouts.

**Solution:** Rescheduled the reporting job and optimized database queries.

**Prevention:** Separate reporting workloads, database monitoring and proper scheduling.

## Incident 4: New Pods Fail During Autoscaling

**Reason:** EKS subnet IP address exhaustion.

**How it occurred:** Multiple applications scaled simultaneously and consumed available subnet IP addresses.

**Impact:** Newly created pods remained in ContainerCreating, while existing pods became overloaded.

**Solution:** Expanded available networking capacity and provisioned worker nodes in suitable subnets.

**Prevention:** Subnet IP utilization monitoring and network capacity planning.

## Incident 5: Linux Server Disk Becomes Full

**Reason:** Debug logging was enabled in production.

**How it occurred:** The application continuously generated large log files without proper log rotation.

**Impact:** The filesystem became full, applications could not write files and services started failing.

**Solution:** Safely archived obsolete logs, restored normal logging levels and recovered disk space.

**Prevention:** Log rotation, centralized logging and disk utilization alerts.

## Incident 6: Application Fails After Secret Rotation

**Reason:** Automated database password rotation.

**How it occurred:** The database password was updated, but application pods continued using the old password.

**Impact:** Database authentication failed and users received application errors.

**Solution:** Reloaded the updated secret and refreshed application database connections.

**Prevention:** Automated credential refresh and secret rotation testing.

## Incident 7: ALB Targets Become Unhealthy

**Reason:** Application team modified the health check endpoint.

**How it occurred:** The application health check path changed from /health to /healthcheck, but ALB continued checking the old endpoint.

**Impact:** ALB health checks returned HTTP 404 and targets were marked unhealthy.

**Solution:** Corrected the ALB health check configuration and verified target health.

**Prevention:** Standardized health check endpoints and deployment validation.

## Incident 8: Application Fails Even After Scaling Pods

**Reason:** Database connection pool exhaustion.

**How it occurred:** Each new application pod opened additional database connections.

For example:

- Application replicas: 20
- Maximum connections per pod: 50
- Potential database connections: 1,000
- Database connection limit: 500

**Impact:** Increasing application replicas created additional database pressure instead of resolving the issue.

**Solution:** Optimized connection pool sizes, investigated connection leaks and considered RDS Proxy.

**Prevention:** Database connection monitoring and capacity planning.

## Incident 9: Application Works Intermittently

**Reason:** One application replica had incorrect configuration.

**How it occurred:** A partial deployment resulted in inconsistent configurations across application replicas.

**Impact:** Requests routed to healthy pods succeeded, while requests routed to the faulty pod failed.

**Solution:** Identified the faulty replica, corrected the configuration and completed a controlled deployment.

**Prevention:** Immutable deployments, meaningful readiness probes and automated testing.

## Incident 10: Multiple Applications Become Inaccessible

**Reason:** CoreDNS became overloaded.

**How it occurred:** Increased microservice communication generated excessive DNS queries.

**Impact:** Applications could not resolve internal Kubernetes Service names.

**Solution:** Restored CoreDNS capacity and investigated excessive DNS requests.

**Prevention:** CoreDNS autoscaling, DNS caching and DNS performance monitoring.

---

# 9. How an SRE Identifies the Actual Root Cause

Whenever a production incident occurs, investigate the following questions:

| Question | Purpose |
|---|---|
| Was the application working previously? | Identify the last known healthy state |
| When did the issue start? | Establish the incident timeline |
| Was there any recent deployment? | Identify application changes |
| Was there any infrastructure change? | Identify Terraform, IAM or networking changes |
| Did application traffic suddenly increase? | Identify capacity issues |
| Is resource utilization gradually increasing? | Identify memory leaks or storage exhaustion |
| Are all users affected or only some? | Understand business impact |
| Are all pods affected or only one? | Identify replica-specific failures |
| Are dependent services healthy? | Identify dependency failures |
| Did any certificate or credential expire? | Identify authentication issues |
| Was any scheduled job running? | Identify resource contention |
| Is the issue limited to one Availability Zone? | Identify infrastructure failures |

---

# 10. Symptoms vs Immediate Cause vs Actual Root Cause

| Symptom | Immediate cause | Actual root cause |
|---|---|---|
| CrashLoopBackOff | Application startup failure | Developer introduced a mandatory environment variable without updating deployment configuration |
| ImagePullBackOff | Docker image unavailable | Registry cleanup policy deleted a required image |
| OOMKilled | Memory limit exceeded | New application version introduced a memory leak |
| Pods Pending | Insufficient CPU | Cluster autoscaler reached maximum node capacity |
| ALB target unhealthy | Health check failure | Developer changed the health check endpoint |
| Disk full | Excessive log files | Debug logging accidentally enabled |
| HTTP 504 | Backend timeout | Scheduled reporting job overloaded database |
| Node NotReady | Kubelet unavailable | Container runtime failure following OS update |
| Application inaccessible | Incorrect targetPort | Application listening port changed during deployment |
| Database connection failure | Authentication failed | Secret rotation was not synchronized with application |
| High latency | CPU throttling | Increased workload exceeded existing CPU limits |
| DNS resolution failure | CoreDNS overloaded | Increased microservice communication |
| Application intermittent failure | One unhealthy replica | Inconsistent deployment configuration |

---

# 11. Standard SRE Incident Management Process

1. Detection – Receive an alert from monitoring tools.
2. Impact Assessment – Identify affected users, applications and business services.
3. Investigation – Check metrics, logs, traces and recent changes.
4. Isolation – Identify the failing application or infrastructure component.
5. Mitigation – Restore service through rollback, scaling or a safe temporary fix.
6. Validation – Confirm application recovery and normal monitoring metrics.
7. Root Cause Analysis – Identify why the incident actually occurred.
8. Prevention – Implement permanent fixes, monitoring improvements and automation.
9. Documentation – Prepare incident reports and update troubleshooting runbooks.

# 12. Important SRE Principles

- A running pod does not necessarily mean the application is healthy.
- High CPU utilization is a symptom, not necessarily the root cause.
- Restarting a service may temporarily resolve an issue but does not necessarily fix the root cause.
- Increasing application replicas may worsen database-related incidents.
- Always investigate recent changes when production suddenly fails.
- Use historical monitoring data to identify gradual resource exhaustion.
- Validate application functionality after implementing a fix.
- Avoid making unnecessary production changes during an incident.
- Restore service safely before performing detailed root cause analysis.
- Implement preventive measures to avoid repeated incidents.

The most important questions an SRE should ask are:

**What failed?**

**Why did it fail?**

**What changed?**

**Why did it fail now?**

**How can we prevent the same issue from happening again?**

These are representative production scenarios for SRE and DevOps interview preparation, not verified incidents from a specific organization.