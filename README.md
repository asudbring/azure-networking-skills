# Azure Networking Skills Plugin

Azure networking is not just a connectivity problem. It is a design problem: which load balancer fits this app, how to secure traffic between tiers, which hybrid connectivity option meets latency requirements, and how to troubleshoot routing issues in production. The Azure Networking Skills Plugin packages networking expertise and MCP-backed execution together so compatible coding agents can do real Azure networking work.

## Skills catalog

### Networking foundation

| Skill | Services | Use when |
|-------|----------|----------|
| `azure-virtual-network` | VNet, subnets, peering, NSGs, ASGs, service endpoints, UDRs | Designing or managing virtual networks, IP addressing, network segmentation |
| `azure-private-link` | Private endpoints, private link services | Accessing PaaS services privately, disabling public endpoints |
| `azure-dns` | Public DNS, Private DNS, DNS Private Resolver | Managing DNS zones, custom domains, hybrid name resolution |
| `azure-bastion` | Azure Bastion (all SKUs) | Secure RDP/SSH access to VMs without public IPs |
| `azure-nat-gateway` | NAT Gateway | Outbound internet connectivity, SNAT port management |
| `azure-route-server` | Route Server, BGP | Dynamic routing with network virtual appliances |
| `azure-traffic-manager` | Traffic Manager | DNS-based global traffic routing and failover |

### Load balancing and content delivery

| Skill | Services | Use when |
|-------|----------|----------|
| `azure-load-balancer` | Azure Load Balancer (Standard, Gateway, Cross-region) | Layer 4 TCP/UDP load balancing, HA ports |
| `azure-application-gateway` | Application Gateway v2, WAF v2 | Layer 7 HTTP/HTTPS load balancing, URL routing, SSL termination |
| `azure-front-door` | Azure Front Door (Standard/Premium) | Global HTTP load balancing, CDN, edge WAF |

### Hybrid connectivity

| Skill | Services | Use when |
|-------|----------|----------|
| `azure-vpn-gateway` | VPN Gateway | Site-to-site, point-to-site, and VNet-to-VNet VPN tunnels |
| `azure-expressroute` | ExpressRoute, Peering Service | Private dedicated connectivity to Azure |
| `azure-virtual-wan` | Virtual WAN | Managed hub-and-spoke networking at scale |

### Network security

| Skill | Services | Use when |
|-------|----------|----------|
| `azure-firewall` | Azure Firewall, Firewall Manager | Centralized network filtering, DNAT/SNAT, threat intelligence |
| `azure-waf` | Web Application Firewall | Protecting web apps from OWASP threats, bot attacks |
| `azure-ddos-protection` | DDoS Protection | Mitigating volumetric and protocol DDoS attacks |

### Network management and monitoring

| Skill | Services | Use when |
|-------|----------|----------|
| `azure-network-watcher` | Network Watcher | Packet capture, flow logs, connection troubleshooting |
| `azure-vnet-manager` | Azure Virtual Network Manager | Managing network groups, connectivity configs, security admin rules |

### Cross-cutting

| Skill | Purpose | Use when |
|-------|---------|----------|
| `azure-network-troubleshooter` | Diagnose connectivity failures, routing issues, DNS problems | Something is broken and you need systematic diagnosis |
| `azure-network-architecture` | Network design guidance and service selection | Designing a new network or choosing between services |

## Prerequisites

- An Azure account or subscription
- **Node.js 18+** on your PATH (`npx` is used to start the MCP servers)
- **Azure CLI** installed and authenticated with `az login`

## Prompts to try

- `Design a hub-and-spoke network for my three-tier application.`
- `Help me choose between Load Balancer, Application Gateway, and Front Door.`
- `Create a private endpoint for my storage account.`
- `My VM can't reach the internet — troubleshoot the issue.`
- `Set up a site-to-site VPN to my on-premises network.`
- `Configure Azure Firewall to filter outbound traffic.`
- `Why is DNS resolution failing in my virtual network?`
- `Plan IP addressing for a network with 50 subnets across 3 regions.`

## Learn more

- [Azure Networking documentation](https://learn.microsoft.com/azure/networking/)
- [Azure Networking fundamentals](https://learn.microsoft.com/azure/networking/fundamentals/networking-overview)
- [Azure MCP Server documentation](https://learn.microsoft.com/azure/developer/azure-mcp-server/)
