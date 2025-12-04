# Custom IAM Policies

## When to Create Custom Policies

### Use Cases for Custom Policies
- **Granular Control**: Need more specific permissions than managed policies provide
- **Compliance Requirements**: Organization-specific security requirements
- **Resource-Specific Access**: Access to specific buckets, instances, or resources
- **Cross-Service Workflows**: Complex permissions spanning multiple services
- **Least Privilege**: Implementing minimal required permissions

## Custom Policy Examples Created

### 1. Developer S3 Access Policy
**Policy Name**: `DevS3AccessPolicy`
**Purpose**: Allow developers access only to development S3 buckets

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "ListAllBuckets",
            "Effect": "Allow",
            "Action": "s3:ListAllMyBuckets",
            "Resource": "*"
        },
        {
            "Sid": "DevBucketAccess",
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket",
                "s3:GetObject",
                "s3:PutObject",
                "s3:DeleteObject"
            ],
            "Resource": [
                "arn:aws:s3:::dev-*",
                "arn:aws:s3:::dev-*/*"
            ]
        },
        {
            "Sid": "DenyProductionBuckets",
            "Effect": "Deny",
            "Action": "s3:*",
            "Resource": [
                "arn:aws:s3:::prod-*",
                "arn:aws:s3:::prod-*/*"
            ]
        }
    ]
}
```

### 2. Limited EC2 Management Policy
**Policy Name**: `DevEC2LimitedPolicy`
**Purpose**: Allow developers to manage only development EC2 instances

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "EC2ReadAccess",
            "Effect": "Allow",
            "Action": [
                "ec2:DescribeInstances",
                "ec2:DescribeImages",
                "ec2:DescribeKeyPairs",
                "ec2:DescribeSecurityGroups",
                "ec2:DescribeSubnets",
                "ec2:DescribeVpcs"
            ],
            "Resource": "*"
        },
        {
            "Sid": "EC2InstanceManagement",
            "Effect": "Allow",
            "Action": [
                "ec2:RunInstances",
                "ec2:TerminateInstances",
                "ec2:StartInstances",
                "ec2:StopInstances",
                "ec2:RebootInstances"
            ],
            "Resource": "*",
            "Condition": {
                "StringEquals": {
                    "ec2:InstanceType": [
                        "t2.micro",
                        "t2.small",
                        "t3.micro",
                        "t3.small"
                    ]
                }
            }
        },
        {
            "Sid": "RequireDevTag",
            "Effect": "Allow",
            "Action": "ec2:RunInstances",
            "Resource": "arn:aws:ec2:*:*:instance/*",
            "Condition": {
                "StringEquals": {
                    "aws:RequestedRegion": "us-east-1"
                },
                "ForAllValues:StringEquals": {
                    "aws:TagKeys": ["Environment"]
                },
                "StringEquals": {
                    "ec2:CreateAction": "RunInstances"
                }
            }
        }
    ]
}
```

### 3. CloudWatch Logs Developer Access
**Policy Name**: `DevCloudWatchLogsPolicy`
**Purpose**: Allow developers to read application logs

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "CloudWatchLogsRead",
            "Effect": "Allow",
            "Action": [
                "logs:DescribeLogGroups",
                "logs:DescribeLogStreams",
                "logs:GetLogEvents",
                "logs:FilterLogEvents"
            ],
            "Resource": [
                "arn:aws:logs:*:*:log-group:/aws/lambda/dev-*",
                "arn:aws:logs:*:*:log-group:/dev/*"
            ]
        },
        {
            "Sid": "CloudWatchMetricsRead",
            "Effect": "Allow",
            "Action": [
                "cloudwatch:GetMetricStatistics",
                "cloudwatch:ListMetrics",
                "cloudwatch:GetMetricData"
            ],
            "Resource": "*"
        }
    ]
}
```

## Policy Creation Process

### 1. Planning Phase
- **Identify Requirements**: What exactly does the user need to do?
- **List Resources**: Which specific AWS resources are involved?
- **Define Actions**: What API calls are needed?
- **Consider Conditions**: Any restrictions (time, IP, MFA, etc.)?

### 2. Writing Phase
- **Start with Deny**: Begin with least privilege
- **Add Specific Allows**: Grant only necessary permissions
- **Use Conditions**: Add restrictions where appropriate
- **Test Incrementally**: Add permissions gradually

### 3. Testing Phase
- **Policy Simulator**: Use IAM Policy Simulator
- **Test User**: Create test user with policy
- **Real Scenarios**: Test actual use cases
- **Edge Cases**: Test boundary conditions

### 4. Implementation Phase
- **Attach to Group**: Never attach directly to users
- **Monitor Usage**: Use CloudTrail and Access Advisor
- **Document**: Record purpose and reasoning
- **Review Schedule**: Set regular review dates

## 🔧 Policy Writing Best Practices

### Structure and Organization
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "DescriptiveName",
            "Effect": "Allow|Deny",
            "Action": ["service:action"],
            "Resource": ["arn:aws:service:::resource"],
            "Condition": {
                "ConditionOperator": {
                    "ConditionKey": "ConditionValue"
                }
            }
        }
    ]
}
```

### Naming Conventions
- **Policy Names**: `ServicePurposePolicy` (e.g., `S3DevAccessPolicy`)
- **Statement IDs**: Descriptive and unique (e.g., `AllowS3DevBuckets`)
- **Consistent Formatting**: Use consistent JSON formatting

### Security Considerations
- **Explicit Deny**: Use deny statements for sensitive resources
- **Condition Keys**: Leverage conditions for additional security
- **Resource ARNs**: Be as specific as possible with resources
- **Regular Review**: Schedule periodic policy reviews

## 📊 Policy Complexity Management

### Simple Policy (Recommended)
- Single service focus
- Clear purpose
- Easy to understand and maintain

### Complex Policy (Use Carefully)
- Multiple services
- Complex conditions
- Harder to troubleshoot

### Policy Size Limits
- **Maximum size**: 6,144 characters for user policies
- **Maximum size**: 10,240 characters for role policies
- **Statement limit**: No hard limit, but keep reasonable

## 🚨 Common Custom Policy Mistakes

1. **Overly Broad Permissions**: Using wildcards unnecessarily
2. **Missing Conditions**: Not restricting access appropriately
3. **Complex Logic**: Making policies too complicated
4. **No Testing**: Not validating policies before deployment
5. **Poor Documentation**: Not explaining policy purpose
6. **Hardcoded Values**: Using specific account IDs or regions when not needed

## 🔄 Policy Maintenance

### Regular Tasks
- **Access Review**: Check if permissions are still needed
- **Condition Updates**: Update IP ranges, time restrictions
- **Resource Updates**: Add/remove resource ARNs
- **Compliance Check**: Ensure policies meet current standards

### Version Control
- **Policy Versions**: Keep track of policy changes
- **Change Documentation**: Record why changes were made
- **Rollback Plan**: Know how to revert problematic changes
- **Testing**: Test changes in non-production first
