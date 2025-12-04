# AWS Managed Policies

## What are AWS Managed Policies?

AWS Managed Policies are pre-built policies created and maintained by AWS. They provide common permission sets for typical use cases.

### Benefits
- **Maintained by AWS**: Automatically updated when new services/features are added
- **Best Practices**: Follow AWS security recommendations
- **Ready to Use**: No need to write custom JSON policies
- **Version Control**: AWS maintains versions and updates

## Commonly Used AWS Managed Policies

### Administrative Policies

#### AdministratorAccess
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "*",
            "Resource": "*"
        }
    ]
}
```
**Use Case**: Full access to all AWS services and resources
**Assigned to**: group-admin, user-admin

#### IAMFullAccess
**Use Case**: Complete access to IAM service
**Permissions**: Create/modify/delete users, groups, roles, policies
**Assigned to**: group-admin

### Read-Only Policies

#### ReadOnlyAccess
**Use Case**: Read-only access to all AWS services
**Permissions**: Describe, list, get operations across all services
**Good for**: Auditors, managers, monitoring tools

#### AmazonEC2ReadOnlyAccess
**Use Case**: View EC2 resources without modification ability
**Permissions**: 
- DescribeInstances
- DescribeImages
- DescribeSecurityGroups
- DescribeKeyPairs
**Assigned to**: group-dev

#### AmazonS3ReadOnlyAccess
**Use Case**: Read access to S3 buckets and objects
**Permissions**:
- ListAllMyBuckets
- ListBucket
- GetObject
- GetObjectVersion
**Assigned to**: group-dev

### Service-Specific Policies

#### AmazonEC2FullAccess
**Use Case**: Complete control over EC2 service
**Permissions**: Launch, terminate, modify EC2 instances and related resources

#### AmazonS3FullAccess
**Use Case**: Full access to S3 service
**Permissions**: Create/delete buckets, upload/download objects, manage permissions

#### CloudWatchReadOnlyAccess
**Use Case**: Monitor AWS resources and applications
**Permissions**: View metrics, logs, and alarms

## Policy Categories

### 1. Job Function Policies
- **SystemAdministrator**: For system administrators
- **DatabaseAdministrator**: For database management
- **NetworkAdministrator**: For network configuration
- **SecurityAuditor**: For security compliance

### 2. Service-Specific Policies
- **AmazonRDSFullAccess**: Database management
- **AmazonVPCFullAccess**: Network configuration
- **AWSLambdaExecute**: Serverless function execution

### 3. Power User Policies
- **PowerUserAccess**: Full access except IAM management
- **DeveloperAccess**: Development-focused permissions

## 🔍 Policy Selection Guide

### For Administrators
```
Primary: AdministratorAccess
Additional: IAMFullAccess (if separate IAM management needed)
```

### For Developers
```
Primary: PowerUserAccess (if trusted)
Alternative: Service-specific read/write policies
```

### For Auditors
```
Primary: ReadOnlyAccess
Additional: SecurityAudit
```

### For Support Staff
```
Primary: SupportUser
Additional: Service-specific read-only policies
```

## 📋 Policy Implementation Steps

### 1. Identify Requirements
- What services does the user/group need access to?
- What level of access (read, write, full)?
- Any compliance requirements?

### 2. Select Appropriate Policy
- Start with job function policies
- Add service-specific policies as needed
- Prefer managed policies over custom when possible

### 3. Attach to Groups
- Attach policies to groups, not individual users
- Test with a single user first
- Document the reasoning

### 4. Monitor and Adjust
- Use Access Advisor to see unused permissions
- Remove unnecessary policies
- Upgrade to more specific policies when needed

## 🚨 Common Mistakes with Managed Policies

1. **Over-Permissioning**: Using AdministratorAccess when specific access is sufficient
2. **Policy Stacking**: Attaching multiple overlapping policies
3. **Ignoring Updates**: Not reviewing when AWS updates policies
4. **No Documentation**: Not documenting why specific policies were chosen
5. **Direct User Assignment**: Attaching policies to users instead of groups

## 🔄 Policy Lifecycle Management

### Regular Review Process
1. **Quarterly Review**: Check if policies still meet requirements
2. **Access Analysis**: Use AWS Access Analyzer to identify unused permissions
3. **Policy Updates**: Review AWS announcements for policy changes
4. **Compliance Check**: Ensure policies meet organizational standards

### When to Replace Managed Policies
- When you need more granular control
- When managed policy is too broad
- When compliance requires specific restrictions
- When you need cross-service resource access patterns
