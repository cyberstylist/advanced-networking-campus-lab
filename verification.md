# Network Verification and Testing Plan

## 1. Purpose

This verification plan is designed to evaluate the functionality, connectivity, routing, and security of the Campus Area Network.

Both positive and negative tests will be performed to confirm that authorized network traffic succeeds and unauthorized traffic is blocked.

## 2. Verification Checklist

| Test ID | Test Description | Expected Result | Actual Result | Status |
| --- | --- | --- | --- | --- |
| T01 | OSPF neighbor relationships | All three adjacencies reach FULL state. | All three distribution switches reached FULL/DR state. | Passed |
| T02 | Distribution switch routing tables | All three switches learn the default route through OSPF. | DIST-A, DIST-B, and DIST-C displayed O*E2 default routes. | Passed |
| T03 | Internal client to external server | Connectivity succeeds through NAT/PAT. | A-CS-PC01 successfully pinged 198.51.100.10 with 0% packet loss on retry. HTTP not separately verified. | Partially Passed |
| T04 | External client to public DMZ Web server | HTTP connection succeeds. | EXTERNAL-PC successfully loaded the webpage using 203.0.113.5, mapped to 10.50.1.242. | Passed |
| T05 | External client to internal workstation | Connection fails. | Ping to 10.50.0.131 returned destination host unreachable with 100% packet loss. | Passed |
| T06 | Unauthorized external port access | Connection is denied. | Telnet to 203.0.113.1 on port 23 timed out. | Passed |
| T07 | IT Sandbox to Administration | Traffic is blocked. | A-IT-PC01 could not reach 10.50.1.130. Packet loss was 100%. | Passed |
| T08 | IT Sandbox to permitted destination | Authorized traffic succeeds. | A-IT-PC01 successfully reached 198.51.100.10 with 0% packet loss on retry. | Passed |
| T09 | DMZ server to internal server | Traffic is blocked. | DMZ-WEB could not ping APP-SERVER-1 at 10.50.1.226. Packet loss was 100%. | Passed |
| T10 | Internal client to approved DMZ service | Approved services succeed and unauthorized services are blocked. | Internal ping to 10.50.1.242 succeeded, but HTTP access was unsuccessful. Unauthorized service restrictions were not separately verified. | Partially Passed |
| T11 | Authorized SSH management access | SSH connection succeeds. | KMS-ADMIN at 10.50.1.162 successfully authenticated to CORE-SW. | Passed |
| T12 | Unauthorized SSH management access | SSH connection is denied. | SSH connection from A-CS-PC01 was refused. | Passed |
| T13 | Departmental DHCP assignment | Valid IPv4 configuration is assigned. | A-CS-PC01 received 10.50.0.131/26 with gateway 10.50.0.129 through DHCP. | Passed |
| T14 | Wireless IPv4 configuration | Client receives an address in 10.50.0.0/25. | Wireless clients received 10.50.0.2 and 10.50.0.3 with the correct subnet mask and gateway. | Passed |
| T15 | Campus wireless connectivity | Wireless clients connect to the common SSID and reach permitted destinations. | Both wireless test devices successfully reached the gateway, application server, and simulated Internet. | Passed |

## 3. Additional Campus Connectivity Tests

| Test ID | Test Description | Expected Result | Actual Result | Status |
| --- | --- | --- | --- | --- |
| T16 | Same departmental VLAN communication | Communication succeeds. | A-CS-PC01 successfully pinged A-CS-PC22 at 10.50.0.130 with 0% packet loss. | Passed |
| T17 | Authorized inter-VLAN communication | Communication succeeds. | A-CS-PC01 successfully reached APP-SERVER-1 in VLAN 20. | Passed |
| T18 | Inter-building communication | Communication succeeds through OSPF routing. | A-CS-PC01 in Building A successfully reached B-ENG-PC01 at 10.50.0.195 in Building B. | Passed |
| T19 | Departmental access to centralized server | Connection succeeds. | A-CS-PC01 successfully pinged APP-SERVER-1 at 10.50.1.226 with 0% packet loss. | Passed |

## 4. Verification Commands

The following commands will be used where supported by the selected Packet Tracer devices:

- show vlan brief
- show interfaces trunk
- show ip interface brief
- show ip route
- show ip ospf neighbor
- show access-lists
- show route (ASA)
- show xlate (ASA)
- ping
- traceroute or tracert
- ipconfig

Web browser testing and Packet Tracer Simulation Mode will also be used to verify application connectivity and firewall behavior.

## 5. Evidence Collection

Verification was performed using Cisco Packet Tracer.
Evidence was collected for the following:

- Completed campus network topology.
- OSPF neighbor relationships and routing tables.
- Departmental DHCP assignments.
- Same-VLAN and inter-VLAN communication.
- Inter-building connectivity.
- Wired and wireless Internet connectivity.
- Wireless access to centralized campus servers.
- Administrative access to campus servers.
- External HTTP access to the public DMZ server.
- IT Sandbox isolation from Administration.
- External access restrictions.
- DMZ isolation from internal networks.
- Authorized and unauthorized SSH management access.

Screenshots demonstrate successful connectivity and
intentionally unsuccessful security tests.

## 6. Packet Tracer Limitations and Outstanding Items

Some physical equipment and advanced security features
cannot be fully evaluated in the simulated environment.

- UPS operation and IDS/IPS inspection were not validated.
- Wireless connectivity was demonstrated, but realistic
  RF coverage and seamless roaming were not verified.
- DNS was not implemented. Connectivity testing used
  IPv4 addresses.
- Internal HTTP access to the DMZ server was unsuccessful,
  although ICMP connectivity was successful.
- Internal Internet connectivity was verified using ICMP,
  but external HTTP access was not separately verified.

Unsupported and unverified functionality is not reported
as successfully tested.

## 7. Final Verification Summary

Total planned tests: 19

- Tests passed: 17
- Tests partially passed: 2
- Tests fully failed: 0
- Tests not attempted: 0

The campus network successfully demonstrated core routing,
departmental connectivity, DHCP, wireless connectivity,
Internet connectivity, public DMZ access, and management
access restrictions.

Intentionally unsuccessful connectivity tests produced
results consistent with the intended security policies.

The public DMZ Web server was successfully accessed from
an external client using its translated public IPv4
address of 203.0.113.5.

Further testing is recommended for internal HTTP access
to the DMZ and application-level Internet connectivity.

## 8. AI Assistance

GitHub Copilot assisted in developing the initial verification plan during Interaction 5. The recommendations were reviewed and expanded to include additional campus connectivity tests.

See copilot-design-log.md for additional information.

## 9. Instructor-Required Connectivity Tests

| Test | Actual Result | Status |
| --- | --- | --- |
| 1. Department workstation to local gateway | A-CS-PC01 reached 10.50.0.129. | Passed |
| 2. Department workstation to another building | A-CS-PC01 reached B-ENG-PC01 at 10.50.0.195. | Passed |
| 3. Department workstation to campus server | A-CS-PC01 reached APP-SERVER-1. | Passed |
| 4. Wireless client to wireless gateway | Wireless clients reached 10.50.0.1. | Passed |
| 5. Wireless client to campus server | Wireless clients reached 10.50.1.226. | Passed |
| 6. Wireless client to simulated Internet | Wireless clients reached 198.51.100.10. | Passed |
| 7. Administrative workstation to server-room device | A-ADMIN-PC01 reached APP-SERVER-1. | Passed |
| 8. IT management workstation to infrastructure | KMS-ADMIN successfully connected to CORE-SW using SSH. | Passed |
| 9. Internal workstation to Internet | A-CS-PC01 reached 198.51.100.10. | Passed |
| 10. External host to public DMZ Web server | EXTERNAL-PC loaded the webpage at 203.0.113.5. | Passed |
| 11. External host to internal workstation | Destination unreachable with 100% packet loss. | Passed - Expected Failure |
| 12. IT Sandbox to prohibited administrative resource | Destination unreachable with 100% packet loss. | Passed - Expected Failure |
| 13. Inter-building routing | All three OSPF adjacencies reached FULL state, and inter-building communication succeeded. | Passed |
| 14. DHCP assignment | Departmental and wireless clients received valid IPv4 configurations. | Passed |
| 15. DNS resolution, if implemented | DNS was not implemented. | Not Applicable |
