# Azure Networking & Troubleshooting

**Azure VNet architecture · NSGs and DNS · Peering and routing · Load Balancer / Application Gateway · Hub-and-spoke with a Windows NVA**

Microsoft Software & Systems Academy (MSSA) — Server and Cloud Administration | AZ-104 hands-on labs, December 2026

## Why I built this

These Azure labs gave me a way to practice the work behind a network diagram: creating address spaces and subnets, deciding which routes and security rules allow traffic, connecting private networks, then proving an application is actually reachable. The final exercise introduced a deliberate forwarding failure so I could compare healthy and broken traffic paths instead of stopping at a green deployment status.

The **first three exercises** came from separate Skillable environments, not one continuously running tenant. The **hub-and-spoke** exercise was also a separate implementation. This repository combines those exercises into one technical reference rather than presenting them as a single production deployment.

## Documentation

| Phase | What I configured and checked | Detailed record |
|---|---|---|
| **01 — Virtual networking** | Address planning, two VNets, ARM template reuse, NSG/ASG rules and DNS queries | [Lab 5](docs/Labs-05-07-Networking.md#lab-5--virtual-networking-security-and-dns) |
| **02 — Intersite connectivity** | VNet peering, Network Watcher, guest firewall behavior, TCP port validation and user-defined routes | [Lab 6](docs/Labs-05-07-Networking.md#lab-6--intersite-connectivity) |
| **03 — Traffic management** | Public Load Balancer backend pool, Application Gateway health and URL path routing | [Lab 7](docs/Labs-05-07-Networking.md#lab-7--network-traffic-management) |
| **04 — Hub-and-spoke** | Hub and two spokes, Windows NVA, symmetric UDRs, packet capture and controlled forwarding-failure recovery | [Hub-and-spoke lab](docs/04-Hub-and-Spoke.md) |

## Topology: Hub-and-spoke lab

```mermaid
flowchart LR
    S1[Spoke 1 VNet<br/>Workload VM] -->|UDR to NVA| H[Hub VNet<br/>Windows NVA]
    H -->|Forwarded traffic| S2[Spoke 2 VNet<br/>IIS application]
    S2 -->|Return traffic via NVA| H
    H -->|Forwarded return traffic| S1
```

The spokes are peered with the hub, not directly with one another. Routes on both sides send inter-spoke traffic through the NVA, which also needs forwarding configured at the Azure NIC and guest operating-system levels.

## What the tests established

| Test | Recorded result | What it **does not** prove |
|---|---|---|
| Direct DNS query to the assigned server | The A record returned the configured private address | Public DNS delegation or public website availability |
| VNet peering and TCP service test | Peering showed connected, and the chosen TCP port succeeded | That every port and direction is permitted |
| Load Balancer test | Backend membership was shown and a VM0 HTTP response was observed | VM1 traffic distribution or failover; those were not verified |
| Application Gateway tests | Healthy HTTP backend responses, image path from VM1 and video path from VM2 | HTTPS, failover and production performance |
| Hub-and-spoke transit | NVA route checks, private IIS connectivity and packet observations were documented | Continuous production operation or long-term resilience |
| Controlled forwarding fault | Spoke-to-spoke path failed when guest forwarding was disabled, then recovered when restored | That all possible routing faults were exercised |

## Troubleshooting decisions I kept

I learned to check **template parameters after deployment** instead of assuming a successful ARM run targeted the intended VNet. Network Watcher and a specific TCP port test proved more than a generic ping or an NSG screen alone. In the hub-and-spoke lab, tracing the **next hop** and forwarding at both the Azure NIC and Windows guest helped distinguish route configuration from packet forwarding. I also kept incomplete tests in the documentation instead of describing an intended outcome as verified.

## Scope and evidence

The linked chapters preserve actual lab settings, commands, troubleshooting and the outcomes recorded at the time. The original MSSA project notes contain screenshot references, but **the screenshot image files have not yet been uploaded to this repository**. To avoid broken images, the chapters currently retain text descriptions at those evidence checkpoints. Where a final test or post-cleanup confirmation was not captured, that limitation is stated explicitly.

This is a training portfolio, not a continuously running Azure deployment. No credentials, private keys or application secrets are included.

## Microsoft training source

- [MicrosoftLearning AZ-104 labs](https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator)
- [Microsoft AZ-104 lab index](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/)