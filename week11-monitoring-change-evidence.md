# Week 11: Monitoring and Change Evidence

## HarborTech Ticket Summary

For ticket **TKT-2026-0011**, Riverside Goods said their website was running slower after a change that nobody remembered making. The web tier Auto Scaling group also didn't match its approved capacity anymore. My job was to look through the monitoring and change records to figure out what happened, instead of just guessing who caused it.

## Client Impact

When a website slows down, customers might have trouble using it, and the support team has to figure out what went wrong. If monitoring is missing or an alarm comes too late, an issue can go unnoticed longer. Changes that weren't approved can also cause security or availability problems. Without good audit records, it gets harder to tell what changed and who or what might have done it.

## AWS Services Involved

- **Amazon CloudWatch:** Used to watch the website's performance.
- **CloudWatch Metrics:** Showed the target response time going up.
- **CloudWatch Logs:** Showed a warning about a slow upstream response and only one healthy target.
- **CloudWatch Alarms:** Reported when the response time went over the set limit.
- **AWS CloudTrail:** Recorded the Auto Scaling API change and the role session involved.
- **AWS Config:** Showed the Auto Scaling group's settings before and after the change.
- **Amazon Athena:** A service that can be used to query log data, but I didn't have Athena query results in this evidence packet.

## Virtualization Connection

AWS resources are virtual and can be changed through the console, an API, or automation instead of someone physically touching a server. That makes monitoring and audit records important. CloudWatch helps show how resources are running, while CloudTrail and AWS Config help show what actions happened and what settings changed.

## Evidence Reviewed

I reviewed the five records in the HarborTech evidence packet:

| Time | Source | What it showed |
| --- | --- | --- |
| 14:05:12 | CloudTrail | An `UpdateAutoScalingGroup` call from an assumed role session requested desired capacity `1` and max size `1`. |
| 14:06:03 | AWS Config | The Auto Scaling group's desired capacity changed from `3` to `1`, and max size changed from `4` to `1`. |
| 14:07:00 | CloudWatch Metric | Target response time increased from `0.3` seconds to `2.4` seconds. |
| 14:07:30 | CloudWatch Logs | A warning reported an upstream response around `2.38` seconds and only `1` healthy target. |
| 14:09:00 | CloudWatch Alarm | The latency alarm changed from `OK` to `ALARM` after response time went above `1` second for two datapoints. |

The packet said there was **no approved change request** on file for that time. It also only showed management events for CloudTrail, so it wasn't a complete picture of every possible action.

## AWS CloudShell Commands Used in the Week 11 Practice Lab

These commands are from the separate **Evidence on Demand** hands-on lab. They show the AWS services I practiced with, but they are **not** commands that directly collected the five records in the Riverside Goods incident packet. I left out the command outputs.

### Security Group Practice

```bash
REGION="us-east-1"
GROUP_NAME="rg-web-sg-PP"

VPC_ID=$(aws ec2 describe-vpcs \
  --region "$REGION" \
  --filters "Name=isDefault,Values=true" \
  --query "Vpcs[0].VpcId" \
  --output text)

SG_ID=$(aws ec2 create-security-group \
  --region "$REGION" \
  --group-name "$GROUP_NAME" \
  --description "Riverside Goods firewall practice" \
  --vpc-id "$VPC_ID" \
  --query "GroupId" \
  --output text)

aws ec2 authorize-security-group-ingress \
  --region "$REGION" \
  --group-id "$SG_ID" \
  --protocol tcp \
  --port 8080 \
  --cidr 203.0.113.0/24

aws ec2 describe-security-groups \
  --region "$REGION" \
  --group-ids "$SG_ID" \
  --query "SecurityGroups[*].{GroupID:GroupId,GroupName:GroupName,InboundRules:IpPermissions}" \
  --output json
```

### CloudWatch Alarm Checks

```bash
aws cloudwatch describe-alarms \
  --alarm-names rg-web-cpu-high-PP \
  --region us-east-1

aws cloudwatch describe-alarm-history \
  --alarm-name rg-web-cpu-high-PP \
  --region us-east-1
```

I also practiced creating a CloudWatch metric alarm and testing its alarm state. The exact creation settings and test arguments are not reproduced here.

### CloudTrail and AWS Config Checks

```bash
aws cloudtrail lookup-events \
  --region us-east-1 \
  --lookup-attributes AttributeKey=EventName,AttributeValue=AuthorizeSecurityGroupIngress

aws configservice describe-configuration-recorders \
  --region us-east-1

aws configservice describe-configuration-recorder-status \
  --region us-east-1
```

### Cleanup and Verification

```bash
bash cleanup.sh

aws ec2 describe-security-groups \
  --region us-east-1 \
  --filters Name=group-name,Values=rg-web-sg-PP

aws cloudwatch describe-alarms \
  --region us-east-1 \
  --alarm-names rg-web-cpu-high-PP
```

The cleanup script removed the practice security group and alarm. I checked afterward that they were no longer present.

## Operational Analysis

The change happened around **14:05–14:06**, and the performance problem showed up around **14:07–14:09**. CloudTrail shows the Auto Scaling update request first, then AWS Config confirms that the group's capacity settings really changed. After that, the response time went up, the logs showed one healthy target, and the alarm went off.

From what I can see, the capacity change is the most likely reason the website slowed down because the timing lines up. The records support that the configuration changed before the slowdown, but they don't prove everything about why it happened. One thing we still don't know is whether a person or an automated process used that role session. We also can't say for sure who approved or started it just from the session name.

## Recommendation

I would have the team check whether the Auto Scaling change was actually supposed to happen and keep watching the website's response time and alarms. Since the settings dropped so much, I would also ask an engineer to review whether they should be changed back to the approved values. I wouldn't change production settings myself without approval.

## Escalation Notes

I would escalate this to the cloud operations team or the appropriate engineer because the website was affected and there wasn't an approved change request on file. The role session should be looked into more, but I wouldn't accuse a specific person just based on the CloudTrail event. Any production rollback or security action should go through the right approval process.

## Lessons Learned

This week showed me why it's important to compare different kinds of evidence instead of relying on just one alarm or log. CloudWatch helped show **when** the website got slower, CloudTrail showed the **API action**, and AWS Config showed the **actual settings change**. Putting the times together helped me understand what most likely happened without acting like every detail was already proven.

## Professional Vocabulary

| Term | What it means to me |
| --- | --- |
| **Monitoring** | Keeping an eye on systems to see if they're working right. |
| **Metric** | A number that shows something about performance, like response time. |
| **Log** | A record of what a system or application reported. |
| **Alarm** | A warning that goes off when a metric reaches a set limit. |
| **CloudWatch** | AWS's service for checking metrics, logs, and alarms. |
| **CloudTrail** | A service that records AWS account and API activity. |
| **AWS Config** | A service that tracks AWS resource settings and how they change. |
| **Audit Trail** | A record that helps show what actions happened and when. |
| **Configuration History** | The record of a resource's settings over time. |
| **Incident Timeline** | Events put in time order so the issue is easier to follow. |
| **Evidence Correlation** | Comparing records from different places to see how they connect. |
