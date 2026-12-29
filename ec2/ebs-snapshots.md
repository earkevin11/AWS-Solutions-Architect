# EBS Snapshots and the Snapshot Recycle Bin

## What they are

An EBS snapshot is a point-in-time backup of an EBS volume. Snapshots are stored and managed by AWS and are incremental: after the first snapshot, later snapshots save only the blocks that changed.

An EBS snapshot is a regional resource, not an Availability Zone resource. You can use it to create an EBS volume in any Availability Zone in the same Region. To recover in a different Region, first copy the snapshot to that Region, then create a volume there.

## Why they matter

Snapshots let you recover volume data without keeping a second live volume attached. Copying snapshots to another Region supports disaster recovery if the source Region becomes unavailable, as well as geographic migration and separate backup retention. The EBS Snapshot Recycle Bin adds a recovery window for snapshots that are accidentally deleted.

## Main use cases

- **Back up and restore:** Capture volume data and create a new volume from a snapshot when needed.
- **Cross-Region disaster recovery:** Copy snapshots to a recovery Region so a volume can be restored there.
- **Move data between Availability Zones:** Create a volume from a snapshot in the target AZ; snapshots themselves are not copied into an AZ.
- **Protect against accidental deletion:** Configure a Recycle Bin retention rule for EBS snapshots so deleted snapshots can be recovered during the retention period.
- **Retain backups independently:** Keep snapshot copies in another Region to support recovery objectives or retention requirements.

## How copying and restoring works

1. Create a snapshot of the source EBS volume.
2. Copy the snapshot to the destination Region if recovery there is required. Copying can be done within the same Region too.
3. Create an EBS volume from the snapshot in the desired Availability Zone.
4. Attach the new volume to an instance in that AZ and recover or use the data.

Encrypted snapshots remain encrypted. When copying an encrypted snapshot, choose or use a KMS key available in the destination Region and ensure the required KMS permissions are in place.

## Snapshot Recycle Bin

The Recycle Bin uses retention rules to retain matching EBS snapshots after deletion, allowing them to be restored before the retention period ends. Rules can target resources by tags or apply more broadly.

Recycle Bin is protection against accidental deletion, not a substitute for a backup strategy: it does not help if a snapshot was never created, and a retained snapshot is permanently deleted when its retention period expires. Plan retention rules and test recovery to ensure they meet the required recovery point and recovery time objectives.

## Key takeaways

- Snapshots are regional; EBS volumes are AZ-specific.
- For cross-AZ recovery in one Region, create a volume from the snapshot in the target AZ. For cross-Region recovery, copy the snapshot to the target Region first.
- Copying to another Region is a key disaster recovery pattern, but recovery still requires creating and attaching a volume in that Region.
- Incremental snapshots reduce storage for unchanged blocks; deleting one snapshot does not necessarily remove blocks still referenced by other snapshots.
- Use the Snapshot Recycle Bin to recover accidentally deleted snapshots within a configured retention period.
- Consider encryption, KMS key access, copy time, retention, and restore testing in the recovery plan.

## Further reading

- [Create Amazon EBS snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-creating-snapshot.html)
- [Copy an Amazon EBS snapshot](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-copy-snapshot.html)
- [Create an EBS volume from a snapshot](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-restoring-volume.html)
- [EBS Snapshot Recycle Bin](https://docs.aws.amazon.com/ebs/latest/userguide/recycle-bin.html)
