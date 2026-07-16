# Week 1 Retrospective - From Database Engineer to Cloud-Aware Engineer

## Week 1 Overview

During Week 1, I studied the foundational concepts of AWS Cloud:

1. Cloud Fundamentals
2. AWS Global Infrastructure
3. Shared Responsibility Model
4. Identity and Access Management (IAM)
5. Amazon EC2
6. Amazon EBS
7. AWS Pricing and Cloud Economics

The goal was not simply to learn AWS terminology, but to understand how cloud concepts relate to my existing experience as a Database Engineer.

---

# What Felt Familiar

One of the biggest surprises was discovering how many cloud concepts already exist in traditional database and infrastructure environments.

### IAM

IAM initially appeared to be a completely new service.

However, many concepts felt familiar:

| AWS IAM | SQL Server |
|----------|------------|
| IAM User | Login |
| IAM Group | Role |
| IAM Policy | GRANT Permission |
| Least Privilege | Security Best Practice |

Rather than learning a completely new concept, I was extending an existing security model to the cloud platform level.

---

### Shared Responsibility Model

Another realization was that I already work within a shared responsibility model today.

Current environment:

```text
Platform Team
↓
Infrastructure

Database Team
↓
Database Operations
```

AWS environment:

```text
AWS
↓
Infrastructure

Database Team
↓
Database Operations
```

The structure changes, but the concept remains similar.

---

### EC2

Before this lesson, I assumed cloud infrastructure was fundamentally different from traditional servers.

After learning EC2, I realized:

> EC2 is essentially a virtual server hosted in AWS.

The operational model changes, but many server concepts remain familiar.

---

# What Changed My Perspective

Several lessons challenged assumptions I previously had about cloud computing.

---

## Cloud Does Not Automatically Mean Less Responsibility

Before Week 1, I loosely associated cloud services with reduced operational effort.

The Shared Responsibility Model clarified that cloud adoption does not eliminate responsibilities.

Instead, responsibilities are redistributed.

Engineers still need to manage:

- Security
- Access control
- Performance
- Monitoring
- Reliability
- Governance

---

## Infrastructure Decisions Have Financial Consequences

The AWS Pricing lesson introduced a perspective that is less visible in traditional environments.

In cloud environments:

- Compute has a cost.
- Storage has a cost.
- Data transfer has a cost.

Engineering decisions directly influence operational expenses.

This reinforced the idea that good engineering balances:

- Performance
- Reliability
- Cost

---

## Storage Is an Architectural Decision

The EBS lesson highlighted that storage should not be treated as an afterthought.

Database performance depends heavily on:

- Latency
- Throughput
- IOPS
- Backup strategy

AWS may manage hardware, but engineers still need to understand storage behavior.

---

# Most Important Insight

The most important insight from Week 1 was:

> Cloud computing is not a replacement for engineering thinking.

Before starting this learning journey, I sometimes viewed cloud services as abstractions that removed operational complexity.

Week 1 showed that while AWS simplifies infrastructure management, engineers are still responsible for understanding systems, troubleshooting problems, and making architectural decisions.

The tools change, but the engineering mindset remains the same.

---

# What-If Production Scenarios

One useful way to evaluate my understanding is to think through common production situations.

---

## Scenario 1

### Users report that the application is slow.

Potential investigation areas:

- Query performance
- CPU utilization
- Memory pressure
- Storage latency (EBS)
- Network connectivity

This reinforced that cloud troubleshooting follows many of the same principles used in database operations.

---

## Scenario 2

### An EC2 instance suddenly becomes unavailable.

Potential considerations:

- Instance status
- Network configuration
- Security Groups
- Storage availability
- Infrastructure events

---

## Scenario 3

### Cloud costs unexpectedly increase.

Potential investigation areas:

- Oversized EC2 instances
- Unused resources
- Excessive storage growth
- Snapshot retention
- Data transfer charges

---

## Scenario 4

### A new engineer requires access to AWS resources.

Potential considerations:

- IAM User
- IAM Group
- IAM Policies
- Principle of Least Privilege

---

# Current Strengths

Based on Week 1, I believe my existing strengths include:

- Troubleshooting mindset
- SQL Server security concepts
- Performance investigation
- Operational thinking
- Understanding responsibility boundaries

These skills transfer well into cloud environments.

---

# Current Knowledge Gaps

Areas that still require development:

- AWS service ecosystem
- Networking concepts
- Cloud-native architecture
- Monitoring and observability
- Infrastructure automation
- Python scripting
- Infrastructure as Code

These will become future learning priorities.

---

# Career Reflection

At the start of Week 1, I viewed AWS primarily as a collection of cloud services.

By the end of Week 1, I began viewing AWS as an operational platform that applies many familiar engineering principles in a different environment.

The biggest realization is that I am not starting from zero.

My experience with:

- SQL Server
- Performance troubleshooting
- Production support
- Monitoring
- Security

provides a foundation that can be extended into cloud operations.

Rather than learning a completely new discipline, I am expanding my existing engineering toolkit.

---

# Key Takeaway

Week 1 taught me that cloud computing is not about memorizing AWS services.

It is about understanding how familiar engineering concepts such as security, infrastructure, storage, operations, and cost management evolve within a cloud environment.

The technologies may change, but the responsibility to think critically, troubleshoot effectively, and build reliable systems remains the same.

---

# Looking Ahead

Week 2 will move beyond foundational concepts and begin exploring the services and architectural patterns that power real cloud workloads.

My goal is to continue learning AWS through the perspective of a Database Engineer while gradually developing the mindset of a cloud-aware Data Operations Engineer.