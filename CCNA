# Networking Lab Series - Ibrahim Kholil

## Cover Page

**Title:** Networking Lab Series
**Author:** Ibrahim Kholil
**Role:** Junior Instructor (IT Support & IoT Basics)
**Organization:** Directorate of Technical Education, Bangladesh

---

## Table of Contents

1. Lab 1: Basic Device Setup + SSH
2. Lab 2: VLAN + Access Port
3. Lab 3: Trunk + Native VLAN
4. Lab 4: Inter-VLAN Routing (SVI)
5. Lab 5: EtherChannel (L2)
6. Lab 6: VTP Configuration
7. Lab 7: Spanning Tree Root Bridge
8. Lab 8: Port Security
9. Lab 9: Static Routing
10. Lab 10: RIP v2 + Authentication
11. Lab 11: EIGRP Neighbor + Basic
12. Lab 12: EIGRP Authentication
13. Lab 13: OSPF Multi-area
14. Lab 14: ACL (Standard + Extended)
15. Lab 15: NAT + PAT
16. Lab 16: GRE Tunnel
17. Lab 17: HSRP
18. Lab 18: DHCP Server
19. Lab 19: Syslog + SNMP
20. Lab 20: Final Enterprise Project

---

## Lab 1: Basic Device Setup + SSH

**Introduction:** Secure remote access setup.
**Topology:** 1 Router + 1 PC
**Real-Life Scenario:** Remote device management in enterprises.
**Concepts:** Difference between SSH and Telnet, RSA key generation.
**Configuration:**

```
hostname R1
ip domain-name lab.local
crypto key generate rsa
line vty 0 4
transport input ssh
```

**Verification:** `show ip ssh` and `show running-config`
**Interview Insight:** SSH is secure while Telnet is plaintext.
**Conclusion:** Always use SSH for remote access.

---

## Lab 2: VLAN + Access Port

**Introduction:** Network segmentation using VLANs.
**Topology:** 1 Switch + 2 PCs
**Real-Life Scenario:** Departmental network separation.
**Concepts:** Broadcast isolation, VLAN tagging.
**Configuration:**

```
vlan 10
interface fa0/1
switchport mode access
switchport access vlan 10
```

**Verification:** `show vlan brief`
**Interview Insight:** VLANs prevent unnecessary broadcast traffic.
**Conclusion:** VLANs improve network organization and security.

---

## Lab 3: Trunk + Native VLAN

**Introduction:** Enable VLAN communication across switches.
**Topology:** 2 Switches
**Real-Life Scenario:** Multi-switch enterprise networks.
**Concepts:** Trunking, tagged vs untagged VLAN.
**Configuration:**

```
switchport mode trunk
switchport trunk native vlan 999
```

**Verification:** `show interfaces trunk`
**Interview Insight:** Native VLAN carries untagged traffic.
**Conclusion:** Trunk links are essential for VLAN propagation.

---

## Lab 4: Inter-VLAN Routing (SVI)

**Introduction:** Enable routing between VLANs.
**Topology:** L3 Switch + VLANs
**Real-Life Scenario:** Office LAN routing.
**Concepts:** L3 switching, SVI configuration.
**Configuration:**

```
interface vlan 10
ip address 192.168.10.1 255.255.255.0
```

**Verification:** `ping` between VLANs
**Interview Insight:** SVIs allow switch to route VLAN traffic.
**Conclusion:** L3 switching reduces router dependency.

---

## Lab 5: EtherChannel (L2)

**Introduction:** Link redundancy and bandwidth aggregation.
**Topology:** 2 Switches with multiple links
**Real-Life Scenario:** Uplink aggregation in enterprise switches.
**Concepts:** Load balancing, channel groups.
**Configuration:**

```
channel-group 1 mode active
```

**Verification:** `show etherchannel summary`
**Interview Insight:** LACP ensures redundancy and load sharing.
**Conclusion:** EtherChannel improves performance and reliability.

---

## Lab 6: VTP Configuration

**Introduction:** VLAN management across switches.
**Topology:** 3 Switches
**Real-Life Scenario:** Centralized VLAN control.
**Concepts:** VTP modes, domain, risk awareness.
**Configuration:**

```
vtp mode server
vtp domain lab
```

**Verification:** `show vtp status`
**Interview Insight:** VTP can propagate incorrect VLANs if misconfigured.
**Conclusion:** Proper VTP setup ensures consistent VLANs.

---

## Lab 7: Spanning Tree Root Bridge

**Introduction:** Loop prevention in switched networks.
**Topology:** Triangle network
**Real-Life Scenario:** Prevent broadcast storms.
**Concepts:** STP, root bridge election.
**Configuration:**

```
spanning-tree vlan 10 priority 4096
```

**Verification:** `show spanning-tree`
**Interview Insight:** Lower priority wins root bridge election.
**Conclusion:** STP stabilizes the network.

---

## Lab 8: Port Security

**Introduction:** Prevent unauthorized access to switch ports.
**Topology:** Switch + PC
**Real-Life Scenario:** Restrict network access to known devices.
**Concepts:** MAC filtering, violation modes.
**Configuration:**

```
switchport port-security
switchport port-security maximum 1
switchport port-security violation shutdown
```

**Verification:** `show port-security interface fa0/1`
**Interview Insight:** Protect, Restrict, Shutdown modes.
**Conclusion:** Port Security enhances Layer 2 security.

---

## Lab 9: Static Routing

**Introduction:** Manual routing configuration.
**Topology:** 2 Routers
**Real-Life Scenario:** Small branch networks.
**Concepts:** Static routes, simple routing.
**Configuration:**

```
ip route 192.168.2.0 255.255.255.0 10.0.0.2
```

**Verification:** `ping remote network`
**Interview Insight:** Use default route for internet traffic.
**Conclusion:** Static routing is suitable for small networks.

---

## Lab 10: RIP v2 + Authentication

**Introduction:** Dynamic routing for small networks.
**Topology:** 3 Routers
**Real-Life Scenario:** Small ISP or branch network.
**Concepts:** RIP v2, routing update control.
**Configuration:**

```
router rip
version 2
network 10.0.0.0
```

**Verification:** `show ip route`
**Interview Insight:** RIP v2 is classless and supports authentication.
**Conclusion:** RIP simplifies routing updates.

---

## Lab 11: EIGRP Neighbor + Basic

**Introduction:** Efficient routing using EIGRP.
**Topology:** 3 Routers
**Real-Life Scenario:** Enterprise network.
**Concepts:** Neighbor formation, DUAL algorithm.
**Configuration:**

```
router eigrp 10
network 10.0.0.0
```

**Verification:** `show ip eigrp neighbors`
**Interview Insight:** EIGRP uses bandwidth and delay for metrics.
**Conclusion:** EIGRP provides fast convergence.

---

## Lab 12: EIGRP Authentication

**Introduction:** Secure routing with EIGRP.
**Topology:** 2 Routers
**Real-Life Scenario:** Prevent unauthorized routing updates.
**Concepts:** MD5 authentication.
**Configuration:**

```
key chain EIGRP-KEY
 key 1
 key-string cisco
interface g0/0
 ip authentication mode eigrp 10 md5
 ip authentication key-chain eigrp 10 EIGRP-KEY
```

**Verification:** `show ip eigrp neighbors`
**Interview Insight:** Neighbor adjacency fails if keys mismatch.
**Conclusion:** Authentication secures routing.

---

## Lab 13: OSPF Multi-area

**Introduction:** Scalable routing with OSPF.
**Topology:** Area 0 + Area 1
**Real-Life Scenario:** Large enterprise network.
**Concepts:** Link-state routing, SPF algorithm.
**Configuration:**

```
router ospf 1
network 10.0.0.0 0.0.0.255 area 0
network 192.168.1.0 0.0.0.255 area 1
```

**Verification:** `show ip route`
**Interview Insight:** Area 0 is backbone and mandatory.
**Conclusion:** OSPF efficiently manages large networks.

---

## Lab 14: ACL (Standard + Extended)

**Introduction:** Traffic filtering and access control.
**Topology:** Router + PC
**Real-Life Scenario:** Restrict unauthorized traffic.
**Concepts:** Standard vs Extended ACL.
**Configuration:**

```
access-list 10 permit 192.168.1.0 0.0.0.255
interface g0/0
ip access-group 10 in
```

**Verification:** Test traffic according to ACL rules.
**Interview Insight:** ACLs process top-down with implicit deny.
**Conclusion:** ACLs are essential for network security.

---

## Lab 15: NAT + PAT

**Introduction:** Private to public IP translation.
**Topology:** Router + Internal Network + Internet
**Real-Life Scenario:** Internal users accessing internet.
**Concepts:** NAT, PAT (Overload).
**Configuration:**

```
access-list 1 permit 192.168.1.0 0.0.0.255
interface g0/0
 ip nat inside
interface g0/1
 ip nat outside
ip nat inside source list 1 interface g0/1 overload
```

**Verification:** `show ip nat translations`
**Interview Insight:** PAT allows multiple users to share one public IP.
**Conclusion:** NAT enables internet access for private networks.

---

## Lab 16: GRE Tunnel

**Introduction:** Site-to-site connectivity.
**Topology:** 2 Routers (WAN)
**Real-Life Scenario:** Branch offices connected over internet.
**Concepts:** Encapsulation, virtual tunnel.
**Configuration:**

```
interface tunnel 0
ip address 10.10.10.1 255.255.255.0
tunnel source g0/0
tunnel destination 2.2.2.2
```

**Verification:** ping tunnel IP
**Interview Insight:** GRE does not encrypt; IPSec required for security.
**Conclusion:** GRE provides logical connectivity across networks.

---

## Lab 17: HSRP

**Introduction:** Gateway redundancy and high availability.
**Topology:** 2 Routers + Switch
**Real-Life Scenario:** Prevent network downtime on router failure.
**Concepts:** Active & Standby router.
**Configuration:**

```
interface g0/0
standby 1 ip 192.168.1.1
standby 1 priority 110
standby 1 preempt
```

**Verification:** `show standby`
**Interview Insight:** Higher priority router becomes active.
**Conclusion:** HSRP ensures network redundancy.

---

## Lab 18: DHCP Server

**Introduction:** Automatic IP assignment.
**Topology:** Router + PC
**Real-Life Scenario:** Efficient IP management in offices.
**Concepts:** DORA process.
**Configuration:**

```
ip dhcp pool LAN
network 192.168.1.0 255.255.255.0
default-router 192.168.1.1
dns-server 8.8.8.8
```

**Verification:** PC receives IP automatically
**Interview Insight:** DHCP simplifies network administration.
**Conclusion:** DHCP reduces manual configuration effort.

---

## Lab 19: Syslog + SNMP

**Introduction:** Network monitoring.
**Topology:** Router + Server
**Real-Life Scenario:** NOC monitoring.
**Concepts:** Log collection, SNMP monitoring.
**Configuration:**

```
logging host 192.168.1.10
snmp-server community public RO
```

**Verification:** Logs visible on server
**Interview Insight:** SNMP v3 is secure.
**Conclusion:** Monitoring ensures network visibility.

---

## Lab 20: Final Enterprise Project

**Introduction:** Complete network design.
**Topology:** Multi-router + VLAN + Firewall
**Real-Life Scenario:** Real company network.
**Concepts:** VLAN + Routing + NAT + ACL + HSRP + DHCP
**Configuration:** Full integration of previous labs
**Verification:** Inter-VLAN, Internet access, failover tests
**Interview Insight:** Demonstrates end-to-end skills
**Conclusion:** Full project proves job-ready capability and enterprise-level skills
