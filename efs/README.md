# Amazon Elastic File System (EFS)

## What it is

Amazon Elastic File System (EFS) is a fully managed, elastic Network File System (NFS) for workloads that run on AWS. It presents a shared filesystem that Linux-based compute resources can mount at the same time.

An EFS file system is regional and can be accessed from EC2 instances in multiple Availability Zones in the same AWS Region. EFS manages capacity, replication, scaling, and file operations; applications interact with it through standard file and directory APIs.

## Purpose

EFS provides a shared file repository that does not require applications to copy or synchronize files between servers. It scales storage automatically as files are added and shrinks as files are deleted, so you do not need to provision a fixed filesystem capacity.

It is designed for workloads that need concurrent access, consistent shared state, and a POSIX-style filesystem.

## Main use cases

- **Shared application storage:** Store application content, configuration, or data that multiple EC2 instances must read and update.
- **Content management:** Host the shared document or media repository for web and publishing applications.
- **Container storage:** Provide persistent, shared storage for containers in services such as Amazon ECS and Amazon EKS.
- **Lift-and-shift applications:** Support applications that depend on an NFS filesystem and cannot be redesigned to use object storage.
- **Development and analytics:** Share code, build products, or datasets across a team or across multiple compute nodes.
- **Backup and data staging:** Use EFS as temporary or persistent storage for data processing, machine-generated data, and backups.

## Examples

- An Auto Scaling group of EC2 web servers mounts the same EFS file system to serve uploaded images.
- A CI/CD fleet mounts EFS so build agents can access common tools and share build artifacts.
- Containers in ECS or EKS use an EFS access point to read and write application data while maintaining access isolation.
- A university or research organization uses EFS to provide shared datasets to a group of EC2-based analysis servers.

Example mount flow:

1. Create an EFS file system in a Region.
2. Create a mount target in each Availability Zone where compute resources need access.
3. Control network access with security groups and file access with permissions and, optionally, EFS access points.
4. Mount the filesystem with the NFS protocol and use it like a normal filesystem.

## Why it is important

EFS removes the need to manage shared storage servers, predict capacity, and synchronize data between hosts. It provides regional availability and concurrent access, so an application can continue serving files when compute resources are replaced or scaled across Availability Zones.

It is also useful for tightly coupled workloads that require a directory hierarchy and file locking, which object storage such as S3 does not provide through the same filesystem interface.

## Storage classes and performance

EFS offers different storage classes for cost optimization:

- **EFS Standard** stores frequently accessed data across multiple Availability Zones.
- **EFS One Zone** stores data in a single Availability Zone and is typically less expensive, at the cost of reduced AZ-level resilience.
- **Infrequent Access (IA)** storage classes reduce cost for less frequently accessed files, with storage lifecycle management or Intelligent-Tiering available to move eligible files automatically.

EFS provides different performance modes and throughput modes. The selected configuration should match workload requirements for latency, IOPS, throughput, and cost.

## Key takeaways

- EFS is managed, elastic, regional file storage for Linux workloads.
- Multiple EC2 instances, containers, and on-premises systems with a network connection can share the same EFS file system.
- Storage capacity grows and shrinks automatically; you pay for the storage used rather than a pre-provisioned volume size.
- Mount targets are created inside a VPC, and network security groups control access.
- Use EFS for shared, file-based, NFS workloads; use EBS for a single-instance block device and S3 for object storage.
- Choose Standard or One Zone storage and the appropriate performance and throughput settings based on availability, latency, and cost requirements.
- Protect data with encryption, access controls, backup policies, and appropriate recovery objectives.

## Further reading

- [What is Amazon EFS?](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html)
- [Creating Amazon EFS file systems](https://docs.aws.amazon.com/efs/latest/ug/creating-using-create-fs.html)
- [Amazon EFS storage classes](https://docs.aws.amazon.com/efs/latest/ug/storage-classes.html)
