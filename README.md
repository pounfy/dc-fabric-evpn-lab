# dc-fabric-evpn-lab

A 2-spine, 2-leaf data-center fabric using containerlab and FRR, with an unnumbered eBGP underlay and a BGP EVPN-VXLAN overlay.

This lab demonstrates that hosts on different leaves share one Layer 2 segment over VNI 100, that traffic has equal-cost paths across both spines (ECMP), and that the fabric keeps forwarding when a spine link fails.

## Topology

![Topology: two spines, two leaves, two hosts](docs/topology.svg)

## Addressing

| Node | Role | ASN | Loopback | Other addresses |
|---|---|---|---|---|
| spine1 | Spine | 65000 | 10.0.0.1/32 | none |
| spine2 | Spine | 65000 | 10.0.0.2/32 | none |
| leaf1 | Leaf (VTEP) | 65101 | 10.0.0.11/32 | VNI 100 |
| leaf2 | Leaf (VTEP) | 65102 | 10.0.0.12/32 | VNI 100 |
| host1 | Host | none | none | 192.168.100.11/24 |
| host2 | Host | none | none | 192.168.100.12/24 |

The loopbacks are the VTEP identities and are advertised into BGP, so the leaves can reach each other's tunnel endpoint. The hosts' `192.168.100.0/24` is the overlay subnet that lives inside VNI 100.

## Links

| Link | One end | Other end |
|---|---|---|
| 1 | spine1 `eth1` | leaf1 `eth1` |
| 2 | spine1 `eth2` | leaf2 `eth1` |
| 3 | spine2 `eth1` | leaf1 `eth2` |
| 4 | spine2 `eth2` | leaf2 `eth2` |
| 5 | leaf1 `eth3` | host1 `eth1` |
| 6 | leaf2 `eth3` | host2 `eth1` |

Fabric links use eBGP unnumbered: no IPv4 addresses on them, only IPv6 link-local.

## How it works

**Underlay.** The underlay is eBGP between each leaf and both spines: the spines share ASN 65000 and each leaf has its own, so BGP's loop check doesn't reject routes between leaves. The sessions are unnumbered (BGP over IPv6 link-local addresses, no IPv4 on the fabric links) and advertise the loopbacks, so every leaf can reach the others' VTEP addresses over two equal-cost paths (ECMP) through the spines.

**Overlay.** On top of that, leaf1 and leaf2 act as VTEPs: each wraps its host's Layer 2 frames in VXLAN (UDP 4789, VNI 100) and tunnels them across the routed underlay. A Linux bridge (`br100`) joins the host-facing port (`eth3`) and the tunnel interface (`vxlan100`), so both hosts share one Layer 2 segment.

**Control plane.** BGP EVPN, carried over the same sessions, tells the leaves what they need to know: type-3 routes say which VTEPs belong to VNI 100, and type-2 routes announce where each host's MAC lives. MACs are learned from routing instead of by flooding.

## Prerequisites

| Item | Detail |
|---|---|
| Host | Ubuntu 24.04 (tested on WSL2), 4 vCPU, 8 GB RAM, 20 GB disk |
| Docker | Docker Engine running on the same machine as containerlab. Docker Desktop's engine does not work (see Lessons learned). |
| containerlab | 0.83.0 |
| Router image | `quay.io/frrouting/frr:10.2.1` |
| Host image | `alpine:3.20` |
| Extras | `tcpdump` on the host, for the encapsulation check |

## Run it

```bash
docker pull quay.io/frrouting/frr:10.2.1
docker pull alpine:3.20
sudo containerlab deploy -t dcfabric.clab.yml
```

Wait about 30 seconds for BGP to converge, then run the checks below. To tear the lab down:

```bash
sudo containerlab destroy -t dcfabric.clab.yml --cleanup
```

## Verification

Saved outputs from a real run are in [`outputs/`](outputs/).

| Check | Command | Result | Output |
|---|---|---|---|
| Underlay up | `docker exec clab-dcfabric-leaf1 vtysh -c "show bgp summary"` | 2 peers Established for IPv4 unicast and L2VPN EVPN | [01](outputs/01-bgp-summary.txt) |
| ECMP | `docker exec clab-dcfabric-leaf1 vtysh -c "show ip route 10.0.0.12"` | Two next hops, one through each spine | [02](outputs/02-ecmp-route.txt) |
| VNI learned | `docker exec clab-dcfabric-leaf1 vtysh -c "show evpn vni"` | VNI 100 with one remote VTEP (10.0.0.12) | [03](outputs/03-evpn-vni.txt) |
| EVPN routes | `docker exec clab-dcfabric-leaf1 vtysh -c "show bgp l2vpn evpn route"` | Type-2 (MAC) and type-3 (IMET) routes from leaf2 | [04](outputs/04-evpn-routes.txt) |
| Data plane | `docker exec clab-dcfabric-host1 ping -c 3 192.168.100.12` | Replies | [05](outputs/05-ping.txt) |
| Remote MAC | `docker exec clab-dcfabric-leaf1 vtysh -c "show evpn mac vni 100"` | host2's MAC listed as remote via 10.0.0.12 | [06](outputs/06-evpn-mac.txt) |
| Encapsulation | `sudo ip netns exec clab-dcfabric-spine1 tcpdump -ni eth1 udp port 4789` | VXLAN packets (VNI 100) between 10.0.0.11 and 10.0.0.12 while host1 pings | [07](outputs/07-vxlan-capture.txt) |

## Failover test

With a long ping running from host1 to host2, one spine link is taken down:

```bash
docker exec clab-dcfabric-host1 ping 192.168.100.12
docker exec clab-dcfabric-spine1 ip link set eth1 down
```

The ping keeps getting replies through the other spine. leaf1's `eth1` shows `NO-CARRIER` while the traffic counters on `eth2` keep rising. Bringing the link back up (`ip link set eth1 up`) restores the BGP session and the second path.

ECMP hashes per flow, so a given ping uses one spine. To exercise the failure, take down the link the flow is actually using.

## Lessons learned

- **containerlab needs Docker Engine on the same machine, not Docker Desktop's.** With Docker Desktop's WSL integration, deploys failed with `namespace path not available`, because the engine runs in a separate WSL distro. Installing Docker Engine inside Ubuntu fixed it.
- **The Alpine host containers exit immediately** unless they are given a long-running command, so the hosts have `cmd: tail -f /dev/null`.
- **MAC entries age out.** `show evpn mac vni 100` is empty after a few minutes of silence, so generate a ping first.
- **vtysh prints warnings on every call** about a missing `/etc/frr/vtysh.conf`. They didn't affect any of the checks, and the saved outputs filter them with `2>/dev/null`.
- **ECMP is per flow.** One ping always uses one spine. Load sharing only shows up across many flows.

## Stretch goals

- [ ] L3 VNI with symmetric IRB and an anycast gateway (one VRF per tenant)
- [ ] Four leaves, two VNIs, and routing between them
- [ ] A dual-homed host with EVPN multihoming (ESI)
- [ ] Swap the leaves for SONiC VS or Nokia SR Linux to show multi-vendor work
- [ ] IPv6 underlay
- [ ] Robot Framework suite that automates the checks above
