# Day 12 Notes - CloudTrail and Three Security Alarms

## 1. The three parts of an alarm
- **CloudTrail** is the camera man: he writes down what happens, but he tells nobody
- **EventBridge** is the watchman: he reads along and compares with his list (the event pattern)
- **SNS** is the operator: he sends me the email
- If EventBridge is missing, everything is still in CloudTrail, but nobody gets told

## 2. Reading CloudTrail
- Event history shows the last 90 days of management events, for free
- Filter Read-only = false shows only changes. Get, List and Describe only read, Put, Create, Delete and Attach change something
- What I check in a login: userName, eventTime, sourceIPAddress, MFAUsed, Success or Failure
- eventTime ends with Z, that means UTC. India is 5 hours 30 minutes later
- Root logins are always recorded in us-east-1

## 3. Alarm 1: root login
    {
      "source": ["aws.signin"],
      "detail-type": ["AWS Console Sign In via CloudTrail"],
      "detail": { "userIdentity": { "type": ["Root"] } }
    }
- Tested: login as my admin user = no mail, login as root = mail
- Why every root login: an attacker could sit in the same office with the same IP, and root is almost never used

## 4. Breaking it in the EventBridge Sandbox
- "root" with a small r: no match, the alarm would never ring
- "aws.iam" instead of "aws.signin": no match
- Without the detail part: it matches every login, also normal users
- Fewer conditions = it rings more often
- "JSON is valid" does not mean that the alarm works. Always test

## 5. Alarm 2: permission changes (built alone)
- source aws.iam, detail-type "AWS API Call via CloudTrail", a list of event names
- Attach: AttachUserPolicy, AttachRolePolicy, AttachGroupPolicy
- Inline: PutUserPolicy, PutRolePolicy, PutGroupPolicy
- Groups: AddUserToGroup, RemoveUserFromGroup
- Others: CreateAccessKey, DetachUserPolicy, DeleteUserPermissionsBoundary
- First version had no AddUserToGroup. An attacker could just join the admin group and nobody would know
- Taking rights away can be an attack too: if a group or policy contains a Deny, removing it gives more rights

## 6. Alarm 3: public bucket (built alone)
- PutBucketPublicAccessBlock, DeleteBucketPublicAccessBlock, PutBucketPolicy, PutBucketAcl
- The CLI command is put-public-access-block, but CloudTrail calls it PutBucketPublicAccessBlock. Do not guess the name, look it up in CloudTrail
- It rings when the protection is switched off and also when it is switched on. The difference is true or false in requestParameters
- Deleting the bucket does not ring, it is not on the list

## 7. My first false positive
- While I created alarm 3, alarm 2 sent me a mail: AttachRolePolicy
- EventBridge had created a role in the background, so that it can send to SNS
- I compared the time and the user: it was me, with MFA. Expected, closed

## Mistakes
- Typo AttachrRolePolicy: valid JSON, but it would have stayed silent for roles
- PutUserPolicy was in the list twice and PutGroupPolicy was missing. Now I write one name per line and count them
- Forgot the first { when I copied the event into the Sandbox

## Next
- Ring only when public access is really opened (false)
- The same alarms with metric filters
