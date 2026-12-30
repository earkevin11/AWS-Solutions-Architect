# Amazon Virtual Private Cloud (VPC)

## What it is

Amazon VPC provides a logically isolated network for AWS resources. A VPC spans the Availability Zones in a Region; its subnets are each associated with one Availability Zone.

## Example architecture

```mermaid
flowchart TB
    Internet([Internet])

    subgraph VPC["VPC 10.0.0.0/16"]
        direction TB
        IGW[Internet Gateway]

        subgraph AZ1[Availability Zone 1]
            direction TB
            subgraph Pub1[Public subnet 10.0.1.0/24]
                ALB[Application Load Balancer]
                NAT[NAT Gateway]
            end
            subgraph Priv1[Private subnet 10.0.11.0/24]
                App1[Application instances]
                DB1[(Database primary)]
            end
        end

        subgraph AZ2[Availability Zone 2]
            direction TB
            subgraph Pub2[Public subnet 10.0.2.0/24]
                ALB2[Application Load Balancer]
            end
            subgraph Priv2[Private subnet 10.0.12.0/24]
                App2[Application instances]
                DB2[(Database standby)]
            end
        end

        RTPub[Public route table: 0.0.0.0/0 -> Internet Gateway]
        RTPriv[Private route table: 0.0.0.0/0 -> NAT Gateway]
    end

    Internet <--> IGW
    IGW <--> ALB
    IGW <--> ALB2
    ALB --> App1
    ALB2 --> App2
    App1 --> NAT
    App2 --> NAT
    NAT --> IGW
    App1 --> DB1
    App2 --> DB1
    DB1 --> DB2
    Pub1 --- RTPub
    Pub2 --- RTPub
    Priv1 --- RTPriv
    Priv2 --- RTPriv
```

### How to read the diagram

- The `10.0.0.0/16` VPC is the isolated network boundary. It contains resources distributed across two Availability Zones for resilience.
- Public subnets in each Availability Zone provide Internet-facing entry points. The Internet Gateway connects these subnets to the Internet, and public route tables send Internet-bound traffic through it.
- Private subnets contain application instances and databases that are not directly accessible from the Internet. Their private IP addresses keep them inside the VPC network.
- Application Load Balancers in the public subnets receive client requests and distribute them to application instances in the private subnets.
- The NAT Gateway in the public subnet allows resources in private subnets to initiate outbound Internet connections, such as software updates, while blocking unsolicited inbound Internet traffic.
- The primary database replicates to a standby database in the second Availability Zone. This illustrates how data and application tiers can remain available across AZs.
- Route tables control traffic direction: public subnets route `0.0.0.0/0` to the Internet Gateway, while private subnets route `0.0.0.0/0` to the NAT Gateway.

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
