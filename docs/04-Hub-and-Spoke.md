[Back to overview](../README.md)

# 04: Hub-and-Spoke Networking and Troubleshooting

## Overview

I implemented a hub-and-spoke network in Azure to simulate centralized connectivity between two isolated branch networks. The hub contains a dedicated Windows Server network virtual appliance (NVA) and a separate workload server. The spokes communicate through the NVA instead of being directly peered.

I checked the routes, forwarding settings, security rules, and application response separately. I then disabled forwarding on the NVA, traced the resulting failure, and restored service.

**Environment:** Microsoft Software and Systems Academy (MSSA), AZ-104 training, December 2026. I followed an instructor-provided scenario and recorded the configuration and test results below. The original screenshots are not yet uploaded to this repository; the text records the results they showed.

## Architecture

```mermaid
flowchart TD
    subgraph HUB["Hub VNet — 10.0.0.0/16"]
        H["vm-hub · 10.0.1.4<br/>snet-hub-workload · 10.0.1.0/24"]
        N["vm-nva · 10.0.2.4<br/>snet-nva · 10.0.2.0/24"]
    end
    subgraph S1["Spoke 1 — 10.1.0.0/16"]
        A["vm-spoke1 · 10.1.1.4<br/>snet-spoke1 · 10.1.1.0/24"]
    end
    subgraph S2["Spoke 2 — 10.2.0.0/16"]
        B["vm-spoke2 · 10.2.1.4<br/>snet-spoke2 · 10.2.1.0/24<br/>IIS · TCP 80"]
    end
    A <-->|"Peering / UDR via NVA"| N
    N <-->|"Peering / UDR via NVA"| B
    H -.- N
```

The diagram follows the logical transit path through the NVA. Peering connects the hub VNet to each spoke VNet; there is no direct spoke-to-spoke peering. Traffic between a spoke and the hub workload uses the direct hub peering. Only traffic between the spokes uses the custom transit routes.

| VNet | Address space | Subnet | Subnet prefix | VM | Private IP |
|---|---|---|---|---|---|
| `vnet-hub` | `10.0.0.0/16` | `snet-hub-workload` | `10.0.1.0/24` | `vm-hub` | `10.0.1.4` |
| `vnet-hub` | `10.0.0.0/16` | `snet-nva` | `10.0.2.0/24` | `vm-nva` | `10.0.2.4` |
| `vnet-spoke1` | `10.1.0.0/16` | `snet-spoke1` | `10.1.1.0/24` | `vm-spoke1` | `10.1.1.4` |
| `vnet-spoke2` | `10.2.0.0/16` | `snet-spoke2` | `10.2.1.0/24` | `vm-spoke2` | `10.2.1.4` |

| Resource | Configuration |
|---|---|
| Resource group | `az104-rg5` |
| Region | East US |
| Virtual machines | Four Windows Server 2025 Datacenter VMs |
| VM size | `Standard_B2als_v2` (2 vCPU, 4 GiB RAM) |
| OS storage | Standard SSD managed disks |
| Networking | One NIC, NIC-associated NSG and Standard public IPv4 per VM, as configured in the lab |
| Routing | Two bidirectional peering pairs; two spoke route tables |

I used `Standard_B2als_v2` as an alternative because the suggested `Standard_B2s` was unavailable. The addressing plan above matches the observed connectivity tests. Static private IP allocation was part of the configuration plan; the screenshots do not independently establish the allocation mode on every NIC.

## 1. Network connectivity and security

I created the three VNets and four subnets, then established bidirectional peering between the hub and each spoke. Virtual network access and forwarded traffic were enabled on both ends of each peering; gateway transit was not required.


**Result:** Both hub peering connections were connected and fully synchronized.

Each VM was configured to use a NIC-associated network security group. I added the same inbound rule to permit traffic from the three lab networks:

| Rule | Source prefixes | Destination / ports | Protocol | Priority | Action |
|---|---|---|---|---:|---|
| `Allow-Lab-Networks` | `10.0.0.0/16`, `10.1.0.0/16`, `10.2.0.0/16` | Any / Any | Any | 100 | Allow |

The default outbound rules were retained. I used VM Run Command to execute PowerShell inside the guests, so the exercise did not need public inbound RDP or HTTP allow rules. The public IPs provided explicit outbound connectivity for the private subnets. The broad private-network allow rule simplified the lab; a production policy would need narrower traffic requirements.

During deployment, the portal's review summary was inconsistent with the selected Basic NSG setting. I verified the actual NIC association after deployment and explicitly configured the final VM's NSG through the Advanced option instead of recreating the earlier VMs.

## 2. Establish a baseline

I configured a scoped Windows Defender Firewall rule on all four servers to allow ICMPv4 echo requests from the lab prefixes. This removed guest ICMP filtering as an obstacle without disabling the firewall.

```powershell
$lab = '10.0.0.0/16','10.1.0.0/16','10.2.0.0/16'
if (-not (Get-NetFirewallRule -Name 'AZ104-ICMP' -ErrorAction SilentlyContinue)) {
    New-NetFirewallRule -Name 'AZ104-ICMP' -DisplayName 'AZ104 Lab ICMPv4' `
        -Direction Inbound -Protocol ICMPv4 -IcmpType 8 `
        -RemoteAddress $lab -Action Allow -Profile Any | Out-Null
}
```

Before configuring the NVA and custom routes, I tested connectivity from `vm-spoke1`.

| Destination | Observed result |
|---|---|
| Hub workload: `10.0.1.4` | Success |
| NVA: `10.0.2.4` | Success |
| Spoke 2: `10.2.1.4` | Failure |


**Finding:** Both hub connections worked, while Spoke 2 remained unreachable from Spoke 1. VNet peering is not transitive, and reaching the NVA itself did not establish that it could forward traffic between the spokes.

## 3. Configure the Windows NVA

I enabled IP forwarding on the Azure NIC of `vm-nva`, then enabled IPv4 forwarding on the corresponding Windows network interface. These are separate controls: Azure permits transit traffic through the NIC, while Windows performs the actual forwarding.

```powershell
$nic = Get-NetIPAddress -IPAddress '10.0.2.4' -AddressFamily IPv4 -ErrorAction Stop
Get-NetIPInterface -InterfaceIndex $nic.InterfaceIndex -AddressFamily IPv4 |
    Select-Object InterfaceIndex, InterfaceAlias, Forwarding
Set-NetIPInterface -InterfaceIndex $nic.InterfaceIndex -AddressFamily IPv4 -Forwarding Enabled
Get-NetIPInterface -InterfaceIndex $nic.InterfaceIndex -AddressFamily IPv4 |
    Select-Object InterfaceIndex, InterfaceAlias, Forwarding
```


**Result:** Windows interface index 6 (`Ethernet`) changed from Disabled to Enabled. This was a native Windows forwarding configuration, not an RRAS or NAT deployment.

## 4. Implement symmetric user-defined routes

I created a separate route table for each spoke subnet. Each contains one user-defined route (UDR) that sends traffic destined for the other spoke to the same NVA private IP.

| Route table | Associated subnet | Route name | Destination | Next hop type | Next hop IP |
|---|---|---|---|---|---|
| `rt-spoke1` | `snet-spoke1` | `route-to-spoke2` | `10.2.0.0/16` | Virtual appliance | `10.0.2.4` |
| `rt-spoke2` | `snet-spoke2` | `route-to-spoke1` | `10.1.0.0/16` | Virtual appliance | `10.0.2.4` |

No custom route table was associated with the hub subnets, and no default route was added. The NVA's system-generated peering routes provide reachability to both spokes.

I inspected the effective routes on both spoke NICs and the NVA. Both UDRs were active, with the correct destination prefix and next-hop address. The NVA had active VNet peering routes for both spoke networks.

Next, I used Network Watcher to check the route decision from `10.1.1.4` to `10.2.1.4`.


**Result:** Next hop type `VirtualAppliance`, address `10.0.2.4`. Azure selected the intended route. Packet delivery was checked in the connectivity tests that followed. The reverse UDR was verified through effective routes; the separate reverse Network Watcher diagnostic was skipped.

After applying the routes, the reverse spoke-to-spoke ping returned four responses out of four (2–7 ms). This was evidence of working round-trip connectivity.

## 5. Verify application connectivity

I installed IIS on `vm-spoke2`, created a simple HTML page identifying the server, and allowed private lab traffic on TCP 80 inside Windows. The installation succeeded, W3SVC was running, and a local HTTP request returned status 200.

From `vm-spoke1`, I then tested both the transport and application layers:

```powershell
Test-NetConnection 10.2.1.4 -Port 80
$r = Invoke-WebRequest 'http://10.2.1.4/index.html' -UseBasicParsing -TimeoutSec 15
$r.StatusCode
$r.Content
```


| Validation | Observed result |
|---|---|
| Client source address | `10.1.1.4` |
| Remote endpoint | `10.2.1.4:80` |
| TCP connection | `TcpTestSucceeded: True` |
| HTTP response | `200 OK` |
| Web page content | `Server: vm-spoke2` |

**Finding:** The private route carried a successful TCP connection and an HTTP response identifying `vm-spoke2`. These checks established IIS connectivity as well as IP reachability.

## 6. Observe transit packets on the NVA

To verify the data path directly, I used Windows Packet Monitor (`pktmon`) on `vm-nva`. I filtered for traffic involving Spoke 1, started a bounded capture, generated ping and HTTP traffic from Spoke 1, and stopped the capture on the NVA.

```powershell
# On vm-nva: start the capture
New-Item -Path 'C:\Lab' -ItemType Directory -Force | Out-Null
pktmon filter remove
pktmon filter add Spoke1 -i 10.1.1.4
pktmon start --capture --pkt-size 0 --file-size 32 --file-name C:\Lab\SpokeTraffic.etl

# Generate ping and HTTP traffic on vm-spoke1 before stopping the capture.
# Back on vm-nva: stop and inspect
pktmon counters
pktmon stop
pktmon etl2txt C:\Lab\SpokeTraffic.etl --out C:\Lab\SpokeTraffic.txt
Get-Content C:\Lab\SpokeTraffic.txt |
    Select-String '10\.1\.1\.4|10\.2\.1\.4' |
    Select-Object -First 12
pktmon filter remove
```


The output showed ICMP echo requests from `10.1.1.4` to `10.2.1.4` and echo replies in the reverse direction. The captured IP addresses remained unchanged, consistent with forwarding without NAT. Repeated records can reflect the same packet being observed at multiple network-stack components.

## 7. Troubleshoot a controlled forwarding failure

**Scenario:** The web application in Spoke 2 becomes unreachable from Spoke 1, even though the hub remains reachable.

I intentionally disabled only guest IPv4 forwarding on the NVA, leaving the Azure NIC forwarding setting, peering, NSGs, and route tables unchanged. I then checked reachability and the application port from Spoke 1.


The NVA and hub remained reachable, but ping and TCP port 80 to Spoke 2 failed. The route configuration was not changed. The failure isolated the guest forwarding layer rather than the basic reachability of the NVA.

**Root cause:** Windows IP forwarding was disabled on the NVA.

**Resolution:** I reenabled forwarding on the Windows interface and repeated the ping, TCP, and HTTP tests.


| Test | Fault active | After repair |
|---|---|---|
| Spoke 2 ICMP reachability | False | True |
| Spoke 2 TCP 80 reachability | False | True |
| HTTP response | Not available (TCP failed) | 200 OK |

The application recovered without a change to the network topology, route tables, or NSGs. The route still pointed to the right next hop during the failure. Restoring Windows forwarding allowed the NVA to pass the traffic again.

## Routing and troubleshooting principles

- **Transit routing:** Peering provides the network connections. Traffic between spokes also needs explicit routes and a functioning forwarding device.
- **Return traffic:** Symmetric spoke UDRs provide request and return paths through the same NVA.
- **Validation:** Effective routes and Network Watcher identify the intended path; packet capture, ICMP, and HTTP show how traffic actually behaves.
- **Fault isolation:** Check route selection, appliance reachability, forwarding, security filtering, and the application listener independently.

## Scope and limitations

A single Windows NVA handled transit in this training environment. High availability, production traffic inspection, and narrowly scoped application security policies were outside the deployment's scope. The reverse effective route and ping were verified; the separate reverse Next Hop diagnostic was skipped. Forwarding persistence after restart, Next Hop while the fault was active, and final resource deletion were not recorded.

For cleanup, save the required evidence, check the contents of the dedicated lab resource group, and delete that group. Shared Network Watcher resources should be retained.

## References

- [Microsoft Learn: Virtual network peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview)
- [Microsoft Learn: Route network traffic with a route table](https://learn.microsoft.com/en-us/azure/virtual-network/tutorial-create-route-table)
- [Microsoft Learn: Set-NetIPInterface](https://learn.microsoft.com/en-us/powershell/module/nettcpip/set-netipinterface)
- [Microsoft Learn: Diagnose VM routing with Network Watcher](https://learn.microsoft.com/en-us/azure/network-watcher/diagnose-vm-network-routing-problem)
- [Microsoft Learn: Pktmon](https://learn.microsoft.com/en-us/windows-server/networking/technologies/pktmon/pktmon)
