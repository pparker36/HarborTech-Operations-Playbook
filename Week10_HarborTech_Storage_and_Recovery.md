# Week 10: HarborTech Storage and Recovery Investigation

**Course:** CPSC 4584 – Special Topics in Information Security  
**Ticket:** TKT-2026-0010  
**Client:** Bright Path Community Services  
**Environment:** AWS Academy Learner Lab, AWS CloudShell  
**Region:** `us-east-1`  
**Status:** Practice investigation completed; production changes not made

## Ticket Summary

Bright Path had an EC2 application disk whose newest documented snapshot was **19 days old**, even though they could only afford to lose **24 hours of data**. The Linux servers also needed to work with the same files, uploaded documents needed object storage, and older records needed to be kept for **seven years**. My job was to try out the AWS storage tools in the learner lab and figure out what would make sense for the client.

The 19-day-old snapshot was **client ticket information**, not a snapshot I found in my student AWS account. I only worked with my own practice resources.

## 1. AWS Environment Verification

I used CloudShell to check which AWS identity, CLI version, and Region I was working with.

```bash
aws sts get-caller-identity
aws --version
aws configure get region
```

If the Region setting is blank, these commands can help check it:

```bash
aws configure list
echo "$AWS_DEFAULT_REGION"
```

I used **`us-east-1`** for the practice resources. The identity check matters because I want to make sure I'm using the correct account and role before touching anything. I'm leaving account numbers, credentials, and tokens out of this public write-up.

## 2. EBS Volume Investigation

First I checked the Availability Zones, then I made a small 1 GiB `gp3` volume in `us-east-1a`.

```bash
aws ec2 describe-availability-zones --region us-east-1

aws ec2 create-volume \
  --availability-zone us-east-1a \
  --size 1 \
  --volume-type gp3 \
  --tag-specifications 'ResourceType=volume,Tags=[{Key=Purpose,Value=IT458Week10}]' \
  --region us-east-1

aws ec2 describe-volumes \
  --volume-ids vol-0159d2d891aa244bb \
  --region us-east-1
```

**What I actually saw:**

```text
Availability Zone: us-east-1a (available)
Volume ID: vol-0159d2d891aa244bb
Type: gp3
Size: 1 GiB
State: available
Attachments: []
Encrypted: false
```

I also accidentally created a second practice volume: `vol-0286998ce108f787c`. Both volumes were later checked and showed `available` with no attachments.

**My take:** EBS makes sense for an EC2 application disk. My test volume was just a small, unattached practice drive, though, not the client's actual disk. Picking the wrong volume ID could mean backing up the wrong data or delaying a recovery.

## 3. EBS Snapshot and Recovery

I created a snapshot of my first practice volume and checked on it until AWS finished.

```bash
aws ec2 create-snapshot \
  --volume-id vol-0159d2d891aa244bb \
  --description "IT458 Week10 practice" \
  --tag-specifications 'ResourceType=snapshot,Tags=[{Key=Purpose,Value=IT458Week10}]' \
  --region us-east-1

aws ec2 describe-snapshots \
  --snapshot-ids snap-0f07e9d8e6468b67e \
  --region us-east-1
```

**What I actually saw:**

```text
Snapshot ID: snap-0f07e9d8e6468b67e
Source volume: vol-0159d2d891aa244bb
Initial state: pending (0%)
Later state: pending (99%)
Final state: completed (100%)
Volume size: 1 GiB
FullSnapshotSizeInBytes: 0
Encrypted: false
```

The snapshot finished, so AWS made a recovery point for my practice volume. **I did not do a restore test.** Also, one successful snapshot doesn't prove the client meets its 24-hour recovery-point requirement. We would need to check the real backup schedule, snapshot history, and ability to restore.

## 4. S3 Object Storage

Next I created my own S3 bucket, made a little text file, uploaded it, and checked the object's details.

```bash
aws s3api create-bucket \
  --bucket it458-week10-parker-20261111 \
  --region us-east-1

printf 'IT458 Week10 practice\n' > week10-sample.txt

aws s3 cp week10-sample.txt \
  s3://it458-week10-parker-20261111/week10-sample.txt \
  --region us-east-1

aws s3api head-object \
  --bucket it458-week10-parker-20261111 \
  --key week10-sample.txt \
  --region us-east-1
```

**Actual evidence:**

```text
Bucket: it458-week10-parker-20261111
Object key: week10-sample.txt
Upload: successful
ContentLength: 22
ContentType: text/plain
ServerSideEncryption: AES256
```

S3 let me upload and inspect a file without attaching a drive to EC2. That makes it a better fit for uploaded documents, while EBS works more like a disk for an instance. The object metadata showed server-side encryption, but I didn't test the client's access permissions.

## 5. S3 Versioning and Lifecycle

I checked versioning on my practice bucket, enabled it, and checked again.

```bash
aws s3api get-bucket-versioning \
  --bucket it458-week10-parker-20261111 \
  --region us-east-1

aws s3api put-bucket-versioning \
  --bucket it458-week10-parker-20261111 \
  --versioning-configuration Status=Enabled \
  --region us-east-1

aws s3api get-bucket-versioning \
  --bucket it458-week10-parker-20261111 \
  --region us-east-1
```

The first check returned no versioning status. The later check returned:

```json
{
    "Status": "Enabled"
}
```

I also wrote a **proposed** lifecycle policy to move objects under `practice/` to S3 Glacier Flexible Retrieval after 90 days:

```json
{
  "Rules": [
    {
      "ID": "PracticeTransitionAfter90Days",
      "Status": "Enabled",
      "Filter": {
        "Prefix": "practice/"
      },
      "Transitions": [
        {
          "Days": 90,
          "StorageClass": "GLACIER"
        }
      ]
    }
  ]
}
```

I saved this as `lifecycle-proposal.json` and validated it:

```bash
python3 -m json.tool lifecycle-proposal.json

aws s3api get-bucket-lifecycle-configuration \
  --bucket it458-week10-parker-20261111 \
  --region us-east-1
```

The JSON validation worked. AWS returned:

```text
An error occurred (NoSuchLifecycleConfiguration) when calling the
GetBucketLifecycleConfiguration operation: The lifecycle configuration does not exist
```

That makes sense because **I never applied the lifecycle policy**. Versioning was enabled, but the transition rule was only a proposal. I also did **not** set an expiration rule. Before setting any delete or retention rules, HarborTech needs to confirm the client's seven-year requirement so records aren't removed too early. The proposed 90-day transition alone does not enforce seven-year retention.

## 6. HarborTech Storage Recommendation

Here's what I would recommend based on the ticket and what I tested:

| Client need | Storage choice | Why |
|---|---|---|
| EC2 application disk | **Amazon EBS** | Block storage for the application disk, with scheduled snapshots and restore testing |
| Files shared by Linux servers | **Amazon EFS** | Multiple Linux instances can work with the same shared file system |
| Uploaded documents | **Amazon S3** | Object storage that supports encryption, access controls, and versioning |
| Records kept for seven years | **Amazon S3 with approved retention and lifecycle settings** | Can keep records for the required period and move less-used data to lower-cost storage when appropriate |

I directly tested **EBS, snapshots, S3, and versioning**, but I **did not create or test EFS**. EFS is a recommendation based on the client's shared-file need, not something I verified in this lab.

I would also want the team to check the real snapshot schedule and test recovery before saying the 24-hour requirement is met. The ticket says the newest documented snapshot is already 19 days old, so that needs attention. For old records, I'd check retrieval-time needs, cost, and the seven-year policy before moving them to colder storage. Any production changes should be approved by the right client and operations teams first.

## 7. Resource Cleanup

Once I had my evidence, I removed the practice resources I made. Because I enabled bucket versioning, I checked the versions first.

```bash
aws s3api list-object-versions \
  --bucket it458-week10-parker-20261111 \
  --region us-east-1
```

The object `week10-sample.txt` had `VersionId: null`, since it was uploaded before versioning was enabled. I deleted that exact version, then checked the bucket again.

```bash
aws s3api delete-object \
  --bucket it458-week10-parker-20261111 \
  --key week10-sample.txt \
  --version-id null \
  --region us-east-1

aws s3api list-object-versions \
  --bucket it458-week10-parker-20261111 \
  --region us-east-1

aws s3api delete-bucket \
  --bucket it458-week10-parker-20261111 \
  --region us-east-1

aws s3api head-bucket \
  --bucket it458-week10-parker-20261111 \
  --region us-east-1
```

**Cleanup evidence:**

```text
Delete object response: {"VersionId": "null"}
List versions afterward: no Versions or DeleteMarkers returned
HeadBucket afterward: 404 Not Found
```

I checked that both of my volumes were `available` and unattached, then deleted the volumes and snapshot.

```bash
aws ec2 describe-volumes \
  --volume-ids vol-0159d2d891aa244bb vol-0286998ce108f787c \
  --query 'Volumes[*].[VolumeId,State,Attachments]' \
  --region us-east-1

aws ec2 delete-volume --volume-id vol-0159d2d891aa244bb --region us-east-1
aws ec2 delete-volume --volume-id vol-0286998ce108f787c --region us-east-1
aws ec2 delete-snapshot --snapshot-id snap-0f07e9d8e6468b67e --region us-east-1

aws ec2 describe-volumes \
  --volume-ids vol-0159d2d891aa244bb vol-0286998ce108f787c \
  --region us-east-1
```

The combined volume check afterward returned `InvalidVolume.NotFound` for the **first volume**. Both deletion commands and the snapshot deletion command returned no error. I reported that the rest of the cleanup was done, but the individual final verification outputs for the **second volume and snapshot** aren't included in this write-up, so I'm not treating those as separately verified here.

I also made a small typo during cleanup (`ws` instead of `aws`), got `command not found`, and then ran the right command. That typo didn't change anything in AWS.

## Escalation and Approval Notes

- **Recovery:** Ask the storage/backup team to verify the client's real snapshot history, set an approved backup schedule, and test a restore. A completed practice snapshot doesn't prove the 24-hour requirement.
- **Retention:** Get the client's retention and compliance requirements confirmed before any expiration rule, Glacier transition, or deletion is put into production.
- **Migration:** Check how quickly older data needs to be retrieved, who needs access to it, and the costs before moving files between storage classes or services.
- **Security:** Review encryption and access controls for production. My practice EBS volume and snapshot showed `Encrypted: false`, so that setup shouldn't just be copied into production.
- **Ownership:** Only the authorized operations/incident teams should approve and make changes to client resources. My lab work was limited to my own disposable resources.

## Lessons Learned

This lab helped me understand the difference between storing a file in S3 and using an EBS disk. I also learned that just seeing a snapshot say **completed** doesn't tell us if the client's actual backup plan is good enough. Versioning can help protect older copies, but it doesn't automatically handle a seven-year retention rule either. And with cleanup, I learned it's worth checking after deleting things instead of just assuming they're gone.

---

**Scope reminder:** All IDs above refer to disposable student lab resources, not client production resources. No credentials, tokens, or AWS account number are included.
