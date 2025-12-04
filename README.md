# AWS IAM Learning Journey

This repository documents my hands-on learning experience with AWS Identity and Access Management (IAM) service.

## 📚 What I Learned Today

### Core Concepts
- **Authentication**: Verifying who you are (username/password, MFA)
- **Authorization**: Determining what you can do (policies and permissions)
- **IAM Users**: Individual identities for people or applications
- **IAM Groups**: Collections of users with similar permissions
- **IAM Policies**: Documents that define permissions

## 🛠️ Practical Implementation

### 1. IAM Users Created
- **root-user**: Account owner with full access
- **user-admin**: Administrative user with elevated permissions
- **user-dev**: Developer user with limited permissions

### 2. IAM Groups Created
- **group-admin**: Administrative group with management permissions
- **group-dev**: Development group with development-specific permissions

### 3. Policy Management
- Applied AWS Managed Policies
- Created Custom User-Defined Policies
- Assigned policies to users and groups

### 4. Security Features Implemented
- **Password Policy**: Configured strong password requirements
- **Multi-Factor Authentication (MFA)**: Added extra security layer

## 📁 Repository Structure

```
aws-iam-learning/
├── README.md
├── users/
│   ├── user-creation-steps.md
│   └── user-permissions.md
├── groups/
│   ├── group-setup.md
│   └── group-assignments.md
├── policies/
│   ├── aws-managed-policies.md
│   ├── custom-policies.md
│   └── policy-examples/
├── security/
│   ├── password-policy.md
│   ├── mfa-setup.md
│   └── best-practices.md
└── screenshots/
    └── (AWS console screenshots)
```

## 🎯 Key Takeaways

1. **Principle of Least Privilege**: Give users only the permissions they need
2. **Group-Based Management**: Easier to manage permissions through groups
3. **Security First**: Always enable MFA and strong password policies
4. **Policy Hierarchy**: Explicit DENY always overrides ALLOW
5. **Root User Protection**: Use root user sparingly, create admin users for daily tasks

## 🔗 Useful Resources

- [AWS IAM Documentation](https://docs.aws.amazon.com/iam/)
- [IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [AWS Policy Generator](https://awspolicygen.s3.amazonaws.com/policygen.html)

---
**Date**: December 4, 2024  
**Learning Focus**: AWS IAM Fundamentals and Hands-on Practice
