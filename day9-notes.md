# Day 9 Notes - Testing Policies, Python Loops, Roles and Trust Policies

## 1. All 4 policies tested in the simulator
- Tool: aws iam simulate-principal-policy. It asks "could this user do this?" without doing it
- Policy 1: reading fazil-practice-1127 = allowed, reading another bucket = implicitDeny
- Policy 2: deleting a file = explicitDeny
- Policy 3: upload with AES256 = allowed, without = implicitDeny
- Policy 4: my IP = allowed, another IP = explicitDeny
- Rule: always test one that should work and one that should fail

### Hidden access I found
- I removed AmazonS3ReadOnlyAccess from the user, but reading was still allowed
- MatchedStatements in the simulator named the policy that allowed it
- It came from a group the user was in. After removing him from the group: implicitDeny
- Lesson: a user's permissions = his own policies + his groups' policies

### Policy 3 rewritten
- s3:content-length-range is not an IAM condition key. It only works in S3 POST policies
- New condition: StringEquals, s3:x-amz-server-side-encryption, AES256
- Meaning: uploads are only allowed if the request asks for AES256 encryption
- Without it the result is implicitDeny: the Allow does not match, and nobody says Deny

## 2. Python loops
- for name in buckets: does the same thing for every item in a list
- 0 spaces = outside the loop, 4 = inside the loop, 8 = inside the if
- Built an MFA checker: loop over users, alert if mfa is False, count them
- Counting: count = 0 before the loop, count = count + 1 inside the if, print after the loop
- My mistake: I compared with True, so it alerted on the safe users. No error, but the wrong answer
- Lesson: ask "which answer is the dangerous one?" and put that in the if

## 3. Roles and trust policies
- A role is like a company jacket. It has no password, and whoever wears it gets its permissions
- Permission policy = what the jacket opens
- Trust policy = who may wear it
- sts:AssumeRole = putting it on. You get temporary keys that expire by themselves
- Principal = who. "Service" for an AWS service, "AWS" for a user, role or account
- Never use "AWS": "*" in a trust policy

### What I did
- Read my Lambda role's trust policy: only lambda.amazonaws.com may use it
- Tried to assume it as admin: AccessDenied. Even an admin needs the trust policy to say yes
- An admin can edit a trust policy, so watch for UpdateAssumeRolePolicy in CloudTrail
- Wrote my own trust policy and created fazil-readonly-role with AmazonS3ReadOnlyAccess
- Error: "may only specify STS AssumeRole actions". I had written Assumerole, it must be AssumeRole

### Who is asking?
- When I run a command myself, AWS knows me from my access key
- When I ask about someone else (simulator), I type their ARN
- ARN order: arn:aws:service:region:account:thing
- user/ is a person, role/ is a role

## Next
- Use the role from the CLI and test it, then delete it
- Permission boundaries
