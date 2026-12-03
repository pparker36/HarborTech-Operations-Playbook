# Week 13 – CloudFormation and Infrastructure as Code

## Overview

This week, I learned how CloudFormation can create and manage AWS resources using a YAML template. I also practiced troubleshooting a failed deployment and fixing the issue in the source template.

## Initial Deployment

I created a stack called `Lab` in `us-east-1`. All eight resources were created successfully, and the stack reached `CREATE_COMPLETE` at 20:34:21 on December 2, 2026 (UTC-06:00). The VPC was the first resource to finish at 20:34:05.

## Failure Evidence and Root Cause

I created a stack called `Lab-Broken` and intentionally changed the security group's CIDR address from `0.0.0.0/0` to `999.0.0.0/0`. The `AppSecurityGroup` resource reached `CREATE_FAILED` at 20:54:51. The error message included: `CIDR block 999.0.0.0/0 is malformed`.

CloudFormation marked the security group as the likely root cause. I traced the issue to the `CidrIp` property under `AppSecurityGroup` in the YAML template. Other resource creation operations were cancelled, and the stack began rolling back.

## Correction and Verification

I changed the CIDR address back to `0.0.0.0/0` and uploaded the corrected template to CloudFormation using a new stack called `Lab-Corrected`. The `AppSecurityGroup` reached `CREATE_COMPLETE` at 21:00:41, and the entire stack reached `CREATE_COMPLETE` at 21:00:48. All eight resources were created successfully, which confirmed that the correction worked in my lab.

Fixing the template instead of changing only the live resource is important because the incorrect value could cause the same problem during future deployments.

## Cleanup

After I finished testing, I deleted all three stacks (`Lab`, `Lab-Broken`, and `Lab-Corrected`) through CloudFormation. I checked the deleted stacks list and confirmed that all three reached `DELETE_COMPLETE`. This helped make sure the resources managed by the stacks were cleaned up and would not cause unnecessary costs.

## Limits of My Authority

I worked within my AWS Academy lab environment. I did not make changes to actual client accounts or production environments. My successful deployment verifies the correction in my lab, not across all 20 client accounts.

## Connection to Virtualization

CloudFormation makes it easier to deploy virtual resources, such as VPCs, subnets, and EC2 instances, without configuring everything manually. Using a reusable template can help keep deployments consistent across multiple AWS accounts.

## Connecting Week 12 Governance to Week 13

In Week 12, I created a small EC2 instance called `ht-w12-review-PP` and applied five tags. I verified the tags in the EC2 console. I also stopped the instance to reduce compute costs and confirmed that its 8 GiB EBS volume was still in use.

I would carry these governance rules into future CloudFormation templates:

| Governance rule | CloudFormation element |
| --- | --- |
| Owner | `Tags` property to identify the person or team that owns the resource. |
| Environment | `Tags` property and a parameter with allowed values such as Development, Testing, or Production. |
| Purpose | `Tags` property to explain what the resource is used for. |
| LifecycleOwner | `Tags` property to identify who is responsible for maintaining or removing the resource. |
| Name | `Tags` property to give each resource a clear and consistent name. |

I would also use a parameter with `AllowedValues` to limit EC2 instance types as a cost-control measure, similar to how I selected a small `t3.micro` instance in Week 12. These are proposed template improvements, not changes I tested in my Week 13 deployment.

## Making Deployments Repeatable Across 20 Accounts

Using the same CloudFormation template would make it easier to keep resource settings, names, and tags consistent across all 20 accounts. It would save time and reduce mistakes compared to setting everything up by hand.

A template cannot guarantee that every account has the right IAM permissions, service quotas, or available resources. I would test the template in one account first, check permissions and limits, and then use CloudFormation StackSets to deploy to the remaining accounts. I would monitor the deployment results and investigate any failures before making more changes.

The tags also help administrators understand who is responsible for lifecycle decisions, but they do not prove that a resource is unused or automatically stop it. I would still check with the resource owner before making changes and verify the results afterward. I did not test a deployment across 20 accounts in my lab.

## What I Learned

I learned that one incorrect value in a template can cause an entire deployment to fail. I also learned how to use stack events to find the root cause and verify a correction. Templates help reduce manual mistakes, but permissions and service limits still need to be checked before deploying across multiple accounts.
