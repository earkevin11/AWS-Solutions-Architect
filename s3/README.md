# Amazon Simple Storage Service (S3)

## What it is

Amazon S3 is object storage. Data is stored as objects in buckets, and objects are addressed by keys within a bucket.

## Why it matters

S3 provides durable, scalable storage that can be accessed by many AWS services and applications. Storage classes and lifecycle rules help balance access needs, retention, and cost.

## Main use cases

- Store application files, media, logs, and backups.
- Host static website assets.
- Keep data lakes and analytics datasets.
- Archive data using lower-cost storage classes.

## Key takeaways

- S3 is object storage, not a block device or a mounted file system.
- A bucket name is globally unique within an AWS partition; objects are identified by keys.
- Use IAM and bucket policies to control access, and keep public access blocked unless public access is explicitly required.
- Versioning can help recover overwritten or deleted objects; lifecycle rules can transition or expire objects.
- Choose a storage class and protection settings based on access patterns, availability needs, and cost.

## Further reading

- [What is Amazon S3?](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
