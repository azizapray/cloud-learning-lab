# Cloud Fundamentals

---

## Learning Objectives

After completing this lesson, I should be able to:

- Explain the concept of cloud computing.
- Differentiate between On-Premises, IaaS, PaaS, and SaaS.
- Understand how operational responsibilities differ across deployment models.
- Relate cloud service models to modern database operations.

---

## What is Cloud Computing?

Cloud Computing is the on-demand delivery of compute power, database storage, application, and any other IT resources needed without owning and maintaining the physical hardware.

## Key Benefits

### Scalability

The ability to accommodate larger loads by making hardware stronger or adding more nodes.

### Elasticity

The ability to automatically adjusting capacity when needed, scaling out during peak workloads and scaling in when demand decreases.

### Cost Optimization

Pay-as-you-go, only pay for what services you really use.

### Agility

Easily and rapidly to develop, test, and launch software applications.

---

# Cloud Service Models

## On-Premises

We own and manage:

- Physical servers
- Networking
- Storage
- Operating System
- Database
- Applications

## Infrastructure as a Service (IaaS)

AWS provides:

- Physical hardware
- Networking
- Virtualization

We still manage:

- Operating System
- SQL Server/PostgreSQL
- Patching
- Backups
- Database configuration

Easy paralel with traditional on-premises IT

**Example**: Amazon EC2

## Platform as a Service (PaaS)

AWS additionally manages:

- Operating System
- Database installation
- Database patching
- Automated backups
- Infrastructure maintenance

We manage:

- Database users
- Schema
- Performance
- Security
- Data

**Example**: Amazon RDS

## Software as a Service (SaaS)

Everything is managed by the provider.

You simply use the application.

**Examples**:

- Microsoft 365
- Google Workspace
- Salesforce

## Comparison from a Database Engineer Perspective

| Deployment Model | Infrastructure | Operating System | Database Engine | Backups | Database Operations |
|------------------|---------------|------------------|-----------------|----------|--------------------------|
| On-Premises | Customer | Customer | Customer | Customer | Customer |
| IaaS (EC2) | AWS | Customer | Customer | Customer | Customer |
| PaaS (RDS) | AWS | AWS | AWS | AWS (automated) | Customer |

---

## Database Perspective

In traditional database environments, there are some common pain-point and limitation that requires coordination between database, infrastructure, and platform teams. The cloud platforms reduce time required to provision resources and enable faster deployment. This allows database engineers to focus more on availability, performance, monitoring, and data governance rather than hardware procurement and infrastructure maintenance.

Rather than replacing database engineers, cloud platforms redefine where database engineers create value.

---

## Professional Reflection

This topic reinforced my understanding that cloud adoption is not simply about moving infrastructure to another provider. Instead, it represents a shift in operational responsibilities.

Based on my current experience supporting production SQL Server environments, I have observed that infrastructure provisioning, server maintenance, and database operations are often handled by different teams. Managed cloud services simplify many infrastructure-related activities, allowing database engineers to dedicate more time to database reliability, performance optimization, monitoring, security, and supporting business requirements.

As organizations continue adopting cloud platforms such as AWS and Azure, understanding these changing responsibility boundaries becomes increasingly important for database professionals.

---

## Real-World Application

In my current production environment, database workloads are gradually transitioning from traditional on-premises infrastructure toward cloud-based environments.

Although my primary responsibility remains database operations—including performance monitoring, troubleshooting, and query optimization, the adoption of cloud services changes how infrastructure is provisioned and maintained.

Understanding cloud service models helps clarify which operational responsibilities remain with database teams and which can be delegated to managed cloud services.

---

## Key Takeaway

Cloud computing shifts the focus of database engineers from managing infrastructure to managing reliable database services.

---

## Next Topic

AWS Global Infrastructure

In the next lesson, I will learn how AWS organizes its global infrastructure through Regions, Availability Zones, and Edge Locations, and why these concepts are critical for designing highly available database systems.