# Shared Responsibility Model

## Learning Objectives

After completing this lesson, I should be able to:

- Explain the AWS Shared Responsibility Model.
- Differentiate between AWS responsibilities and customer responsibilities.
- Understand how responsibilities change across IaaS and PaaS services.
- Explain what responsibilities remain with database teams when using managed cloud services.

## Concept

The AWS Shared Responsibility Model defines how security and operational responsibilities are divided between AWS and the customer.

AWS describes this as:
Security OF the Cloud
vs
Security IN the Cloud

### AWS Responsibility

AWS is responsible for:

- Physical data centers
- Hardware
- Networking infrastructure
- Hypervisors
- Physical security
- Availability of cloud services

AWS calls this:
Security OF the Cloud

### Customer Responsibility

Customers remain responsible for:

- Identity management
- Access control
- Data protection
- Application configuration
- Database configuration
- User management

AWS calls this:
Security IN the Cloud

## Example Comparison

### On EC2 (IaaS)

AWS manages:

- Hardware
- Networking
- Virtualization

Customer manages:

- Operating System
- SQL Server installation
- Database patching
- Backups
- Security configuration

### On RDS (PaaS)

AWS additionally manages:

- Operating System
- Database installation
- Database patching
- Automated backups

Customer still manages:

- Database users
- Permissions
- Schema design
- Query performance
- Data security
- Data governance

## Database Engineer Perspective

Before learning the Shared Responsibility Model, it was easy to assume that moving databases to managed cloud services would significantly reduce the need for database administration.

However, this lesson clarified that cloud providers do not replace database engineers. Instead, they reduce infrastructure-related responsibilities while database teams remain accountable for database performance, user access, security configuration, schema design, monitoring, and operational reliability.

Understanding these responsibility boundaries helps database engineers focus their efforts on activities that directly create business value.

## Platform Engineer Perspective

The Shared Responsibility Model is essential for designing secure cloud environments because it clearly defines which controls are managed by AWS and which remain the responsibility of the customer.

As a Platform Engineer, understanding these boundaries helps prevent incorrect assumptions that could create operational or security risks. Infrastructure may be managed by AWS, but customer-owned responsibilities such as access control, configuration management, monitoring, and governance still require careful planning and execution.

## Professional Reflection

One insight from this lesson is that cloud adoption does not eliminate operational responsibilities; it redistributes them.

In my current role, many infrastructure-related activities are handled by other teams. This lesson helped me understand that even when infrastructure management is delegated to AWS, organizations still require skilled engineers to manage access, security, database performance, monitoring, and operational processes.

Understanding where these boundaries exist is important for effective collaboration between database, platform, and infrastructure teams.

## Key Takeaway

Cloud platforms do not eliminate operational responsibilities. They redefine responsibility boundaries, allowing organizations to focus more on managing data, security, performance, and business value rather than physical infrastructure.

## Career Connection

This lesson strengthens my understanding of operational ownership in cloud environments. As I continue developing toward a cloud-aware Data Operations Engineer role, understanding responsibility boundaries will help me collaborate more effectively with Platform, Infrastructure, Security, and Application teams.