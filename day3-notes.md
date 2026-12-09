# Day 3 — AWS Security Labs (9 Dec 2026)

## CloudTrail
- Audit log of every API action in AWS account
- 90 days free event history
- Shows who did what, when, from where

## IAM Password Policy and MFA
- 14 chars minimum, uppercase+lowercase+numbers+symbols
- 90-day expiry, prevent reuse of last 3
- MFA enabled on FazilPracticeUser via Authenticator app

## EC2 Instance
- Launched fazil-practice-ec2-1 (t3.micro, Amazon Linux 2023)
- SSH using key pair: ssh -i ~/fazil-key.pem ec2-user@ip
- chmod 400 = only owner can read the key file

## Security Group Live Test
- Installed Apache (httpd) on EC2
- Removed port 80 → website stopped
- Added port 80 back → website worked
- Security groups block/allow traffic in real time

## IAM Role on EC2
- Never use access keys on EC2 (security risk)
- Attach IAM Role instead (temporary auto-rotating credentials)
- EC2-S3-ReadOnly: read worked, upload blocked (least privilege)

## VPC Flow Logs Analysis
- Saw my HTTP traffic — ACCEPT
- Saw random bot IPs scanning ports — REJECT
- Bots scan every IP 24/7 — security matters

## SSH Debugging
- Timed out because security group had old IP
- Phone hotspot changes IP — update My IP in security group
