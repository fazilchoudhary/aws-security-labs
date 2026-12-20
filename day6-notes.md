# Day 6 Notes - AWS Security Labs

## Topics Covered

### 1. AWS Systems Manager (SSM)
- Central place to manage EC2 instances without SSH
- **Session Manager:** remote terminal access WITHOUT opening port 22
  - No SSH key needed, no inbound rule needed
  - All commands are logged (audit trail)
  - Uses IAM for access control instead of key files
- **Fleet Manager:** visual dashboard showing all managed instances
- Requires `AmazonSSMManagedInstanceCore` policy on the EC2 role
- SSM Agent comes pre-installed on Amazon Linux 2023

#### SSM Troubleshooting (Real-World Debug)
- Fleet Manager showed 0 managed nodes
- Root cause: **IGW route was missing** from the public route table
- Without internet access, SSM agent couldn't reach AWS to register
- Fix: added 0.0.0.0/0 → fazil-igw route back to public-rt
- CloudWatch logs confirmed: "EC2RoleProvider Successfully connected" after fix
- **Lesson:** Always check route tables when connectivity fails

### 2. Parameter Store (SSM)
- Secure storage for configuration values and secrets
- Two types:
  - **String:** plain text (environment names, URLs, non-sensitive config)
  - **SecureString:** encrypted values (passwords, API keys, tokens)
- SecureString uses KMS encryption (default aws/ssm key or custom key)
- Access from CLI: aws ssm get-parameter --name "/path/name"
- Add --with-decryption flag to see SecureString values
- Hierarchical naming: /fazil/app/db-password, /fazil/app/environment
- **FREE** — no charge for standard parameters

#### Parameters Created
- /fazil/app/db-password — SecureString (default aws/ssm key)
- /fazil/app/environment — String, value: production
- /fazil/app/api-key — SecureString (custom fazil-master-key KMS key)
- /fazil/app/sns-topic-arn — String, value: SNS topic ARN for alerts

### 3. KMS (Key Management Service)
- Manages encryption keys for your AWS services
- **Customer Managed Keys (CMK):** keys YOU create and control
- Two important permission levels:
  - **Key Administrator:** can manage the key (enable, disable, delete, change policies) but CANNOT use it to encrypt/decrypt
  - **Key User:** can USE the key to encrypt and decrypt data
- Created fazil-master-key for encrypting Parameter Store secrets
- EC2 role needed to be added as **Key User** to decrypt parameters encrypted with custom key
- **Lesson:** Encryption without access control is useless — KMS lets you control WHO can decrypt

### 4. EventBridge
- Central event router — catches specific AWS actions and triggers responses
- Different from CloudWatch:
  - CloudWatch = metrics and thresholds (CPU > 80%)
  - EventBridge = specific events (someone created a user)
- Created rule fazil-iam-user-alerr to alert on IAM CreateUser events
- Event pattern matches: source (aws.iam) + detail-type + eventName
- Target: SNS topic → email notification
- **Requires an active CloudTrail trail** — default Event History is NOT enough

#### EventBridge Debugging
1. Event pattern had space: "create user" → fixed to "CreateUser"
2. Wrong case: "Createuser" → fixed to "CreateUser" (capital U)
3. No email received → discovered **no CloudTrail trail existed**
4. Created fazil-management-trail → EventBridge started working
- **Lesson:** Case sensitivity matters everywhere. CloudTrail trail is required for API call events.

### 5. Lambda + Parameter Store Integration
- Updated fazil-s3-logger to fetch SNS topic ARN from Parameter Store instead of hardcoding
- Uses ssm.get_parameter(Name='/fazil/app/sns-topic-arn') in Lambda code
- Added AmazonSSMReadOnlyAccess policy to Lambda's execution role

#### Lambda Debugging (3 errors, 3 fixes)
1. **Wrong service:** wrote S3 instead of SNS in parameter name → fixed
2. **InvalidParameter:** ARN format was wrong → fixed the parameter value
3. **Topic not found:** extra "s" in fazil-CPU-alerts → removed the "s"
- **Lesson:** One wrong character breaks everything. Always copy-paste ARNs, never type manually.

### 6. AWS Config
- Continuously monitors HOW your resources are configured
- Checks compliance against rules you set
- **Managed Rules:** 757 pre-built rules from AWS
- Resources are either **COMPLIANT** or **NON_COMPLIANT**
- **Detective** — detects violations AFTER they happen, doesn't prevent them
- Maps to real compliance frameworks: PCI-DSS, NIST, CIS, ISO-27001, FedRAMP
- **NOT free** — charges per configuration item and rule evaluation

#### Config Hands-On
- Enabled Config with restricted-ssh rule (checks if SSH is open to 0.0.0.0/0)
- Opened SSH to 0.0.0.0/0 → Config flagged as **NON_COMPLIANT**
- Restricted SSH back to My IP → Config showed **COMPLIANT**
- Cleaned up: stopped recorder, deleted rule to stop charges

#### Trigger Types
- **Change-triggered:** evaluates when resource config changes
- **Periodic:** evaluates on a schedule (e.g., every 24 hours)
- **Hybrid:** both change-triggered AND periodic

### 7. Security Hub (Concept Only)
- Central dashboard pulling security findings from ALL security services
- Aggregates findings from Config, IAM Access Analyzer, GuardDuty, etc.
- Scores account against CIS Benchmarks and AWS Foundational Security Best Practices
- Findings rated: CRITICAL / HIGH / MEDIUM / LOW
- 30-day free trial, then charges per finding
- Could not enable hands-on (account restriction) — will use at first job

### 8. CloudTrail Trail
- Created fazil-management-trail — first active trail
- One trail is FREE for management events
- Required for EventBridge to receive "AWS API Call via CloudTrail" events
- Records WHO did WHAT WHEN across your entire AWS account
- Delivers logs to S3 bucket

---

## How Services Fit Together (Security Stack)

| Service | What It Answers |
|---------|----------------|
| CloudTrail | WHO did WHAT WHEN? (audit log) |
| CloudWatch | HOW is something performing? (metrics/alarms) |
| EventBridge | WHEN something specific happens, react (event router) |
| AWS Config | ARE my resources configured correctly? (compliance) |
| Security Hub | WHAT is my overall security posture? (central dashboard) |
| KMS | WHO can encrypt/decrypt data? (key management) |
| Parameter Store | WHERE do I store secrets safely? (config storage) |
| SSM Session Manager | HOW do I access servers securely? (no SSH needed) |

---

## Errors and Fixes Today
1. Missing IGW route → SSH timeout + SSM agent couldn't register
2. EventBridge "create user" with space → case-sensitive, no spaces
3. EventBridge "Createuser" wrong case → "CreateUser" (capital U)
4. Lambda SNS parameter: S3 instead of SNS → wrong service name
5. Lambda InvalidParameter → bad ARN format in Parameter Store
6. Lambda Topic not found → extra "s" in topic name (alerts vs alert)
7. No EventBridge email → no CloudTrail trail existed
8. Config no evaluation results → Daily frequency hadn't recorded yet → switched to Continuous

---

## Golden Rules Added
- Always copy-paste ARNs, never type them manually
- Case sensitivity matters EVERYWHERE in AWS
- CloudTrail trail is REQUIRED for EventBridge API call events
- Config detects but doesn't prevent — it's detective, not preventive
- SSM Session Manager > SSH for security (no open ports, full audit trail)
- KMS key admin ≠ key user — separation of duties

---

## Resources Active (End of Day 6)
- EC2: fazil-practice-ec2-1 — **STOPPED**
- S3: fazil-practice-1127, fazil-logs-bucket, config-bucket-898565151730
- Lambda: fazil-s3-logger (working with Parameter Store integration)
- SNS: fazil-CPU-alert (confirmed working)
- EventBridge: fazil-iam-user-alerr (confirmed working with CloudTrail)
- CloudTrail: fazil-management-trail (active)
- KMS: fazil-master-key (active)
- Parameter Store: 4 parameters under /fazil/app/
- Config: recorder OFF, rules deleted

