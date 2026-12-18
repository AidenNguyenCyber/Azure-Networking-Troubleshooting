# Azure Networking & Troubleshooting

**Azure VNet architecture · NSGs and DNS · Peering and routing · Load Balancer / Application Gateway · Hub-and-spoke with a Windows NVA**

Microsoft Software & Systems Academy (MSSA): Server and Cloud Administration | AZ-104 hands-on labs, December 2026

## Project background

I configured Azure networks, routes, and security rules, then tested traffic between VMs and the applications they hosted. The exercises cover private connectivity and public web traffic. In the hub-and-spoke deployment, I deliberately disabled forwarding, traced the failure, and restored connectivity.

I completed the **first three exercises** in separate Skillable environments and built the **hub-and-spoke** network in another lab. The addresses and resource names belong to their individual exercises.

## Documentation

| Phase | What I configured and checked | Detailed record |
|---|---|---|
| **01: Virtual networking** | Address planning, two VNets, ARM template reuse, NSG/ASG rules and DNS queries | [Lab 5](docs/Labs-05-07-Networking.md#lab-5) |
| **02: Intersite connectivity** | VNet peering, Network Watcher, guest firewall behavior, TCP port validation and user-defined routes | [Lab 6](docs/Labs-05-07-Networking.md#lab-6) |
| **03: Traffic management** | Public Load Balancer backend pool, Application Gateway health and URL path routing | [Lab 7](docs/Labs-05-07-Networking.md#lab-7) |
| **04: Hub-and-spoke** | Hub and two spokes, Windows NVA, symmetric UDRs, packet capture and controlled forwarding-failure recovery | [Hub-and-spoke lab](docs/04-Hub-and-Spoke.md) |

## Topology: Hub-and-spoke lab

```mermaid
flowchart LR
    S1[Spoke 1 VNet<br/>Workload VM] -->|UDR to NVA| H[Hub VNet<br/>Windows NVA]
    H -->|Forwarded traffic| S2[Spoke 2 VNet<br/>IIS application]
    S2 -->|Return traffic via NVA| H
    H -->|Forwarded return traffic| S1
```

The spokes are peered with the hub, not directly with one another. Routes on both sides send inter-spoke traffic through the NVA, which also needs forwarding configured at the Azure NIC and guest operating-system levels.

## Test results

| Test | Result | Not verified by this test |
|---|---|---|
| Direct DNS query to the assigned server | The A record returned the configured private address | Public DNS delegation or public website availability |
| VNet peering and TCP service test | Peering showed connected, and the chosen TCP port succeeded | That every port and direction is permitted |
| Load Balancer test | Backend membership was shown and a VM0 HTTP response was observed | VM1 traffic distribution or failover; those were not verified |
| Application Gateway tests | Healthy HTTP backend responses, image path from VM1 and video path from VM2 | HTTPS, failover and production performance |
| Hub-and-spoke transit | NVA route checks, private IIS connectivity and packet observations were documented | Continuous production operation or long-term resilience |
| Controlled forwarding fault | Spoke-to-spoke path failed when guest forwarding was disabled, then recovered when restored | That all possible routing faults were exercised |

## Troubleshooting approach

After deployment, I checked the resolved **template parameters and VNet configuration** to confirm that ARM had targeted the intended network. Network Watcher identified routing and security findings, and TCP tests checked specific service ports. For hub-and-spoke traffic, I traced the **next hop** and inspected forwarding at both the Azure NIC and Windows guest. These checks separated route selection from the appliance's ability to forward packets.

## About the lab records

The chapters include my settings, commands, troubleshooting notes, and test results. **The original screenshots have not yet been uploaded here**, so their captions describe the captured results. Unfinished tests and missing cleanup confirmations are identified in the relevant sections.

These were temporary training environments. Credentials, private keys, and application secrets are excluded.

## Microsoft training source

- [MicrosoftLearning AZ-104 labs](https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator)
- [Microsoft AZ-104 lab index](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/)
