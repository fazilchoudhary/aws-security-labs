# Project 1 - Secure AWS Environment with Upload Alerts

I built a small AWS environment by hand and wanted it to be secure from the start. I reach the server without SSH, the files are private and encrypted, and I get an email when someone uploads a suspicious file, for example an .exe.

## What is in it

- **VPC** with one public and one private subnet, each with its own route table
- **Internet gateway** attached to the VPC
- **EC2 server** that I reach with Session Manager, without SSH
- **S3 bucket** with Block Public Access and encryption
- **Lambda** function that checks every uploaded file
- **SNS** topic that sends the alert by email
- **Parameter Store** for the SNS topic address, so it is not written in the code

## How the alert works

    File uploaded to S3
      -> S3 starts the Lambda function
      -> Lambda checks the file extension
      -> risky (.exe, .zip, .tar, .sh, .bat, .ps1): email through SNS
      -> normal: only written to the CloudWatch log

The email shows the bucket, file name, size, time and the IP address of the uploader.

## Security decisions

- **Session Manager instead of SSH.** It needs no open inbound port, and there is no SSH key that could get lost
- **Private bucket and encryption are two different things.** Block Public Access and IAM decide who gets in. Encryption protects the data itself
- **No NAT gateway.** It costs money every hour and this is a free-tier lab. That is why the server was in the public subnet
- **Deleted after testing.** The server only existed while I needed it

## What went wrong

**First version (wrong):** two subnets, but only one route table for both. When I added the route to the internet gateway for the public subnet, the private subnet got it too and became public. There was no error message.

**Now (fixed):** two subnets, two route tables. The public one has the route to the internet gateway. The private one only has the local route.

**What I learned:** the name "private" does not make a subnet private. The route table does.

## How I tested it

- Uploaded a fake .exe file: the email arrived
- Uploaded a normal .txt file: no email, only a log entry
- Once an email seemed to be missing. I checked S3, the Lambda log, the code, the SNS topic and the subscription one by one. All were fine, my mail app was just not loading new mails

## Update: an alarm for the alarm

If the Lambda crashes, no alert is sent and everything looks fine. So I added a CloudWatch alarm on Lambda errors. It sends me an email after a single error.

I tested it by sending the Lambda an event it cannot read. The test found a real problem: **the function timed out after 3 seconds.** That is the default limit, and after a longer break the Lambda needs almost that long just to start. A real alert could have been lost. I raised the timeout to 15 seconds and tested both cases again.

## What I would do better

- Move the server to the private subnet and use a NAT gateway or VPC endpoints
- Scan the content of the file. My Lambda only checks the name, so a renamed file would get through
- Build it with Terraform instead of clicking it together

## Services used

VPC, EC2, Systems Manager, S3, KMS, Lambda, SNS, CloudWatch, IAM
