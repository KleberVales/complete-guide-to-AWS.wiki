# Knowledge

## AWS Shared Responsibility Model
- The AWS Shared Responsibility Model defines how security and compliance duties are divided between AWS and the customer.
- AWS is responsible for **security of the cloud** (infrastructure, hardware, software, facilities).
- Customers are responsible for **security in the cloud** (data, applications, configurations, access management).
- Responsibilities vary depending on the type of service (IaaS, PaaS, SaaS).

---

# Skills

## Components of the Shared Responsibility Model
- **AWS responsibilities**: Protecting infrastructure, physical security, networking, hypervisors, and managed service layers.
- **Customer responsibilities**: Managing data, identity, access, encryption, application security, and compliance.
- **Shared responsibilities**: Some tasks are shared, such as patching, monitoring, and configuration depending on the service.

## Customer Responsibilities
- Configure access controls using **AWS IAM**.
- Secure data through encryption (in transit and at rest).
- Manage operating systems, applications, and firewall settings in IaaS services.
- Apply compliance requirements relevant to their industry (e.g., HIPAA, GDPR).
- Monitor usage and audit logs with **CloudTrail** and **CloudWatch**.

## AWS Responsibilities
- Maintain physical security of data centers.
- Ensure redundancy, availability, and durability of infrastructure.
- Provide secure networking, storage, and compute environments.
- Patch and update managed services (e.g., RDS, DynamoDB).
- Offer compliance certifications and documentation (e.g., ISO, SOC, PCI DSS).

## Shared Responsibilities
- **Patch management**: AWS patches infrastructure; customers patch guest OS and applications.
- **Configuration management**: AWS provides secure defaults; customers configure according to their needs.
- **Monitoring**: AWS provides tools; customers must implement monitoring and alerting.

## Responsibility Changes by Service Type
- **Amazon EC2 (IaaS)**:  
  - AWS secures infrastructure.  
  - Customer manages OS, applications, firewall, IAM, and data.  
- **Amazon RDS (Managed Database Service)**:  
  - AWS manages database software, patching, backups, and availability.  
  - Customer manages database schema, data, IAM, and application-level security.  
- **AWS Lambda (Serverless)**:  
  - AWS manages infrastructure, runtime, scaling, and availability.  
  - Customer manages code, IAM permissions, and data security.

---
