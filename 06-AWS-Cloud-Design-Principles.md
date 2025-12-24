# What is the AWS Well-Architected Framework?

The AWS Well-Architected Framework is a set of best practices and guidelines provided by AWS to help customers design and operate reliable, secure, efficient, and cost-effective systems in the cloud. It consists of six pillars, each addressing key areas of cloud architecture.

# The Six Pillars of the Well-Architected Framework

## 1. Operational Excellence

Focuses on running and monitoring systems to deliver business value and continually improving processes and procedures.

**Key Design Principles:**

- Perform operations as code

- Make frequent, small, reversible changes

- Refine operations procedures frequently

- Anticipate failure

- Learn from all operational events

**AWS Services Supporting This Pillar:**

- AWS CloudFormation

- AWS CloudTrail

- Amazon CloudWatch

- AWS Config

- AWS Systems Manager

## 2. Security

Focuses on protecting information and systems while delivering business value through risk assessments and mitigation strategies.

**Key Design Principles:**

- Implement a strong identity foundation

- Enable traceability

- Apply security at all layers

- Automate security best practices

- Protect data in transit and at rest

- Keep people away from data

- Prepare for security events

**AWS Services Supporting This Pillar:**

- AWS IAM

- AWS KMS

- AWS Shield

- Amazon GuardDuty

- AWS Security Hub

- AWS WAF

## 3. Reliability

Focuses on the ability of a system to recover from infrastructure or service disruptions and dynamically acquire computing resources to meet demand.

**Key Design Principles:**

- Automatically recover from failure

- Test recovery procedures

- Scale horizontally to increase aggregate system availability

- Stop guessing capacity

- Manage change in automation

**AWS Services Supporting This Pillar:**

- Auto Scaling

- Amazon Route 53

- Amazon RDS Multi-AZ

- AWS Backup

- Amazon S3 Cross-Region Replication

## 4. Performance Efficiency

Focuses on using computing resources efficiently to meet system requirements and maintaining that efficiency as demand changes and technologies evolve.

**Key Design Principles:**

- Democratize advanced technologies

- Go global in minutes

- Use serverless architectures

- Experiment more often

- Consider mechanical sympathy

**AWS Services Supporting This Pillar:**

- AWS Lambda

- Amazon ECS/EKS

- Amazon Aurora

- Amazon ElastiCache

- Amazon CloudFront

## 5. Cost Optimization

Focuses on avoiding unnecessary costs and achieving the lowest possible price point for the required business outcome.

**Key Design Principles:**

- Implement cloud financial management

- Adopt a consumption model

- Measure overall efficiency

- Stop spending money on undifferentiated heavy lifting

- Analyze and attribute expenditure

**AWS Services Supporting This Pillar:**

- AWS Cost Explorer

- AWS Budgets

- AWS Trusted Advisor

- AWS Compute Optimizer

- Reserved Instances & Savings Plans

## 6. Sustainability

Focuses on minimizing the environmental impacts of running cloud workloads by maximizing energy efficiency and reducing resource consumption.

**Key Design Principles:**

- Understand your impact

- Establish sustainability goals

- Maximize utilization

- Anticipate and adopt new, more efficient hardware and software offerings

- Use managed services

- Reduce the downstream impact of your cloud workloads

**AWS Services Supporting This Pillar:**

- AWS Graviton processors

- Amazon S3 Intelligent-Tiering

- AWS Lambda (serverless)

- AWS Fargate

- AWS Auto Scaling















