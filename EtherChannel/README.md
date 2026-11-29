# EtherChannel Configuration Using LACP

## 1. Project Overview

This lab demonstrates the configuration of EtherChannel between two Cisco Catalyst 2960-24TT switches using the Link Aggregation Control Protocol (LACP).

Four physical FastEthernet connections are bundled into one logical connection, known as Port-channel 1.

## 2. Network Topology

The network consists of:

- 2 Cisco Catalyst 2960-24TT switches
- 4 FastEthernet connections
- 1 logical EtherChannel group
- LACP as the negotiation protocol

![EtherChannel Network Topology](images/topology.png)

## 3. Technologies Used

- Cisco Packet Tracer
- EtherChannel
- LACP (IEEE 802.3ad / 802.1AX)
- Port-channel
- FastEthernet

## 4. Configuration Verification

The EtherChannel configuration was verified using:

```bash
show etherchannel summary
```

### Verification Results

```text
Number of channel-groups in use: 1
Number of aggregators: 1

Group  Port-channel  Protocol  Ports
1      Po1(SU)       LACP      Fa0/1(P)
                                Fa0/2(P)
                                Fa0/3(P)
                                Fa0/4(P)
```

### Understanding the Output

| Output | Meaning |
|---|---|
| Po1 | Port-channel 1 |
| SU | Layer 2 port-channel, up and in use |
| LACP | EtherChannel negotiation protocol |
| (P) | Interface successfully bundled |

![EtherChannel Verification](images/verification.png)

## 5. Theoretical Bandwidth

Each FastEthernet connection operates at 100 Mbps.

With four physical connections:

**4 × 100 Mbps = 400 Mbps**

The theoretical aggregate bandwidth is 400 Mbps. Actual traffic distribution depends on the EtherChannel load-balancing method.

## 6. Benefits of EtherChannel

- Combines multiple physical links into one logical connection.
- Provides increased aggregate bandwidth.
- Provides link redundancy.
- Helps avoid treating bundled links as separate independent connections in the switching topology.

## 7. Learning Outcomes

Through this lab, I practised:

- Understanding EtherChannel.
- Using LACP to negotiate link aggregation.
- Bundling multiple FastEthernet interfaces.
- Verifying EtherChannel using Cisco IOS commands.
- Interpreting Port-channel status and interface membership.

## 8. Project File

The Cisco Packet Tracer project file is included in this folder:

`etherchannel.pkt`

Open it using Cisco Packet Tracer to explore the network topology and configuration.

---

**Part of my CCNA Labs & Networking Practice repository.**

Learning. Practising. Building. Improving.
