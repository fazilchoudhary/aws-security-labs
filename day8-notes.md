# Day 8 Notes - Root Key Fix, Policy Evaluation, First Python

## 1. I found that my CLI was running as root
- aws sts get-caller-identity shows who I am. It showed root
- Why it is bad: root can do everything and normal IAM policies cannot limit it. If that key leaks, the whole account is gone

### How I fixed it
1. Created fazil-admin with AdministratorAccess and MFA
2. Created an access key for it and ran aws configure
3. Checked get-caller-identity: now shows user/fazil-admin
4. Deactivated the root key, did not delete it yet
5. Tested everything: identity, listing buckets, upload, alert email
6. Deleted the root key
7. Verified: AccountAccessKeysPresent = 0
- Rule for changing keys: find, replace, test, deactivate, delete
- Deactivate first, because it can be undone. Delete cannot

### Other key cleanup
- Found and deleted a forgotten key on a test user, over 100 days old
- Deleted key files from Downloads and Desktop
- Moved SSH keys to the .ssh folder

## 2. How AWS decides
1. Is there a Deny that matches? Then explicitDeny, stop
2. Is there an Allow that matches? Then allowed
3. Nothing matches? Then implicitDeny
- A statement only counts if action, resource AND condition all match
- Not denied does not mean allowed

## 3. Policy 4 fixed: only from my IP
- Old version: Allow with IpAddress. It blocked nobody, because another policy allowed the same action from anywhere
- New version: Allow, plus Deny with NotIpAddress for my IP
- Meaning: if you are NOT at this IP, you are denied, whatever other policies say
- Simulator: my IP = allowed, another IP = explicitDeny
- Removed IAMFullAccess from the test user, because he could have removed his own Deny

## 4. Lambda: my first own change
- Added print(json.dumps(event)) to see the full event in CloudWatch Logs
- Added the uploader's IP address to the alert email
- Bug: I wrote json.dump, it gave a TypeError. json.dump writes to a file, json.dumps gives text
- Lambda tried 3 times (1 try and 2 retries), then the event was lost
- Lesson: silence is not safe. A broken Lambda sends no alert

## 5. Python basics
- Variables, strings, integers, True and False
- Lists: the index starts at 0, [-1] is the last one, len() counts
- Dictionaries: a label and a value, like a cupboard with drawers
- if and else
- = saves a value, == compares
- Read errors from the bottom up: SyntaxError, NameError, IndexError, KeyError, TypeError
