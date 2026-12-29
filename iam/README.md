# AWS Identity and Access Management (IAM)

## What it is

IAM controls authentication and authorization for AWS. It defines who or what can sign in and which AWS actions they can perform on which resources.

## Why it matters

IAM is a core security boundary. Correct permissions help prevent unauthorized access and limit the impact of compromised credentials or mistakes.

## Main use cases

- Create users and groups for people who need AWS console or programmatic access.
- Use roles to grant temporary credentials to AWS services, workloads, or federated users.
- Use policies to grant permissions to principals and control access to resources.
- Require multi-factor authentication (MFA) and delegate access across accounts.

## Key takeaways

- Apply least privilege: grant only the permissions needed for a task.
- Prefer IAM roles and temporary credentials over long-lived access keys, especially for applications and AWS services.
- An explicit `Deny` overrides an `Allow`.
- Authentication proves identity; authorization determines what that identity may do.

## Further reading

- [What is IAM?](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
