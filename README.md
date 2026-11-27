# Troubleshooting #37: Kiosk Reaches Other Kiosks but Not Payments

_Level: Easy — BuildTheNet 3D Sandbox troubleshooting — Host configuration_

**Status: Verified.** Completed on 2026-11-27; every requirement was machine-checked against the network built in BuildTheNet and passed.

Snapshot taken 2026-11-27. Built in a simulation — no physical or production equipment was involved.

## The ticket

**Reported symptom:** Kiosk-3 reaches the other kiosks but not the payments server in the server VLAN.

Helpdesk Ticket #137: A kiosk on the Aruba campus can reach other kiosks on its segment but cannot reach PaymentsSrv (192.168.40.20) in the server VLAN. The other kiosks have no problem with payments.

_Area: Host configuration_

## Required resolution

Fix Kiosk-3 so it reaches PaymentsSrv, without changing the router or the server.

## Checks

| # | Check | Status | Checked by |
|---|---|---|---|
| 1 | Kiosk-3 to PaymentsSrv works | Passed | Sandbox check |
| 2 | Kiosk-3 FastEthernet0 keeps its documented addressing | Passed | Sandbox check |
| 3 | PaymentsSrv keeps its documented addressing | Passed | Sandbox check |
| 4 | ARU-GW keeps its documented addressing | Passed | Sandbox check |

## Root cause

Kiosk-3 has an empty defaultGateway, so nothing off-subnet is reachable.

## The fix

What was changed to resolve the ticket, compared with the network as it was reported:

Compared with the starting topology, the learner changed the configuration of 1 device.

**Kiosk-3**

```diff
+ default-gateway 192.168.30.1
```

## Result

Every check passed on this snapshot:

> Kiosk-3 has a gateway and reaches the payments server.

## Topology

![Topology diagram](topology.svg)

## Addressing

| Device | Interface | Address | Mask | Mode | Gateway |
|---|---|---|---|---|---|
| ARU-GW | 1/1/1 | 192.168.30.1/24 | 255.255.255.0 | routed |  |
| ARU-GW | 1/1/2 | 192.168.40.1/24 | 255.255.255.0 | routed |  |
| Kiosk-3 | FastEthernet0 | 192.168.30.60/24 | 255.255.255.0 | VLAN 1 | 192.168.30.1 |
| PaymentsSrv | FastEthernet0 | 192.168.40.20/24 | 255.255.255.0 | VLAN 1 | 192.168.40.1 |

## Device configurations

Running-configs as `show running-config` prints them in the BuildTheNet sandbox. Passwords, secrets, keys and SNMP communities are replaced with `<removed>`.

- [ARU-GW](configs/ARU-GW.txt)

---

Built on [BuildTheNet](https://www.buildthenet.io/sandbox)
