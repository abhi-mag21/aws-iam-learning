# User Permissions Overview

## Permission Assignment Strategy

### Root User Permissions
- **Access Level**: Unrestricted
- **Cannot be limited**: IAM policies don't apply to root user
- **Unique Capabilities**:
  - Close AWS account
  - Change support plan
  - Access billing information
  - Modify account settings
  - Enable MFA on root account

### User-Admin Permissions
**AWS Managed Policy**: `AdministratorAccess`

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

**What this allows**:
- Full access to all AWS services
- Create/modify/delete resources
- Manage other IAM users and policies
- Access most billing information (if enabled)

**What this doesn't allow**:
- Account-level operations (close account, change support plan)
- Root user specific actions

### User-Dev Permissions
**Recommended Policies for Developer**:

1. **EC2 Limited Access**:
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ec2:DescribeInstances",
                "ec2:DescribeImages",
                "ec2:DescribeKeyPairs",
                "ec2:DescribeSecurityGroups",
                "ec2:RunInstances",
                "ec2:TerminateInstances"
            ],
            "Resource": "*"
        }
    ]
}
```

2. **S3 Development Bucket Access**:
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject",
                "s3:DeleteObject",
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::dev-bucket-*",
                "arn:aws:s3:::dev-bucket-*/*"
            ]
        }
    ]
}
```

3. **CloudWatch Logs Read Access**:
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "logs:DescribeLogGroups",
                "logs:DescribeLogStreams",
                "logs:GetLogEvents"
            ],
            "Resource": "*"
        }
    ]
}
```

## Permission Inheritance

### Direct User Policies
- Policies attached directly to the user
- Highest priority in evaluation

### Group Policies
- Policies inherited from groups user belongs to
- Combined with direct user policies

### Permission Evaluation Logic
1. **Explicit DENY** - Always takes precedence
2. **Explicit ALLOW** - Grants permission if no deny exists
3. **Implicit DENY** - Default if no explicit allow

## 🔍 Testing Permissions

### How to Verify User Permissions
1. **IAM Policy Simulator**: Test policies before applying
2. **Access Advisor**: See which services user has accessed
3. **CloudTrail**: Monitor actual API calls made by user
4. **Login as User**: Test actual console access

### Permission Troubleshooting
- Check for conflicting policies
- Verify policy syntax
- Ensure resource ARNs are correct
- Check for explicit denies
- Validate policy attachment

## 📊 Permission Comparison

| Action | Root User | User-Admin | User-Dev |
|--------|-----------|------------|----------|
| Create EC2 instances | ✅ | ✅ | ✅ (limited) |
| Delete IAM users | ✅ | ✅ | ❌ |
| Access billing | ✅ | ✅ (if enabled) | ❌ |
| Close AWS account | ✅ | ❌ | ❌ |
| View CloudWatch logs | ✅ | ✅ | ✅ (read-only) |
| Modify security groups | ✅ | ✅ | ❌ |
