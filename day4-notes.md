# Day 4 — AWS Security Labs (10-11 Dec 2026)

## S3 Bucket Policy (JSON Practice)
- Wrote Allow policy: PutObject + GetObject for FazilPracticeUser
- Wrote Deny policy: DeleteObject to prevent file deletion
- Learned: Resource ARN needs /* inside quotes for objects
- Learned: Action names are case-sensitive (s3:DeleteObject not s3:DeleteObjects)

## IAM Policy Conditions
- IpAddress condition: restrict access by source IP (aws:SourceIp)
- MFA condition: BoolIfExists / aws:MultiFactorAuthPresent
- Conditions add extra security layers on top of Allow/Deny

## S3 Versioning and Encryption
- Versioning keeps every version of every file, recoverable after delete
- SSE-S3: default free encryption (AWS manages key)
- SSE-KMS: custom key with audit trail (costs money)

## S3 Access Logging and Presigned URLs
- Access logging sends all request logs to a separate bucket
- Presigned URLs: temporary time-limited access to private objects

## IAM Access Analyzer
- Scans for resources accessible from outside account
- External access analyzer = free
- No findings = good, nothing publicly exposed

## VPC Endpoints
- Private tunnel between VPC and AWS services (no internet needed)
- Gateway type for S3 = free
- Adds route automatically to route tables

## VPC Peering
- Connects two VPCs for private communication
- Free (pay only for data transfer)
- Requires routes in BOTH directions
- Cleaned up: created fazil-2 VPC, peered, verified, deleted

## CloudWatch Dashboard
- Built fazil-security-dashboard with 3 widgets:
  1. Billing — EstimatedCharges number widget
  2. EC2 CPU — CPUUtilization line graph
  3. Alarms — Status of all alarms (billing alarm OK)
- One screen to monitor everything important

## CloudWatch Log Insights
- Query language for searching CloudWatch logs like a database
- Five key commands: fields, filter, stats, sort, limit
- Queried VPC Flow Logs: found 1,643 rejected connections
- Grouped by srcAddr: found repeat scanners (85.217.149.9 = 9 hits)
- Grouped by dstPort: port 443 most targeted (71), then 123, 23, 22
- Real internet bots scan AWS IPs 24/7 — all blocked by security groups

## CloudTrail Deeper Dive
- Filter by Event name: ConsoleLogin shows every login with IP and MFA status
- Filter by Resource type: AWS::S3::Bucket shows all bucket actions
- Filter by User name: shows everything a specific IAM user did
- Three filters cover most security investigations

## Trusted Advisor
- Free security checks: EBS snapshots, RDS snapshots, S3 permissions, MFA on root, security groups
- All checks passed — 0 issues
- Port classification: green (80,443), red (22,3389,3306), yellow (other)
- First thing a security auditor checks at a new company

## S3 Event Notifications
- S3 can notify you instantly when files are uploaded or deleted
- Setup: S3 event → SNS topic → email
- Had to add SNS access policy allowing s3.amazonaws.com to Publish
- ARNs are case-sensitive — fazil-CPU-alert not fazil-cpu-alert
- Notification arrived within 3 seconds of uploading a file
- Production pattern: S3 event → Lambda function for auto-response

## Key Takeaways
- Log Insights + CloudTrail = investigate any security incident
- Trusted Advisor = quick security audit of entire account
- Event notifications = real-time alerting on data changes
- Everything in AWS is logged, tracked, and auditable
