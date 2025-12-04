# IAM Groups Setup

## Why Use Groups?

### Benefits of Group-Based Management
- **Easier Permission Management**: Assign policies to groups, not individual users
- **Scalability**: Add new users to existing groups
- **Consistency**: Ensure users with similar roles have same permissions
- **Maintenance**: Update permissions once for entire group

## Group Creation Process

### 1. Group-Admin Setup

**Creation Steps**:
1. Navigate to IAM Console → Groups
2. Click "Create New Group"
3. Enter group name: `group-admin`
4. Attach policies:
   - `AdministratorAccess` (AWS Managed)
   - `IAMFullAccess` (AWS Managed)
   - `BillingFullAccess` (AWS Managed - if needed)
5. Review and create group

**Purpose**: Administrative users who need elevated permissions

**Attached Policies**:
```
- AdministratorAccess: Full access to AWS services
- IAMFullAccess: Manage IAM users, groups, roles
- BillingFullAccess: Access billing and cost management
```

### 2. Group-Dev Setup

**Creation Steps**:
1. Navigate to IAM Console → Groups
2. Click "Create New Group"
3. Enter group name: `group-dev`
4. Attach policies:
   - `AmazonEC2ReadOnlyAccess` (AWS Managed)
   - `AmazonS3ReadOnlyAccess` (AWS Managed)
   - Custom development policies (see custom-policies.md)
5. Review and create group

**Purpose**: Developers who need limited access to development resources

**Attached Policies**:
```
- AmazonEC2ReadOnlyAccess: View EC2 resources
- AmazonS3ReadOnlyAccess: Read S3 objects
- CustomDevPolicy: Limited write access to dev resources
```

## Group Policy Strategy

### Administrative Group Policies
- Full access to most services
- Ability to manage other users
- Billing access (optional)
- No account-level operations (reserved for root)

### Development Group Policies
- Read access to production resources
- Full access to development/staging resources
- Limited access to sensitive services
- No user management capabilities

### Security Group Policies (Future)
- Security service access (GuardDuty, Security Hub)
- CloudTrail and CloudWatch access
- Compliance and audit capabilities
- No resource creation/deletion

## 🔧 Group Management Best Practices

### Naming Conventions
- Use descriptive names: `group-admin`, `group-dev`, `group-security`
- Include environment if needed: `group-dev-staging`, `group-dev-prod`
- Avoid generic names: `users`, `team1`, `access`

### Policy Assignment
- Start with AWS managed policies
- Add custom policies for specific needs
- Regularly review and audit group permissions
- Remove unused policies

### Group Hierarchy
```
Organization
├── group-admin (Full administrative access)
├── group-dev (Development access)
├── group-security (Security tools access)
├── group-readonly (Read-only access)
└── group-billing (Billing and cost access)
```

## 📋 Group Setup Checklist

- [ ] Group name follows naming convention
- [ ] Appropriate AWS managed policies attached
- [ ] Custom policies created and attached if needed
- [ ] Group description added
- [ ] Permissions tested with test user
- [ ] Documentation updated
- [ ] Team notified of new group availability

## 🚨 Common Group Management Mistakes

1. **Too Many Groups**: Creating groups for every minor permission difference
2. **Overlapping Permissions**: Groups with conflicting or redundant policies
3. **Generic Names**: Using unclear group names
4. **No Documentation**: Not documenting group purpose and policies
5. **Stale Groups**: Keeping unused groups active
