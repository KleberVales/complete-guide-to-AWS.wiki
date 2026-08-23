# 1. Introduction to cloud computing 

## 1.1 What is Cloud Computing
## 1.2 Traditional IT (On-Premises) vs Cloud Computing
## 1.3 Key Characteristics of Cloud Computing
## 1.4 Key Characteristics of Cloud Computing
## 1.5 Benefits of Cloud Computing

# 2. Deployment models: Public, Private, and Hybrid Cloud 

## 2.1 What Are Cloud Deployment Models
## 2.2 Public Cloud
## 2.3 Private Cloud
## 2.4 Hybrid Cloud
## 2.5 Comparison Table

# 3. Advantages of the cloud: Elasticity, scalability, costs, etc. 

## 3.1 Why Cloud Advantages Matter
## 3.2 Scalability
## 3.3 Elasticity
## 3.4 High Availability and Fault Tolerance
## 3.5 Cost Optimization
## 3.6 Agility and Speed
## 3.7 Global Reach
## 3.8 Security at Scale
## 3.9 Operational Efficiency

# 4. Service models: IaaS, PaaS, SaaS

## 4.1 What Are Cloud Service Models
## 4.2 Infrastructure as a Service (IaaS)
## 4.3 Platform as a Service (PaaS)
## 4.4 Software as a Service (SaaS)
## 4.5 Responsibility Comparison Table (essencial para prova)
## 4.6 Benefits Comparison


---

||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---

# 1. Introduction to cloud computing 

## What is Cloud Computing

Cloud computing is the on-demand delivery of IT resources and applications via the Internet with pay-as-you-go pricing. Instead of owning and maintaining physical data centers and servers, you can access technology services—such as computing power, storage, and databases—on an as-needed basis from a cloud provider like AWS.

## Traditional IT (On-Premises) vs Cloud Computing

Aspecto | Traditional IT (On-Premises) | Cloud Computing
-- | -- | --
Infrastructure Ownership | You own and manage all hardware and software. | The cloud provider owns and manages the infrastructure. You rent what you need.
Upfront Costs | High capital expenditure (CapEx) for hardware, software, and data centers. | Low to no upfront costs; operational expenditure (OpEx) model.
Scalability | Limited by physical hardware; scaling requires purchasing and deploying new equipment. | Highly elastic; scale up or down instantly based on demand.
Maintenance | You are responsible for maintenance, updates, and security patches. | The provider handles maintenance, updates, and security of the infrastructure.
Time to Deploy | Weeks or months to procure, set up, and configure new resources. | Minutes to deploy new services using a web console or API.
Cost Model | Fixed costs regardless of usage. | Pay only for what you use (utility pricing).
Reliability & Availability | Depends on your own infrastructure and redundancy investments. | Built-in redundancy, high availability, and global infrastructure.
Security Responsibility | You are fully responsible for physical and digital security. | Shared responsibility model; provider secures the cloud, you secure what’s in the cloud.


## Key Characteristics of Cloud Computing

According to the National Institute of Standards and Technology (NIST), cloud computing has five essential characteristics:

- **On-Demand Self-Service**
    - Users can provision computing resources automatically without human interaction with the service provider.

- **Broad Network Access**
    - Services are available over the network and accessed through standard mechanisms (e.g., web browsers, mobile apps, APIs).

- **Resource Pooling**
    - The provider’s computing resources are pooled to serve multiple customers using a multi-tenant model, with different physical and virtual resources dynamically assigned and reassigned.

- **Rapid Elasticity**
    - Resources can be rapidly and elastically provisioned to quickly scale out and rapidly released to scale in.

- **Measured Service**
    - Cloud systems automatically control and optimize resource use by leveraging a metering capability at some level of abstraction appropriate to the type of service (e.g., storage, processing, bandwidth).


## Benefits of Cloud Computing

Benefit | Description | AWS Example
-- | -- | --
Cost Savings | Eliminates upfront capital expenses; pay only for what you use. | AWS Pricing Models: On-Demand, Reserved Instances, Savings Plans.
Scalability & Elasticity | Automatically scale resources up or down based on demand. | AWS Auto Scaling, Elastic Load Balancing.
Agility & Speed | Rapidly deploy applications and services globally. | AWS CloudFormation, AWS CLI, SDKs.
Global Reach | Deploy applications in multiple regions worldwide with low latency. | AWS Regions, Availability Zones, Edge Locations (CloudFront).
Reliability & High Availability | Built-in redundancy and failover capabilities across data centers. | Multiple Availability Zones, Amazon RDS Multi-AZ, S3 Cross-Region Replication.
Security | Advanced security features, compliance certifications, and shared responsibility model. | AWS IAM, AWS Shield, AWS KMS, Compliance Programs (e.g., GDPR, HIPAA).
Focus on Core Business | Offload undifferentiated heavy lifting (e.g., infrastructure management) to AWS. | Managed Services: Amazon RDS, AWS Lambda, Amazon EKS.
Disaster Recovery | Easily implement backup, recovery, and business continuity plans. | AWS Backup, Amazon S3 Glacier, AWS Disaster Recovery services.
Innovation | Access to cutting-edge technologies like AI/ML, IoT, and big data analytics. | Amazon SageMaker, AWS IoT Core, Amazon QuickSight.
Sustainability | AWS is committed to running on renewable energy and improving energy efficiency. | AWS’s goal to power operations with 100% renewable energy by 2025.


# 2. Deployment models: Public, Private, and Hybrid Cloud 

## 2.1 What Are Cloud Deployment Models

Cloud deployment models define how cloud computing resources are hosted, managed, and accessed by organizations. The choice of deployment model depends on factors such as security needs, compliance requirements, cost, and control.

There are three primary cloud deployment models recognized by AWS and industry standards:

1. Public Cloud

2. Private Cloud

3. Hybrid Cloud

## 2.2 Public Cloud

In the public cloud model, computing resources are owned and operated by a third-party cloud service provider (like AWS, Azure, or Google Cloud) and delivered over the public Internet. Resources are shared among multiple organizations (multi-tenancy).

- **Key Characteristics:**

   - Ownership & Management: Provider-owned and managed.

   - Access: Available to the general public or large industry groups.

   - Cost Model: Pay-as-you-go, no upfront investment.

   - Scalability: Highly scalable and elastic.

   - Security: Provider ensures infrastructure security; customer is responsible for data and access security.

- **AWS Example:**

AWS Regions and Availability Zones are public cloud infrastructure. Services like Amazon EC2, S3, and Lambda are delivered via the AWS public cloud.

- **Use Cases:**

   - Web hosting

   - Development and testing environments

   - SaaS applications (e.g., Salesforce, Slack)

   - Big data analytics

## 2.3 Private Cloud

In the private cloud model, computing resources are used exclusively by a single organization. The infrastructure may be hosted on-premises or by a third-party provider, but it is not shared with other organizations.

- **Key Characteristics:**

   - Ownership & Management: Can be owned and managed by the organization or a dedicated provider.

   - Access: Restricted to one organization.

   - Cost Model: High upfront CapEx; operational costs vary.

   - Scalability: Limited to the organization's own capacity.

   - Security: Full control over security, ideal for sensitive data.

- **AWS Example:**

AWS offers AWS Outposts, which brings AWS infrastructure and services to on-premises data centers, creating a consistent hybrid experience.

- **Use Cases:**

   - Government agencies with strict compliance needs

   - Financial institutions handling sensitive data

   - Healthcare organizations (HIPAA compliance)

   - Enterprises with legacy systems that cannot move to public cloud

## 2.4 Hybrid Cloud

Hybrid cloud combines public and private cloud models, allowing data and applications to be shared between them. This model provides greater flexibility, optimization of existing infrastructure, and the ability to leverage public cloud scalability while maintaining sensitive data on-premises.

- **Key Characteristics:**

   - Ownership & Management: Mix of on-premises/private and public cloud resources.

   - Access: Integrated environment; seamless data and application portability.

   - Cost Model: Balances CapEx and OpEx.

   - Scalability: Extend on-premises capacity with public cloud.

   - Security: Critical data can stay on-premises; less sensitive workloads can use public cloud.


## 2.5 Comparison Table

Aspect | Public Cloud | Private Cloud | Hybrid Cloud
-- | -- | -- | --
Ownership | Provider | Organization or dedicated provider | Mix of both
Tenancy | Multi-tenant | Single-tenant | Multi- and single-tenant
Cost | OpEx (pay-as-you-go) | High CapEx, ongoing OpEx | Balanced CapEx/OpEx
Scalability | Highly elastic | Limited to owned capacity | Extensible with public cloud
Security | Shared responsibility | Full control by organization | Customizable based on workload
Compliance | Provider certifications + customer responsibility | Full control for compliance | Flexibility to meet specific regulations
Management | Managed by provider | Managed by organization/provider | Mixed management
Use Cases | Web apps, SaaS, big data | Sensitive data, legacy systems, strict compliance | Disaster recovery, cloud bursting, migration
AWS Services | EC2, S3, Lambda, etc. | AWS Outposts, VMware Cloud on AWS | AWS Direct Connect, Storage Gateway, Site-to-Site VPN


# 3. Advantages of the cloud: Elasticity, scalability, costs, etc. 

## 3.1 Why Cloud Advantages Matter

The adoption of cloud computing fundamentally transforms how organizations build, deploy, and manage IT resources. Understanding the core advantages of the cloud is essential for making informed decisions about digital transformation, reducing costs, improving performance, and driving innovation.

## 3.2 Scalability

Scalability refers to the ability to increase or decrease IT resources to meet changing demands. In the cloud, this is often automated and can be done vertically (scaling up/down) or horizontally (scaling out/in).

- **Vertical Scaling:** Increasing the size of an individual server (e.g., adding more CPU, RAM).

- **Horizontal Scaling:** Adding more servers to a pool to distribute the load.

**Why it matters:**

Enables organizations to handle growth in users, data, or traffic without over-provisioning or performance degradation.

## 3.3 Elasticity

Elasticity is the ability to dynamically scale resources automatically in response to workload changes in real time. It’s a key differentiator from traditional IT, where scaling is manual and slow.

- **Auto-scaling:** Resources are added or removed automatically based on metrics like CPU usage or request count.

- **Pay-per-use:** You only pay for the resources you actually consume.

**Why it matters:**

Eliminates the need to predict traffic spikes and prevents overpaying for idle capacity.

## 3.4 High Availability and Fault Tolerance

- **High Availability (HA):** Ensures systems are operational and accessible with minimal downtime, often through redundancy across multiple servers or data centers.

- **Fault Tolerance:** The ability of a system to continue operating properly even if some components fail.

**Cloud implementations include:**

- Multi-region deployments

- Load balancers

- Automated failover

- Redundant storage

**Why it matters:**

Minimizes business disruption and maintains user trust through reliable service.

## 3.5 Cost Optimization

Cloud computing introduces a shift from CapEx to OpEx, enabling organizations to pay only for what they use.

- Pay-as-you-go pricing: No upfront costs; pay per hour, request, or GB.

- Resource optimization: Tools to monitor and right-size underused resources.

- Reserved capacity: Discounts for committing to long-term use.

**Why it matters:**

Reduces wasted spend and aligns IT costs directly with business activity.

## 3.6 Agility and Speed

Agility refers to the ability to rapidly develop, test, and deploy applications. The cloud provides:

- Self-service portals: Instant access to infrastructure.

- Infrastructure as Code (IaC): Automate deployments.

- DevOps and CI/CD pipelines: Accelerate software delivery.

**Why it matters:**

Organizations can innovate faster, experiment with new ideas, and respond quickly to market changes.

## 3.7 Global Reach

Cloud providers operate data centers in regions worldwide, allowing organizations to deploy applications closer to end-users for:

- Low latency: Improved user experience.

- Data sovereignty: Comply with local data laws.

- Disaster recovery: Distribute workloads across geographies.

**Why it matters:**

Enables global expansion without building physical infrastructure.

## 3.8 Security at Scale

Cloud providers invest heavily in security, offering:

- Built-in security controls: Firewalls, encryption, identity management.

- Compliance certifications: Meet industry standards (e.g., ISO, SOC, GDPR).

- Shared responsibility model: Provider secures the infrastructure; customer secures their data and applications.

**Why it matters:**

Even small organizations can leverage enterprise-grade security without large in-house teams.


## 3.9 Operational Efficiency

Cloud computing reduces the operational burden of managing physical infrastructure through:

- Automation: Routine tasks like backups, patching, and monitoring.

- Managed services: Databases, machine learning, analytics offered as fully managed services.

- Centralized management: Unified dashboards and tools for governance and oversight.

**Why it matters:**

IT teams can focus on strategic initiatives rather than maintenance tasks.

# 4. Service models: IaaS, PaaS, SaaS

## 4.1 What Are Cloud Service Models

Cloud service models define the level of control, flexibility, and management that users have over cloud resources. They are often described as layers of abstraction, where each model provides a different balance between user responsibility and provider-managed services.

The three primary cloud service models are:

- Infrastructure as a Service (IaaS)

- Platform as a Service (PaaS)

- Software as a Service (SaaS)

These models form a continuum from the most user-managed (IaaS) to the most provider-managed (SaaS).

## 4.2 Infrastructure as a Service (IaaS)

Infrastructure as a Service (IaaS) provides virtualized computing resources over the internet. Users rent fundamental IT infrastructure—servers, storage, networking, and virtualization—on a pay-as-you-go basis.

**What the user manages:**

- Operating systems

- Applications

- Data

- Runtime environments

- Middleware

**What the provider manages:**

- Physical servers

- Hypervisors

- Storage systems

- Networking infrastructure

- Data centers

**Key Characteristics:**

- Flexibility: Users have full control over the OS and software stack.

- Scalability: Easily scale infrastructure up or down.

- Cost Model: Pay only for the resources consumed.

**Use Cases:**

- Web hosting

- Development and testing environments

- High-performance computing

- Disaster recovery solutions

## 4.3 Platform as a Service (PaaS)

Platform as a Service (PaaS) provides a platform allowing customers to develop, run, and manage applications without the complexity of building and maintaining the underlying infrastructure.

**What the user manages:**

- Applications

- Data

**What the provider manages:**

- Operating systems

- Runtime environments

- Middleware

- Servers

- Storage

- Networking

- Data centers

**Key Characteristics:**

- Productivity: Developers focus on code, not infrastructure.

- Integrated tools: Built-in development tools, databases, and middleware.

- Automated deployment: Streamlined deployment and scaling.

**Use Cases:**

- Application development and testing

- API development and management

- Business intelligence and analytics platforms

- Database management systems

## 4.4 Software as a Service (SaaS)

Software as a Service (SaaS) delivers software applications over the internet on a subscription basis. Users access the software through a web browser without worrying about installation, maintenance, or infrastructure.

**What the user manages:**

- Application configuration

- User data

- User access management

**What the provider manages:**

- Everything else: application, data, runtime, middleware, OS, virtualization, servers, storage, networking, and data centers

**Key Characteristics:**

- Accessibility: Accessible from any device with internet connectivity.

- Automatic updates: Provider handles all updates and patches.

- Multi-tenancy: Single application instance serves multiple customers.

**Use Cases:*

- Email and collaboration tools

- Customer relationship management (CRM)

- Enterprise resource planning (ERP)

- Document management and storage

## 4.5 Responsibility Comparison Table (essencial para prova)

Layer | IaaS | PaaS | SaaS
-- | -- | -- | --
Applications | Customer | Customer | Provider
Data | Customer | Customer | Provider
Runtime | Customer | Provider | Provider
OS | Customer | Provider | Provider
Virtualization | Provider | Provider | Provider
Hardware | Provider | Provider | Provider


## 4.6 Benefits Comparison

Model | Main Benefit
-- | --
IaaS | Full control
PaaS | Faster development
SaaS | Zero infrastructure management





