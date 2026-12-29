# Amazon Elastic Block Store (EBS)

## What it is

Amazon Elastic Block Store (EBS) provides persistent block storage volumes for EC2 instances. EBS volumes behave like network-attached block devices and retain data independently of instance lifecycle.

## Why it matters

EBS separates storage from compute, allowing a volume to be created, backed up, stopped from use, or attached to another compatible EC2 instance without losing its data. It supports databases and applications that need durable, low-latency block storage.

## Main use cases

- Store operating system, database, and application data.
- Persist data when an EC2 instance is stopped or terminated.
- Create, copy, encrypt, restore, and snapshot volumes.
- Expand or change storage capacity and performance as workload needs change.
- Move data between Availability Zones through a snapshot.

## Volume types

| Family | Best suited for |
| --- | --- |
| General Purpose SSD (`gp2`, `gp3`) | Balanced price and performance for many workloads |
| Provisioned IOPS SSD (`io1`, `io2`, `io2 Block Express`) | I/O-intensive databases and applications with defined IOPS requirements |
| Throughput Optimized HDD (`st1`) | Frequently accessed, throughput-intensive sequential workloads |
| Cold HDD (`sc1`) | Large, infrequently accessed workloads with the lowest HDD cost |

## Key takeaways

- EBS volumes are AZ-specific and must be attached to an instance in the same AZ.
- Instance store is ephemeral; EBS provides persistent block storage.
- Most EBS volumes persist after instance termination only when the delete-on-termination setting is disabled.
- Snapshots are regional and incremental.
- Copy a snapshot to another Region for cross-Region disaster recovery or migration.
- Use encryption and KMS policies to protect sensitive data, snapshots, and restored volumes.
- Choose SSD types for IOPS-sensitive transactional workloads and HDD types for throughput-heavy sequential workloads.
- See [EBS snapshots and the Snapshot Recycle Bin](../ebs-snapshots.md) for backup, recovery, and accidental-deletion protection.

## Exam-oriented notes

- Use **Provisioned IOPS SSD** when a workload requires a predictable high IOPS target.
- Use **Throughput Optimized HDD** for large sequential workloads such as streaming or data processing.
- Use **Cold HDD** for the least frequently accessed large datasets.
- EBS Multi-Attach is limited to specific compatible SSD volume types and supported EC2 instance configurations.

## Further reading

- [What is Amazon EBS?](https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html)
- [Amazon EBS volume types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html)
