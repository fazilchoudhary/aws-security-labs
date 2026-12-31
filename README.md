# AWS Security Labs

I am Fazil, a BCA graduate from Bangalore, and I am learning cloud security by building things on AWS. This repo has my projects and my daily notes, including what went wrong and how I fixed it.

## Projects

- [Project 1 - Secure AWS environment with upload alerts](project-1-secure-environment.md): VPC, EC2 without SSH, private S3 bucket and an email alert for suspicious files
- [Project 2 - Secure VPC](project-2-secure-vpc.md): public and private subnets, NACLs, security groups and what I found in the flow logs

## Things I found and fixed in my own account

- **My CLI was running with the root key.** I created an admin user with MFA, moved the CLI to it, tested everything and deleted the root key
- **A forgotten access key** on a test user, more than 100 days old. Deleted
- **Old open ports.** My practice server still had port 22 open for an old IP address and port 80 open for everyone, left over from earlier labs. Closed both
- **An alert that could fail silently.** My upload alert was close to the 3 second Lambda timeout. I found it while testing a new alarm for Lambda errors, and fixed it
- **Hidden access through a group.** A user had no S3 policy, but could still read S3. The policy simulator showed me why
- **Policies that did nothing.** Two of my first policies were accepted by AWS, but did not work. Now I always test one action that should work and one that should fail

## Notes

- [Day 1](day1-notes.md): S3 policies, encryption, IAM policy simulator
- [Day 2](day2-notes.md): VPC, subnets, security groups, NACLs, flow logs
- [Day 3](day3-notes.md): CloudTrail, MFA, EC2, IAM roles
- [Day 4](day4-notes.md): policy conditions, versioning, VPC endpoints, peering, Logs Insights
- [Day 5](day5-notes.md): Lambda, S3 trigger, suspicious file alerts
- [Day 6](day6-notes.md): Session Manager, Parameter Store, KMS, EventBridge, Config
- [Day 7](day7-notes.md): security audit from the CLI, IAM cleanup, JSON policies
- [Day 8](day8-notes.md): root key fix, policy evaluation, first Python
- [Day 9](day9-notes.md): testing policies, Python loops, trust policies
- [Day 10](day10-notes.md): troubleshooting, permission boundaries
- [Day 12](day12-notes.md): CloudTrail, alarms for root login, permission changes and public buckets
- [Day 13](day13-notes.md): EventBridge patterns, a better bucket alarm, deleting a KMS key safely
- [My AWS CLI cheat sheet](cli-cheat-sheet.md)

## Next

- Project 3: alerts for root login, IAM changes and public buckets
- Docker and Terraform
