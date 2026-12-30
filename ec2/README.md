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

## Amazon EBS as an external hard drive

An Amazon EBS volume acts much like an external hard drive in the cloud: specifically, it is a raw, unformatted block storage device that you can attach to and detach from an EC2 virtual machine.

How it is similar to an external hard drive:

- **Independent lifecycle:** Just like unplugging a USB drive from a broken laptop keeps the files safe, data on an EBS volume persists even if the attached EC2 instance stops, restarts, or suffers a hardware failure.
- **Portable between servers:** You can detach an EBS volume from one EC2 instance and attach it to another instance in the same Availability Zone to move data or recover files.
- **One-to-one connection:** By default, an EBS volume attaches to a single EC2 instance at a time, much like a physical external drive plugs into one computer. AWS also offers a specialized Multi-Attach feature for certain SSD volume types.
- **Requires formatting:** Brand-new data volumes arrive as raw block devices that you must format with a file system, such as ext4 or NTFS, and mount before storing files.

## Key takeaways

- An EC2 instance runs in one Availability Zone.
- Instance type determines the available compute, memory, storage, and network characteristics.
- EBS volumes are block storage resources attached to instances; EBS snapshots provide point-in-time backups.
- Amazon EFS provides shared, elastic file storage that multiple Linux instances can mount across Availability Zones.
- For EBS snapshot copying, recovery, and deletion protection, see [EBS snapshots and the Snapshot Recycle Bin](ebs-snapshots.md).

## Further reading

- [What is Amazon EC2?](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
