# IAM Security Best Practices

## Core Security Principles

### 1. Principle of Least Privilege
- **Grant Minimum Permissions**: Give users only what they need to do their job
- **Regular Reviews**: Periodically audit and remove unnecessary permissions
- **Just-in-Time Access**: Provide temporary elevated access when needed
- **Granular Policies**: Use specific actions and resources instead of wildcards

### 2. Defense in Depth
- **Multiple Security Layers**: Don't rely on single security control
- **MFA Everywhere**: Enable multi-factor authentication for all users
- **Network Controls**: Use VPC, security groups, and NACLs
- **Monitoring**: Implement comprehensive logging and alerting

### 3. Zero Trust Model
- **Verify Everything**: Don't trust based on network location
- **Continuous Validation**: Regularly re-verify access permissions
- **Assume Breach**: Design security assuming compromise will occur
- **Explicit Verification**: Require explicit permission grants

## Account-Level Security

### Root Account Protection
```
✅ Enable MFA on root account
✅ Use strong, unique password
✅ Limit root account usage
✅ Monitor root account activity
✅ Store root credentials securely
✅ Create admin users for daily tasks
```

### Account Settings
- **Contact Information**: Keep account contact info current
- **Security Questions**: Use strong, unique security questions
- **Billing Alerts**: Set up billing notifications
- **Support Plan**: Consider appropriate support level

## User Management Security

### User Creation Best Practices
- **Unique Users**: One user per person, no shared accounts
- **Descriptive Names**: Use clear, consistent naming conventions
- **Minimal Initial Access**: Start with minimal permissions, add as needed
- **Temporary Users**: Set expiration for temporary access
- **Onboarding Process**: Standardized user creation workflow

### Access Key Management
```bash
# Rotate access keys regularly
aws iam create-access-key --user-name username
aws iam delete-access-key --user-name username --access-key-id AKIAIOSFODNN7EXAMPLE

# List access keys and last used dates
aws iam get-access-key-last-used --access-key-id AKIAIOSFODNN7EXAMPLE
```

### Password Security
- **Strong Password Policy**: Enforce complexity requirements
- **Regular Rotation**: Require periodic password changes
- **No Reuse**: Prevent password reuse
- **Secure Storage**: Use password managers
- **Emergency Procedures**: Plan for password reset scenarios

## Group and Policy Security

### Group Management
- **Role-Based Groups**: Create groups based on job functions
- **Minimal Groups**: Avoid creating too many overlapping groups
- **Clear Naming**: Use descriptive group names
- **Regular Cleanup**: Remove unused groups
- **Documentation**: Document group purposes and policies

### Policy Security
- **Explicit Deny**: Use deny statements for sensitive resources
- **Condition Keys**: Leverage conditions for additional security
- **Resource Specificity**: Avoid wildcards in resource ARNs when possible
- **Regular Review**: Audit policies for unnecessary permissions
- **Version Control**: Track policy changes

### Example Secure Policy Structure
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowSpecificS3Access",
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject"
            ],
            "Resource": "arn:aws:s3:::my-specific-bucket/*",
            "Condition": {
                "StringEquals": {
                    "s3:x-amz-server-side-encryption": "AES256"
                },
                "IpAddress": {
                    "aws:SourceIp": "203.0.113.0/24"
                }
            }
        },
        {
            "Sid": "DenySensitiveActions",
            "Effect": "Deny",
            "Action": [
                "iam:DeleteUser",
                "iam:DeleteRole"
            ],
            "Resource": "*"
        }
    ]
}
```

## Monitoring and Auditing

### CloudTrail Configuration
```bash
# Enable CloudTrail for all regions
aws cloudtrail create-trail \
    --name security-audit-trail \
    --s3-bucket-name security-logs-bucket \
    --include-global-service-events \
    --is-multi-region-trail \
    --enable-log-file-validation
```

### Key Metrics to Monitor
- **Failed Login Attempts**: Potential brute force attacks
- **Privilege Escalation**: Users gaining additional permissions
- **Unusual API Calls**: Unexpected service usage
- **Access Key Usage**: Programmatic access patterns
- **Policy Changes**: Modifications to permissions

### Automated Monitoring
```json
{
    "CloudWatch Alarms": [
        "Root account usage",
        "Failed console logins",
        "IAM policy changes",
        "Access key creation/deletion",
        "MFA device changes"
    ]
}
```

## Incident Response

### Security Incident Checklist
1. **Immediate Response**
   - [ ] Identify compromised accounts
   - [ ] Disable affected users/access keys
   - [ ] Change passwords
   - [ ] Review recent activity

2. **Investigation**
   - [ ] Analyze CloudTrail logs
   - [ ] Check for privilege escalation
   - [ ] Identify affected resources
   - [ ] Document timeline

3. **Remediation**
   - [ ] Remove unauthorized access
   - [ ] Patch security gaps
   - [ ] Update policies
   - [ ] Strengthen monitoring

4. **Recovery**
   - [ ] Restore legitimate access
   - [ ] Verify system integrity
   - [ ] Update procedures
   - [ ] Conduct lessons learned

### Emergency Procedures
- **Break Glass Access**: Emergency admin access procedures
- **Contact Information**: Updated emergency contact list
- **Escalation Path**: Clear incident escalation process
- **Communication Plan**: Internal and external communication procedures

## Compliance and Governance

### Regular Security Tasks
- **Weekly**: Review failed login attempts and unusual activity
- **Monthly**: Audit user permissions and group memberships
- **Quarterly**: Review and update policies and procedures
- **Annually**: Comprehensive security assessment and penetration testing

### Compliance Frameworks
- **SOC 2**: System and Organization Controls
- **PCI DSS**: Payment Card Industry Data Security Standard
- **HIPAA**: Health Insurance Portability and Accountability Act
- **GDPR**: General Data Protection Regulation
- **ISO 27001**: Information Security Management

### Documentation Requirements
- **Policy Documentation**: Written security policies and procedures
- **Access Reviews**: Regular access certification processes
- **Audit Trails**: Comprehensive logging and monitoring
- **Training Records**: Security awareness training documentation

## 🔧 Security Tools and Services

### AWS Native Security Services
- **AWS Config**: Configuration compliance monitoring
- **AWS Security Hub**: Centralized security findings
- **Amazon GuardDuty**: Threat detection service
- **AWS CloudFormation**: Infrastructure as code security
- **AWS Systems Manager**: Patch management and compliance

### Third-Party Integration
- **SIEM Tools**: Security Information and Event Management
- **Identity Providers**: SAML/OIDC federation
- **Privileged Access Management**: PAM solutions
- **Vulnerability Scanners**: Security assessment tools

## 🚨 Common Security Mistakes

### High-Risk Practices to Avoid
1. **Using Root Account Daily**: Use admin users instead
2. **Overprivileged Users**: Granting excessive permissions
3. **Shared Accounts**: Multiple people using same credentials
4. **Hardcoded Credentials**: Access keys in source code
5. **No MFA**: Single-factor authentication only
6. **Stale Access**: Not removing access for departed users
7. **Weak Passwords**: Not enforcing strong password policies
8. **No Monitoring**: Lack of security event monitoring

### Security Anti-Patterns
- **Wildcard Policies**: Using * for actions and resources unnecessarily
- **Long-Lived Keys**: Access keys that never rotate
- **No Conditions**: Policies without appropriate restrictions
- **Admin for Everyone**: Giving all users administrative access
- **No Backup**: Single points of failure in access management

## 🔄 Continuous Improvement

### Security Maturity Model
1. **Basic**: Fundamental security controls in place
2. **Managed**: Documented processes and regular reviews
3. **Defined**: Standardized security practices across organization
4. **Quantitatively Managed**: Metrics-driven security improvements
5. **Optimizing**: Continuous security enhancement and innovation

### Regular Assessment
- **Security Posture Reviews**: Quarterly security assessments
- **Penetration Testing**: Annual third-party security testing
- **Vulnerability Assessments**: Regular security scanning
- **Compliance Audits**: Periodic compliance verification
- **Training Updates**: Ongoing security awareness training

### Staying Current
- **AWS Security Blog**: Regular updates on security best practices
- **Security Bulletins**: AWS security notifications and patches
- **Industry News**: General cybersecurity threat intelligence
- **Training**: Continuous security education and certification
- **Community**: Participation in security communities and forums
