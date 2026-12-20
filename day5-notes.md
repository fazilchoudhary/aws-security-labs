# Day 5 — AWS Security Labs

**Date:** December 14, 2026
**Time:** 8:36 PM - ~10:36 PM

## Topics Covered

### 1. AWS Lambda (Serverless)
- Runs code without managing a server
- Only runs when triggered — you pay per execution
- Free tier: 1 million requests + 400,000 GB-seconds/month
- Created fazil-s3-logger function in Python 3.15
- Test event: simulates a trigger to check if function works

### 2. Lambda + S3 Trigger
- Connected Lambda to S3 bucket fazil-practice-1127
- Trigger: every time a file is uploaded (ObjectCreated event)
- Lambda automatically logs: action, bucket name, file name, size, time
- Logs go to CloudWatch Log Groups

### 3. Lambda Security Automation (Suspicious File Detection)
- Added suspicious file extension list: .exe, .zip, .tar, .sh, .bat, .ps1
- Logic: if file matches suspicious extension → HIGH RISK alert via SNS email
- Normal files → just logged to CloudWatch quietly
- Used boto3 (AWS SDK for Python) to publish to SNS topic
- Tested with test.exe (got HIGH RISK email) and safe.txt (no email, just log)

### 4. boto3 (AWS SDK for Python)
- Library that lets Python code talk to AWS services
- boto3.client('sns') — creates connection to SNS
- sns.publish() — sends message to SNS topic
- Lambda has boto3 built-in, no need to install

### 5. IAM Policy Practice (5 Scenarios)

**Scenario 1: List all buckets + get objects from specific bucket**
- Missed /* on Resource for GetObject (need bucket AND bucket/*)

**Scenario 2: Allow upload (PutObject), deny delete (DeleteObject)**
- Perfect — two statements, Allow + Deny

**Scenario 3: S3 full access only from VPC endpoint**
- Correct structure with Condition block
- Learned: use vpce-ID not endpoint name in condition

**Scenario 4: EC2 start/stop only for tagged instances + deny terminate**
- 100% correct including tag condition
- aws:ResourceTag/Environment: "Development"

**Scenario 5: Deny all S3 unless MFA is used**
- Learned BoolIfExists condition operator
- "aws:MultiFactorAuthPresent": "false" — deny when MFA NOT present
- Mistakes: lowercase b in BoolIfExists, missing comma after Resource array

## Key Mistakes & Lessons

1. JSON commas — every field needs comma except the last one
2. Case sensitivity matters everywhere — BoolIfExists not boolIfExists
3. Resource for object-level actions needs /* suffix
4. Condition values use endpoint IDs (vpce-xxx), not names
5. Windows hides file extensions — use CloudShell to create test files with exact names

## Lambda Function Details

- Function name: fazil-s3-logger
- Runtime: Python 3.15
- Trigger: S3 ObjectCreated on fazil-practice-1127
- Role: fazil-s3-logger-role-0cb5783c
- Permissions: S3ReadOnly + SNSFullAccess + LambdaBasicExecution
- SNS Topic: fazil-CPU-alert
- SNS ARN: arn:aws:sns:us-east-1:REDACTED:fazil-CPU-alert

