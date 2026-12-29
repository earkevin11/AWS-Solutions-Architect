# Amazon Virtual Private Cloud (VPC)

## What it is

Amazon VPC provides a logically isolated network for AWS resources. A VPC spans the Availability Zones in a Region; its subnets are each associated with one Availability Zone.

## Why it matters

VPC networking determines how workloads communicate with each other, the internet, on-premises networks, and other VPCs. Subnet placement and traffic controls are central to designing secure, resilient architectures.

## Main use cases

- Isolate application networks and separate public-facing resources from private workloads.
- Connect workloads to the internet using internet gateways and, for private subnets, NAT gateways where outbound internet access is needed.
- Connect AWS networks to on-premises environments or other VPCs.
- Control traffic using route tables, security groups, and network ACLs.

## Key takeaways

- A VPC is regional; each subnet belongs to a single Availability Zone.
- A subnet is not public just because it has a public IP address range: its route table needs a route to an internet gateway, and the resource must also have suitable addressing and security rules.
- Security groups are stateful and apply to network interfaces; network ACLs are stateless and apply at the subnet boundary.
- Route tables determine where traffic is directed.
- Use multiple AZs for resilient architectures, and avoid overlapping IP ranges when planning network connections.

## Further reading

- [What is Amazon VPC?](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
