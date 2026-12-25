# Day 10 Notes - Practice Day, Troubleshooting, Permission Boundaries

## 1. IAM practice: finding hidden access
- Created a test user with no policies and put him in s3-readonly-group
- list-attached-user-policies showed an empty list, but the simulator said reading S3 = allowed
- The access came from the group
- After removing him from the group: implicitDeny
- To see everything a user can do, check 3 places: his own policies, his inline policies, his groups
- Policies are attached and detached. Users are added to and removed from groups

## 2. S3 practice
- Did the 5 checks from memory: encryption, public access, versioning, policy, logging
- Uploading the same file name twice gives one file with two versions
- Deleting a file in a versioned bucket only adds a delete marker. The old versions are still there
- aws s3 rb failed with BucketNotEmpty, because the old versions were still inside
- The console Empty button removes all versions, then the bucket can be deleted
- Old versions still cost money
- Tip: "path does not exist" usually means a wrong file name. I made note.text and tried to upload note.txt

## 3. Python from an empty file
- Wrote a bucket encryption checker without a template: list, loop, if, else
- My usual mistakes: missing quotes around labels, true instead of True, = and == mixed up, wrong indentation

## 4. Troubleshooting: the alert email did not arrive
Checked every step, one by one:
1. Did S3 start the Lambda? Yes, the log showed the event
2. Did the code run? Yes, HIGH RISK in the log and no error
3. Does the code send the message? Yes, sns.publish is inside the if
4. Is the topic right? Yes, checked the value in Parameter Store
5. Am I subscribed? Yes, the subscription was confirmed
- The real cause: the Gmail app on my phone was not loading new mails. The alert was there on the laptop
- Lesson: check from another device first
- Normal files also start the Lambda, but only suspicious ones send an email
- Weak point of my Lambda: it only checks the file ending, not the content

## 5. Using a role in the console
- Switched to fazil-readonly-role with Switch role
- AWS showed me as assumed-role/fazil-readonly-role/fazil-admin, so the real user is still visible
- IAM was denied, because the role only has AmazonS3ReadOnlyAccess
- Group: permissions are added to yours. Role: permissions replace yours while you use it
- "no identity-based policy allows the action" in an error means implicit deny
- "with an explicit deny" in an error means explicit deny

## 6. Permission boundaries
- A boundary is the maximum a user or role can have. It gives no permissions, it only limits
- Think of a list and a wall. The action must be on the list AND inside the wall
- AdministratorAccess with an S3 read-only boundary can still only read S3
- A big boundary with no policies gives nothing

### What I tested
- Boundary AmazonS3ReadOnlyAccess on a user who also has CloudWatchReadOnlyAccess
- CloudWatch: implicitDeny, not allowed by the boundary
- Reading S3: allowed, on the list and inside the boundary
- Uploading to S3 would also be blocked, even though his own policy allows it

### Why companies use it
- Developers can create users and roles without making themselves admin
- Allow iam:CreateUser only if the new user gets the same boundary (condition key iam:PermissionsBoundary)
- Deny iam:DeleteUserPermissionsBoundary, so nobody can remove it

## 7. A policy from an empty file
- Task: an intern can list and open files in one bucket, but can never delete them
- Allow s3:ListBucket on the bucket and s3:GetObject on the files (/*)
- Deny s3:DeleteObject on the files
- Result: open = allowed, upload = implicitDeny, delete = explicitDeny
- If someone gives him more rights later, uploading could work, but deleting stays blocked
- Mistakes: missing quotes, arn:aws3 instead of arn:aws:s3, saved as a notebook instead of .json, Version line missing

## 8. A policy with my own IP is only an exercise
- My internet is a mobile hotspot, so my IP changes and can be shared with others
- Companies use a fixed office or VPN address for this
