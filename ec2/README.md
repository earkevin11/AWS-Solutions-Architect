# Amazon Elastic Compute Cloud (EC2)

## What it is

Amazon EC2 provides resizable virtual server instances in AWS. You choose instance types, operating system images, storage, and networking to fit a workload.

## Why it matters

EC2 provides flexible compute capacity without purchasing and maintaining physical servers. Instance families and sizes let you match compute, memory, storage, and network capacity to application needs.

## Main use cases

- Run web applications, APIs, and application servers.
- Host batch jobs, development environments, and custom software.
- Scale fleets of instances to meet changing demand.
- Attach persistent block storage using Amazon EBS.

## Key takeaways

- An EC2 instance runs in one Availability Zone.
- Instance type determines the available compute, memory, storage, and network characteristics.
- EBS volumes are block storage resources attached to instances; EBS snapshots provide point-in-time backups.
- Amazon EFS provides shared, elastic file storage that multiple Linux instances can mount across Availability Zones.
- For EBS snapshot copying, recovery, and deletion protection, see [EBS snapshots and the Snapshot Recycle Bin](ebs-snapshots.md).

## Further reading

- [What is Amazon EC2?](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
