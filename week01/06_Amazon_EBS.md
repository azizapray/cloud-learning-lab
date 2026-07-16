# Amazon EBS (Elastic Block Store)

## Learning Objectives

After completing this lesson, I should be able to:

- Explain what Amazon EBS is.
- Understand the relationship between EC2 and EBS.
- Describe how EBS stores data for cloud workloads.
- Differentiate between ephemeral storage and persistent storage.
- Understand EBS snapshots and backup concepts.
- Explain why storage design is important for database performance and reliability.

---

## Concept

Amazon EBS (Elastic Block Store) is a persistent block storage service designed for use with Amazon EC2.

EBS provides virtual disks that can be attached to EC2 instances.

These volumes are used to store:

- Operating systems
- Application files
- Database files
- Logs
- Configuration files

Unlike memory (RAM), data stored on EBS remains available even after an EC2 instance is stopped.

---

## Why EBS Exists

A server needs two major resources:

### Compute

Provided by:

- CPU
- Memory (RAM)

In AWS, this is provided by:

```text
Amazon EC2
```

### Storage

Used for:

- Files
- Databases
- Operating systems
- Logs

In AWS, this is provided by:

```text
Amazon EBS
```

Think of it as:

```text
EC2
↓
Computer

EBS
↓
Hard Drive / SSD
```

EC2 provides processing power.

EBS provides persistent storage.

---

## Key Characteristics of EBS

### Persistent Storage

EBS volumes persist independently from the EC2 instance.

Example:

```text
Stop EC2
↓
Start EC2
↓
Data still exists
```

This is critical for production systems.

Without persistence, databases would lose data whenever a server restarts.

---

### Block Storage

EBS operates at the block level.

This means the operating system sees EBS as a disk.

Examples:

- C:\ Drive on Windows
- /dev/xvda on Linux

Applications and databases can read and write directly to the storage volume.

---

### Elastic

EBS volumes can be resized without rebuilding the server.

Example:

```text
100 GB
↓
200 GB
↓
500 GB
```

This flexibility reduces operational overhead.

---

## EBS Volume Types

AWS offers several volume types optimized for different workloads.

### General Purpose SSD (gp3)

Most commonly used.

Suitable for:

- Applications
- Web servers
- Development environments
- Many production workloads

Provides a balance of:

- Cost
- Performance
- Flexibility

---

### Provisioned IOPS SSD (io2)

Designed for high-performance workloads.

Examples:

- SQL Server
- Oracle Database
- Mission-critical applications

Optimized for:

- Low latency
- Consistent performance
- High IOPS requirements

---

### Throughput Optimized HDD (st1)

Designed for:

- Large sequential workloads
- Log processing
- Data warehousing

Not ideal for transactional databases.

---

## EBS Snapshots

A Snapshot is a point-in-time backup of an EBS volume.

Snapshots are stored in Amazon S3.

Example:

```text
EBS Volume
↓
Create Snapshot
↓
Stored in S3
```

Snapshots can be used to:

- Recover from failures
- Create new volumes
- Support disaster recovery
- Protect against accidental deletion

---

## Why Snapshots Matter

Imagine:

```text
Database Server
↓
Disk Failure
```

Without backups:

```text
Data Loss
```

With snapshots:

```text
Restore Volume
↓
Recover Environment
```

Snapshots are a foundational component of cloud backup strategies.

---

## EBS vs Local Storage

| Local Server Disk | Amazon EBS |
|------------------|------------|
| Physical disk | Virtual disk |
| Hardware replacement required | Managed by AWS |
| Manual expansion | Resize on demand |
| Backup tools required | Integrated snapshots |
| Limited flexibility | Highly elastic |

---

## Database Engineer Perspective

Storage is one of the most important components of database performance.

A well-designed database can still experience poor performance if storage is slow or improperly configured.

As a Database Engineer, understanding EBS helps explain:

- Database latency
- Disk bottlenecks
- Backup strategies
- Recovery planning
- Storage scalability

While AWS manages the underlying infrastructure, database teams must still understand storage behavior because it directly affects database performance and reliability.

This lesson also reinforces that cloud infrastructure does not eliminate the importance of storage architecture.

---

## Platform Engineer Perspective

Platform Engineers are responsible for selecting appropriate storage solutions based on workload requirements.

Considerations include:

- Capacity
- IOPS requirements
- Throughput requirements
- Availability
- Cost optimization

Choosing the wrong storage type can lead to performance issues or unnecessary expenses.

A strong understanding of EBS helps Platform Engineers design reliable and scalable cloud environments.

---

## Professional Reflection

Before learning about EBS, I viewed cloud infrastructure primarily from the perspective of virtual servers.

This lesson highlighted that storage is a separate architectural component that must be planned independently.

One important realization is that cloud infrastructure still follows many of the same principles as traditional environments. Applications and databases continue to rely heavily on storage performance, capacity planning, and backup strategies.

The difference is that AWS provides more flexibility and automation compared to managing physical hardware.

---

## Real-World Application

In SQL Server environments, storage performance often influences:

- Query execution speed
- Backup duration
- Restore duration
- Index maintenance operations
- Transaction processing

When troubleshooting performance issues, database engineers frequently investigate storage-related bottlenecks.

If SQL Server were running on EC2 with EBS, understanding:

- Volume types
- IOPS
- Throughput
- Snapshot strategies

would be essential for maintaining performance and reliability.

This lesson helped connect cloud storage concepts with familiar database operational concerns.

---

## Key Takeaway

Amazon EBS provides persistent block storage for EC2 instances and serves as the foundation for storing operating systems, applications, and databases in AWS.

Understanding EBS is important because storage performance, scalability, and recoverability directly impact the reliability of cloud workloads.

---

## Career Connection

As I continue developing toward a cloud-aware Data Operations Engineer role, understanding EBS strengthens my knowledge of infrastructure fundamentals.

Storage is a critical component of application and database performance, and familiarity with EBS will help me collaborate more effectively with Platform Engineers and troubleshoot cloud-based production systems.

---

## Next Topic

### Lesson 07 - AWS Pricing and Cloud Economics

Key questions to explore:

- How does AWS charge for resources?
- What are On-Demand, Reserved, and Spot pricing models?
- How can organizations optimize cloud costs?
- Why is cost awareness an important engineering skill?

Understanding cloud pricing is essential because technical decisions often have direct financial implications in cloud environments.