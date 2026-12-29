# Amazon Machine Images (AMI)

## What it is

An Amazon Machine Image (AMI) provides the information required to launch an EC2 instance. It identifies the root volume template, launch permissions, and block device mappings.

## Why it matters

AMIs let you standardize and automate EC2 deployments so that instances start with a consistent operating system, software, configuration, and storage layout. They are useful for rapid scaling and repeatable recovery.

## Main use cases

- Create a golden image for approved operating system and application configurations.
- Launch multiple EC2 instances with the same configuration.
- Automate scaling for an Auto Scaling group.
- Preserve a tested prelaunch state for later instance recovery.
- Share or publish an image to approved AWS accounts or the AWS Marketplace.
- Copy an AMI to another Region for regional deployment and disaster recovery.

## AMI sources

- AWS-provided AMIs.
- Public AMIs published by third parties.
- AMIs shared with your AWS account.
- AMIs you create by launching an instance, configuring it, and creating an image.
- AWS Marketplace AMIs.

## AMI and EBS behavior

AMIs can use Amazon EBS-backed root volumes or, for supported combinations, instance store-backed root volumes. EBS-backed AMIs reference EBS snapshots for the root volume and any additional EBS volumes in the block device mapping.

An AMI is regional. To launch the image in another Region, copy or reproduce it in that Region. AMI copies can use EBS snapshots, and encryption settings must be considered for copied snapshots and volumes.

## Key takeaways

- An AMI is a template for launching instances, not a running EC2 instance.
- AMIs are regional resources.
- EBS-backed AMIs can be stopped and started; instance store-backed data is ephemeral.
- Creating an AMI does not automatically replace the need for application and database backups.
- Use launch templates or Auto Scaling configurations to standardize AMI IDs and launch settings.
- Tag AMIs and maintain lifecycle policies or automation to control cost and prevent stale deployments.
- AMIs support rapid recovery, consistent baselines, scaling, and regional migration.

## AMI lifecycle

1. Start with a trusted base AMI.
2. Install approved software and apply configuration.
3. Test the resulting instance.
4. Create an image and preserve a known-good AMI ID.
5. Use the AMI through launch templates or Auto Scaling.
6. Copy, share, or deprecate it according to lifecycle and security requirements.

## Further reading

- [Amazon Machine Images](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html)
- [Create an Amazon EBS-backed Linux AMI](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/creating-an-ami-ebs.html)
