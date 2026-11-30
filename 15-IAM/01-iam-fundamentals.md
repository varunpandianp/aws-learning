
# AWS IAM – Identity and Access Management

**Level:** Junior Cloud & DevOps Engineer  
**Category:** AWS Security  
**Recommended Filename:** `iam.md`

---

# 1. What is AWS IAM?

IAM stands for Identity and Access Management.

AWS IAM is a service that helps us securely manage access to AWS resources.

It controls:
- Who can access AWS resources.
- What actions they can perform.
- Which resources they can access.
- Under what conditions they can access resources.

### Three Important Questions

1. Authentication – Who are you?
2. Authorization – What are you allowed to do?
3. Access Control – Which resources can you access?

### Real-Time Example

Imagine a company has:
- 5 Developers
- 2 DevOps Engineers
- 2 Database Administrators
- 1 Security Engineer

Every employee should not receive Administrator access.

Instead, permissions are assigned based on job responsibilities.

| Employee | Permissions |
|---|---|
| Developer | Specific EC2, S3 and application resources |
| DevOps Engineer | EC2, VPC, EKS, CloudWatch and deployment |
| DBA | RDS and database-related permissions |
| Security Engineer | IAM, CloudTrail and security auditing |

This is called the **Principle of Least Privilege**.

Give users only the permissions required to perform their jobs.

---

# 2. IAM Main Components

Five important IAM components:

1. IAM Users
2. IAM Groups
3. IAM Policies
4. IAM Roles
5. Identity Providers

| Component | Purpose |
|---|---|
| User | Represents an individual identity |
| Group | Organizes multiple IAM users |
| Policy | Defines permissions |
| Role | Provides temporary permissions to trusted identities or services |
| Identity Provider | Allows external identities to authenticate with AWS |

---

# 3. IAM User

An IAM user represents an individual identity inside an AWS account.

An IAM user can have:

- Username
- Console password (optional)
- Access keys (optional)
- Permissions through policies
- Membership in IAM groups

### Real-Time Example

A company hires a developer named Rahul.

The administrator creates an IAM user:

    Username: rahul-dev

    Permissions:
    - Start EC2 instances
    - Stop EC2 instances
    - View CloudWatch logs
    - Access a particular S3 bucket

Rahul can access only the resources permitted by his policies.

### Important Points

- IAM users are account-specific.
- An IAM user can belong to multiple groups.
- An IAM user can have policies attached directly.
- An IAM user can have console access, programmatic access, or both.
- IAM users are long-term identities.
- Avoid permanent access keys when temporary credentials or federation are suitable.

### IAM User Authentication

**1. AWS Management Console**

Uses username and password, optionally protected by MFA.

**2. Programmatic Access**

Uses access keys through AWS CLI, SDKs or applications.

---

# 4. IAM Group

An IAM group is a collection of IAM users.

Instead of attaching the same policy individually to 20 developers, we can create one group and attach the policy to that group.

### Real-Time Example

    AWS Account
        |
        |-- IAM Group: Developers
        |       |
        |       |-- User 1
        |       |-- User 2
        |       |-- User 3
        |
        |-- IAM Group: DevOps
                |
                |-- User 4
                |-- User 5

Attach a policy to the Developers group.

Every member receives the permissions granted by that policy.

### Important Points

- An IAM group cannot contain another group.
- An IAM group cannot sign in.
- An IAM group does not have credentials.
- A user can belong to multiple groups.
- Group permissions are inherited by its users.
- Groups simplify centralized permission management.

---

# 5. Difference Between IAM User and IAM Group

| IAM User | IAM Group |
|---|---|
| Represents an individual identity | Represents a collection of users |
| Can authenticate | Cannot authenticate |
| Can have access keys | Cannot have access keys |
| Can have console password | Cannot have console password |
| Can have policies attached | Can have policies attached |
| Can belong to multiple groups | Can contain multiple users |
| Used for individual access | Used for centralized permission management |

### Interview Answer

An IAM user represents an individual identity in AWS, whereas an IAM group is a collection of IAM users.

We attach common permissions to groups to simplify access management.

A user can belong to multiple groups, but a group cannot contain another group.

---

# 6. IAM Policy

An IAM policy is a JSON document that defines permissions.

It tells AWS:

- Which actions are allowed?
- Which actions are denied?
- Which resources are affected?
- Under what conditions can the actions be performed?

### Basic IAM Policy Structure

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "s3:ListBucket",
            "Resource": "arn:aws:s3:::my-company-bucket"
        }
    ]
}
```

### Policy Elements

| Field | Meaning |
|---|---|
| Version | Policy language version |
| Statement | Contains permission statements |
| Effect | Allow or Deny |
| Action | AWS API action |
| Resource | AWS resource ARN |
| Condition | Optional conditions for access |
| Principal | Identity that receives access in applicable resource-based policies |

### Understanding the Policy

Effect:

    "Effect": "Allow"

Allows the specified action.

Action:

    "Action": "s3:ListBucket"

Allows listing the specified S3 bucket.

Resource:

    "Resource": "arn:aws:s3:::my-company-bucket"

Limits the permission to the specified bucket.

### Real-Time Use Case

A developer needs permission to list objects in a particular S3 bucket.

Instead of providing full S3 access, create a policy that allows only the required operations.

This follows the Principle of Least Privilege.

---

# 7. Three Types of IAM Policies

The three common policy management types are:

1. AWS Managed Policies
2. Customer Managed Policies
3. Inline Policies

## 7.1 AWS Managed Policies

These are predefined policies created and maintained by AWS.

Examples:

- AmazonEC2FullAccess
- AmazonS3ReadOnlyAccess
- AmazonVPCFullAccess
- ReadOnlyAccess
- AdministratorAccess

### Real-Time Use Case

A junior developer needs read-only S3 access.

Instead of writing a custom JSON policy, an administrator can attach:

    AmazonS3ReadOnlyAccess

Advantages:

- Easy to use.
- AWS maintains the policy.
- Suitable for common permission requirements.

Disadvantages:

- May provide more permissions than required.
- AWS can update the permissions over time.
- Not always suitable for strict production least-privilege requirements.

## 7.2 Customer Managed Policies

These are custom policies created and maintained by your organization.

Example:

A developer should access only:

    Bucket: company-dev-assets
    Permission: Read and upload objects

Create a custom policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket"
            ],
            "Resource": "arn:aws:s3:::company-dev-assets"
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject"
            ],
            "Resource": "arn:aws:s3:::company-dev-assets/*"
        }
    ]
}
```

Advantages:

- Full control over permissions.
- Reusable across multiple users, groups and roles.
- Centrally managed.
- Suitable for organization-specific requirements.

## 7.3 Inline Policies

An inline policy is embedded directly into a single IAM identity:

- IAM User
- IAM Group
- IAM Role

It has a one-to-one relationship with that identity.

### Real-Time Use Case

A developer needs unique permissions for a particular project.

An inline policy can be attached directly to that developer's IAM user.

Advantages:

- Directly associated with one identity.
- Useful for unique permissions.

Disadvantages:

- Difficult to manage at scale.
- Cannot be reused as a standalone managed policy.
- Must be maintained individually.

### Managed vs Inline Policies

| Feature | AWS Managed | Customer Managed | Inline |
|---|---|---|---|
| Created by | AWS | Customer | Customer |
| Reusable | Yes | Yes | No |
| Customizable | No, not directly | Yes | Yes |
| Central management | AWS | Customer | Per identity |
| Best use | Common permissions | Organization-specific permissions | Unique identity-specific permissions |

Production recommendation:

Prefer customer managed policies for reusable, organization-specific permissions.

Use AWS managed policies carefully and avoid unnecessary inline policies.

---

# 8. How Many Policies Can We Attach?

Important AWS IAM interview question.

### Default IAM Managed Policy Quotas

| IAM Identity | Managed Policies Allowed |
|---|---:|
| Single IAM User | 10 |
| Single IAM Group | 10 |
| Single IAM Role | 20 |

Some limits are adjustable:

- User: 10 to maximum 20.
- Group: 10, not adjustable.
- Role: 20 to maximum 25.

An IAM user can belong to a maximum of 10 groups.

Therefore, a user can receive permissions from:

- Directly attached managed policies.
- Policies attached to all groups the user belongs to.
- Inline policies.

Important:

These are managed policy attachment limits. Inline policies have separate aggregate character limits.

### Example

    IAM User: Rahul

    Direct Policies:
        1. EC2ReadOnly
        2. S3Access

    Groups:

        Developers
            - EC2StartStop
            - CloudWatchReadOnly

        Project-Team
            - ProjectS3Access
            - CodeBuildAccess

Rahul receives permissions from both directly attached policies and his groups.

---

# 9. Difference Between User, Group, Policy and Role

| Feature | User | Group | Policy | Role |
|---|---|---|---|---|
| Meaning | Individual identity | Collection of users | Permission document | Assumable identity |
| Authentication | Yes | No | No | Through assumption/federation |
| Has credentials | Can have | No | No | No permanent credentials |
| Permissions | Through policies | Through policies | Defines permissions | Through policies |
| Main purpose | Individual access | Permission management | Access control | Temporary access |
| Common use | Developer login | DevOps team | S3 access rules | EC2 access to S3 |

### Easy Way to Remember

- User: Who is accessing AWS?
- Group: Which team does the user belong to?
- Policy: What permissions are allowed or denied?
- Role: Which identity can temporarily assume permissions?

---

# 10. IAM Role

An IAM role is an identity that provides temporary permissions to a trusted entity.

Unlike an IAM user, a role does not have permanent passwords or access keys.

When an entity assumes a role, AWS Security Token Service (STS) provides temporary security credentials.

## Real-Time Use Case – EC2 Accessing S3

Imagine:

You launch an EC2 instance and deploy a Python application.

The application needs to download configuration files from an S3 bucket.

A common beginner approach is to create an IAM user, generate access keys and store them inside the EC2 application.

Avoid this approach.

Why?

- Access keys can leak.
- Credentials need rotation.
- Someone may accidentally upload credentials to GitHub.
- Managing credentials across multiple instances becomes difficult.

### Production Approach: Use IAM Role

Architecture:

    EC2 Instance
         |
         | Needs S3 access
         |
    IAM Role: EC2-S3-Role
         |
         | Attached Permissions Policy
         |
    S3 Read Access
         |
         v
    Amazon S3 Bucket

### How It Works

1. Create an IAM role.
2. Select EC2 as the trusted entity.
3. Attach an S3 permissions policy.
4. Attach the role through an EC2 instance profile.
5. Launch or associate the instance with that profile.
6. EC2 obtains temporary credentials through the instance metadata service.
7. Application uses those credentials to access S3.

No hardcoded access keys are required.

### Other Real-Time IAM Role Use Cases

| Role | Real-Time Purpose |
|---|---|
| EC2 Role | EC2 accesses S3, CloudWatch or Systems Manager |
| Lambda Execution Role | Lambda accesses DynamoDB, S3 or CloudWatch Logs |
| ECS Task Role | Container application accesses AWS services |
| EKS IAM Role | Kubernetes workloads access AWS services |
| CodeBuild Role | CodeBuild accesses S3, ECR and other services |
| Cross-Account Role | One AWS account accesses another AWS account |
| GitHub Actions Role | GitHub Actions deploys infrastructure using OIDC |

---

# 11. Difference Between IAM Policy and IAM Role

| IAM Policy | IAM Role |
|---|---|
| Defines permissions | Provides an identity that can be assumed |
| JSON permission document | AWS IAM identity |
| Does not authenticate | Has a trust relationship |
| Can be attached to users, groups and roles | Can be assumed by trusted principals |
| Defines allowed and denied actions | Defines who can assume it and what it can do |

### Two Important Policies Associated With a Role

An IAM role commonly involves two important policy documents.

**1. Trust Policy**

Defines WHO can assume the role.

Example:

An EC2 service is allowed to assume an EC2 role.

**2. Permissions Policy**

Defines WHAT the role can do after it is assumed.

Example:

The role can read objects from a particular S3 bucket.

### Trust Policy Example

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": "ec2.amazonaws.com"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}
```

Explanation:

    "Principal": {
        "Service": "ec2.amazonaws.com"
    }

EC2 is the trusted service.

    "Action": "sts:AssumeRole"

Allows EC2 to assume the role.

### Permissions Policy Example

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::company-backup",
                "arn:aws:s3:::company-backup/*"
            ]
        }
    ]
}
```

This gives the role permission to list the bucket and read its objects.

Interview Point:

A trust policy controls who can assume a role.

A permissions policy controls what the role can do.

---

# 12. IAM Access Flow – User to Resource

Understand this architecture:

    IAM User
        |
        v
    IAM Policy
        |
        v
    AWS Resource
        |
        v
    Permission Evaluation
        |
        v
    Allow / Deny

### Example

    Developer
        |
        v
    S3ReadOnlyPolicy
        |
        v
    Amazon S3
        |
        v
    Can read objects
    Cannot upload or delete objects

The user does not directly receive permissions from the resource.

AWS evaluates the applicable policies for the request.

Note: A group is optional. A user can receive policies directly or through groups.

---

# 13. IAM Service Role Flow – Service to Resource

Important for DevOps engineers.

Example: Lambda accessing DynamoDB.

    AWS Lambda Function
            |
            v
    Lambda Execution Role
            |
            v
    Permissions Policy
            |
            v
    Amazon DynamoDB

### Detailed Flow

1. Create a Lambda function.
2. Create or select an execution role.
3. Set Lambda as the trusted service.
4. Attach DynamoDB permissions.
5. Lambda assumes the execution role.
6. Lambda receives temporary credentials.
7. Lambda accesses DynamoDB according to its permissions.

### More Examples

    EC2 ------> EC2 IAM Role ------> S3

    Lambda ---> Lambda IAM Role ---> DynamoDB

    ECS ------> Task IAM Role -----> S3

    CodeBuild -> Build IAM Role ---> ECR

    GitHub Actions
          |
          v
    OIDC Identity Provider
          |
          v
    IAM Role
          |
          v
    AWS Deployment Resources

---

# 14. Identity Provider (IdP) in IAM

An Identity Provider is an external system that manages user identities and authentication.

Instead of creating separate IAM users for every employee, organizations can use an existing identity management system.

### Examples

- Microsoft Entra ID (formerly Azure Active Directory)
- Okta
- Google Workspace
- Active Directory
- GitHub Actions (OIDC workload identity)

### Why Do We Need an Identity Provider?

Imagine a company has 5,000 employees.

Every employee needs access to AWS.

Creating and managing 5,000 IAM users individually is difficult.

Instead:

1. Employees authenticate through the company's identity provider.
2. The IdP verifies their identity.
3. The IdP provides a trusted authentication assertion or token.
4. AWS validates the federation.
5. AWS grants access through an IAM role or IAM Identity Center permission assignment.
6. The user receives temporary AWS credentials.

### Identity Federation Architecture

    Employee
        |
        v
    Microsoft Entra ID
        |
        v
    SAML Authentication
        |
        v
    AWS IAM Identity Center
        |
        v
    AWS Account Access

### Types of Identity Federation

## 14.1 SAML 2.0

SAML stands for Security Assertion Markup Language.

Commonly used for enterprise Single Sign-On (SSO).

Example:

A company uses Microsoft Entra ID for employee authentication.

Employees sign in once and access authorized AWS accounts without maintaining separate IAM user credentials.

## 14.2 OpenID Connect (OIDC)

OIDC is commonly used for workload identity federation.

Example: GitHub Actions deploying applications to AWS.

    GitHub Actions
          |
          v
    OIDC Token
          |
          v
    AWS IAM OIDC Provider
          |
          v
    IAM Role
          |
          v
    AWS Deployment

This avoids storing permanent AWS access keys in GitHub repository secrets.

### SAML vs OIDC

| SAML 2.0 | OIDC |
|---|---|
| XML-based protocol | JSON-based identity layer over OAuth 2.0 |
| Common for enterprise SSO | Common for modern applications and workloads |
| Often used with workforce identity | Often used with GitHub Actions |
| Uses SAML assertions | Uses ID tokens and claims |

### IAM Identity Center vs IAM Identity Provider

These are related but different.

**IAM Identity Center:**

Recommended for centralized workforce access across multiple AWS accounts.

**IAM SAML/OIDC Provider in IAM:**

Establishes trust with an external identity provider so external identities or workloads can assume IAM roles.

For modern enterprise workforce access, prefer IAM Identity Center rather than creating individual IAM users for employees.

---

# 15. Types of IAM Policies – Another Classification

There is another important policy classification based on where permissions are applied.

## 15.1 Identity-Based Policies

Policies attached to an IAM identity:

- IAM User
- IAM Group
- IAM Role

Example:

A developer has an IAM policy allowing access to an S3 bucket.

    IAM User
        |
        v
    Identity-Based Policy
        |
        v
    S3 Bucket

## 15.2 Resource-Based Policies

Policies attached directly to an AWS resource.

Examples:

- S3 Bucket Policy
- SQS Queue Policy
- SNS Topic Policy
- Lambda Function Resource Policy
- KMS Key Policy

Example:

An S3 bucket policy allows a particular IAM role from another AWS account to read objects.

    External AWS Account
           |
           v
       IAM Role
           |
           v
       S3 Bucket Policy
           |
           v
       S3 Bucket

### Identity-Based vs Resource-Based Policy

| Identity-Based | Resource-Based |
|---|---|
| Attached to an identity | Attached to a resource |
| Defines what an identity can do | Defines who can access a resource |
| User, group, role | S3, SQS, SNS, Lambda, etc. |
| Example: S3ReadOnlyPolicy | Example: S3 Bucket Policy |

### Real-Time DevOps Example

Your AWS account has an S3 bucket, and another AWS account needs to upload backup files.

You can configure a bucket policy that trusts a specific IAM role from the external account.

This is cross-account resource access.

---

# 16. How AWS Evaluates IAM Permissions

AWS does not simply check whether one policy says Allow.

It evaluates all applicable permission controls.

### Basic Evaluation Rules

1. By default, access is denied.
2. An applicable explicit Deny overrides an Allow.
3. An applicable Allow grants access unless another applicable control restricts it.
4. An explicit Deny cannot be overridden by another Allow.

### Example 1: Allow

```json
{
    "Effect": "Allow",
    "Action": "s3:GetObject",
    "Resource": "*"
}
```

The specified S3 read action is allowed, subject to other applicable controls.

### Example 2: Explicit Deny

```json
{
    "Effect": "Deny",
    "Action": "s3:DeleteObject",
    "Resource": "*"
}
```

Even if another applicable policy allows deletion, this explicit Deny takes precedence.

### Example 3: Multiple Policies

    IAM User: Rahul

    Policy 1:
        Allow EC2 StartInstances

    Policy 2:
        Allow EC2 StopInstances

    Policy 3:
        Deny EC2 TerminateInstances

Result:

| Action | Result |
|---|---|
| Start EC2 | Allowed |
| Stop EC2 | Allowed |
| Terminate EC2 | Denied |

### Important Production Concepts

Other permission controls can also restrict access:

- Service Control Policies (SCPs)
- Permissions Boundaries
- Session Policies
- Resource-Based Policies
- VPC Endpoint Policies

Do not assume that an identity-based Allow always means the request succeeds.

---

# 17. IAM Account Settings

When you open the AWS IAM Dashboard, you will find account-level security and access management settings.

## 17.1 Account Alias

An AWS account has a 12-digit account ID.

Example:

    123456789012

Instead of sharing the account ID in the IAM sign-in URL, you can configure an account alias.

Example:

    company-production

The sign-in URL becomes:

    https://company-production.signin.aws.amazon.com/console

An account alias is a convenient identifier, not an additional security boundary.

## 17.2 Account Password Policy

A password policy defines requirements for IAM users signing in through the AWS Management Console.

You can configure:

- Minimum password length.
- Uppercase letters.
- Lowercase letters.
- Numbers.
- Special characters.
- Password expiration.
- Password reuse prevention.
- Password changes.

Production recommendation:

Use strong authentication and MFA.

For workforce access, prefer IAM Identity Center and federated SSO instead of managing numerous IAM users.

## 17.3 MFA – Multi-Factor Authentication

MFA adds another authentication factor.

    Username + Password
            |
            v
      MFA Verification
            |
            v
      AWS Console Access

MFA options include:

- Virtual authenticator applications.
- Hardware security keys.
- Supported hardware MFA devices.

Enable MFA on the AWS root user and privileged identities.

## 17.4 Credential Report

A credential report provides information about IAM users and their credentials.

It helps security teams identify:

- Users without MFA.
- Old access keys.
- Password age.
- Unused credentials.
- Password rotation status.

## 17.5 Access Analyzer

IAM Access Analyzer helps identify resources shared outside their intended trust zone and provides policy validation and access analysis capabilities.

Examples:

- Public S3 access.
- Cross-account access.
- External principals accessing resources.

## 17.6 Root User

The AWS root user is the identity created when you open an AWS account.

It has extensive account-level privileges.

Best practices:

- Enable MFA.
- Do not use root for daily operations.
- Do not create root access keys.
- Use IAM Identity Center or IAM roles for regular administration.
- Protect root credentials carefully.

---

# 18. AWS IAM Practical Labs

These are useful hands-on exercises for your AWS DevOps learning.

## Practical 1: Create an IAM User

Objective: Create a developer user.

Steps:

1. Open AWS Management Console.
2. Search for IAM.
3. Select Users.
4. Click Create user.
5. Enter username: developer01.
6. Configure console access if required.
7. Add the user to an appropriate group or attach a policy.
8. Enable MFA.
9. Test access.

## Practical 2: Create an IAM Group

Objective: Manage developer permissions centrally.

Steps:

1. Open IAM.
2. Select User groups.
3. Click Create group.
4. Group name: Developers.
5. Attach a suitable policy.
6. Add developer01 to the group.
7. Test permissions.

## Practical 3: Create a Custom IAM Policy

Objective: Allow read-only access to one S3 bucket.

Policy:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket"
            ],
            "Resource": "arn:aws:s3:::devops-practice-bucket"
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject"
            ],
            "Resource": "arn:aws:s3:::devops-practice-bucket/*"
        }
    ]
}
```

Steps:

1. IAM → Policies.
2. Create policy.
3. Select JSON.
4. Paste the policy.
5. Name: S3ReadOnlyCustomPolicy.
6. Create policy.
7. Attach it to the Developers group.
8. Test S3 access.

## Practical 4: Create an EC2 IAM Role

Objective: Allow an EC2 instance to access S3 without access keys.

Steps:

1. Open IAM.
2. Select Roles.
3. Click Create role.
4. Select AWS service.
5. Select EC2.
6. Attach an appropriate S3 permissions policy.
7. Role name: EC2-S3-Access-Role.
8. Create role.
9. Open EC2.
10. Select an instance.
11. Actions → Security → Modify IAM role.
12. Attach the newly created role.

Test from EC2:

```bash
# Check the identity being used
aws sts get-caller-identity

# List S3 buckets
aws s3 ls

# List objects in a particular bucket
aws s3 ls s3://devops-practice-bucket/
```

Remember: The role's policy must permit the requested S3 operations.

## Practical 5: Test Explicit Deny

1. Create a policy allowing S3 access.
2. Create another policy explicitly denying s3:DeleteObject.
3. Attach both to the same test identity.
4. Attempt to delete an object.
5. Observe the access-denied response.

This demonstrates how explicit Deny overrides Allow.

---

# 19. Important AWS IAM CLI Commands

Before running these commands, configure AWS CLI credentials for an appropriately authorized administrator or use an assumed role.

## Check Current AWS Identity

```bash
aws sts get-caller-identity
```

## Create an IAM User

```bash
aws iam create-user \
    --user-name developer01
```

## List IAM Users

```bash
aws iam list-users
```

## Create an IAM Group

```bash
aws iam create-group \
    --group-name Developers
```

## Add User to Group

```bash
aws iam add-user-to-group \
    --user-name developer01 \
    --group-name Developers
```

## List Group Users

```bash
aws iam get-group \
    --group-name Developers
```

## Attach AWS Managed Policy to Group

```bash
aws iam attach-group-policy \
    --group-name Developers \
    --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

## Attach Policy to User

```bash
aws iam attach-user-policy \
    --user-name developer01 \
    --policy-arn arn:aws:iam::aws:policy/AmazonEC2ReadOnlyAccess
```

## List Attached User Policies

```bash
aws iam list-attached-user-policies \
    --user-name developer01
```

## List Group Policies

```bash
aws iam list-attached-group-policies \
    --group-name Developers
```

## Create an IAM Role

```bash
aws iam create-role \
    --role-name EC2-S3-Role \
    --assume-role-policy-document file://trust-policy.json
```

## Attach a Policy to a Role

```bash
aws iam attach-role-policy \
    --role-name EC2-S3-Role \
    --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

## List IAM Roles

```bash
aws iam list-roles
```

## Delete a User

```bash
aws iam delete-user \
    --user-name developer01
```

Note: Before deleting a user, remove group memberships, attached policies, inline policies, access keys and other dependent resources as applicable.

---

# 20. IAM Best Practices in Production

As a DevOps/SRE engineer, these practices are important.

| Best Practice | Why? |
|---|---|
| Least privilege | Prevent unnecessary access |
| Enable MFA | Protect identities |
| Use IAM roles | Avoid hardcoded credentials |
| Avoid root account usage | Reduce security risks |
| Use IAM Identity Center | Centralized workforce access |
| Remove unused credentials | Reduce credential exposure |
| Use customer managed policies | Maintain centralized control |
| Enable CloudTrail | Audit AWS API activities |
| Use Access Analyzer | Identify unintended external access |
| Review permissions regularly | Remove unnecessary privileges |
| Use OIDC for CI/CD | Avoid permanent AWS access keys |
| Use separate AWS accounts | Isolate environments |

### Real-World DevOps Architecture

Imagine a company with three AWS environments:

    AWS Organization
           |
       +---+---+
       |   |   |
      Dev Stage Prod
       |   |   |
      EC2 RDS S3
       |   |   |
       +---+---+
           |
    IAM Identity Center
           |
      Workforce Users

Developers receive development permissions, while production deployment permissions are restricted to authorized DevOps engineers and deployment pipelines.

CI/CD pipelines use IAM roles and OIDC federation rather than permanent access keys.

---

# 21. Important IAM Interview Questions

### Q1. What is AWS IAM?

IAM is an AWS service used to manage identities and control access to AWS resources through users, groups, roles and policies.

### Q2. What is the difference between IAM user and IAM role?

An IAM user represents an individual identity with potentially long-term credentials. An IAM role is an assumable identity that provides temporary credentials.

### Q3. What is an IAM policy?

An IAM policy is a JSON document that defines permissions using Effect, Action, Resource and optionally Condition.

### Q4. What is the difference between IAM group and IAM role?

A group organizes IAM users and distributes common permissions. A role provides temporary permissions to a trusted identity or service that assumes it.

### Q5. How many policies can we attach to a group?

By default, we can attach 10 managed policies to an IAM group. This quota is not adjustable.

### Q6. Can an IAM user belong to multiple groups?

Yes. An IAM user can belong to a maximum of 10 IAM groups.

### Q7. Can an IAM group contain another IAM group?

No. IAM groups cannot be nested.

### Q8. Can we attach a policy directly to an IAM user?

Yes. We can attach AWS managed or customer managed policies directly to an IAM user. We can also embed inline policies.

### Q9. What is an inline policy?

An inline policy is a policy embedded directly into one IAM user, group or role. It is not independently reusable.

### Q10. What is the difference between AWS managed and customer managed policies?

AWS managed policies are created and maintained by AWS. Customer managed policies are created and maintained by the AWS account owner.

### Q11. Why do we need IAM roles for EC2?

To allow EC2 applications to access AWS services using temporary credentials without storing permanent access keys.

### Q12. What is a trust policy?

A trust policy defines which principals are allowed to assume an IAM role.

### Q13. What is the difference between trust policy and permissions policy?

Trust policy defines who can assume the role. Permissions policy defines what actions the role can perform.

### Q14. What happens when an Allow and Deny policy conflict?

An applicable explicit Deny overrides an Allow.

### Q15. What is an Identity Provider?

An Identity Provider is an external identity management system that authenticates users or workloads and enables federated access to AWS.

### Q16. What is OIDC?

OpenID Connect is an identity layer over OAuth 2.0. It allows trusted external workloads, such as GitHub Actions, to obtain temporary AWS credentials through role assumption.

### Q17. Why do we need IAM Identity Center?

It provides centralized workforce access and single sign-on across multiple AWS accounts and supported applications.

### Q18. What is the Principle of Least Privilege?

Giving an identity only the minimum permissions necessary to perform its required tasks.

---

# 22. Quick Revision – IAM Mental Model

Remember these five components:

| Component | Remember |
|---|---|
| User | Who is accessing? |
| Group | Which team? |
| Policy | What permissions? |
| Role | Who can assume temporary access? |
| Identity Provider | Where is the external identity authenticated? |

### Two Architecture Flows to Memorize

**Human Access:**

    User → Group → Policy → AWS Resource

Note: Group is optional. A user can receive permissions directly through policies.

**Service Access:**

    AWS Service → IAM Role → Permissions Policy → AWS Resource

### Most Important Interview Concepts

1. User vs Group
2. User vs Role
3. Policy vs Role
4. Trust Policy vs Permissions Policy
5. AWS Managed vs Customer Managed vs Inline Policy
6. Identity-Based vs Resource-Based Policy
7. IAM Identity Center
8. SAML vs OIDC
9. Explicit Deny vs Allow
10. IAM Policy Attachment Limits

---

# 23. Official AWS Documentation

1. AWS IAM Introduction:
   https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html

2. IAM Policies and Permissions:
   https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html

3. IAM Roles:
   https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html

4. IAM Groups:
   https://docs.aws.amazon.com/IAM/latest/UserGuide/id_groups.html

5. Temporary Security Credentials:
   https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html

6. Identity Providers and Federation:
   https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers.html

7. IAM Quotas and Limits:
   https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_iam-quotas.html

---

# 24. GitHub Learning Log

## AWS IAM – Identity and Access Management

**Topic:** IAM Fundamentals  
**Date:** 29-11-2026

### Topics Covered

- Introduction to AWS IAM
- IAM Users and Groups
- IAM Roles and Policies
- AWS Managed Policies
- Customer Managed Policies
- Inline Policies
- Identity Providers
- SAML and OIDC Federation
- IAM Identity Center
- Trust Policy vs Permissions Policy
- Identity-Based vs Resource-Based Policies
- IAM Account Settings
- IAM Security Best Practices

### Practical Exercises

- Created IAM users
- Created IAM groups
- Attached AWS managed policies
- Created customer managed policies
- Tested explicit Deny
- Created an EC2 IAM role
- Tested EC2-to-S3 access
- Practised AWS IAM CLI commands

### Key Learning

IAM controls who can access AWS resources and what actions they can perform.

IAM roles provide temporary credentials, while policies define permissions.

### Next Topic

AWS Lambda – Serverless Computing

---

**End of AWS IAM Notes**
