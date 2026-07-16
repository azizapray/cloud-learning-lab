# AWS Global Infrastructure

## Learning Objectives

At the end of this lesson, you should be able to:

- Explain how AWS organizes its global cloud infrastructure.
- Differentiate between Regions, Availability Zones (AZs), and Edge Locations.
- Understand why Regions and Availability Zones are fundamental for designing highly available systems.
- Explain how AWS global infrastructure influences database deployment and disaster recovery strategies.

---

## Concept

AWS Global Infrastructure

AWS operates one of the world's largest cloud infrastructures.

Instead of running all services from a single massive data center, AWS distributes its infrastructure across multiple geographic locations around the world.

This global architecture enables organizations to deploy applications closer to users, improve service availability, and build disaster-resilient systems.

AWS Global Infrastructure consists of three primary components:

- Regions
- Availability Zones (AZs)
- Edge Locations

---

### AWS Regions

A Region is a separate geographic area where AWS maintains multiple data centers.

Each Region operates independently from other Regions.

Examples include:

- Asia Pacific (Jakarta)
- Asia Pacific (Singapore)
- Asia Pacific (Tokyo)
- US East (N. Virginia)
- Europe (Frankfurt)

Organizations select Regions based on factors such as:

- latency
- regulatory compliance
- disaster recovery strategy
- service availability
- cost

### Availability Zones (AZ)

Each Region contains multiple Availability Zones.

An Availability Zone consists of one or more physically separate data centers connected through high-speed, low-latency networking.

Each AZ has independent:

- power
- cooling
- networking
- physical security

This design minimizes the impact of failures affecting a single data center.

### Edge Locations

Edge Locations are part of AWS's content delivery network (CloudFront).

Unlike Regions and Availability Zones, Edge Locations are designed to deliver content closer to end users, reducing latency for web applications and static content.

They are less relevant for database deployment but play an important role in overall application performance.

---

## Architecture Overview

                    AWS Global Infrastructure

                          AWS

         ┌─────────────────────────────────┐
         │ Region: Asia Pacific (Jakarta)  │
         │                                 │
         │   ┌─────────┐   ┌─────────┐      │
         │   │  AZ A   │   │  AZ B   │      │
         │   └─────────┘   └─────────┘      │
         └─────────────────────────────────┘

         ┌─────────────────────────────────┐
         │ Region: Asia Pacific (Singapore)│
         │                                 │
         │   ┌─────────┐   ┌─────────┐      │
         │   │  AZ A   │   │  AZ B   │      │
         │   └─────────┘   └─────────┘      │
         └─────────────────────────────────┘

          Edge Locations (distributed globally)

---

## Database Perspective

Availability Zones are important for database workloads because databases are often considered as one of the critical systems.

In traditional on-premises environments, implementing high availability usually requires significant planning, dedicated infrastructure, and coordination between database, infrastructure, and networking teams.

AWS simplifies many of these architectural considerations by allowing managed services, such as Amazon RDS Multi-AZ deployments, to automatically maintain standby database instances in separate Availability Zones.

Understanding the relationship between Regions and Availability Zones helps database engineers design systems that balance availability, disaster recovery, latency, and operational complexity.

It is also important to have a deeper understanding between high availability and disaster recovery. Deploying resources across multiple Availability Zones protects against failures within a Region, while deploying across multiple Regions provides stronger protection against regional outages and supports broader disaster recovery strategies.

---

## Real-World Application

In my current production environment, cloud infrastructure is provisioned and managed by a dedicated Platform Team, while the database team focuses primarily on performance monitoring, troubleshooting, query optimization, and operational support.

Although I am not directly responsible for cloud infrastructure design, understanding AWS Global Infrastructure helps me collaborate more effectively with Platform Teams and better understand the architectural decisions that influence production database services.

As cloud adoption continues to increase, this knowledge will become increasingly valuable as database engineers work more closely with platform and infrastructure teams.

---

## Professional Reflection

Before learning AWS Global Infrastructure, I viewed cloud migration primarily as moving servers from on-premises environments into AWS.

This lesson helped me realize that cloud architecture begins with making design decisions long before any servers or databases are deployed.

As someone currently working in database operations, understanding Regions and Availability Zones enables me to better appreciate how infrastructure design affects database availability, operational resilience, and disaster recovery planning.

More importantly, this lesson broadened my perspective beyond database administration by introducing the architectural thinking required in Platform Engineering.

---

## Real-World Application

In my current production environment, cloud infrastructure is provisioned and managed by a dedicated Platform Team, while the database team focuses primarily on performance monitoring, troubleshooting, query optimization, and operational support.

Although I am not directly responsible for cloud infrastructure design, understanding AWS Global Infrastructure helps me collaborate more effectively with Platform Teams and better understand the architectural decisions that influence production database services.

As cloud adoption continues to increase, this knowledge will become increasingly valuable as database engineers work more closely with platform and infrastructure teams.

---

## Key Takeaway

AWS Global Infrastructure is not simply a collection of data centers around the world. It is an architectural foundation that enables organizations to build highly available, resilient, and scalable systems. Understanding this architecture helps database engineers think beyond database administration and appreciate how infrastructure design directly influences database reliability and operational continuity.

---

## Career Connection

This lesson strengthens my understanding of cloud architecture from both database operations and platform engineering perspectives, bringing me one step closer to becoming a cloud-aware Data Operations Engineer while establishing the architectural mindset needed for future growth toward Data Engineering.

---

## Next Topic

Shared Responsibility Model

The next lesson explores how operational responsibilities are divided between AWS and customers, and why understanding these boundaries is essential for designing, operating, and securing cloud-based database systems.
