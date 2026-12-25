# My AWS CLI Cheat Sheet

IAM lists, EC2 describes, S3 is short.
Pattern: aws + service + action + --options

## Who am I
- aws sts get-caller-identity : which user or role am I
- aws configure : save a key and region
- aws configure list : what the CLI uses now

## S3 files
- aws s3 ls : list buckets
- aws s3 cp FILE s3://BUCKET : upload a file
- aws s3 rm s3://BUCKET --recursive : delete all files
- aws s3 rb s3://BUCKET : delete an empty bucket

## S3 settings
- aws s3api get-bucket-encryption --bucket BUCKET
- aws s3api get-public-access-block --bucket BUCKET
- aws s3api get-bucket-versioning --bucket BUCKET
- aws s3api get-bucket-policy --bucket BUCKET
- aws s3api get-bucket-logging --bucket BUCKET

## IAM users
- aws iam list-users : all users
- aws iam list-groups-for-user --user-name USER : his groups
- aws iam list-attached-user-policies --user-name USER : his managed policies
- aws iam list-user-policies --user-name USER : his inline policies
- aws iam list-access-keys --user-name USER : his keys
- aws iam remove-user-from-group --user-name USER --group-name GROUP

## IAM policies
- aws iam create-policy --policy-name NAME --policy-document file://PATH
- aws iam create-policy-version --policy-arn ARN --policy-document file://PATH --set-as-default
- aws iam attach-user-policy --user-name USER --policy-arn ARN
- aws iam detach-user-policy --user-name USER --policy-arn ARN

## Roles
- aws iam get-role --role-name ROLE --query Role.AssumeRolePolicyDocument : who may use it
- aws iam create-role --role-name ROLE --assume-role-policy-document file://PATH
- aws iam attach-role-policy --role-name ROLE --policy-arn ARN
- aws iam list-attached-role-policies --role-name ROLE
- aws sts assume-role --role-arn ARN --role-session-name NAME

## Testing and audit
- aws iam simulate-principal-policy --policy-source-arn ARN --action-names ACTION --resource-arns ARN
- aws iam get-account-summary : AccountAccessKeysPresent must be 0
- aws iam generate-credential-report : audit of all users

## Useful options
- --query : show only a part of the answer
- --output table or text : change how it looks
- --region : which region
- help : aws iam help shows all commands

## Added on Day 10

### Users and groups
- aws iam create-user --user-name USER
- aws iam get-user --user-name USER --query User.Arn --output text : his ARN
- aws iam add-user-to-group --user-name USER --group-name GROUP
- aws iam list-attached-group-policies --group-name GROUP : what the group gives
- aws iam delete-user --user-name USER : only works when nothing is attached any more

### Finding ARNs
- aws iam list-users --query "Users[*].[UserName,Arn]" --output table
- aws iam list-policies --scope Local --query "Policies[*].[PolicyName,Arn]" --output table

### Simulator, full command
- aws iam simulate-principal-policy --policy-source-arn USER-ARN --action-names s3:GetObject s3:PutObject --resource-arns arn:aws:s3:::BUCKET/test.txt --query "EvaluationResults[*].[EvalActionName,EvalDecision]" --output table

### Logs and alerts
- aws logs tail /aws/lambda/FUNCTION --since 20m --region us-east-1 : newest log lines
- aws sns list-subscriptions --region us-east-1 : who gets the alerts
- aws ssm get-parameter --name NAME --region us-east-1 --query Parameter.Value --output text : read a value
