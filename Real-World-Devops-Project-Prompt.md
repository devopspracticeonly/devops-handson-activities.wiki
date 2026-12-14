Act as a Senior DevOps Engineer, Site Reliability Engineer, Cloud Architect and Technical Interviewer with extensive experience managing enterprise production environments.

I have approximately 4–5 years of experience in AWS, DevOps, SRE and Cloud Platform Engineering. I want to understand an entire real-world enterprise DevOps project from scratch to an advanced level so that I can confidently explain my project architecture, responsibilities, operational activities and technical decisions during interviews.

## Strict Instructions

- Do not provide textbook definitions or generic theoretical explanations.
- Explain everything using practical enterprise production scenarios.
- Explain how components are actually configured, connected, deployed, monitored and maintained.
- Explain why each technical decision was taken.
- Provide realistic infrastructure numbers, configurations, repository structures, naming conventions and operational workflows.
- Maintain consistency throughout the project. Do not change infrastructure numbers or architecture between sections.
- Explain how different teams work together in production.
- Include realistic technical challenges, limitations, trade-offs and operational failures.
- Explain what activities a DevOps Engineer with 4–5 years of experience would personally perform and what activities would be handled by senior architects, developers, security teams or database teams.
- Distinguish my confirmed experience from assumed reference architecture.
- Do not invent professional achievements or incidents and present them as my actual experience.
- Use simple, understandable Indian English.
- Avoid unnecessary theoretical definitions.
- Include practical commands, YAML configurations, Terraform structures and Jenkinsfiles wherever relevant.
- Explain every important decision with WHY, HOW, WHEN and WHAT IF.
- Include interviewer counter-questions with practical answers after every major section.

## My Project Background

Use the following information as the starting point:

- Experience: Approximately 4–5 years
- Role: AWS Cloud DevOps Engineer / SRE / Platform Engineer
- Client: US-based enterprise manufacturing organization
- AWS accounts: Approximately 20
- EC2 instances: Approximately 150
- EKS worker nodes: Approximately 40–50
- Kubernetes pods: Approximately 300+
- Cloud platform: AWS
- Container orchestration: Amazon EKS
- Infrastructure provisioning: Terraform
- CI/CD: Jenkins
- GitOps: Argo CD
- Containerization: Docker
- Container registry: Amazon ECR
- Monitoring: Prometheus, Grafana and CloudWatch
- Application monitoring: Dynatrace / AppDynamics
- Logging: Splunk
- Scripting: Python and Bash
- Version control: Git
- Package management: Helm
- Security: IAM, RBAC, Secrets Manager and Trivy

The infrastructure numbers are approximate. Wherever information is missing, propose a realistic reference architecture and clearly mark it as an assumption.

# 1. Project Overview and Business Architecture

Explain:

- What business problem the project solves.
- What applications are running.
- Who uses these applications.
- What technologies developers use.
- How many microservices exist.
- How frontend, backend, databases and external services communicate.
- How many development and operations teams are involved.
- How many DevOps and SRE engineers support the platform.
- What the DevOps team's actual responsibilities are.
- How production support and on-call responsibilities are managed.
- How a customer request travels from the browser to the database and returns.

Provide a complete end-to-end architecture diagram.

# 2. Complete AWS Infrastructure Architecture

Explain how approximately 20 AWS accounts could be organized.

Include:

- Development accounts
- QA accounts
- UAT accounts
- Staging accounts
- Production accounts
- Shared services accounts
- Networking accounts
- Security accounts
- Logging accounts
- Disaster recovery accounts

Explain:

- Why multiple AWS accounts are required.
- How AWS Organizations and Control Tower are used.
- How engineers access different accounts.
- How cross-account IAM roles work.
- How centralized logging is implemented.
- How AWS resources communicate across accounts.
- How account-level security and governance are managed.
- How AWS costs are tracked.

Provide an account-wise infrastructure inventory.

# 3. Environment Management

Explain how Development, QA, UAT, Staging and Production environments are managed.

For every environment, provide:

- Number of AWS accounts
- Number of VPCs
- Number of EKS clusters
- Number of worker nodes
- EC2 instance types
- Number of namespaces
- Number of applications
- Number of pods
- Minimum and maximum replicas
- Database configuration
- High availability requirements
- Deployment frequency
- Access restrictions

Explain whether environments use separate clusters, namespaces or AWS accounts and why.

Explain how configuration, secrets, Helm values and Terraform state files are isolated between environments.

# 4. Complete EKS Cluster Architecture

Design a realistic EKS infrastructure consistent with approximately 40–50 worker nodes and 300+ pods.

Explain:

- Total number of EKS clusters.
- Number of worker nodes in each cluster.
- Number of application pods in each cluster.
- Number of system pods.
- Number of DaemonSet pods.
- Number of namespaces.
- Node groups and instance types.
- CPU and memory capacity.
- Availability Zone distribution.
- On-Demand and Spot instance usage.
- Managed node groups.
- Cluster Autoscaler or Karpenter, whichever is appropriate.
- HPA configuration.
- Pod resource requests and limits.
- Taints and tolerations.
- Node affinity.
- Pod anti-affinity.
- Topology spread constraints.
- PodDisruptionBudgets.

Provide a cluster-wise inventory table.

Show how application pods are distributed across worker nodes.

Explain how new applications are onboarded into the existing cluster.

# 5. Complete AWS Networking Architecture

Explain the actual networking design used by the project.

Include:

- VPC CIDR ranges
- Public subnets
- Private application subnets
- Private database subnets
- Availability Zones
- Internet Gateway
- NAT Gateway
- Route tables
- Security groups
- NACLs
- Transit Gateway
- VPC peering
- VPC endpoints
- PrivateLink
- Route 53
- ACM certificates
- AWS WAF
- Application Load Balancers
- Network Load Balancers

Explain how:

- External users access applications.
- Internal applications communicate.
- EKS pods receive IP addresses.
- Pods access S3, ECR and Secrets Manager.
- Private workloads access external APIs.
- Applications communicate across VPCs and AWS accounts.
- On-premises systems communicate with AWS.
- Engineers access private infrastructure securely.

Provide realistic IP address examples and traffic flow diagrams.

# 6. Git Repository and Branching Strategy

Explain how repositories are organized across development and DevOps teams.

Include realistic repository examples:

- Application source code repository
- Terraform infrastructure repository
- Helm charts repository
- GitOps configuration repository
- Jenkins shared library repository
- Monitoring configuration repository
- Automation scripts repository

Show the complete folder structure of each important repository.

Explain:

- Feature branches
- Development branches
- Release branches
- Main branch
- Hotfix branches
- Pull requests
- Branch protection
- Code reviews
- Merge approvals
- Release tagging

Explain how a developer's code change eventually reaches production.

# 7. Complete CI/CD Pipeline

Explain the entire Jenkins CI/CD pipeline used in the project.

Start from a developer committing code and finish with production deployment.

Explain each stage:

1. Git webhook trigger
2. Source code checkout
3. Dependency installation
4. Application build
5. Unit testing
6. SonarQube analysis
7. Dependency vulnerability scanning
8. Docker image build
9. Trivy image scanning
10. Image tagging
11. Push image to Amazon ECR
12. Update GitOps repository
13. Argo CD synchronization
14. Deployment validation
15. Smoke testing
16. Integration testing
17. Production approval
18. Production deployment
19. Post-deployment monitoring
20. Rollback

Explain:

- Where Jenkins is hosted.
- How many Jenkins controllers and agents are used.
- How agents are provisioned.
- How Jenkins authenticates with AWS.
- How credentials are managed.
- How Jenkins accesses ECR.
- How Jenkins accesses Git repositories.
- How multiple applications reuse the same pipeline.
- How Jenkins shared libraries are implemented.
- How failed builds are handled.
- How parallel stages are implemented.
- How pipeline execution time is optimized.
- How artifacts are promoted between environments.
- Whether the same Docker image is reused across environments.

Provide a realistic production-style Jenkinsfile.

Explain every important stage in understandable language.

# 8. Complete Argo CD Architecture

Explain exactly how Argo CD is installed, configured and connected to the EKS clusters.

Include:

- Where Argo CD is hosted.
- Whether Argo CD is centralized or installed separately in each cluster.
- Why that architecture was selected.
- How Argo CD connects to remote EKS clusters.
- How cluster authentication works.
- How Git repositories are registered.
- How repository credentials are managed.
- How Argo CD Applications are created.
- How AppProjects are configured.
- How ApplicationSets are used.
- How Helm charts and environment-specific values are managed.
- How automatic synchronization works.
- How self-healing works.
- How pruning works.
- How production approvals are handled.
- How synchronization waves are configured.
- How Argo CD itself is upgraded and monitored.
- How Argo CD RBAC and SSO are configured.
- How application rollback is performed.

Provide realistic Argo CD Application and ApplicationSet YAML files.

Explain the complete communication flow between:

Developer → Git → Jenkins → ECR → GitOps repository → Argo CD → EKS cluster.

Explain what happens when:

- Someone manually modifies a deployment.
- Someone deletes a Kubernetes resource.
- Git configuration is incorrect.
- Argo CD becomes unavailable.
- Git repository becomes unavailable.
- EKS cluster becomes unreachable.
- HPA and Argo CD modify the same replica count.

# 9. Terraform Infrastructure Management

Explain how Terraform is used to manage approximately 20 AWS accounts.

Include:

- Terraform repository structure.
- Reusable modules.
- Environment-specific configurations.
- Provider configuration.
- Cross-account role assumption.
- S3 remote backend.
- State locking.
- State file versioning.
- State isolation.
- Terraform plan approvals.
- Infrastructure deployment pipelines.
- Resource imports.
- Infrastructure drift detection.
- Module versioning.
- Provider version upgrades.
- Resource lifecycle management.

Provide realistic Terraform module structures for:

- VPC
- EKS
- EC2
- IAM
- RDS
- S3
- Security groups
- Load balancers

Explain how a new AWS environment is provisioned from scratch.

Explain how existing production infrastructure is modified without unnecessary downtime.

Include realistic Terraform production failures and recovery procedures.

# 10. Application Deployment Strategy

Explain how applications are deployed into Kubernetes.

Include:

- Deployment
- Service
- Ingress
- ConfigMap
- Secret
- ServiceAccount
- HPA
- PDB
- NetworkPolicy
- PVC
- Helm charts

Provide a realistic example of deploying a Java Spring Boot application.

Include:

- Dockerfile
- Helm chart structure
- Deployment configuration
- Resource requests and limits
- Health probes
- Service configuration
- Ingress configuration
- Environment variables
- Secret references

Explain how rolling, blue-green and canary deployments are implemented.

Explain how zero-downtime deployment is achieved in practice, including graceful shutdown, readiness gates and connection draining.

# 11. EKS Cluster Upgrade and Maintenance

Explain exactly how the DevOps team upgrades an existing production EKS cluster.

Include:

- How often cluster upgrades are performed.
- How upgrade requirements are identified.
- How deprecated Kubernetes APIs are detected.
- How application compatibility is checked.
- How the control plane is upgraded.
- How VPC CNI, CoreDNS and kube-proxy are upgraded.
- How managed node groups are upgraded.
- How AMI versions are updated.
- How new worker nodes are provisioned.
- How old worker nodes are cordoned and drained.
- How PDB restrictions are handled.
- How stateful workloads are protected.
- How cluster capacity is maintained.
- How application availability is validated.
- How production upgrade approvals are obtained.
- How monitoring is performed during upgrades.
- What recovery options exist if the upgrade fails.

Clearly explain which components support rollback and which do not.

Provide a complete upgrade runbook with practical commands and a realistic maintenance window.

Explain how development, QA and production clusters are upgraded in sequence.

# 12. Monitoring and Observability Architecture

Explain the actual monitoring architecture used in the project.

Include:

- Prometheus
- Grafana
- Alertmanager
- Node Exporter
- kube-state-metrics
- CloudWatch
- Splunk
- Dynatrace or AppDynamics
- Distributed tracing
- OpenTelemetry, where applicable

Explain:

- Where monitoring components are deployed.
- Whether monitoring is centralized or cluster-specific.
- How Prometheus discovers application metrics.
- How ServiceMonitor and PodMonitor work.
- How metrics are collected from EC2 instances.
- How multiple clusters are monitored.
- How logs are collected from containers.
- How logs are forwarded to Splunk.
- How dashboards are organized.
- How alerts are configured.
- How alerts reach on-call engineers.
- How alert noise is reduced.
- How monitoring data is retained.
- How monitoring infrastructure itself is monitored.

Provide realistic PromQL queries and alert rules for:

- High CPU utilization
- CPU throttling
- Memory utilization
- Pod restarts
- Node NotReady
- Disk utilization
- High application latency
- HTTP 5xx errors
- ALB unhealthy targets
- Database connection exhaustion
- CoreDNS failures
- Certificate expiration

Explain SLI, SLO and error budgets using actual project-style service targets rather than definitions.

# 13. Security and Access Management

Explain how security is implemented across the project.

Include:

- AWS IAM
- Cross-account IAM roles
- IAM Identity Center
- Kubernetes RBAC
- ServiceAccounts
- IRSA or EKS Pod Identity
- AWS Secrets Manager
- KMS
- Secret rotation
- NetworkPolicy
- Security groups
- AWS WAF
- Container vulnerability scanning
- AWS CloudTrail
- AWS Config
- GuardDuty
- Pod Security Standards

Explain:

- How developers access non-production clusters.
- How production access is restricted.
- How temporary elevated access is granted.
- How Jenkins authenticates with AWS.
- How Argo CD authenticates with EKS.
- How applications access S3 without static access keys.
- How secrets are injected into pods.
- How compromised credentials are handled.
- How security vulnerabilities are remediated.

# 14. Database, Storage and Backup Management

Explain how the DevOps team supports:

- Amazon RDS
- PostgreSQL or MySQL
- Redis
- Amazon S3
- EBS
- EFS
- Kubernetes PV and PVC
- CSI drivers

Explain:

- Database connectivity.
- Database credentials.
- Multi-AZ configuration.
- Read replicas.
- Automated backups.
- Snapshot management.
- Point-in-time recovery.
- Storage expansion.
- Database failover.
- Backup retention.
- Disaster recovery testing.

Clearly distinguish DevOps responsibilities from DBA responsibilities.

# 15. Real-World Advanced Production Incidents

Do not limit this section to textbook issues such as incorrect image tags, missing environment variables or simple CrashLoopBackOff errors.

Provide at least 25 realistic enterprise production incidents covering:

- NAT Gateway port exhaustion
- Conntrack table exhaustion
- MTU mismatch
- TCP retransmission
- Intermittent ALB 502 errors
- Connection draining failures
- DNS caching after RDS failover
- Retry storms
- Cascading microservice failures
- Thread pool exhaustion
- Database lock contention
- Cache stampede
- Database replication lag
- EKS subnet IP exhaustion
- CoreDNS overload
- Kubernetes API server throttling
- Prometheus high cardinality
- JVM garbage collection pauses
- EBS IOPS exhaustion
- Inode exhaustion
- File descriptor exhaustion
- STS credential refresh failure
- Argo CD and HPA reconciliation conflicts
- Terraform state mapping issues
- PodDisruptionBudget blocking node upgrades
- AZ-specific networking failures
- Secret rotation failures
- Noisy neighbor issues

For every incident, explain:

1. What exactly happened in production.
2. What business activity or technical change triggered it.
3. How the issue developed internally.
4. What users experienced.
5. What monitoring alert was generated.
6. What the initial investigation showed.
7. Which misleading symptoms were observed.
8. Which commands, logs, metrics and traces were checked.
9. How the actual root cause was confirmed.
10. What immediate mitigation was performed.
11. What permanent solution was implemented.
12. How service recovery was validated.
13. What preventive actions were taken.
14. What follow-up questions an interviewer might ask.

Use realistic sample logs, incident timelines and monitoring values.

Clearly label all scenarios as practice incidents unless I confirm that I actually handled them.

# 16. Daily, Weekly and Monthly DevOps Activities

Explain what an engineer with 4–5 years of experience actually does in an enterprise project.

Daily activities:

- Morning health checks
- Monitoring dashboards
- Reviewing alerts
- Daily stand-up meetings
- Production support
- Deployment activities
- Jenkins pipeline troubleshooting
- Argo CD synchronization issues
- Infrastructure requests
- Developer support
- Incident investigation
- Ticket updates

Weekly activities:

- Infrastructure changes
- Vulnerability remediation
- Resource optimization
- Reviewing failed deployments
- Capacity reviews
- Change management meetings
- Automation improvements
- Monitoring improvements

Monthly or periodic activities:

- EKS upgrades
- OS patching
- Certificate reviews
- Backup validation
- Disaster recovery exercises
- AWS cost optimization
- Security audits
- IAM access reviews
- Infrastructure drift reviews
- Runbook updates

Provide a realistic example of a complete working day from morning to evening.

Explain how Jira, ServiceNow, Slack or Microsoft Teams are used in daily operations.

# 17. Production Incident Management

Explain the complete incident management process.

Include:

- P1, P2, P3 and P4 severity classification.
- On-call rotation.
- Incident acknowledgment.
- Incident bridge calls.
- Incident commander responsibilities.
- Communication with developers.
- Communication with management.
- Business impact assessment.
- Temporary mitigation.
- Permanent resolution.
- SLA tracking.
- RCA documentation.
- Postmortem meetings.
- Preventive action tracking.

Provide a complete sample P1 incident with realistic timestamps, technical investigation, communication updates and RCA.

# 18. Change Management and Production Releases

Explain how production changes are actually performed in enterprise organizations.

Include:

- Change requests.
- Change Advisory Board approvals.
- Release windows.
- Implementation plans.
- Validation plans.
- Rollback plans.
- Emergency changes.
- Developer approvals.
- Security approvals.
- Business approvals.
- Post-release monitoring.

Provide a complete example of a production release from change request creation to closure.

# 19. Disaster Recovery and High Availability

Explain:

- Multi-AZ architecture.
- Regional failure handling.
- RTO and RPO.
- Database recovery.
- Infrastructure recovery using Terraform.
- Kubernetes workload recovery using Argo CD.
- Backup and restore.
- DNS failover.
- Disaster recovery environments.
- Disaster recovery testing.

Provide a realistic scenario where the primary AWS region becomes unavailable.

Explain how the team restores applications and validates business functionality.

# 20. AWS Cost Optimization

Explain actual cost optimization activities performed by DevOps engineers.

Include:

- EC2 rightsizing.
- EKS node optimization.
- Spot instances.
- Savings Plans.
- Unused EBS volumes.
- Old snapshots.
- NAT Gateway costs.
- S3 lifecycle policies.
- CloudWatch log retention.
- ECR lifecycle policies.
- Kubernetes resource optimization.
- Monitoring costs.

Explain how engineers identify unnecessary costs without affecting production reliability.

# 21. Automation and Scripting

Provide realistic Python and Bash automation examples used in enterprise projects.

Include:

- EC2 inventory reporting.
- EKS health checks.
- AWS resource tagging.
- Unused resource identification.
- Certificate expiration checks.
- Backup validation.
- Daily infrastructure reports.
- Kubernetes deployment validation.
- Automated log analysis.
- Cross-account AWS resource inventory.

Explain how these scripts are scheduled, monitored and maintained.

# 22. Project Ownership and Team Responsibilities

Explain who handles what in the organization.

Include:

- Application developers
- DevOps engineers
- SRE engineers
- Cloud architects
- Platform engineers
- Network engineers
- Security engineers
- Database administrators
- QA engineers
- Release managers
- Product owners

Explain how a DevOps engineer collaborates with these teams during deployments, infrastructure changes and production incidents.

Clearly distinguish what I personally perform, what I assist with and what other teams own.

# 23. Complete Interview Project Explanation

After explaining the entire project, prepare the following interview answers:

- 30-second self-introduction.
- 1-minute project explanation.
- 3-minute detailed project explanation.
- 5-minute end-to-end architecture explanation.
- Current roles and responsibilities.
- Daily activities.
- AWS infrastructure scale.
- EKS cluster architecture.
- CI/CD pipeline explanation.
- Argo CD architecture explanation.
- Terraform architecture explanation.
- Monitoring architecture explanation.
- Production incident explanation.
- EKS cluster upgrade explanation.
- Most challenging technical problem.
- Automation implemented.
- Security responsibilities.
- Disaster recovery responsibilities.
- Cost optimization activities.

Answers should sound natural and conversational, not memorized or generated.

# 24. Interview Counter-Questions

Act as a senior technical interviewer and generate at least 100 project-specific counter-questions.

Examples:

- Why do you have multiple EKS clusters?
- How many pods run in each cluster?
- How did you decide the number of worker nodes?
- Why did you choose those EC2 instance types?
- How do you calculate cluster capacity?
- Why is Jenkins hosted in that particular environment?
- How does Jenkins authenticate with AWS?
- How does Argo CD connect to multiple clusters?
- What happens if Argo CD goes down?
- How do you prevent Argo CD from overwriting HPA?
- How do you promote the same image from QA to production?
- How do you upgrade EKS without downtime?
- What happens if the node upgrade fails?
- How do you manage Terraform state across 20 accounts?
- How do you troubleshoot an application when all pods are healthy?
- How do you handle a production incident when CPU and memory are normal?
- What happens when all ALB targets become unhealthy?
- How do you handle database failover?
- How do you monitor multiple EKS clusters?
- What activities did you personally perform?

Provide practical answers and additional follow-up questions for each.

# 25. Final Project Documentation

At the end, provide:

- Complete architecture diagram.
- AWS account inventory.
- Environment-wise infrastructure inventory.
- Cluster-wise inventory.
- Worker node and pod distribution.
- Complete networking flow.
- CI/CD workflow.
- Argo CD deployment workflow.
- Terraform repository structure.
- Monitoring architecture.
- Security architecture.
- Production support workflow.
- Cluster upgrade runbook.
- Daily responsibilities.
- Advanced production incidents.
- Interview questions and answers.
- A one-page project revision sheet.

# Output Instructions

First, establish a single consistent project architecture and infrastructure inventory.

Do not start explaining individual tools before establishing the complete project architecture.

Maintain a project reference sheet containing all important infrastructure numbers, assumptions and technical decisions. Refer to this sheet throughout the explanation.

Explain one major section at a time in sufficient detail. Do not compress the entire project into a generic overview.

Whenever I say NEXT, continue with the next section while maintaining the same project architecture and infrastructure numbers.

Whenever I ask a counter-question, answer it in the context of the same project.

If a detail is not confirmed by me, explain a realistic implementation as a reference example instead of claiming that I performed it.

My ultimate objective is to understand the project deeply enough to explain its architecture, operational workflows, production challenges and technical decisions confidently in a DevOps or SRE interview.

Start with Section 1: Project Overview, Business Architecture and Complete Infrastructure Inventory.