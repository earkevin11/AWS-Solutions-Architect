# Amazon Elastic File System (EFS)

## What it is

Amazon Elastic File System (EFS) is a fully managed, elastic Network File System (NFS) for workloads that run on AWS. It presents a shared filesystem that Linux-based compute resources can mount at the same time.

An EFS file system is regional and can be accessed from EC2 instances in multiple Availability Zones in the same AWS Region. EFS manages capacity, replication, scaling, and file operations; applications interact with it through standard file and directory APIs.

## Purpose

EFS provides a shared file repository that does not require applications to copy or synchronize files between servers. It scales storage automatically as files are added and shrinks as files are deleted, so you do not need to provision a fixed filesystem capacity.

It is designed for workloads that need concurrent access, consistent shared state, and a POSIX-style filesystem.

## When EFS is a good fit

Choose EFS when your application needs a shared folder that multiple Linux-based servers or containers can use at the same time, especially when those clients run in different Availability Zones or scale up and down. It is a good fit when the application expects ordinary files and directories, needs shared updates to be visible to other clients, and you want storage capacity to grow without sizing a disk in advance.

For example, use EFS for user-uploaded files shared by a fleet of web servers, shared application content, or a common dataset used by several compute nodes. A useful question is: **Do multiple Linux clients need to read and write the same files through a filesystem path?** If yes, EFS may fit.

EFS is usually not the best choice for every storage need:

- For a disk attached to one EC2 instance, consider **EBS**.
- For objects accessed through an API or URL rather than as shared files, consider **S3**.
- For Windows servers that need native SMB shares, consider **Amazon FSx for Windows File Server**; EFS is typically mounted by Linux clients over NFS.
- If a workload is sensitive to network-filesystem latency or has demanding performance needs, verify EFS performance and cost against the workload before choosing it.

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

## How to picture it

If you know Windows file sharing, think of EFS as a managed shared network drive for Linux servers:

```mermaid
flowchart LR
    subgraph VPC["Your AWS VPC"]
        subgraph AZA["Availability Zone A"]
            AppA["EC2 app server"]
            MTA["EFS mount target"]
            AppA -->|"NFS over TCP 2049"| MTA
        end
        subgraph AZB["Availability Zone B"]
            AppB["EC2 app server"]
            MTB["EFS mount target"]
            AppB -->|"NFS over TCP 2049"| MTB
        end
    end
    EFS[("Regional EFS file system<br/>shared folders and files")]
    MTA --- EFS
    MTB --- EFS
```

Both servers mount the same EFS file system, so a file created or changed by one can be accessed by the other. EFS mount targets are the network entry points in your VPC; security groups control which clients can connect. The file system is regional, while mount targets are placed in the Availability Zones where clients run.

| Windows file-sharing idea | EFS equivalent |
| --- | --- |
| Shared folder on a file server | EFS file system and its directories |
| PCs opening the same shared files | EC2 instances or containers mounting EFS |
| Network path to the file server | NFS connection to an EFS mount target |
| Share/network access rules | VPC routing and security groups, usually allowing NFS on TCP 2049 |

The main difference is that EFS is a managed AWS service, not a Windows server or SMB share. Linux clients typically mount it as a directory using NFS. Clients must have network connectivity to the mount target, and file permissions still control what they can read or change. It is not automatically reachable from every machine on the internet or from a home network.

Example mount flow:

1. Create an EFS file system in a Region.
2. Create a mount target in each Availability Zone where compute resources need access.
3. Control network access with security groups and file access with permissions and, optionally, EFS access points.
4. Mount the filesystem with the NFS protocol and use it like a normal filesystem.

## How Amazon EBS compares to an external hard drive

An Amazon EBS volume acts much like an external hard drive in the cloud: specifically, it is a raw, unformatted block storage device that you can attach to and detach from an EC2 virtual machine.

### How EBS is similar to an external hard drive

- **Independent lifecycle:** Just like unplugging a USB drive from a broken laptop keeps the files safe, data on an EBS volume persists even if the attached EC2 instance stops, restarts, or suffers a hardware failure.
- **Portable between servers:** You can detach an EBS volume from one EC2 instance and attach it to another instance in the same Availability Zone to move data or recover files.
- **One-to-one connection:** By default, an EBS volume attaches to a single EC2 instance at a time, much like a physical external drive plugs into one computer. AWS also offers a specialized Multi-Attach feature for certain SSD volume types.
- **Requires formatting:** Brand-new data volumes arrive as raw block devices that you must format with a file system, such as ext4 or NTFS, and mount before storing files.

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
