# FortiGate Site-to-Site VPN

Two independent FortiGate VM firewalls (HQ and Branch) connected by a
site-to-site IPsec VPN tunnel, built manually via CLI in VMware Workstation.

## Objectives
- Deploy two independent FortiGate VM instances for an HQ and a Branch site
- Configure NAT, static routing, and firewall policies on each site
- Establish a site-to-site IPsec VPN tunnel (IKEv2, pre-shared key)
- Verify the negotiation channel is live with a packet capture
- Document the build, topology, and troubleshooting process in full

## Topology

| Site   | Interface | Role           | Address             |
|--------|-----------|----------------|----------------------|
| HQ     | port1     | WAN (shared)   | 192.168.72.128/24   |
| HQ     | port2     | LAN            | 192.168.136.10/24   |
| Branch | port1     | WAN (shared)   | 192.168.72.130/24   |
| Branch | port2     | LAN            | 192.168.50.254/24   |

VPN tunnel: IKEv2, pre-shared key authentication, AES256-SHA256 proposal —
named `HQ-to-Branch` / `Branch-to-HQ`.

## Status

| Component                           | Status                                      |
|--------------------------------------|----------------------------------------------|
| HQ FortiGate — interfaces, LAN       | Complete                                     |
| Branch FortiGate — interfaces, LAN   | Complete (re-addressed during troubleshooting) |
| IPsec Phase 1 (IKE negotiation)      | **Established** — confirmed live via packet capture |
| IPsec Phase 2 (data-plane SA)        | **Pending** — most consistent with a trial-license restriction |
| Firewall policies (both sides)       | Complete                                     |
| Static routing (both sides)          | Complete                                     |

## Evidence

See [`/screenshots`](./screenshots) for:
- Build overview (all four VMs)
- Firewall policy configuration
- Phase 1 (IKE) Security Association established
- Phase 2 tunnel selectors
- Routing table showing traffic routed via the tunnel
- Packet capture of live IKE (UDP 500) negotiation between HQ and Branch

Full write-up with figures: [`/docs/FortiGate_Site-to-Site_VPN_Report.pdf`](./docs)

## Configuration

See [`/configs`](./configs) for the CLI configuration from both firewalls
(Phase 1/Phase 2 and firewall policies). Pre-shared keys are redacted.

## Troubleshooting Highlights

- Diagnosed and resolved a FortiGate license invalidation caused by an unsafe VM shutdown
- Identified that a cloned VM retained an unregistered placeholder license serial
- Traced a persistent Branch-site connectivity fault to an IP address conflict
  between the FortiGate LAN interface and VMware's own host-only virtual adapter —
  diagnosed using interface checks, packet captures, and Windows network configuration review
- Worked around a GUI wizard object-count limitation on the trial license by
  configuring the VPN directly through the CLI
- Investigated the Phase 2 negotiation failure using IKE debug and flow-trace
  tools; selectors, policies, and routes were all confirmed correct, pointing
  to a trial-license restriction on Phase 2 SA creation

## Tools Used

VMware Workstation, FortiGate VM, Alpine Linux (LAN test hosts)

## Skills Demonstrated

FortiGate CLI configuration, IPsec (IKEv2) Phase 1/2, firewall policies,
static routing, VMware VM cloning and virtual network troubleshooting,
packet capture analysis, systematic fault isolation across routing, Layer 2,
licensing, and host networking layers.
