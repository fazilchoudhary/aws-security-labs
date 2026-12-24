# Day 7 Notes - CLI Security Audit, IAM Cleanup, JSON Policies

## 1. S3 security audit from the CLI (E-P-V-P-L)
- E, Encryption: aws s3api get-bucket-encryption --bucket BUCKET
  - AES256 means SSE-S3 is on
- P, Public access: aws s3api get-public-access-block --bucket BUCKET
  - All 4 values should be true: BlockPublicAcls, IgnorePublicAcls, BlockPublicPolicy, RestrictPublicBuckets
- V, Versioning: aws s3api get-bucket-versioning --bucket BUCKET
  - Status Enabled means old versions of files are kept
- P, Policy: aws s3api get-bucket-policy --bucket BUCKET
  - NoSuchBucketPolicy means no bucket policy is attached
- L, Logging: aws s3api get-bucket-logging --bucket BUCKET
  - TargetBucket shows where the logs go
- s3 is for simple file work, s3api is for detailed settings

## 2. IAM audit from the CLI
- Password rules: aws iam get-account-password-policy
- Users and last login: aws iam list-users --query "Users[*].[UserName,PasswordLastUsed]" --output table
  - None means the user never logged in with a password
- Create the report: aws iam generate-credential-report
- Save the report: aws iam get-credential-report --query "Content" --output text > cred-report.txt
- Decode it on Windows: certutil -decode cred-report.txt cred-report.csv
  - The report is Base64. That is encoding, not encryption
- The report shows MFA status, access keys, password use and last activity

## 3. Deleting an IAM user, in the right order
1. Remove from groups: aws iam remove-user-from-group
2. Delete access keys: aws iam delete-access-key
3. Detach managed policies: aws iam detach-user-policy
4. Delete inline policies: aws iam delete-user-policy
5. Delete the user: aws iam delete-user
- If the user has a console password or MFA, remove those first too

## 4. Bucket cleanup
- Empty a bucket: aws s3 rm s3://BUCKET --recursive
- Delete it: aws s3 rb s3://BUCKET
- With versioning on, --recursive does not remove old versions. The console Empty button does
- Went from 8 buckets to 4

## 5. JSON policies
- Version is always 2012-10-17. It is the policy language version, not a date to update
- Key names are case sensitive: Version, Statement, Effect, Action, Resource, Condition
- Comma after every item except the last one
- Condition goes inside the statement
- [ ] is for a list of several items
- arn:aws:s3:::BUCKET is the bucket itself (ListBucket)
- arn:aws:s3:::BUCKET/* is the files inside (GetObject, PutObject, DeleteObject)

### The 4 policies I wrote
1. Allow GetObject and ListBucket on one bucket
2. Deny DeleteObject on all buckets
3. Allow PutObject with a size limit (did not work, fixed on Day 9)
4. Allow ListAllMyBuckets only from my IP (did not block anyone, fixed on Day 8)

### Creating and attaching
- Create: aws iam create-policy --policy-name NAME --policy-document file://PATH
- Attach: aws iam attach-user-policy --user-name USER --policy-arn ARN
- Update: aws iam create-policy-version --policy-arn ARN --policy-document file://PATH --set-as-default
- A managed policy keeps up to 5 versions
- The default limit is 10 managed policies per user

## What went wrong
- A missing comma after Version gave MalformedPolicyDocument
- Two policies were accepted by AWS but did not do what I wanted
- Lesson: "policy created" only means the format is OK. It does not mean the policy works. Always test
