# Cisco Packet Tracer lab — VLAN segmentation and inter-VLAN routing

A self-contained network lab: two VLANs, an 802.1Q trunk, router-on-a-stick
inter-VLAN routing, and DHCP relay. Roughly 90 minutes to build from an empty canvas.

This is the network design that the Active Directory lab conceptually sits on.
Packet Tracer cannot run Active Directory — it simulates Cisco devices, not Windows
servers — so the two halves are **designed together but run separately**. Say that
plainly in your README. Claiming they are physically connected is the kind of thing
that falls apart in an interview.

---

## What you will end up with

| Capability | Proven by |
|---|---|
| VLAN segmentation | Two broadcast domains on one switch |
| 802.1Q trunking | Single link carrying both VLANs to the router |
| Inter-VLAN routing | A client in VLAN 20 reaching a server in VLAN 10 |
| DHCP relay | `ip helper-address` forwarding broadcasts across a subnet boundary |
| Layer 2 security | Port security and unused-port shutdown (extension 3) |

---

## Topology

```
                          ┌──────────────┐
                          │     R01      │
                          │  Cisco 2911  │
                          │              │
                          │ Gi0/0.10  ───┼── 192.168.10.1/24  (VLAN 10 gateway)
                          │ Gi0/0.20  ───┼── 192.168.20.1/24  (VLAN 20 gateway)
                          └──────┬───────┘
                                 │ Gi0/0
                                 │  802.1Q trunk — VLANs 10, 20
                                 │
                          ┌──────┴───────┐
                          │     SW01     │
                          │  Cisco 2960  │
                          │ 192.168.10.2 │
                          └──┬────────┬──┘
                    Fa0/1    │        │    Fa0/2
                  VLAN 10    │        │    VLAN 20
                             │        │
                     ┌───────┴──┐  ┌──┴───────┐
                     │   DC01   │  │   PC01   │
                     │ .10.10   │  │ .20.100  │
                     └──────────┘  └──────────┘
```

---

## Device list

Drag these from the bottom-left device panel:

| Device | Category | Model | Rename to |
|---|---|---|---|
| Router | Network Devices > Routers | **2911** | `R01` |
| Switch | Network Devices > Switches | **2960** | `SW01` |
| PC | End Devices > End Devices | **PC-PT** | `DC01` |
| PC | End Devices > End Devices | **PC-PT** | `PC01` |

To rename: click the device, then click its name label under the icon and type.

> Use the 2911 specifically. Older models like the 1841 have FastEthernet ports and
> the interface names in the config below will not match.

---

## Cabling

Use **Copper Straight-Through** (the solid black line in Connections).

| From | Port | To | Port |
|---|---|---|---|
| R01 | GigabitEthernet0/0 | SW01 | GigabitEthernet0/1 |
| SW01 | FastEthernet0/1 | DC01 | FastEthernet0 |
| SW01 | FastEthernet0/2 | PC01 | FastEthernet0 |

**The router's ports are administratively down by default.** The link light will stay
red until you issue `no shutdown` in the config below. This is expected — do not
re-cable trying to fix it.

Switch-to-switch or switch-to-router of the same "layer" would need a crossover
cable on real gear, but modern devices auto-negotiate (MDI-X) and Packet Tracer
simulates that, so straight-through is fine throughout.

---

## Step 1 — Configure SW01

Click SW01 → **CLI** tab → press Enter to get a prompt → paste:

```
enable
configure terminal

hostname SW01
no ip domain-lookup

! --- Create the VLANs ------------------------------------------------
vlan 10
 name SERVERS
vlan 20
 name CLIENTS
exit

! --- Access port to the domain controller ----------------------------
interface FastEthernet0/1
 description DC01 - domain controller
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
exit

! --- Access port to the client ---------------------------------------
interface FastEthernet0/2
 description PC01 - client workstation
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
exit

! --- Trunk to the router ---------------------------------------------
interface GigabitEthernet0/1
 description Trunk to R01 - carries VLAN 10 and 20
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit

! --- Management address ----------------------------------------------
interface vlan 10
 description Switch management
 ip address 192.168.10.2 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.10.1

end
write memory
```

**Two things worth understanding here.**

`spanning-tree portfast` puts an access port straight into forwarding instead of
waiting ~30 seconds through the listening and learning states. On a port connected to
a PC that delay is pure nuisance — and it is why a workstation sometimes fails to get
a DHCP lease on first boot. Never apply it to a port facing another switch.

`ip default-gateway` on a Layer 2 switch is not for routing user traffic. It only
tells the switch itself how to reply to management traffic from another subnet. The
2960 does not route.

---

## Step 2 — Configure R01

Click R01 → **CLI** tab. It may ask "Continue with configuration dialog? [yes/no]" —
answer **no**, then press Enter.

```
enable
configure terminal

hostname R01
no ip domain-lookup

! --- Physical interface must be up before subinterfaces work ----------
interface GigabitEthernet0/0
 description Trunk to SW01
 no ip address
 no shutdown
exit

! --- VLAN 10 : Servers ------------------------------------------------
interface GigabitEthernet0/0.10
 description Servers - VLAN 10 gateway
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
exit

! --- VLAN 20 : Clients ------------------------------------------------
interface GigabitEthernet0/0.20
 description Clients - VLAN 20 gateway
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 ip helper-address 192.168.10.10
exit

end
write memory
```

**The three things people get wrong here.**

The physical interface `Gi0/0` gets **no IP address** and must be `no shutdown`. The
addresses live on the subinterfaces. If the parent is down, every subinterface is
down with it.

`encapsulation dot1Q 10` must come **before** the `ip address` line. Reverse them and
IOS rejects the address.

The subinterface number and the VLAN ID do not technically have to match — `Gi0/0.99`
with `encapsulation dot1Q 10` is legal. But matching them is universal convention and
mismatching them will confuse anyone reading your config, including you in a month.

**Why `ip helper-address` is there:** a DHCP DISCOVER is a broadcast, and routers do
not forward broadcasts. With the DHCP server in VLAN 10 and clients in VLAN 20, that
request dies at the router unless you explicitly tell it to relay. Without this line,
clients sit on 169.254.x.x APIPA addresses forever. This is one of the best things in
the whole lab to be able to explain out loud.

**Do not also add `ip dhcp pool` on the router.** Pick one DHCP source. Running the
router's own DHCP *and* a relay to a server produces conflicting leases.

---

## Step 3 — Configure the end devices

Click **DC01** → **Desktop** tab → **IP Configuration** → **Static**:

| Field | Value |
|---|---|
| IPv4 Address | `192.168.10.10` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `192.168.10.1` |
| DNS Server | `192.168.10.10` |

Click **PC01** → **Desktop** → **IP Configuration** → **Static**:

| Field | Value |
|---|---|
| IPv4 Address | `192.168.20.100` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `192.168.20.1` |
| DNS Server | `192.168.10.10` |

> Leave these static for now. Selecting DHCP will fail, because nothing in this
> topology is currently handing out addresses — the helper-address points at
> `192.168.10.10`, which is a plain PC in Packet Tracer, not a DHCP server. Extension 1
> below fixes that properly.

---

## Step 4 — Verification

### From PC01

Desktop → Command Prompt:

```
ping 192.168.20.1
```
Its own gateway. Proves the access port and VLAN assignment are right.

```
ping 192.168.10.1
```
The other VLAN's gateway. Proves the trunk and subinterfaces are up.

```
ping 192.168.10.10
```
**The one that matters** — a host in VLAN 20 reaching a host in VLAN 10. Proves
end-to-end inter-VLAN routing.

The first ping of any sequence often times out while ARP resolves. That is normal.
Four replies out of five is a pass.

### On SW01

```
show vlan brief
```
VLAN 10 SERVERS should list `Fa0/1`; VLAN 20 CLIENTS should list `Fa0/2`. If a port
is sitting in VLAN 1, the `switchport access vlan` command did not take.

```
show interfaces trunk
```
Gi0/1 must appear, mode `on`, encapsulation `802.1q`, with **10,20** under both
"Vlans allowed" and "Vlans in spanning tree forwarding state". If this command
returns nothing, there is no trunk and inter-VLAN routing cannot work.

```
show interfaces status
```
Both access ports `connected`.

### On R01

```
show ip interface brief
```
`Gi0/0` up/up with no address; `Gi0/0.10` and `Gi0/0.20` up/up with their addresses.
Any "administratively down" means a missing `no shutdown` on the parent.

```
show ip route
```
Two directly-connected routes, `C 192.168.10.0/24` and `C 192.168.20.0/24`.

```
show vlans
```
Confirms the dot1Q subinterface-to-VLAN mapping.

---

## Step 5 — Watch it work (Simulation mode)

This is the feature that makes Packet Tracer worth using, and most people never
touch it.

1. Bottom-right, click **Simulation** (the stopwatch icon)
2. Click **Edit Filters** → **Show All/None** to clear → tick only **ICMP** and **ARP**
3. On PC01, open Command Prompt and run `ping 192.168.10.10`
4. Click **Capture / Forward** repeatedly and watch the packet move

You will see:

- ARP first — PC01 does not know its gateway's MAC address yet
- The frame reaching SW01 **untagged** on the access port
- SW01 adding an **802.1Q tag** as it forwards up the trunk
- R01 stripping the tag, routing between subinterfaces, re-tagging for VLAN 10
- SW01 stripping the tag again before delivery to DC01

Click any packet to open the PDU details and see the actual headers. Screenshot the
one showing the 802.1Q tag on the trunk — that single image communicates that you
understand tagging better than a paragraph of text would.

---

## Troubleshooting

| Symptom | Likely cause | Command to confirm |
|---|---|---|
| Can ping own gateway, not the other VLAN | Trunk not formed | `show interfaces trunk` — empty means no trunk |
| Nothing pings at all | Router interface still shut | `show ip interface brief` |
| Subinterface won't take an IP | `encapsulation dot1Q` issued after the address | Re-enter encapsulation first |
| Port in wrong VLAN | Typo, or command applied to the wrong interface | `show vlan brief` |
| Link light stays red | Missing `no shutdown`, or wrong cable type | `show interfaces status` |
| Client can't get DHCP across VLANs | Missing `ip helper-address` | `show running-config interface gi0/0.20` |
| Config lost after reopening the file | Never saved to NVRAM | `write memory` on every device |
| `show interfaces trunk` blank on 3560 | Encapsulation not set before trunk mode | 3560 needs `switchport trunk encapsulation dot1q` first |

**Save every device with `write memory`.** Packet Tracer saves the running config in
the `.pkt` file only if you have copied it to startup. Losing an hour of CLI work to
this is a rite of passage you can skip.

---

## Extensions

Do at least one. This is what lifts the lab above the version everyone else submits.

### 1. Real DHCP with relay (recommended — makes helper-address meaningful)

Replace DC01 with a **Server-PT** (End Devices → Server). Set it static to
`192.168.10.10`, then Services → **DHCP**:

| Field | Value |
|---|---|
| Pool name | `CLIENTS` |
| Default Gateway | `192.168.20.1` |
| DNS Server | `192.168.10.10` |
| Start IP | `192.168.20.100` |
| Subnet Mask | `255.255.255.0` |
| Max Users | `100` |

**Save** then **On**. Now set PC01 to DHCP — it should receive a lease from a server
in a different subnet, which only works because of `ip helper-address`. Screenshot
the lease.

Then remove the helper-address, renew, and watch it fail. Put it back. That
before-and-after is the single best thing you can put in your troubleshooting log.

### 2. A third VLAN

Add VLAN 30 `GUEST` on `192.168.30.0/24` with a new subinterface `Gi0/0.30`. Proves
the design scales rather than being copied once.

### 3. Layer 2 hardening

```
interface range FastEthernet0/3-24
 shutdown
 switchport access vlan 999
exit

interface FastEthernet0/2
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
 switchport port-security mac-address sticky
exit
```

Disabling unused ports and parking them in an unused VLAN is standard practice and
maps directly to ACSC Essential Eight thinking. Verify with
`show port-security interface fa0/2`.

### 4. Restrict guest access with an ACL

```
access-list 110 deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
access-list 110 permit ip any any

interface GigabitEthernet0/0.30
 ip access-group 110 in
exit
```

Guests reach the internet but not the server VLAN. Test by pinging from a VLAN 30
host to `192.168.10.10` — it should fail while other pings still work.

---

## What to screenshot

| File | Content |
|---|---|
| `07-packet-tracer-topology.png` | The full canvas with green link lights |
| `08-show-interfaces-trunk.png` | Trunk carrying VLANs 10 and 20 |
| `09-inter-vlan-ping.png` | PC01 successfully pinging 192.168.10.10 |
| `10-dot1q-tag-simulation.png` | PDU details showing the 802.1Q tag on the trunk |
| `11-show-vlan-brief.png` | Ports correctly assigned to VLANs |

---

## For your resume

> **Segmented Network Design** | Cisco Packet Tracer, 802.1Q, inter-VLAN routing
> - Designed and configured a two-VLAN network with an 802.1Q trunk and
>   router-on-a-stick inter-VLAN routing, verifying end-to-end reachability between
>   separated server and client subnets.
> - Implemented DHCP relay via `ip helper-address` so clients could obtain leases from
>   a server in a different subnet, and used Packet Tracer simulation mode to trace
>   frame tagging across the trunk.

Only claim the second bullet if you actually did extension 1.
