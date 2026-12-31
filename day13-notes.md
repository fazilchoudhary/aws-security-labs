# Day 13 Notes - EventBridge from Zero, a Better Bucket Alarm, KMS Cleanup

## 1. EventBridge explained with letters
- Something happens in AWS = a letter is written (the event)
- source and detail-type are on the envelope: who is it from, and what kind of letter is it
- detail is the letter inside: what exactly happened
- The event pattern is my note: "bring me only letters like this"
- In the letter a value has no [ ]. In my note every value has [ ], because it is a list of what I accept
- { } opens a box, [ ] is what I accept
- What is not on the note does not matter. A note with only "source": ["aws.s3"] brings every S3 action

## 2. AND and OR
- Between the lines: AND, everything has to match
- Inside [ ]: OR, one value is enough
- $or: OR between different lines

## 3. Better alarm for public buckets
- Problem: my first alarm also rang when somebody made a bucket safer
- A condition on "false" in the same rule would have silenced the other event names, because those events do not have this field. So I made a second rule
- true = the block is on = safe. false = the block is off = dangerous
- First version checked only BlockPublicPolicy. With the CLI, an attacker could switch off only one of the other three
- Final version checks all four:

    "PublicAccessBlockConfiguration": {
      "$or": [
        { "BlockPublicAcls": [false] },
        { "IgnorePublicAcls": [false] },
        { "BlockPublicPolicy": [false] },
        { "RestrictPublicBuckets": [false] }
      ]
    }

- Tested like an attacker: created an empty bucket with the CLI, switched off only BlockPublicAcls, and the mail came
- I created the new rule before I changed the old one, so the account was never without an alarm

## 4. Alarm for deleted buckets
- Added DeleteBucket to the first bucket rule and tested it by deleting an old practice bucket
- This alarm comes late: a bucket must be empty before it can be deleted, so the files are already gone
- The alarm tells me it happened. Versioning gets the files back

## 5. Deleting a KMS key safely
1. Look what still uses it: Parameter Store, CloudTrail trail, SNS topic, EBS volumes, S3 buckets
2. Move what still needs it: one SecureString parameter, now encrypted with aws/ssm
3. Schedule the deletion with a waiting period of 30 days. The key stops working right away, but I can still cancel
4. Only after that it is really gone, and everything encrypted with it could never be read again
- "Last used" on the key page also helps: my second key was never used at all

## Mistakes
- Forgot the [ ] around two values
- Wrote publicAccessBlockConfiguration with a small p. The JSON was valid, but the alarm would never have rung. Always copy names from a real event
- Pasted the pattern into the field for the sample event
- An alarm that never rings passes every "should not ring" test. I always need one test where it has to ring

## Next
- Metric filters and alarms
- Python functions
