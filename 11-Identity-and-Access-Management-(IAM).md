# Knowledge

## Identity and Access Management (IAM)
- **AWS IAM** allows you to securely control access to AWS services and resources.
- Provides fine-grained permissions through policies attached to users, groups, and roles.
- Supports centralized management of authentication and authorization.

## Importance of Protecting the Root User Account
- The root user has **full administrative privileges** across the AWS account.
- It should only be used for initial setup and critical tasks.
- Best practice: enable **Multi-Factor Authentication (MFA)** and avoid daily use.

## Principle of Least Privilege
- Grant only the minimum permissions necessary for a user or role to perform their tasks.
- Reduces risk of accidental or malicious misuse.
- Regularly review and adjust permissions to align with business needs.

## AWS IAM Identity Center (AWS Single Sign-On)
- Provides centralized access management across AWS accounts and applications.
- Supports integration with external identity providers (e.g., Microsoft Active Directory, Okta).
- Simplifies user provisioning and enforces consistent access policies.

---

# Skills

## Understanding Access Keys, Password Policies, and Credential Storage
- **Access Keys**: Used for programmatic access (CLI, SDKs). Rotate regularly.
- **Password Policies**: Define complexity, rotation, and reuse rules for IAM users.
- **Credential Storage**: Use **AWS Secrets Manager** or **AWS Systems Manager Parameter Store** to securely store credentials.

## Authentication Methods in AWS
- **Multi-Factor Authentication (MFA)**: Adds an extra layer of security for IAM users and the root account.
- **IAM Identity Center**: Provides single sign-on across multiple accounts.
- **Cross-Account IAM Roles**: Allow secure access between AWS accounts without sharing credentials.

## Defining Groups, Users, and Policies
- **Groups**: Collections of IAM users with shared permissions.
- **Users**: Individual identities with credentials for human access.
- **Managed Policies**: Predefined by AWS for common use cases.
- **Custom Policies**: Created by customers to meet specific requirements.
- Apply the **least privilege principle** when assigning policies.

## Root User Exclusive Tasks
- Only the root user can perform certain actions, such as:
  - Changing account settings.
  - Closing the AWS account.
  - Restoring IAM user permissions.
  - Managing tax and billing information.

## Protecting the Root User
- Enable **MFA** for the root account.
- Do not use the root account for daily operations.
- Create IAM users and roles for administrative tasks.
- Monitor root account activity with **CloudTrail**.

## Types of Identity Management
- **Local IAM Users and Roles**: Managed directly within AWS IAM.
- **Federated Access**: Integration with external identity providers using SAML, OIDC, or Active Directory.
- **Temporary Credentials**: Provided via AWS STS (Security Token Service) for short-term access.

---
