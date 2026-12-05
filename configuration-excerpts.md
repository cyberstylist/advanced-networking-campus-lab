# Campus Area Network Configuration Excerpts

## 1. VLAN Configuration

The campus network uses departmental VLANs to separate
network traffic and support security policies.

| VLAN | Purpose |
| --- | --- |
| 10 | Computer Science |
| 11 | Business |
| 12 | Engineering |
| 13 | Mathematics and Science |
| 14 | Humanities |
| 15 | Arts and Communications |
| 16 | Administration |
| 17 | IT Sandbox |
| 20 | Centralized Servers |
| 30 | DMZ |
| 40 | Campus Wireless |
| 99 | Network Management |

VLAN 1 is not used for production traffic.

Verification command: show vlan brief

## 2. Trunk Configuration

Trunk connections support VLAN communication between
access and distribution switches. Separate Layer 2
connections support campus-wide wireless and management
VLAN connectivity.

Verification command: show interfaces trunk

## 3. OSPF Routing

OSPF Area 0 provides dynamic routing between the core
switch and the three building distribution switches.

The core switch advertises its default route to the
distribution switches.

Representative core configuration:

    router ospf 1
    default-information originate

Verification commands:

    show ip ospf neighbor
    show ip route

All three OSPF neighbor relationships reached FULL state.

## 4. DHCP Configuration

DHCP provides automatic IPv4 addressing for departmental
workstations and wireless clients.

Representative verified assignments:

| Network | Client Address | Subnet Mask | Gateway |
| --- | --- | --- | --- |
| Computer Science | 10.50.0.131 | 255.255.255.192 | 10.50.0.129 |
| Wireless | 10.50.0.2 | 255.255.255.128 | 10.50.0.1 |

Successful DHCP assignments are documented in the
evidence folder.

## 5. Firewall, NAT and DMZ

The ASA firewall separates the internal campus network,
the external network, and the DMZ.

| Interface | Security Level |
| --- | --- |
| Inside | 100 |
| DMZ | 50 |
| Outside | 0 |

Dynamic NAT/PAT supports outbound Internet connectivity.

The public DMZ Web server uses static NAT:

- Private address: 10.50.1.242
- Public address: 203.0.113.5

External HTTP access to the public DMZ server was
successfully verified.

The core switch uses 10.50.1.250 as its default next hop.

Firewall configuration evidence is available in:

evidence/CAMPUS-FW-NAT-DMZ-ACL-Configuration.png

## 6. IT Sandbox Security

The IT Sandbox network is restricted from accessing
the Administration network while retaining permitted
network connectivity.

Verification demonstrated:

- Unsuccessful access to Administration.
- Successful access to the simulated Internet.

Supporting evidence:

evidence/T07-T08-Sandbox-Security.png

## 7. Secure Network Management

SSH management access is restricted to the authorized
management workstation at 10.50.1.162.

Representative configuration:

    ip access-list standard MGMT-ONLY
     permit host 10.50.1.162
     deny any

    line vty 0 15
     access-class MGMT-ONLY in
     login local
     transport input ssh

Authorized SSH access succeeded, while unauthorized
SSH access was refused.

## 8. Configuration Evidence

Additional configuration screenshots are provided in
the evidence folder.

The submitted Packet Tracer file contains the complete
implemented network and device configurations.

Passwords and credentials are intentionally excluded
from this documentation.
