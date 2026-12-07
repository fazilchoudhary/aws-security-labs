# Day 1 - 7th December 2026

Today is the first day I started writing on git.
I have been practicing AWS hands-on for past few days now.
Today I installed git, configured the mail/name, created aws-security-labs repo and pushed it to github.

S3 bucket policy - created a bucket and attached policies to test. Got familiar with implicit and explicit deny and allow. Added some content inside the bucket and learnt about the concept of versioning through uploading same 2 files.

S3 block public access - looked at the 4 safety toggles that prevent accidental public access.

S3 Default Encryption - SSE-S3 is on by default, every file gets encrypted automatically once put inside a S3 bucket.

S3 static website hosting - it was disabled at first, enabled it but access got denied as the block public access toggle was on. Also got to know that it uses HTTP and not HTTPS. To add HTTPS we need CloudFront in front which encrypts data in transit.

IAM Policy Simulator - tested what my practice user can and cannot do. GetObject was allowed, PutObject and DeleteObject were implicit deny.

Custom IAM Policy - created my own policy with GetObject and PutObject for my bucket only. Attached it to practice user, upload worked. Removed it after testing.
