# P2 · Enterprise Routing (Multi-Area OSPF + EIGRP Redistribution)

**Group:** 6 students · **Time:** 1 week · **Presentation:** 10 minutes
**Devices:** 6× Cisco c3725, 2× VPCS

## 1. About the topic
As networks grow, routers can end up knowing every detail of the whole network and recalculating whenever anything changes anywhere. When two organisations merge, their networks may also run routing protocols that measure and trust routes differently.

In this project you investigate how to structure a large network so routers learn only what they need, and what happens when routes cross from one routing protocol into another at more than one point.

## 2. Topology

![P2 topology](topology.png)


| Device | Interface | IP address | Domain |
|---|---|---|---|
| R1 | Fa0/0 | 10.0.12.1/30 | OSPF area 0 |
| R1 | Fa0/1 | 10.0.13.1/30 | OSPF area 0 |
| R1 | Fa1/0 (NM-1FE-TX) | 10.0.15.1/30 | OSPF area 0 |
| R2 | Fa0/0 | 10.0.12.2/30 | OSPF area 0 |
| R2 | Fa0/1 | 10.1.24.1/30 | OSPF area 1 |
| R4 | Fa0/0 | 10.1.24.2/30 | OSPF area 1 |
| R4 | Fa0/1 | 172.16.10.1/24 | OSPF area 1 |
| R4 | Lo1–Lo4 | 172.16.0.1/24, 172.16.1.1/24, 172.16.2.1/24, 172.16.3.1/24 | OSPF area 1 |
| R3 | Fa0/0 | 10.0.13.2/30 | OSPF area 0 |
| R3 | Fa0/1 | 172.31.36.1/30 | EIGRP 100 |
| R5 | Fa0/0 | 10.0.15.2/30 | OSPF area 0 |
| R5 | Fa0/1 | 172.31.56.1/30 | EIGRP 100 |
| R6 | Fa0/0 | 172.31.36.2/30 | EIGRP 100 |
| R6 | Fa0/1 | 172.31.56.2/30 | EIGRP 100 |
| R6 | Fa1/0 (NM-1FE-TX) | 172.31.6.1/24 | EIGRP 100 |
| R6 | Lo1 | 192.168.100.1/24 | See requirement 2 |
| PC1 | e0 | 172.16.10.10/24, gateway 172.16.10.1 | |
| PC2 | e0 | 172.31.6.10/24, gateway 172.31.6.1 | |

Router IDs: R1 1.1.1.1, R2 2.2.2.2 … R6 6.6.6.6.

## 3. What you must implement
1. OSPF with two areas (area 0 and area 1, as shown) and EIGRP AS 100. R4's loopbacks must appear in other routers' tables as /24 networks.
2. R6's Lo1 must appear in EIGRP as an **external** route, not as a normal EIGRP network.
3. Connect the two routing domains in both directions, first **at R3 only**, then **at both R3 and R5**. PC1 and PC2 must be able to reach each other.
4. Area 1 must become a **stub** area, then a **totally stubby** area.
5. R2 must advertise R4's four loopbacks to area 0 as **one summary route**.
6. With two border routers, fix the problems you find using **two different methods**:
   - routes must never be sent back into the domain they came from;
   - R3 and R5 must reach the EIGRP networks directly, not through the other border router.

## 4. Experiment

**Part A: area types.** Run each condition, then look at R4.

| Measurement on R4 | Area 1 normal | Stub | Totally stubby |
|---|---|---|---|
| Number of LSAs of each type (`show ip ospf database`) | | | |
| Number of routes in the routing table | | | |
| Can PC1 reach PC2 and 192.168.100.1? Through a specific route or a default route? | | | |

**Part B: redistribution.** Keep area 1 normal for this part.

| Measurement | Border at R3 only | R3 + R5, no fix | R3 + R5, fixed |
|---|---|---|---|
| R5's route to 192.168.100.0/24: source and next hop | | | |
| Traceroute from PC1 to 192.168.100.1 | | | |
| Do routes that started in OSPF come back into OSPF (or the reverse)? Where? | | | |
| Does PC1 still reach PC2 when the R3–R6 link fails? | | | |

**Part C: summarisation.** Shut down and re-enable one of R4's loopbacks. Does R1's SPF run count increase (`show ip ospf statistics`)? Record it without and with the summary from requirement 5.

**Before you start testing,** write down your prediction for every cell.

## 5. What you must deliver
1. **Live demo** (the main deliverable, see the Presentation section).
2. **Results sheet (1 page, PDF):** the completed experiment tables, your predictions next to your results, and each member's name and role.
3. **GNS3 project:** *File → Export portable project* (without base images), including the saved router configs.

## 6. Presentation (10 minutes)
Have the project **running before your turn**.

| Minutes | What you show |
|---|---|
| 0–2 | The topology, the two areas and the two routing domains |
| 2–6 | Live tests chosen by the TA (for example: change the area type, or remove a fix and show the problem). Explain each result |
| 6–10 | Questions to each member |

## 7. Grading (out of 10)

| Area | Marks |
|---|---|
| Requirements working in the demo | 3 |
| Live tests work and are explained correctly | 3 |
| Individual answers to questions | 3 |
| Results sheet | 1 |

## 8. Guidelines
- Use only the **c3725** router image and GNS3's built-in devices (VPCS, Ethernet switch).
- When you create the c3725 template, calculate an **Idle-PC** value (right-click a running router → *Idle-PC*). Without it every router uses 100% of a CPU core.
- If a router needs more than two ports, add an **NM-1FE-TX** module (slot 1 gives Fa1/0, slot 2 gives Fa2/0).
- **Never add a Cloud or NAT node.** The project must not connect to any real network.
- Save configs with `copy running-config startup-config` before saving the GNS3 project.
- AI tools are allowed but must be mentioned on the results sheet. You must be able to explain every command you use.
- Sharing work between groups is not allowed.
