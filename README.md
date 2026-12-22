# Least-Privilege Access on AWS (S3 + IAM)

A small hands-on lab: a private S3 bucket and an IAM user that can read only that bucket. I tested both what the user can do and what it cannot do.

## Goal

Apply the principle of least privilege: give an identity only the permissions it needs, then verify that everything else is denied.

## Setup

- **S3 bucket** with Block Public Access enabled, containing one test file
- **IAM policy** (`policy.json`) that allows listing the bucket and reading its objects
- **IAM user** `s3-reader-test` with only this policy attached
- **AWS CLI** in CloudShell, using a separate profile for the test user

Account hygiene: MFA on the main sign-in and a zero-spend budget alert.

## Policy

| Action | Scope | Why |
| --- | --- | --- |
| `s3:ListBucket`, `s3:GetBucketLocation` | The bucket | See which files exist |
| `s3:GetObject` | Objects in the bucket | Read the files |

Nothing else is allowed. IAM denies by default, so upload, delete and account-wide listing need no explicit deny rule here.

## Test results

| # | Test | Command | Expected | Result |
| --- | --- | --- | --- | --- |
| 1 | List files in the bucket | `aws s3 ls s3://<bucket>` | Allowed | Allowed |
| 2 | Read a file | `aws s3 cp s3://<bucket>/test.txt -` | Allowed | Allowed |
| 3 | Upload a file | `aws s3 cp deneme.txt s3://<bucket>/` | Denied | AccessDenied (`s3:PutObject`) |
| 4 | Delete a file | `aws s3 rm s3://<bucket>/test.txt` | Denied | AccessDenied (`s3:DeleteObject`) |
| 5 | List all buckets | `aws s3 ls` | Denied | AccessDenied (`s3:ListAllMyBuckets`) |

All commands were run with `--profile reader`.

Example output (account ID removed):

```text
An error occurred (AccessDenied) when calling the PutObject operation:
User: arn:aws:iam::<account-id>:user/s3-reader-test is not authorized to perform:
s3:PutObject ... because no identity-based policy allows the s3:PutObject action
```

## What I learned

- Bucket-level and object-level permissions use different ARNs: `arn:aws:s3:::bucket` and `arn:aws:s3:::bucket/*`.
- IAM denies any action that no policy allows.
- Testing the denied actions matters as much as testing the allowed ones.

## Limitations and next steps

- The test used a long-term access key, which was deleted afterwards. An IAM role with temporary credentials would be the better choice in a real system.
- Next: repeat the lab with an IAM role and review the activity in CloudTrail.
