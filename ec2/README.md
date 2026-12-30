# Amazon Elastic Compute Cloud (EC2)

## On this page

- [What it is](#what-it-is)
- [Why it matters](#why-it-matters)
- [Main use cases](#main-use-cases)
- [How EC2 and EBS work together](#how-ec2-and-ebs-work-together)
- [Key takeaways](#key-takeaways)
- [Further reading](#further-reading)

## What it is

Amazon EC2 provides resizable virtual server instances in AWS. You choose instance types, operating system images, storage, and networking to fit a workload.

## Why it matters

EC2 provides flexible compute capacity without purchasing and maintaining physical servers. Instance families and sizes let you match compute, memory, storage, and network capacity to application needs.

## Main use cases

- Run web applications, APIs, and application servers.
- Host batch jobs, development environments, and custom software.
- Scale fleets of instances to meet changing demand.
- Store operating systems and application data on storage attached to an instance.

## How EC2 and EBS work together

EC2 is the virtual server that provides compute, memory, and networking. Amazon EBS (Elastic Block Store) provides block storage volumes that you attach to an EC2 instance, much like connecting a hard drive to a computer. The instance runs your software; the volume stores its operating system or data.

EBS is a separate AWS resource with its own lifecycle. An EBS volume can remain after an instance stops, and it can be detached and attached to another instance in the same Availability Zone. Whether a volume is deleted when an instance is terminated depends on its delete-on-termination setting.

### What an EBS volume is

An EBS volume is a raw block storage device. Before using a new data volume to store files, format it with a file system (such as ext4 or NTFS) and mount it on the instance.

- By default, a volume is attached to one EC2 instance at a time. Multi-Attach is available for certain volume types.
- An EBS volume and the EC2 instance it attaches to must be in the same Availability Zone.
- EBS snapshots provide point-in-time backups of volumes. See [EBS snapshots and the Snapshot Recycle Bin](ebs-snapshots.md) for copying, recovery, and deletion protection.

## Key takeaways

- An EC2 instance runs in one Availability Zone.
- Instance type determines the available compute, memory, storage, and network characteristics.
- EC2 provides compute; EBS provides attachable block storage. They are separate resources with related but distinct lifecycles.
- Amazon EFS provides shared, elastic file storage that multiple Linux instances can mount across Availability Zones.

## Further reading

- [What is Amazon EC2?](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
