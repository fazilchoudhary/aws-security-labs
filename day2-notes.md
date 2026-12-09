# Day 2 — AWS Security Labs (8 Dec 2026)

## S3 Lifecycle Rules
- Auto-move/delete objects after X days to save costs
- Storage classes: Standard → Glacier → Deep Archive
- Created and tested a lifecycle rule on fazil-practice-1127 bucket

## VPC Deep Dive
- Built fazil-vpc from scratch (10.0.0.0/16)
- Created public-subnet (10.0.1.0/24) and fazil-private-subnet (10.0.2.0/24)
- Attached fazil-igw to VPC for internet access
- Route table: 0.0.0.0/0 → igw makes a subnet public
- Private subnet has no internet route — isolated by design

## Security Groups
- fazil-web-sg: SSH (port 22) + HTTP (port 80)
- Stateful — if inbound is allowed, outbound response is automatic
- Allow rules only, no deny

## NACLs
- Stateless firewall at subnet level
- Allow AND deny rules, rule numbers decide priority
- Need explicit outbound ephemeral ports (1024-65535)
- Defense in depth: NACL + Security Group = two layers

## VPC Flow Logs
- Records all network connection attempts (accept + reject)
- Sent to CloudWatch log group fazil-vpc-flow-logs

## Built second VPC independently
- Created fazil-2 VPC on my own to practice
- Found I missed the 0.0.0.0/0 → igw route, fixed it
- Deleted after verification
