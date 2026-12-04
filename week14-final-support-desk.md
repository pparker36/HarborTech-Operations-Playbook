# Week 14 – Final Support Desk Simulation

## Ticket Information

- Client: Riverside Goods
- Ticket: TKT-2026-1403
- Affected system: Product catalog website
- Region: us-east-1
- Stack: ht-parker-final
- Defect area: Networking

## Client Issue

The client reported that the product catalog website had been deployed, but they could not find an address to access it. This was preventing the website from being handed over to the store managers.

## Troubleshooting

I deployed the original CloudFormation template and confirmed that the stack reached `CREATE_COMPLETE`. I then checked the EC2 instance, subnet, route table, and security group using the AWS CLI.

```bash
STACK=ht-parker-final
FILTER="Name=tag:aws:cloudformation:stack-name,Values=$STACK"
aws ec2 describe-instances --filters "$FILTER" \
  --query 'Reservations[].Instances[].{Id:InstanceId,Public:PublicIpAddress,Private:PrivateIpAddress,State:State.Name}'
aws ec2 describe-subnets --filters "$FILTER" \
  --query 'Subnets[].{Id:SubnetId,Cidr:CidrBlock,AutoPublicIp:MapPublicIpOnLaunch}'
```

The original instance was running, but its public IP returned `null`. The public subnet had automatic public IP assignment disabled. The route table had a default route to the internet gateway, and the security group allowed HTTP traffic on TCP port 80.

## Root Cause

The `MapPublicIpOnLaunch` property under the `PublicSubnet` resource was set to `false` instead of `true`. This prevented the web server from automatically receiving a public IP address at launch.

## Correction Applied

I corrected the CloudFormation template by changing the public subnet property:

```yaml
# Before
MapPublicIpOnLaunch: false

# After
MapPublicIpOnLaunch: true
```

I created and executed the `fix-public-ip` change set. The stack reached `UPDATE_COMPLETE`, and I confirmed that the public subnet setting changed to `true` while the private subnet remained `false`.

The existing EC2 instance still did not have a public IP address. I checked Systems Manager, but it returned an empty list. I then created the `recover-web-server` change set by renaming the web server logical ID to `WebServerRecovered` and updating its references in the template. This created a replacement instance in the corrected public subnet. The original instance was terminated.

## Verification

| Check | Before | After |
| --- | --- | --- |
| Public subnet automatic public IP assignment | false | true |
| Private subnet automatic public IP assignment | false | false |
| Web server public IP | null | Assigned |
| Web server state | running | running (replacement instance) |
| HTTP response | Not tested because no public IP was available | HTTP/1.1 200 OK |

I tested the replacement web server using `curl -I --max-time 10 http://<public-ip>/` and received the following response (excerpt):

```text
HTTP/1.1 200 OK
Server: Apache/2.4.71 (Amazon Linux)
```

I also retrieved the website content and received:

```text
HarborTech client site for Riverside Goods is healthy.
```

I checked the S3 bucket and confirmed that `catalog/catalog.txt` was present, all four public access block settings were enabled, and default encryption was set to `AES256`.

## Evidence

The evidence bundle is named `week14-evidence-parker.zip` and contains:

- `01-stack-outputs.json`
- `02-resource-inventory.txt`
- `03-defect-evidence.txt`
- `04-verification.txt`

## Cleanup and Authority

The lab stack must be deleted after the evidence has been saved. The S3 bucket must be emptied before deleting the stack. Cleanup has not yet been verified at the time of writing.

In a real production environment, I would not replace an EC2 instance or make changes to networking without approval. I would escalate the proposed changes to the cloud operations team or authorized administrator and follow the company's change management process.

## What I Learned

I learned that a successful CloudFormation deployment does not always mean the environment is working correctly. I also learned that enabling automatic public IP assignment on a subnet does not automatically give an existing EC2 instance a public IP. It is important to collect evidence before making changes, correct the template, and test the actual service afterward.
