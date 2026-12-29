# Project 2 - Secure VPC

I built my own private network inside AWS, where I control how things talk to each other. I separated what must be reachable from what nobody outside should reach, and then I looked at the logs to see who was knocking.

## What is in it

- **VPC** 10.0.0.0/16
- **Public subnet** 10.0.1.0/24, for things that must be reachable, for example a website
- **Private subnet** 10.0.2.0/24, for things nobody outside should reach, for example a database
- **Two route tables**, one for each subnet
- **Internet gateway** attached to the VPC
- **NACL and security group** as two layers of protection
- **S3 gateway endpoint**, so traffic to S3 does not go over the internet
- **VPC Flow Logs** in CloudWatch

## How it works

    Internet
      -> internet gateway
      -> public route table (0.0.0.0/0 to the internet gateway)
      -> NACL, the gate of the subnet
      -> security group, the door of the server
      -> server

    Private subnet: only the local route, no way in from the internet

## Security decisions

- **Two layers.** The NACL is the gate of the whole subnet. The security group is the door of one server. If I make a mistake in one, the other can still protect me
- **NACL is stateless.** It does not remember a connection, so I need rules for both directions, also for the reply ports 1024-65535
- **Security group is stateful.** If a request is allowed in, the reply is allowed out automatically
- **SSH only from my own IP address**, not from everywhere
- **Gateway endpoint for S3.** It is free, and the traffic to S3 stays off the internet

## What I found in the flow logs

I searched the flow logs with CloudWatch Logs Insights and found **1,643 rejected connections**. Many of them looked like bots that scan the internet all day. The ports they tried most were 443, 123, 23 and 22.

**What I learned:** every public IP address gets scanned. That is why a port that is not needed must stay closed.

## What went wrong

- **The route to the internet gateway was missing.** The gateway was attached to the VPC, but no traffic got through. This happened to me more than once, and now I find it on my own
- **I associated the wrong subnet with the public route table.** There was no error message, it just did not work. I needed help to find it
- **SSH suddenly timed out.** My internet connection had a new IP address, and the rule still had the old one. I updated the rule. Today I use Session Manager, so I do not need port 22 at all

## My checklist when a connection fails

1. Is the route there? 0.0.0.0/0 to the internet gateway
2. Is the right subnet associated with this route table?
3. Does the security group allow the port and my current IP?
4. Does the NACL allow both directions?

## I also tried

- **VPC peering:** connected two VPCs. It needs routes in both directions
- **Building it a second time on my own:** I missed the internet route, found it and fixed it

## What I would do better

- Put a real server in the private subnet and test that it cannot be reached
- Get an alert when the rejected connections suddenly go up
- Build it with Terraform

## Services used

VPC, EC2, CloudWatch, S3, Systems Manager
