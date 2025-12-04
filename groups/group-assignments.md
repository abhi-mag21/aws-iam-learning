# Group Assignments

## User-to-Group Mapping

### Current Assignments

| User | Groups | Effective Permissions |
|------|--------|----------------------|
| root-user | None (inherent permissions) | Full account access |
| user-admin | group-admin | Administrative access |
| user-dev | group-dev | Development access |

## Assignment Process

### Adding Users to Groups

**Method 1: Through User Management**
1. Navigate to IAM Console → Users
2. Select user (e.g., `user-admin`)
3. Go to "Groups" tab
4. Click "Add user to groups"
5. Select appropriate group (`group-admin`)
6. Click "Add to groups"

**Method 2: Through Group Management**
1. Navigate to IAM Console → Groups
2. Select group (e.g., `group-admin`)
3. Go to "Users" tab
4. Click "Add users to group"
5. Select users to add
6. Click "Add users"

### Removing Users from Groups
1. Navigate to group or user
2. Select user/group relationship
3. Click "Remove from group"
4. Confirm removal

## Permission Inheritance Examples

### User-Admin in Group-Admin
**Direct Policies**: None
**Group Policies**: 
- AdministratorAccess
- IAMFullAccess

**Effective Result**: Full administrative access to AWS services

### User-Dev in Group-Dev
**Direct Policies**: None
**Group Policies**:
- AmazonEC2ReadOnlyAccess
- AmazonS3ReadOnlyAccess
- CustomDevPolicy

**Effective Result**: Limited development access

## Multiple Group Assignments

### Scenario: User in Multiple Groups
If a user belongs to multiple groups:
- **Permissions are additive**: User gets ALL permissions from ALL groups
- **Explicit DENY wins**: Any deny in any policy blocks access
- **No conflicts**: Permissions don't cancel each other

### Example: Developer with Admin Access
```
user-dev-lead:
├── group-dev (development permissions)
└── group-admin (administrative permissions)

Result: Full admin access + development permissions
```

## 🔄 Assignment Strategies

### Role-Based Assignment
- Assign users to groups based on job function
- One primary group per user (recommended)
- Additional groups for special access only

### Environment-Based Assignment
```
user-john:
├── group-dev-staging (staging environment access)
└── group-dev-production (production read-only)
```

### Project-Based Assignment
```
user-sarah:
├── group-project-alpha (Project Alpha resources)
└── group-project-beta (Project Beta resources)
```

## 📊 Assignment Matrix

### Recommended Group Assignments by Role

| Role | Primary Group | Additional Groups | Justification |
|------|---------------|-------------------|---------------|
| System Admin | group-admin | None | Full administrative needs |
| Developer | group-dev | None | Development work only |
| DevOps Engineer | group-admin | group-dev | Deploy and manage infrastructure |
| Security Analyst | group-security | group-readonly | Security tools + read access |
| Manager | group-readonly | group-billing | Oversight and cost management |

## 🔍 Monitoring Group Assignments

### Regular Review Process
1. **Monthly Review**: Check user-group assignments
2. **Access Audit**: Verify users still need assigned permissions
3. **Cleanup**: Remove users from unnecessary groups
4. **Documentation**: Update assignment records

### Tools for Monitoring
- **IAM Access Advisor**: See which permissions are actually used
- **CloudTrail**: Monitor API calls by users
- **AWS Config**: Track IAM configuration changes
- **Custom Scripts**: Automate assignment reporting

## 📋 Assignment Checklist

- [ ] User role clearly defined
- [ ] Appropriate primary group identified
- [ ] Additional groups justified
- [ ] Assignment tested
- [ ] User notified of access
- [ ] Assignment documented
- [ ] Review date scheduled

## 🚨 Assignment Anti-Patterns

1. **Everyone in Admin Group**: Giving all users administrative access
2. **No Group Usage**: Assigning policies directly to users
3. **Stale Assignments**: Not removing users from groups when roles change
4. **Over-Assignment**: Adding users to multiple overlapping groups
5. **No Documentation**: Not tracking why users are in specific groups
