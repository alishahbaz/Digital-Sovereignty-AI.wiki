# Operational Sovereignty

**Operational sovereignty** is the ability to control where and how your systems run.

Data sovereignty asks where information lives. Operational sovereignty asks where computation lives and who remains in control of the environment.

## What it includes

- Data centers
- Cloud regions
- Public cloud
- On-premises infrastructure
- Hybrid environments
- Networking
- Storage
- GPUs and compute
- Monitoring and incident response

## Why it matters

Every AI system needs an operational foundation. The place where work happens affects:

- Performance
- Latency
- Cost
- Compliance
- Security
- Availability
- Regulatory exposure
- Who can access the environment

Whether the system runs on-prem, in public cloud, or across a hybrid environment, you should still understand where the work is happening.

## Key questions

1. **Where is the workload deployed?**
2. **Who manages the environment?**
3. **Who controls access?**
4. **What is being monitored?**
5. **What happens when a service is unavailable?**
6. **Can we verify the operational controls?**

## Operational map

```mermaid
flowchart TB
    Request["Request from user/system"] --> App["App runtime"]
    App --> Infra["Cloud region / data center"]
    Infra --> Compute["Compute / GPU / storage"]
    Infra --> Network["Networking / API"]
    Compute --> Model["Model call"]
    Model --> Response["Response / action"]
    Infra --> Ops["Ops controls: access, monitoring, failover"]
```

## Practical controls

- Document deployment regions.
- Separate environments: dev, test, staging, production.
- Use identity and access management.
- Monitor access, compute, and AI calls.
- Define failover and disaster recovery.
- Understand provider responsibilities.
- Keep operational records for audits.
- Control which regions or providers are allowed.

## Important idea

Operational sovereignty is not about choosing one cloud. It is about keeping intentional control over where work happens and who can influence it.

## Related

- [Key Questions](Key-Questions)
- [Diagrams](Diagrams)
- [Technology Sovereignty](Technology-Sovereignty)
