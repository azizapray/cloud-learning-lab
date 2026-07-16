# Amazon EC2 (Elastic Compute Cloud)

## Learning Objectives

After completing this lesson, I should be able to:

- Explain what Amazon EC2 is.
- Understand the purpose of EC2 in AWS.
- Describe common EC2 components and configurations.
- Differentiate EC2 from managed services such as Amazon RDS.
- Relate EC2 concepts to traditional servers and virtual machines.
- Understand how EC2 fits into the responsibilities of Database and Platform Engineers.

---

## Concept

Amazon EC2 (Elastic Compute Cloud) is AWS's virtual server service.

EC2 allows users to provision and run virtual machines in the cloud without purchasing or maintaining physical hardware.

Instead of buying a physical server, installing hardware, and managing a data center, organizations can launch virtual servers on demand through AWS.

An EC2 instance can be used to run:

- Applications
- Websites
- APIs
- Databases
- Monitoring tools
- Internal business systems

EC2 is one of the foundational services in AWS and is often the starting point for many cloud workloads.

---

## Why EC2 Exists

Traditionally, deploying a new server required:

- Purchasing hardware
- Waiting for delivery
- Installing operating systems
- Configuring networking
- Preparing storage

This process could take days or even weeks.

With EC2:

- Servers can be provisioned within minutes.
- Resources can be scaled up or down as needed.
- Organizations only pay for what they use.

This provides flexibility, speed, and cost efficiency.

---

## Key Components of EC2

### 1. EC2 Instance

An EC2 Instance is a virtual server running in AWS.

Examples:

- Windows Server
- Linux Server
- Application Server
- Database Server

Think of an EC2 Instance as a cloud-hosted virtual machine.

---

### 2. Amazon Machine Image (AMI)

An AMI is a template used to create EC2 instances.

An AMI contains:

- Operating System
- Configuration settings
- Installed software (optional)

Examples:

- Windows Server 2022 AMI
- Ubuntu Linux AMI
- SQL Server on Windows AMI

An AMI is similar to a preconfigured VM template.

---

### 3. Instance Types

AWS provides different EC2 instance sizes depending on workload requirements.

Examples:

| Family | Purpose |
|----------|----------|
| T-Series | General purpose, low-cost workloads |
| M-Series | Balanced CPU and memory |
| C-Series | Compute-intensive workloads |
| R-Series | Memory-intensive workloads |

Organizations select instance types based on workload characteristics.

---

### 4. Storage (EBS)

Most EC2 instances use Amazon EBS (Elastic Block Store) for storage.

EBS functions similarly to a virtual hard drive attached to a server.

Examples:

- Operating system files
- Application files
- Database files

EBS volumes can be resized without replacing the server.

---

### 5. Security Groups

Security Groups act as virtual firewalls for EC2 instances.

They control:

- Incoming traffic
- Outgoing traffic

Example:

Allow:

- TCP 443 (HTTPS)
- TCP 1433 (SQL Server)

Block:

- Unnecessary ports

Security Groups are one of the first layers of network security in AWS.

---

## EC2 vs Traditional Servers

| Traditional Server | Amazon EC2 |
|-------------------|------------|
| Physical hardware required | Virtual server |
| Hardware procurement needed | Provisioned on demand |
| Scaling may take weeks | Scaling can take minutes |
| Hardware maintenance required | AWS manages hardware |
| High upfront cost | Pay-as-you-go |

---

## EC2 vs Amazon RDS

This comparison is particularly important for Database Engineers.

### EC2 + SQL Server

You manage:

- Windows Server
- SQL Server installation
- SQL Server patching
- Backups
- Maintenance
- Security configuration

AWS manages:

- Physical infrastructure
- Networking
- Virtualization

---

### Amazon RDS for SQL Server

AWS additionally manages:

- Operating System
- SQL Server installation
- Automated patching
- Automated backups

You still manage:

- Users
- Permissions
- Database design
- Query performance
- Indexes
- Monitoring

---

## Database Engineer Perspective

EC2 is particularly relevant because many organizations migrate existing database servers to EC2 before adopting fully managed database services.

From a Database Engineer's perspective, EC2 feels very familiar because it closely resembles a traditional server environment. The primary difference is that the underlying infrastructure is managed by AWS.

When running SQL Server on EC2, database teams still retain responsibility for installation, configuration, performance tuning, maintenance, monitoring, backups, and troubleshooting.

Understanding EC2 helps bridge the gap between traditional database administration and cloud-based infrastructure.

---

## Platform Engineer Perspective

For Platform Engineers, EC2 serves as a fundamental building block for cloud infrastructure.

Platform teams are responsible for decisions such as:

- Selecting instance types
- Designing network architecture
- Managing scalability
- Implementing security controls
- Ensuring high availability

EC2 provides the flexibility to design infrastructure according to organizational requirements while benefiting from AWS-managed hardware and networking.

---

## Professional Reflection

Before learning about EC2, I viewed cloud infrastructure as something fundamentally different from traditional servers.

After this lesson, I realized that EC2 is essentially a virtual server hosted in AWS. The concepts are familiar, but the operational model is different.

Instead of purchasing and maintaining hardware, organizations can provision resources on demand and scale them as needed. This significantly reduces infrastructure overhead while maintaining flexibility.

As a Database Engineer, EC2 feels like a natural transition from traditional environments because many responsibilities remain similar to those of managing on-premises database servers.

---

## Real-World Application

In my current environment, I regularly interact with SQL Server instances but have limited visibility into the underlying infrastructure managed by other teams.

If SQL Server were hosted on EC2:

- Database Engineers would continue managing SQL Server operations.
- Platform Engineers would manage cloud infrastructure.
- AWS would manage the physical hardware layer.

This mirrors the Shared Responsibility Model and highlights the collaboration required between multiple teams to maintain reliable production systems.

---

## Key Takeaway

Amazon EC2 provides on-demand virtual servers in the cloud, allowing organizations to run applications and databases without managing physical hardware.

For Database Engineers, EC2 represents a cloud-based extension of traditional server administration rather than a completely new paradigm.

---

## Career Connection

Understanding EC2 is an important step toward becoming a cloud-aware Data Operations Engineer.

Many cloud environments still rely on virtual machines for running applications, databases, and supporting services. By understanding EC2, I can better collaborate with Platform Engineers, troubleshoot cloud-based systems, and bridge the gap between database operations and cloud infrastructure.

---

## Next Topic

### Lesson 06 - Amazon EBS (Elastic Block Store)

Key questions to explore:

- What is Amazon EBS?
- How does cloud storage differ from local disk storage?
- How do EC2 instances store data?
- What happens when an EC2 instance is stopped or terminated?
- Why is storage architecture important for database workloads?

As a Database Engineer, understanding storage is critical because database performance, reliability, and recoverability are heavily influenced by how storage is designed and managed.