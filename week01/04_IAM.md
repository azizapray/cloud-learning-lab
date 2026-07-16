# Lesson 04 - AWS Identity and Access Management (IAM)

## Learning Objectives

After completing this lesson, I should be able to:

- Explain the purpose of AWS IAM.
- Differentiate between IAM Users, Groups, Roles, and Policies.
- Understand the Principle of Least Privilege.
- Explain why IAM is a critical security service in AWS.
- Relate IAM concepts to familiar database security concepts.

---

## Concept

IAM (Identity and Access Management) is the AWS service used to control:

- Who can access AWS resources.
- What actions they can perform.
- Which resources they can access.

IAM acts as the gatekeeper of an AWS environment.

Without IAM, anyone with access could potentially create, modify, or delete cloud resources, creating significant security and operational risks.

---

## Why IAM Exists

Imagine a company with multiple teams:

- Platform Engineers
- Database Engineers
- Developers
- Security Team

Not everyone should have full administrator access.

For example:

A developer may need access to:

- AWS Lambda
- Amazon S3

But should not necessarily have access to:

- Production databases
- Billing information
- Security configurations

IAM allows organizations to enforce these access boundaries and follow security best practices.

---

## Key Components of IAM

### 1. IAM User

An IAM User represents an individual identity.

Examples:

- Alice
- Bob
- Charlie

Each IAM User can have:

- Username
- Password
- Access Keys
- Assigned Permissions

#### Database Engineer Perspective

An IAM User is similar to a SQL Server Login.

SQL Server example:

```sql
CREATE LOGIN Alice
WITH PASSWORD = 'StrongPassword';
```

Both represent identities that can authenticate and access a system.

---

### 2. IAM Group

An IAM Group is a collection of IAM Users.

Instead of assigning permissions individually:

- Alice → S3 Access
- Bob → S3 Access
- Charlie → S3 Access

We can create a single group:

```text
Developers Group
```

Then assign permissions to the group.

All members automatically inherit those permissions.

#### Database Engineer Perspective

An IAM Group is conceptually similar to a Database Role.

SQL Server example:

```sql
CREATE ROLE Developers;

ALTER ROLE Developers ADD MEMBER Alice;
ALTER ROLE Developers ADD MEMBER Bob;
```

This approach simplifies permission management and improves consistency.

---

### 3. IAM Policy

A Policy is a document that defines permissions.

Example:

```json
{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "*"
}
```

This policy allows reading objects from Amazon S3.

Policies answer the question:

> What actions is this identity allowed to perform?

#### Database Engineer Perspective

A Policy is similar to a GRANT statement in SQL Server.

Example:

```sql
GRANT SELECT ON dbo.Customers TO UserA;
```

Both define what actions a user is permitted to perform.

---

### 4. IAM Role

An IAM Role is an identity that can be assumed temporarily.

Unlike IAM Users:

- No permanent password
- No permanent credentials

Roles are commonly used by:

- EC2 Instances
- Lambda Functions
- Applications
- AWS Services

#### Example

Instead of storing credentials directly inside an application:

```text
Application
    ↓
Assume IAM Role
    ↓
Access Amazon S3
```

This is more secure because credentials are managed automatically by AWS.

#### Database Engineer Perspective

An IAM Role is somewhat similar to:

```sql
EXECUTE AS USER = 'ReportingUser';
```

A temporary change of identity to perform specific actions.

---

## Principle of Least Privilege

One of the most important security principles in AWS.

### Rule

Grant only the permissions required to perform a task.

Avoid:

```text
Administrator Access
Just in case
```

Instead:

```text
Only the permissions actually required
```

### Database Example

Bad practice:

```text
db_owner for everyone
```

Good practice:

```text
SELECT permission only for reporting users
```

The same principle applies in AWS.

Limiting permissions reduces security risks and accidental changes.

---

## Why IAM Matters

A common misconception is:

> Cloud security only means firewalls and network protection.

In reality, many security incidents are caused by:

- Excessive permissions
- Shared credentials
- Forgotten access keys
- Misconfigured access policies

IAM is often the first layer of security in AWS.

---

## Database Engineer Perspective

IAM felt familiar because many of its concepts already exist in database administration. Users, roles, permissions, and least privilege are principles I regularly work with when managing database access.

The key difference is that IAM operates at the cloud platform level rather than the database level. Understanding IAM helps me extend the same security mindset beyond SQL Server and into cloud infrastructure.

---

## Platform Engineer Perspective

IAM is one of the most critical services in AWS because it defines who can interact with cloud resources and what actions they are allowed to perform.

A well-designed IAM strategy reduces security risks, limits accidental changes, and supports governance across large cloud environments. Platform engineers must carefully design permission boundaries while balancing security and operational efficiency.

---

## Professional Reflection

This lesson was easier to understand because the underlying concepts are already familiar from SQL Server administration. While the terminology differs, the core principles of authentication, authorization, and least privilege remain the same.

The lesson also reinforced that cloud security is not only about infrastructure protection. Proper identity and access management is equally important because excessive permissions can introduce significant operational and security risks.

---

## Real-World Application

In my current environment, access control already follows principles similar to IAM.

Examples include:

- Determining who receives sysadmin access.
- Controlling who can create or modify databases.
- Managing permissions for SQL Agent Jobs.
- Restricting access to production data.
- Applying role-based access rather than assigning permissions individually.

This lesson helped me recognize that IAM extends these familiar database security concepts to the cloud platform level.

---

## Key Takeaway

IAM provides the foundation for controlling access in AWS by defining identities, permissions, and security boundaries.

The same principles of users, roles, and least privilege that apply to databases also apply to cloud environments.

---

## Career Connection

As I progress toward a cloud-aware Data Operations Engineer role, IAM knowledge will help me understand cloud security fundamentals and collaborate more effectively with Platform, Security, and Infrastructure teams.

Understanding IAM also strengthens my ability to design secure operational processes and manage access responsibly in cloud-based environments.