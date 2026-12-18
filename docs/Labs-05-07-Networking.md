[Back to overview](../README.md)

# Azure Networking — Labs 5, 6 and 7

## Project overview

This document combines three Azure networking labs completed during MSSA training. Together, they cover network foundations, private connectivity, and web traffic management. Each section preserves the implementation details, configuration values, commands, screenshots, troubleshooting, and interview review questions from the original write-ups.

The business scenario is a company organizing its core IT and manufacturing systems, connecting selected services, and directing public web requests to the appropriate servers. The exercises ran in separate Skillable environments; the reused resource names do not represent one continuously running deployment.

| Section | Skillable activity | Microsoft lab | Resource group | Focus |
| --- | --- | --- | --- | --- |
| [Virtual Networking](#lab-5) | 5 | 04 | `az104-rg4` | VNets, subnetting, ARM, NSG/ASG, and DNS |
| [Intersite Connectivity](#lab-6) | 6 | 05 | `az104-rg5` | Network diagnostics, peering, TCP validation, and routing |
| [Network Traffic Management](#lab-7) | 7 | 06 | `az104-rg6` | Load Balancer, Application Gateway, and URL path routing |

The document includes four original screenshots per lab and five interview questions with answers per lab. Captions distinguish recorded configurations from tested behavior. Public IP addresses shown in the evidence are historical training endpoints.

The exercises were based on [Microsoft's AZ-104 lab material](https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator), adapted for Skillable Cloud Slice. The implementation screenshots are from December 1 and December 3, 2026. Original ARM JSON files were not supplied with the screenshot evidence; their filenames and relevant settings are documented in the appropriate sections.

---

<a id="lab-5"></a>

## Lab 5 — Virtual Networking, Security and DNS

**Training reference:** Skillable activity 5, *Implement Virtual Networking* — Microsoft AZ-104 Lab 04.  
**Environment:** Azure training subscription, resource group `az104-rg4`.  
**Evidence:** Four screenshots from the implementation session.

### Scenario and purpose

A growing organization needs separate networks for core business services and manufacturing systems. Core services need space for shared infrastructure and databases. Manufacturing needs separate segments for sensor-related workloads. Administrators also need a consistent way to describe permitted network traffic and locate services by name.

This phase establishes that network foundation. I created the first virtual network through the Azure portal, reused its exported ARM configuration to deploy the second network, configured NSG rules using an application security group, and tested a public DNS record against an Azure authoritative name server. The lab also prescribed a private DNS exercise, documented separately below because its completion was not captured.

These networks are a training design. The subnet names describe where future workloads could be placed; this phase did not deploy application servers, database servers or manufacturing sensors. Later phases demonstrate connectivity and traffic management in separate lab environments.

### Network design

The intended configuration used two nonoverlapping address spaces:

| Virtual network | Address space | Subnet | Subnet prefix | Intended role |
|---|---|---|---|---|
| `CoreServicesVnet` | `10.20.0.0/16` | `SharedServicesSubnet` | `10.20.10.0/24` | Shared business and infrastructure services |
| `CoreServicesVnet` | `10.20.0.0/16` | `DatabaseSubnet` | `10.20.20.0/24` | Database workloads |
| `ManufacturingVnet` | `10.30.0.0/16` | `SensorSubnet1` | `10.30.20.0/24` | First manufacturing workload segment |
| `ManufacturingVnet` | `10.30.0.0/16` | `SensorSubnet2` | `10.30.21.0/24` | Second manufacturing workload segment |

A `/16` reserves a larger address block for the VNet; each `/24` allocates a smaller block within it. A `/24` contains 256 addresses, of which Azure reserves five, leaving 251 available for resources. Keeping most of each VNet unallocated leaves space for additional subnets.

The design separates address allocation from security. Subnets organize resources and provide a place to associate routing or security settings, but creating separate subnets does not itself prohibit communication. Network security rules determine which flows are allowed. See [Azure virtual networking](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview) and [Azure networking address-space guidance](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-faq).

### Task 1 — Create the Core Services network in the portal

In **Virtual networks → Create**, I used `CoreServicesVnet` and resource group `az104-rg4`. The lab specified East US. On the address configuration page, I replaced the suggested address space with `10.20.0.0/16` and removed the automatically supplied default subnet before adding the two named subnets.

| Field | Shared services | Database |
|---|---|---|
| Subnet name | `SharedServicesSubnet` | `DatabaseSubnet` |
| Starting address | `10.20.10.0` | `10.20.20.0` |
| Size | `/24` | `/24` |

The portal separates **Starting address** and **Size**. Entering `10.20.10.0/24` in a field that expects only a starting address is incorrect; the `/24` belongs in the size selector. Each subnet must also fit inside the parent VNet address space.

After deployment, I opened **CoreServicesVnet → Settings → Subnets** to verify the names and address prefixes. This check is more informative than a generic deployment-success notification because it shows the specific configuration created.


> **Original lab evidence:** Initial Core Services subnet configuration. The corresponding screenshot has not yet been added to this GitHub repository.


*Evidence 1 — The initial subnet list shows SharedServicesSubnet at 10.20.10.0/24 and DatabaseSubnet at 10.20.20.0/24. This image was captured before the template-targeting issue described below.*

The next operation was **Automation → Export template**. The exported `template.json` described the resources, and `parameters.json` supplied deployment values. These exports were used during the exercise, but the original JSON files were not supplied with the screenshot evidence for this documentation package.

### Task 2 — Deploy Manufacturing with an ARM template

Instead of recreating the second network through the portal, the lab reused the exported network configuration. The required substitutions were:

| Core Services value | Manufacturing value |
|---|---|
| `CoreServicesVnet` | `ManufacturingVnet` |
| `10.20.0.0/16` | `10.30.0.0/16` |
| `SharedServicesSubnet` | `SensorSubnet1` |
| `10.20.10.0/24` | `10.30.20.0/24` |
| `DatabaseSubnet` | `SensorSubnet2` |
| `10.20.20.0/24` | `10.30.21.0/24` |

I loaded the edited resource file through **Deploy a custom template → Build your own template in the editor → Load file**. The parameter file was loaded separately through **Edit parameters**. Both files and the deployment form needed to agree on the target VNet name before submission.

An ARM parameter's identifier and its value serve different purposes. An identifier such as `virtualNetworks_CoreServicesVnet_name` is an internal reference. If the template references that identifier consistently, its name does not force deployment to CoreServicesVnet. The supplied value does. Renaming only an identifier, or changing only a template default while supplying an older parameter value, is not a reliable correction.

The final Manufacturing deployment completed successfully:


> **Original lab evidence:** Successful Manufacturing VNet and subnet deployment. The corresponding screenshot has not yet been added to this GitHub repository.


*Evidence 2 — Deployment details show ManufacturingVnet, ManufacturingVnet/SensorSubnet1 and ManufacturingVnet/SensorSubnet2 with status OK. The screenshot proves successful resource deployment; the address prefixes come from the intended configuration above.*

The practical benefit of this approach is repeatability: a resource definition can be reviewed, adjusted and deployed again. The session also demonstrated its main operational risk. Reusing an existing resource name can update that resource, so reviewing the target name matters as much as validating the JSON. [ARM parameter documentation](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/parameters) explains how parameters supply deployment values.

### Task 3 — Configure application and network security groups

#### Create the ASG and associate the NSG

The lab used two different resource types:

| Resource | Name | Responsibility |
|---|---|---|
| Application security group | `asg-web` | Identify a logical group of network interfaces for use in security rules |
| Network security group | `myNSGSecure` | Evaluate rules that allow or deny matching traffic |

The required NSG association was **CoreServicesVnet → SharedServicesSubnet**. This association defines where the subnet-level rules apply. It does not attach the NSG to DatabaseSubnet or ManufacturingVnet.

#### Define the traffic rules

| Setting | Inbound rule | Outbound rule |
|---|---|---|
| Name | `AllowASG` | `DenyInternetOutbound` |
| Priority | `100` | `4096` |
| Source | Application security group `asg-web` | Any |
| Source ports | Any | Any |
| Destination | Any | Service tag `Internet` |
| Destination ports | `80,443` | Any |
| Protocol | TCP | Any |
| Action | Allow | Deny |

For the inbound rule, `asg-web` is the **source**. The rule permits matching TCP traffic originating from interfaces in that ASG toward destinations covered by the NSG association. It is not a rule that exposes ASG members to incoming internet traffic.

NSGs evaluate lower priority numbers first. The custom outbound deny at priority `4096` is evaluated before the default `AllowInternetOutBound` rule at `65001`. The custom inbound allow also coexists with Azure's default rules; adding it does not produce an “only ports 80 and 443 are allowed” policy for every possible source.


> **Original lab evidence:** NSG inbound and outbound rule configuration. The corresponding screenshot has not yet been added to this GitHub repository.


*Evidence 3 — The rule list shows AllowASG, source asg-web, TCP ports 80/443 and priority 100, together with DenyInternetOutbound at priority 4096. The Action column is outside the captured area; intended actions are documented in the table.*

No VM interfaces were added to the ASG in this exercise, and no workload traffic test was captured. The evidence establishes rule configuration rather than demonstrated enforcement against live application traffic. See Microsoft's [NSG rule evaluation](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview) and [ASG documentation](https://learn.microsoft.com/en-us/azure/virtual-network/application-security-groups).

### Task 4 — Configure and test DNS

#### Public DNS: implementation and observed result

A DNS zone groups records for a domain. Its practical role is to let clients use stable service names while administrators manage the addresses behind those names.

The public-zone exercise used:

| Setting | Value |
|---|---|
| Zone | `contoso1234.com` |
| Record name | `www` |
| Record type | A |
| Record value | `10.1.1.4` |
| Azure authoritative server queried | `ns1-05.azure-dns.com` |

The first command used the lab computer's default resolver:

```cmd
nslookup www.contoso1234.com
```

That query returned a non-existent-domain response. I then queried the Azure-assigned server explicitly:

```cmd
nslookup www.contoso1234.com ns1-05.azure-dns.com
```

The successful answer was:

```text
Name:    www.contoso1234.com
Address: 10.1.1.4
```


> **Original lab evidence:** Default resolver failure followed by successful authoritative DNS query. The corresponding screenshot has not yet been added to this GitHub repository.


*Evidence 4 — The default resolver, lodSense.localdomain, returned a non-existent-domain response. The explicit query to the Azure authoritative server returned the configured A record.*

Creating an Azure DNS zone does not automatically register a domain or change its public delegation. The result confirms that the Azure server answered for the lab record; it does not establish that public DNS resolvers would discover the zone. Domain ownership and registrar delegation were not verified.

The record points to a private IP used by the exercise. A successful lookup therefore proves name resolution against that server, not public website availability or the existence of a responding host at that address. See [DNS zones and records](https://learn.microsoft.com/en-us/azure/dns/dns-zones-records) and [delegating a domain to Azure DNS](https://learn.microsoft.com/en-us/azure/dns/dns-delegate-domain-azure-dns).

#### Private DNS: prescribed exercise

The remaining lab instructions called for a private zone, a VNet link and a manually created A record:

| Component | Prescribed value |
|---|---|
| Zone | `private.contoso.com`, adjusted if using a different lab domain |
| Virtual network link | `manufacturing-link` |
| Linked network | `ManufacturingVnet` |
| A record | `sensorvm` → `10.1.1.4` |

The portal workflow was **Private DNS zones → Create**, followed by **Virtual network links** and **Recordsets**. The VNet link makes the zone available through Azure-provided DNS for the linked network. A record alone does not create a VM or establish a route to it.

The exact final private-zone name, link state and a private DNS query were not captured. This subsection records the prescribed configuration rather than claiming a verified private-name-resolution result. Microsoft describes the link's purpose in [Private DNS virtual network links](https://learn.microsoft.com/en-us/azure/dns/private-dns-virtual-network-links).

### Troubleshooting and lessons learned

#### Template reuse changed the wrong network

During editing, the deployment retained the CoreServices target name while incorporating Manufacturing subnet values. An address mismatch caused a failed deployment, and a later successful operation targeted the original network. The error became apparent when sensor subnet names appeared while selecting a CoreServices subnet for the NSG association.

Recovery focused on aligning the Manufacturing name, parent address space and subnet prefixes, then restoring the original CoreServices address space and subnets. A successful Manufacturing deployment was captured, but a separate final CoreServices subnet screenshot was not retained after the repair.

The operational lesson is to inspect the resolved resource name and address relationships before submitting a reused template. A deployment-success message confirms that Azure accepted an operation; it does not prove the operation targeted the intended resource. ARM's incremental deployment mode can still update properties of an existing resource included in the template, as explained in [deployment modes](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/deployment-modes).

#### The inbound-rule form could not find the ASG

The rule editor reported no available application security groups. The session returned to the ASG prerequisite before completing the rule. The final NSG screenshot shows `asg-web` as the source.

There was no confirmed activity-log finding explaining the earlier absence. It should not be attributed to deletion or to the VNet update without evidence. When a dependent resource is unavailable, check its existence, subscription, region and deployment status before recreating other resources.

#### The first DNS queries failed

An early command included a hostname typo. After correcting the name, the default-resolver lookup still failed. Selecting the zone's authoritative Azure server returned the expected address.

This separated two questions: whether the record existed on the authoritative server, and whether the default resolver could discover it. Repeating the same query against the same resolver would not distinguish those causes.

### Verification summary

| Capability | Evidence and result |
|---|---|
| Core Services subnet creation | Initial names and prefixes captured |
| Manufacturing ARM deployment | VNet and both subnet resources show OK |
| NSG configuration | Custom rule names, priorities and relevant matching fields captured |
| Public DNS record | Direct authoritative query returned `10.1.1.4` |
| Final Core Services repair | Guided in the session; separate final-state screenshot not retained |
| Live NSG enforcement / private DNS resolution | No captured runtime validation |

### Interview review

#### 1. Why use a /16 VNet with /24 subnets?

The VNet reserves address space for the environment; a subnet allocates part of it to a workload segment. The larger block permits future subnet additions without immediately redesigning the VNet. The chosen sizes should reflect workload growth and avoid overlap with networks that may later connect.

#### 2. Does putting a database in its own subnet make it secure?

It provides a useful boundary for applying controls, but it does not automatically deny traffic. I would review the effective NSG rules, routes and application access requirements. Security depends on the controls applied to that boundary and their validation.

#### 3. What is the difference between an ASG and an NSG?

An ASG identifies a group of interfaces that a rule can reference. An NSG contains the actual traffic rules. In this exercise, the ASG was the source condition in an inbound NSG rule; its position in the rule matters when explaining which traffic is permitted.

#### 4. Why did a successful ARM deployment still require troubleshooting?

The deployment could succeed while updating the wrong named resource. The useful checks were the target VNet name, parent CIDR and subnet prefixes. This experience showed why I need to validate the resulting resource configuration as well as deployment status.

#### 5. What did the successful nslookup prove?

It proved that the explicitly queried Azure authoritative server returned the configured A record. It did not prove public delegation, internet reachability or application availability. Those require separate checks at the DNS, network and service layers.

---

<a id="lab-6"></a>

## Lab 6 — Intersite Connectivity

**Skillable Lab 6 · Microsoft AZ-104 Lab 05: Implement Intersite Connectivity**

### Objective and business scenario

A company can separate its central IT services and manufacturing systems into different networks while still needing selected services to communicate. For example, a manufacturing application might need a central directory service, monitoring system, or management server. The administrator must establish a network path and verify that the required service is reachable.

In this phase, I deployed two Windows virtual machines in separate Azure virtual networks, recorded an unsuccessful connectivity test, configured VNet peering, and verified a successful TCP connection after enabling the required Windows Firewall rules. I also prepared a perimeter subnet and route table for a future network virtual appliance.

This exercise used a **separate Azure lab environment** from the virtual networking phase. The VNet names were reused, but the resource group, IP addresses, and subnet names changed. The three phases belong to one portfolio project because they develop complementary networking skills; they are not one continuously running deployment.

### Environment and addressing

| Component | Name | Address or purpose |
|---|---|---|
| Resource group | `az104-rg5` | Resources for this exercise |
| Core services VNet | `CoreServicesVnet` | `10.0.0.0/16` |
| Core subnet | `Core` | `10.0.0.0/24` |
| Core services VM | `CoreServicesVM` | Private IP `10.0.0.4` |
| Manufacturing VNet | `ManufacturingVnet` | `172.16.0.0/16` |
| Manufacturing subnet | `Manufacturing` | `172.16.0.0/24` |
| Manufacturing VM | `ManufacturingVM` | Private IP `172.16.0.4` |
| Perimeter subnet | `perimeter` | `10.0.1.0/24` |
| Route table | `rt-CoreServices` | Associated with `perimeter` |

The two VNets use non-overlapping address spaces, a [requirement for VNet peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-peering). I followed this lab's addressing plan instead of reusing the `10.20.0.0/16` and `10.30.0.0/16` networks from the preceding exercise.

### Task 1 — Create a core services virtual machine and virtual network

I started with **Virtual machines → Create → Virtual machine** and selected `az104-rg5` as the resource group. During VM creation, I created `CoreServicesVnet` and its `Core` subnet from the Networking tab. This workflow provisions a VM and its supporting network together.

The important networking fields were:

| Configuration level | Field | Value |
|---|---|---|
| Virtual network | Name | `CoreServicesVnet` |
| Virtual network | Starting address and size | `10.0.0.0` and `/16` |
| Subnet | Name | `Core` |
| Subnet | Starting address and size | `10.0.0.0` and `/24` |

The VNet supplies the overall address space; the subnet allocates a portion of it to this workload. Sharing the same starting address does not make them the same-sized network. The `/24` subnet fits inside the larger `/16` VNet, leaving space for additional subnets.

The lab specified **Public inbound ports: None** during VM creation. The later test used the VM's private address, so it did not require opening RDP to the internet. This setting alone should not be interpreted as evidence that a public IP resource was absent.

### Task 2 — Create a virtual machine in a different virtual network

I created `ManufacturingVM` in the same resource group, selecting a new network rather than the existing Core Services network:

- VNet: `ManufacturingVnet`, using `172.16.0.0/16`.
- Subnet: `Manufacturing`, using `172.16.0.0/24`.

Both VMs had to finish deploying and be running before I tested connectivity. Placing resources in one resource group organizes their management; it does not establish a private network connection between separate VNets. That connection was the next part of the exercise.

### Task 3 — Use Network Watcher to test the connection between virtual machines

I opened **Network Watcher → Network diagnostic tools → Connection troubleshoot** and tested TCP port `3389` from `CoreServicesVM` to `ManufacturingVM`. This established a baseline before creating the peering.

| Test setting | Value |
|---|---|
| Source | `CoreServicesVM` |
| Destination | `ManufacturingVM` |
| Protocol | TCP |
| Destination port | `3389` |
| Source port | Unspecified |

The diagnostic output contained several separate findings:

| Diagnostic | Captured result | Interpretation |
|---|---|---|
| Connectivity test | **Unreachable**; 316 probes sent and failed | The requested connection was unsuccessful. |
| Outbound NSG diagnostic | **Deny**, identifying `CoreServicesVM-nsg` | The source-side NSG evaluation reported a denial. |
| Inbound NSG diagnostic | **Allow** | The destination-side NSG check did not report an inbound denial. |
| Next-hop diagnostic | Check succeeded; next-hop type **None** | The tool returned a routing result, but that result did not provide a usable next hop. |
| Destination port check | **Reachable** | This individual check did not override the overall failed connectivity result. |


> **Original lab evidence:** Network Watcher baseline showing unreachable connectivity, an outbound NSG denial, and next-hop type None. The corresponding screenshot has not yet been added to this GitHub repository.


*Screenshot 1 — Baseline from CoreServicesVM to ManufacturingVM before peering. Read the individual diagnostic rows alongside the overall connectivity result.*

This was a useful troubleshooting lesson: a green status on one row does not mean the complete network path works. In particular, **Next hop: Success** described the diagnostic operation; the returned next-hop type was still `None`. The screenshot also reported an NSG issue, so I did not attribute every failed check to a single cause. Microsoft's [Connection troubleshoot overview](https://learn.microsoft.com/en-us/azure/network-watcher/connection-troubleshoot-overview) explains the tool's combined connectivity, routing, and security diagnostics.

### Task 4 — Configure virtual network peerings between virtual networks

I opened **CoreServicesVnet → Settings → Peerings → Add** and configured the two peering links:

| Peering direction | Link name |
|---|---|
| Core Services to Manufacturing | `CoreServicesVnet-to-ManufacturingVnet` |
| Manufacturing to Core Services | `ManufacturingVnet-to-CoreServicesVnet` |

The lab enabled access to the remote virtual network and receipt of forwarded traffic in both directions. The local and remote link names identify the two sides of the relationship; they do not represent two separate application connections.


> **Original lab evidence:** Core Services peering showing Fully Synchronized and Connected. The corresponding screenshot has not yet been added to this GitHub repository.


*Screenshot 2 — The retained Core Services peering view reports **Fully Synchronized** and **Connected**.*

Peering creates private connectivity between the VNets over Microsoft's network while preserving their separate address spaces and resource boundaries. It does not merge their subnets or remove NSG and guest firewall controls. For the application to work, both the network path and the endpoint's access rules must allow the connection.

The forwarded-traffic option deserves separate attention. Allowing forwarded traffic permits that class of traffic across a peering, but it does not deploy a router, configure an appliance, or automatically create transit connectivity through a third VNet. Those require additional design and configuration, as the [peering configuration guidance](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-peering) explains.

### Task 5 — Use Azure PowerShell to test the connection between virtual machines

The next test used **VM Run command → RunPowerShellScript**, which [executes PowerShell inside the selected VM](https://learn.microsoft.com/en-us/azure/virtual-machines/windows/run-command). I first recorded CoreServicesVM's private IP, `10.0.0.4`, and enabled its Windows Firewall rules for Remote Desktop:

```powershell
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

I ran that command on **CoreServicesVM**, because it would receive the connection. I then switched to **ManufacturingVM** and ran:

```powershell
Test-NetConnection 10.0.0.4 -Port 3389
```

The captured output was:

```text
ComputerName     : 10.0.0.4
RemoteAddress    : 10.0.0.4
RemotePort       : 3389
InterfaceAlias   : Ethernet
SourceAddress    : 172.16.0.4
TcpTestSucceeded : True
```


> **Original lab evidence:** PowerShell TCP test from ManufacturingVM to CoreServicesVM succeeding on port 3389. The corresponding screenshot has not yet been added to this GitHub repository.


*Screenshot 3 — ManufacturingVM successfully established TCP connectivity to CoreServicesVM's private IP on port 3389.*

This result confirms an operational service-port connection after the peering and guest firewall changes. The [`Test-NetConnection` port test](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection?view=windowsserver2025-ps) does not establish an interactive RDP login or prove that every port is accessible.

The direction also matters: the Network Watcher baseline tested **Core → Manufacturing**, while the successful PowerShell test ran **Manufacturing → Core**. These are useful observations from before and after configuration, but they are not the same directional test repeated unchanged. A stricter validation plan would repeat the original test and check each required direction separately.

### Task 6 — Create a custom route

Peering supplied connectivity; the final task introduced explicit control over the route taken by selected traffic. I added the `perimeter` subnet to CoreServicesVnet and associated `rt-CoreServices` with it.

The lab's custom route configuration was:

| Route setting | Value |
|---|---|
| Name | `PerimetertoCore` |
| Destination type | IP addresses |
| Destination prefix | `10.0.0.0/16` |
| Next-hop type | Virtual appliance |
| Next-hop address | `10.0.1.7` |
| Associated subnet | `perimeter` — `10.0.1.0/24` |

The configuration sequence was **CoreServicesVnet → Subnets**, followed by **Route tables → rt-CoreServices → Routes**, and finally **Subnets → Associate** on the route table. Creating a route table alone is insufficient: its subnet association determines which workloads use its routes.


> **Original lab evidence:** Route table association listing perimeter subnet 10.0.1.0/24 in CoreServicesVnet. The corresponding screenshot has not yet been added to this GitHub repository.


*Screenshot 4 — The retained association page lists `perimeter`, `10.0.1.0/24`, and `CoreServicesVnet`.*

The intended instruction is: traffic originating from the associated perimeter subnet and matching `10.0.0.0/16` should use `10.0.1.7` as the virtual-appliance next hop, subject to normal route selection. Associating this table with `perimeter` does not place it on every traffic path between the two VNets.

**The appliance at `10.0.1.7` was not deployed in this lab.** The screenshot verifies the subnet association; it does not display the route entry or prove packet forwarding through an appliance. A functioning deployment would also require an appliance at the next-hop address, appropriate forwarding and security configuration, and a viable return path. Pointing traffic at an absent next hop does not create a working firewall service.

These are the exercise's prescribed settings, not a production firewall design. Microsoft's [routing guidance](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview) recommends placing an NVA in a different subnet from workloads routed through it to avoid routing loops; the future NVA and this route's associated subnet share the perimeter range in this exercise.

### Validation summary

| Outcome | Evidence and scope |
|---|---|
| Failed connectivity baseline recorded | Network Watcher reported Unreachable, an outbound NSG denial, and next-hop type None. |
| Peering connected | Core Services peering displayed Connected and Fully Synchronized. |
| Private TCP connection succeeded | ManufacturingVM reached `10.0.0.4:3389`; `TcpTestSucceeded` was True. |
| Route table associated | Perimeter subnet association is visible in the retained screenshot. |
| Appliance forwarding | Outside the implemented lab scope; no NVA or forwarding test was completed. |

### Troubleshooting and lessons learned

**Enter address and prefix fields separately.** During network creation, I had to distinguish the VNet's `/16` address space from the subnet's `/24` range. In the portal form, the Starting address field takes `10.0.0.0`, while the Size field specifies `/24`. Entering the full CIDR string in a field expecting only an IP address causes a validation problem.

**Check the selected VM before running a command.** The firewall change belonged on CoreServicesVM, while the connectivity command belonged on ManufacturingVM. Running the test from the wrong machine would answer a different question and could produce misleading evidence.

**Keep configuration status and traffic validation separate.** A Connected peering is necessary evidence of the network relationship, but the TCP test establishes that a specific service port is reachable. Likewise, a route table association confirms configuration without proving that an absent appliance can forward packets.

**Use a failure to narrow the investigation.** The baseline identified both routing and NSG observations. In a production incident, I would retain the source, destination, protocol, port, and timestamps, inspect the applicable routes and security rules, then repeat the same test after each relevant change.

### Interview review

#### 1. Why did the VMs need peering if they were in the same resource group?

A resource group is a management boundary. It does not connect separate virtual networks. Peering established the private network relationship while allowing the two environments to retain different address spaces.

#### 2. Why configure Windows Firewall after creating the peering?

Peering provides a network path. Windows Firewall still controls incoming traffic at the operating system. I enabled the Remote Desktop firewall rules on the destination and then tested TCP port 3389 from the other VM.

#### 3. What did `TcpTestSucceeded: True` prove?

It proved that the source VM could establish a TCP connection to the specified private IP and port at test time. It did not prove that an RDP login succeeded, that every service was reachable, or that the opposite direction had been tested.

#### 4. What is the difference between an NSG rule and a custom route?

An NSG evaluates whether traffic is allowed or denied. A route determines where matching traffic should go next. Both can affect connectivity, but changing a route does not automatically permit traffic through a security rule or endpoint firewall.

#### 5. Did this lab deploy a firewall between Manufacturing and Core Services?

No. It prepared a perimeter subnet and a route table referring to a future virtual appliance. I would describe this as routing configuration, with the table association captured, and explain that appliance deployment and forwarding validation remained outside the exercise.

### References

The implementation follows the Microsoft AZ-104 **Implement Intersite Connectivity** exercise as supplied through Skillable. Resource names and addresses above reflect this lab environment. Microsoft documentation provides the conceptual background for the networking and diagnostic behavior discussed here.

- [Manage Azure virtual network peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-peering)
- [Azure virtual network traffic routing](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview)
- [Network Watcher connection troubleshoot](https://learn.microsoft.com/en-us/azure/network-watcher/connection-troubleshoot-overview)
- [Run scripts in a Windows VM with Run Command](https://learn.microsoft.com/en-us/azure/virtual-machines/windows/run-command)
- [Test-NetConnection command reference](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection?view=windowsserver2025-ps)

---

<a id="lab-7"></a>

## Lab 7 — Network Traffic Management

**Skillable Lab 7 · Microsoft AZ-104 Lab 06 — Implement Network Traffic Management**

### Project outcome

I deployed the supplied infrastructure template, configured a public Azure Load Balancer, and implemented URL path routing through Azure Application Gateway. The gateway returned the image endpoint from VM1 and the video endpoint from VM2. Its health report showed successful HTTP responses from both servers.

The Load Balancer had two registered, running backend VMs, and its public endpoint returned the page from VM0. Repeated browser tests did not produce a response from VM1. I recorded that as an incomplete verification rather than assuming that pool membership proved successful traffic distribution.

This phase demonstrates how a cloud administrator publishes services, separates different types of web requests, and checks whether the configured paths actually work.

### Scenario and environment

The scenario was a company website with more than one web server and separate image and video services. Clients needed a stable entry point while the infrastructure selected the appropriate backend.

Two services addressed different requirements:

- **Azure Load Balancer:** distribute incoming TCP connections across eligible web servers.
- **Application Gateway:** inspect the HTTP request path and select the image, video, or default backend pool.

These were separate public endpoints in the same lab VNet. Application Gateway was not placed behind the Load Balancer, and the two services were not configured as a chain.

| Resource | Name or address | Role |
|---|---|---|
| Resource group | `az104-rg6` | Container for this lab deployment |
| Virtual network | `az104-06-vnet1` | Network containing the backend VMs and gateway subnet |
| VM0 | `az104-06-vm0` — `10.60.0.4` | Load Balancer backend |
| VM1 | `az104-06-vm1` — `10.60.1.4` | Load Balancer backend and image endpoint |
| VM2 | `az104-06-vm2` — `10.60.2.4` | Video endpoint |
| Load Balancer | `az104-lb` | Public TCP entry point |
| Application Gateway | `az104-appgw` | Public HTTP entry point with path routing |
| Gateway subnet | `subnet-appgw` — `10.60.3.224/27` | Dedicated subnet for the gateway |

This was a separate environment from the previous networking and peering labs. Their resource groups and address spaces were not reused. The provided instructions contained differing region examples, so this write-up does not infer a deployed region, VM size, or operating-system image from those examples.

### Task 1 — Provision the infrastructure with an ARM template

I used the lab-provided files, `az104-06-vms-template.json` and `az104-06-vms-parameters.json`, through **Deploy a custom template**. The template established the foundation: a VNet with three subnets, an NSG, and three VMs. Each VM occupied its own subnet.

The workflow was to load the template, load its corresponding parameters, select `az104-rg6`, supply the required deployment values, and wait for deployment to finish before creating the traffic management services. Keeping the template and parameters together mattered: the template described the resources, while the parameters supplied values for that deployment.

The expected `AllFiles` location initially appeared empty. I located the supplied files and continued with the template deployment.

**Why this task mattered:** the template provided a repeatable starting configuration and kept the exercise focused on traffic management. The template was provided by the training lab. The original JSON files were not supplied with the screenshot evidence used for this write-up.

### Task 2 — Configure the public Azure Load Balancer

#### Frontend, backend pool, rule, and probe

I created a Standard, regional, public Load Balancer named `az104-lb`. Its frontend configuration, `az104-fe`, used the public IP resource `az104-lbpip`. The NIC-based backend pool, `az104-be`, contained VM0 and VM1.

| Setting | Lab configuration | Purpose |
|---|---|---|
| Frontend configuration | `az104-fe` | Address clients contact |
| Public IP resource | `az104-lbpip`, Standard, static | Public destination for the service |
| Backend pool | `az104-be` | Eligible backend members |
| Backend members | VM0 and VM1 | Servers intended to handle connections |
| Rule | `az104-lbrule` | Connect frontend traffic to the backend pool |
| Protocol and ports | TCP, frontend `80` → backend `80` | Forward the lab's HTTP connections |
| Health probe | `az104-hp`, TCP port `80`, 5-second interval | Check whether the backend port accepts connections |
| Session persistence | None | Use the default connection distribution behavior |

The frontend IP was the service's destination address. It was useful even with a single Load Balancer because clients needed one entry point rather than a list of VM addresses. The backend pool identified the servers; the rule tied the frontend, port, pool, and probe together. Microsoft's [Load Balancer components](https://learn.microsoft.com/en-us/azure/load-balancer/components) describes those relationships.

The frontend IP identifies the service's destination. For a public Load Balancer, Azure maps the frontend IP and port to the selected backend's private IP and port, and maps the response back. NAT describes that address translation; the frontend IP is the address used in it. This lab used the Load Balancer's configuration and did not deploy a separate Azure NAT Gateway resource.

The TCP probe and the VM power state answer different questions. A VM marked **Running** may still have an unavailable web service. A successful TCP probe checks the listener on the configured port; it does not verify that every application page returns the correct content. See [Load Balancer health probes](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-custom-probe-overview).

#### Evidence — backend membership


> **Original lab evidence:** Load Balancer backend pool showing VM1 and VM0 with their private IP addresses and Running state. The corresponding screenshot has not yet been added to this GitHub repository.


*The `az104-be` pool contains VM1 at `10.60.1.4` and VM0 at `10.60.0.4`. Both are shown running. This screenshot establishes pool membership and VM state, not probe health or distribution to both servers.*

#### Browser validation and remaining limitation

I tested the Load Balancer public address using explicit HTTP:

```text
http://<load-balancer-public-ip>/
```

An initial HTTPS attempt did not load the site. Retesting over HTTP returned:

```text
Hello World from az104-06-vm0
```

The lab rule used port 80. Using HTTPS directed the browser to a different protocol and port than the configured test endpoint. The successful HTTP response confirmed the working client-to-VM0 path through the public endpoint.

Further refreshes and private browsing attempts continued to show VM0. I checked the backend pool and confirmed that VM1 was present and running, but I did not capture its Load Balancer probe status or receive its page through this endpoint.

Azure Load Balancer's default distribution uses a hash of connection properties, including source and destination addresses and ports and the protocol. It is not a promise to alternate servers with each browser refresh. A reused connection stays with its selected backend; a new connection can also select the same server. See [Microsoft's distribution mode documentation](https://learn.microsoft.com/en-us/azure/load-balancer/distribution-mode-concepts).

**Verified:** the public HTTP endpoint reached VM0, and both VMs were registered in the pool. **Unverified:** traffic distribution to VM1 and the reason it was not observed. A later investigation would check VM1's probe status, service listener, and applicable security rules before changing the Load Balancer configuration.

### Task 3 — Configure Azure Application Gateway

#### Gateway foundation

I added `subnet-appgw` with the range `10.60.3.224/27` to the lab VNet, then configured `az104-appgw` to use it. This subnet was dedicated to the gateway; the backend VMs remained in their existing subnets.

The lab configuration used **Standard_v2**, two instances, autoscaling disabled, and a public frontend backed by `az104-gwpip`. The listener, `az104-listener`, accepted HTTP on port 80. The routing rule, `az104-gwrule`, used priority 10 and backend settings named `az104-http`.

The `/27` range records this lab's design; it is not a general recommendation for production capacity. Similarly, deploying two gateway instances did not constitute a failover test. No WAF policy, HTTPS listener, certificate, or TLS termination was configured or demonstrated in this exercise.

#### Backend pools and URL paths

I configured a default pool containing VM1 and VM2, plus one dedicated pool for each content path.

| Pool | Backend members | Routing use |
|---|---|---|
| `az104-appgwbe` | VM1 — `10.60.1.4`; VM2 — `10.60.2.4` | Default backend |
| `az104-imagebe` | VM1 — `10.60.1.4` | Requests matching `/image/*` |
| `az104-videobe` | VM2 — `10.60.2.4` | Requests matching `/video/*` |

Under the routing rule's **Backend targets** section, I added the two path targets using the shared `az104-http` settings:

| Path | Target name | Backend pool |
|---|---|---|
| `/image/*` | `images` | `az104-imagebe` |
| `/video/*` | `videos` | `az104-videobe` |

The gateway selected a pool from the URL path. It did not inspect an image file and infer that it belonged on VM1. A request had to match the configured path pattern. Multiple requests from one page or user session could therefore reach different pools according to their paths. This behavior follows the gateway's [request routing rule configuration](https://learn.microsoft.com/en-us/azure/application-gateway/configuration-request-routing-rules).

For example, a page can request a logo and a video separately. These are HTTP requests, not automatically separate user sessions. Path routing also differs from session affinity, which concerns keeping a user's requests on a selected backend. Affinity was not tested here. See [how Application Gateway handles requests](https://learn.microsoft.com/en-us/azure/application-gateway/how-application-gateway-works).

#### Evidence — backend health

During provisioning, the gateway showed Updating, a Stopped warning, and an empty backend health view. I checked the resource group's deployment status and waited while deployment was still active. After deployment completed, the health view populated successfully.


> **Original lab evidence:** Application Gateway backend health showing four healthy HTTP backend entries with status code 200. The corresponding screenshot has not yet been added to this GitHub repository.


*All four entries are Healthy on HTTP port 80, and each reports a received 200 status code.*

There were **two distinct servers**, not four. VM1 appeared in the default and image pools; VM2 appeared in the default and video pools. The screenshot demonstrated healthy probe responses for those backend entries at the time of capture. It did not measure website performance or prove every application function. Microsoft describes the report's scope in [Application Gateway backend health](https://learn.microsoft.com/en-us/azure/application-gateway/application-gateway-backend-health).

#### Evidence — image and video routing

I used the Application Gateway frontend address for these tests, not the Load Balancer address. Opening only the root URL would test the default backend and would not establish that either path rule worked.

```text
http://<application-gateway-public-ip>/image/
http://<application-gateway-public-ip>/video/
```


> **Original lab evidence:** Browser displaying the image URL path and Image from az104-06-vm1. The corresponding screenshot has not yet been added to this GitHub repository.


*The `/image/` request returned `Image from: az104-06-vm1`.*


> **Original lab evidence:** Browser displaying the video URL path and Video from az104-06-vm2. The corresponding screenshot has not yet been added to this GitHub repository.


*The `/video/` request returned `Video from: az104-06-vm2`.*

These checks combined the requested path and the responding server in the same evidence. They verified HTTP routing to the intended backends. The pages were lab responses; this did not demonstrate actual video streaming, content delivery performance, or application session behavior.

### Troubleshooting record

| Observation | Action and result | Lesson |
|---|---|---|
| Load Balancer website failed to load with HTTPS | Retested with explicit `http://`; VM0 responded | Match the request protocol and port to the configured service before changing infrastructure. |
| Repeated requests returned only VM0 | Confirmed both pool members were running; VM1 distribution remained unverified | Pool membership, probe health, and successful client traffic are separate checks. |
| Gateway health initially showed no entries during provisioning | Checked the active deployment and waited; four healthy entries subsequently appeared | Establish provisioning state before diagnosing a missing health result. |
| Initial gateway test used only the root address | Retested `/image/` and `/video/`; each returned the intended VM | A default backend response does not validate a path-specific rule. |

The session did not diagnose the underlying cause of the transient gateway Stopped warning. It also did not establish why the Load Balancer tests continued returning VM0. Those gaps remain explicit rather than being filled with a presumed cause.

### Validation and boundaries

| Check | Recorded result |
|---|---|
| Load Balancer pool membership | VM0 and VM1 present and running |
| Load Balancer public HTTP test | VM0 response observed |
| Load Balancer distribution to VM1 | Not verified |
| Gateway backend health | Four healthy entries representing two VMs |
| Image URL path | VM1 response verified |
| Video URL path | VM2 response verified |
| HTTPS, WAF, failover, or performance testing | Not performed |
| Final resource deletion | Not established by the captured evidence |

Application Gateway's successful requests to VM1 do not retroactively verify VM1 through the Load Balancer: they use different frontend and routing configurations. The public IPs visible in screenshots are historical lab addresses, not maintained project endpoints.

### Interview review

#### 1. Why did this project use both Load Balancer and Application Gateway?

They demonstrated different selection decisions. The Load Balancer selected a backend for a TCP connection. Application Gateway examined the HTTP path and selected the corresponding pool. In this exercise, `/image/` needed VM1 and `/video/` needed VM2, so path-aware routing was the relevant capability.

#### 2. Why is a frontend IP needed when there is only one Load Balancer?

Clients still need an address to contact. The frontend provides that service address; the backend pool identifies the servers behind it. Clients can use the same frontend while administrators change eligible backend members. The frontend address and backend membership solve different problems.

#### 3. Does a running VM mean it is a healthy backend?

No. Running describes the VM's power state. Its service might be stopped, its port might be blocked, or the probe might fail. I verified the VM state and pool membership for the Load Balancer, but only captured HTTP health results for Application Gateway. I would not combine those observations into a broader claim.

#### 4. Why did refreshing the browser not prove that load balancing was broken?

The default Load Balancer algorithm hashes connection properties instead of alternating every page request. Browsers can reuse connections, and independent connections can select the same backend. Repeated VM0 responses justified checking health and configuration, but did not identify a root cause by themselves.

#### 5. What evidence best demonstrates that path routing worked?

A healthy backend report is useful, but the direct test is a request to the exact path and a response identifying the intended server. My `/image/` screenshot identifies VM1; `/video/` identifies VM2. A successful root-page request would only demonstrate the default route.

### Sources

- Implementation values: the supplied Skillable adaptation of **Microsoft AZ-104 Lab 06 — Implement Network Traffic Management**.
- Results: the four screenshots embedded above and the additional VM0 browser response reviewed during the session.
- [Azure Load Balancer distribution modes](https://learn.microsoft.com/en-us/azure/load-balancer/distribution-mode-concepts).
- [Application Gateway backend health](https://learn.microsoft.com/en-us/azure/application-gateway/application-gateway-backend-health).
- [Application Gateway request routing rules](https://learn.microsoft.com/en-us/azure/application-gateway/configuration-request-routing-rules).
- [How Application Gateway works](https://learn.microsoft.com/en-us/azure/application-gateway/how-application-gateway-works).