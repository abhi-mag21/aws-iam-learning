# IAM User Creation Steps

## Step-by-Step Process

### 1. Creating IAM Users

#### Root User
- **What it is**: The account owner created when AWS account was opened
- **Access Level**: Complete unrestricted access to all AWS services
- **Use Case**: Account-level operations, billing access, initial setup
- **Security Note**: Should be used sparingly, enable MFA immediately

#### User-Admin
**Creation Steps:**
1. Navigate to IAM Console → Users
2. Click "Add users"
3. Enter username: `user-admin`
4. Select access type: AWS Management Console access
5. Set password (custom or auto-generated)
6. Attach policies: `AdministratorAccess` (AWS Managed Policy)
7. Review and create user

**Purpose**: Day-to-day administrative tasks without using root user

#### User-Dev
**Creation Steps:**
1. Navigate to IAM Console → Users
2. Click "Add users"
3. Enter username: `user-dev`
4. Select access type: AWS Management Console access + Programmatic access
5. Set password requirements
6. Attach limited policies (see user-permissions.md)
7. Review and create user

**Purpose**: Development work with restricted permissions

## 🔑 Access Keys

### When to Create Access Keys
- **Programmatic Access**: For CLI, SDK, or API access
- **Applications**: For applications running outside AWS
- **CI/CD Pipelines**: For automated deployments

### Security Best Practices
- Rotate access keys regularly
- Never hardcode keys in source code
- Use IAM roles for EC2 instances instead of access keys
- Store keys securely (AWS Secrets Manager, environment variables)

## 📋 User Creation Checklist

- [ ] Username follows naming convention
- [ ] Appropriate access type selected
- [ ] Strong password policy enforced
- [ ] Minimal required permissions assigned
- [ ] MFA enabled (recommended)
- [ ] Access keys created only if needed
- [ ] User added to appropriate groups
- [ ] Login tested successfully

## 🚨 Common Mistakes to Avoid

1. **Over-privileging**: Giving more permissions than needed
2. **Shared Accounts**: Multiple people using same user account
3. **Weak Passwords**: Not enforcing strong password policies
4. **Unused Access Keys**: Creating keys when not needed
5. **No MFA**: Not enabling multi-factor authentication
