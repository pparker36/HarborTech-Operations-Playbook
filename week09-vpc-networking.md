# Week 9: VPC Networking and Troubleshooting

**Course:** CPSC 4584 – Special Topics in Information Security  
**Case:** HarborTech Ticket TKT-2026-0009  
**Topic:** Packet Has No Path: VPC Troubleshooting

## HarborTech Ticket Summary

For this ticket, the application is running, but people outside the network still can't reach the website. The expected connection is from an internet user to the web server at `198.51.100.24` on TCP port `80`. The server is running and the web service is listening, so I think we need to look at the network path instead of assuming the application is broken. The biggest question is whether the subnet has the right route to let internet traffic reach the server.

## Client Impact

If a route is missing or a subnet is set up incorrectly, the website might be working on the server but still be unavailable to customers. Security groups and network ACLs can also block connections even when everything else looks correct. For a business, that could mean customers can't use the application, employees lose access, and work gets delayed. This is why checking the whole network path matters.

## AWS Services Involved

This investigation involves Amazon VPC, subnets, route tables, internet gateways, security groups, network ACLs, IP addresses, and CIDR blocks. A NAT gateway is another important concept because it lets servers in private subnets make outbound connections, such as downloading updates, without allowing unsolicited inbound connections through the NAT gateway. VPC Flow Logs could also help show whether traffic is being accepted or rejected if they are enabled.

## Virtualization Connection

What I learned is that an AWS VPC works like a network that is built and controlled through software instead of physical cables and routers. We can create subnets, choose routes, and set rules for what traffic is allowed. Even though the servers are virtual, they still need a working network path. Just having a public IP or an internet gateway doesn't automatically mean a website is reachable.

## Evidence Reviewed

The assignment provided a **simulated VPC evidence packet**, not live output from my own AWS commands. Here is what I reviewed:

| Evidence | What was shown |
|---|---|
| Required connection | Internet client to web server using TCP port `80` |
| Instance | Running, with the web service listening on TCP port `80` |
| Public IPv4 address | `198.51.100.24` (documentation/example address in the simulation) |
| VPC CIDR | `10.42.0.0/16` |
| Subnet | `subnet-a9a1` |
| Associated route table | `rtb-0a91` |
| Route shown | `10.42.0.0/16` → `local` (active) |
| Internet gateway | `igw-0a91` attached to `vpc-0a91` |
| Security group | `sg-0a91` allows inbound TCP `80` from `0.0.0.0/0` |
| Network ACL | Inbound TCP `80` allowed; outbound TCP `1024-65535` allowed |
| Subnet type | Called a “public subnet” in the ticket, but that is not proved by the route shown |
| NAT gateway | No NAT gateway configuration was provided for this public-web-server path |
| VPC Flow Logs | No flow-log records were provided |
| Connectivity test | No actual test results were provided |

Only selected rules were shown, so I can't assume the full security group and network ACL configuration is correct. I also can't say I ran tests that weren't part of the packet.

## Operational Analysis

From what I understand, the security group and the network ACL have rules that appear to allow the expected web traffic, so I wouldn't change those first. The part that stands out is the route table. The only route shown is the local `10.42.0.0/16` route, and that route handles traffic inside the VPC. I don't see evidence of a `0.0.0.0/0` route pointing to the internet gateway. This makes routing the most likely place to investigate first. However, the packet doesn't show the complete route table, so I can't say for sure that the default route is missing. The public subnet label also needs to be verified instead of just assumed.

## Recommendation

My first step would be to check the **complete route table** associated with `subnet-a9a1` and see whether it has an active `0.0.0.0/0` route pointing to the attached internet gateway. I would also verify the subnet association and review the complete network ACL and security group rules. If the internet route really is missing, I would document that and recommend adding the correct route **only after getting approval**. Then I would have the connection tested from outside the VPC on port `80` and review the result. I think that is better than changing random security rules when the problem hasn't been fully confirmed.

## Escalation Notes

I would escalate a proposed production route-table or internet-gateway change to the networking or cloud team for approval. Security group, network ACL, and architecture changes should also go through the right approval process. Since I only have a partial evidence packet, I would not make a production change based on a guess. If the route turns out to be correct, I would ask the team to review the remaining traffic controls and any available VPC Flow Logs or connectivity test results.

## Lessons Learned

This week helped me understand that a running server does not always mean its website is available. I used to think that having a public IP and an internet gateway would be enough, but the subnet needs the correct route and the traffic rules need to work together. I also learned not to jump straight into changing a security group just because the connection isn't working. It makes more sense to check each part of the path and explain what the evidence actually proves before trying to fix anything.

## Professional Vocabulary

- **VPC:** A private network we set up in AWS for our cloud resources.
- **Subnet:** A smaller section of a VPC where we place resources like servers.
- **Route Table:** A set of directions that tells network traffic where it should go.
- **Internet Gateway:** A connection between a VPC and the internet when the routes and other settings support it.
- **NAT Gateway:** A service that lets private-subnet resources connect outward without accepting unsolicited inbound internet connections through the gateway.
- **Security Group:** A set of traffic rules attached to resources like EC2 instances; it is stateful.
- **Network ACL:** Traffic rules for a subnet; it is stateless, so inbound and outbound rules both matter.
- **CIDR:** A way to describe a range of IP addresses, such as `10.42.0.0/16`.
- **Public Subnet:** A subnet whose route table has a route to an internet gateway.
- **Private Subnet:** A subnet without a direct route to an internet gateway. It may use a NAT gateway for outbound access.
- **VPC Flow Logs:** Records of IP traffic information that can help with investigating network connections when flow logging is enabled.

---

*Note: This report is based on the simulated Week 9 HarborTech evidence packet. No live AWS changes or connectivity tests are claimed here.*
