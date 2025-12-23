# What Are Cloud Service Models

Cloud service models define the level of control, flexibility, and management that users have over cloud resources. They are often described as layers of abstraction, where each model provides a different balance between user responsibility and provider-managed services.

The three primary cloud service models are:

- Infrastructure as a Service (IaaS)

- Platform as a Service (PaaS)

- Software as a Service (SaaS)

These models form a continuum from the most user-managed (IaaS) to the most provider-managed (SaaS).

# Infrastructure as a Service (IaaS)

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

# Platform as a Service (PaaS)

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

# Software as a Service (SaaS)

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

# Responsibility Comparison Table (essencial para prova)

Layer | IaaS | PaaS | SaaS
-- | -- | -- | --
Applications | Customer | Customer | Provider
Data | Customer | Customer | Provider
Runtime | Customer | Provider | Provider
OS | Customer | Provider | Provider
Virtualization | Provider | Provider | Provider
Hardware | Provider | Provider | Provider


# Benefits Comparison

Model | Main Benefit
-- | --
IaaS | Full control
PaaS | Faster development
SaaS | Zero infrastructure management

