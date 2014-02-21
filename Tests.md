## ovs-rstp  functional testing

**ovs-rstp** is an implementation of the Rapid Spanning Tree Protocol (RSTP) on the Open vSwitch virtual switch.  RSTP is defined [IEEE 802.1D-2004](http://standards.ieee.org/getieee802/download/802.1D-2004.pdf) as a set state machines that interoperates using shared variables.

**ovs-rstp**  source code is available on [GitHub](https://github.com/M3S/ovs-rstp/).

We describe here a set of functional tests on **ovs-rstp**: the first is performed by interconnecting several instances of ovs-rstp on a Mininet simulator, the second being an interoperability test with commercial switches. The document is based on ovs-rstp release [tag].

## Mininet testing
Our first tests have been carried out by interconnecting several PCs running ovs-rstp to check the correct negotiation of RSTP port roles and states both at startup and after the addition or the removal of links and switches.

The need to test our implementation on more complex networks drove us towards the use of [Mininet](http://mininet.org/) simulator with our modified Open vSwitch on nodes, which enabled us to create more complex topologies, with an arbitrary number of nodes and endpoints.

### Test topology
Next figure shows the test network topology. There are four nodes, connected by five links and two endpoints, all the bridges and ports have the same priority The default priority for a bridge is 80:00, while for a port is 80.

![](img/fig1.png)

### Network configuration at startup
Every bridge port can be in the following **states**:
* (D) Discarding Port: a port that receives and processes Bridge Protocol Data Units (BPDUs), it does not execute the learning and forwarding processes;
* (L) Learning Port: a port that receives and processes BPDUs, executes the learning process, but not the forwarding one;
* (F) Forwarding Port: a port that receives and processes BPDUs and executes both the learning and the forwarding processes.

RSTP assign to each port a role, which determines the port state. The possible roles are:
* (R) Root Port: the port which can reach the Root Bridge with the lower path cost;
* (D) Designated Port: a port that serves a LAN, allowing it to reach the Root Bridge with the lower cost available;
* (A) Alternate Port: a port that offers an alternative path towards the Root Bridge; it can be used when a fault occurres;
* (B) Backup Port: a port that provides an alternative path towards the Root Bridge to a LAN;
* (D) Disabled Port: a non-operative port, excluded from the active topology.

![](img/legenda.png)

RSTP configures the network as shown in next figure. The Root Bridge is the one with the lower bridge ID and any other bridge configures its own ports to reach it with the lower cost. In this case the Root Bridge is OVS-bridge1 and because all the links have the same cost, the choice is made based on the port IDs (the lower the better). Links with a red "X" are excluded from the active topology.

![](img/fig2.png)

As an example, the command ovs-vsctl list b s4 shows the information about the OVS-bridge4:

```
root@mininet-vm:/home/mininet# ovs-vsctl list b s4
_uuid               : 78ebdd83-85e6-4e5d-ac58-b5a880da8305
controller          : []
datapath_id         : "0000000000000004"
datapath_type       : ""
external_ids        : {}
fail_mode           : standalone
flood_vlans         : []
flow_tables         : {}
ipfix               : []
mirrors             : []
name                : "s4"
netflow             : []
other_config        : {datapath-id="0000000000000004", rstp-address="44:44:44:44:44:44"}
ports               : [021969ad-364a-49b6-9333-d03db5d0dc20, 433aeb44-e02c-43a7-ae7c-fa0609959bee, 79dafe49-62c0-4d8f-b435-54f65d835c1d, 947659fa-f20f-42bb-863c-50409d530394, dea63ffe-45b6-491a-9dec-ee38ead4f7a5]
protocols           : []
rstp_enable         : true
rstp_status         : {rstp_bridge_id="80:00:44:44:44:44:44:44", rstp_bridge_port_id="80:04", rstp_designated_id="80:00:11:11:11:11:11:11", rstp_designated_port_id="80:03", rstp_root_id="80:00:11:11:11:11:11:11", rstp_root_path_cost="00:00:07:D0"}
sflow               : []
status              : {}
stp_enable          : false
```

In the _rstp\_status_ field it is possible to notice that _OVS-bridge4_ recognizes _OVS-bridge1_ as the Root Bridge and that it can be reached from the interface _eth4_. Interfaces _eth2_ and _eth3_ are set to _Alternate/Discarding_ to avoid network loops.

If h1 pings h2, packets will flow towards _OVS-bridge3_, _OVS-bridge1_ and _OVS-bridge4_.

```
mininet> h1 ping h2
PING 10.0.0.2 (10.0.0.2) 56(84) bytes of data.
64 bytes from 10.0.0.2: icmp_req=1 ttl=64 time=997 ms
64 bytes from 10.0.0.2: icmp_req=2 ttl=64 time=0.031 ms
64 bytes from 10.0.0.2: icmp_req=3 ttl=64 time=0.625 ms
64 bytes from 10.0.0.2: icmp_req=4 ttl=64 time=0.051 ms
```

_OVS-bridge2_ will send BPDUs on its interfaces, containing information about the Root Bridge, the cost to reach it, its own ID and its own port ID.

```
root@mininet-vm:/home/mininet# tcpdump -i s2-eth2 -X
tcpdump: WARNING: s2-eth2: no IPv4 address assigned
tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on s2-eth2, link-type EN10MB (Ethernet), capture size 65535 bytes
14:29:07.189363 STP 802.1w, Rapid STP, Flags [Learn, Forward], bridge-id 8000.22:22:22:22:22:22.8002, length 36
        0x0000:  4242 0300 0002 023c 8000 1111 1111 1111  BB.....<........
        0x0010:  0000 07d0 8000 2222 2222 2222 8002 0100  ......""""""....
        0x0020:  1400 0200 0f00 00        
```

### Changing the root bridge
In order to force a different root bridge, we modify _OVS-bridge2_ priority:
```
ovs-vsctl set Bridge s2 other_config:rstp-priority=28672
```

RSTP reconfigures the network and the bridges will update their configurations as shown in next figure.

![](img/fig3.png)

Now, for example, _OVS-bridge4_ recognizes OVS-bridge2 as the Root Bridge.

```
root@mininet-vm:/home/mininet# ovs-vsctl list b s4
_uuid               : 78ebdd83-85e6-4e5d-ac58-b5a880da8305
controller          : []
datapath_id         : "0000000000000004"
datapath_type       : ""
external_ids        : {}
fail_mode           : standalone
flood_vlans         : []
flow_tables         : {}
ipfix               : []
mirrors             : []
name                : "s4"
netflow             : []
other_config        : {datapath-id="0000000000000004", rstp-address="44:44:44:44:44:44"}
ports               : [021969ad-364a-49b6-9333-d03db5d0dc20, 433aeb44-e02c-43a7-ae7c-fa0609959bee, 79dafe49-62c0-4d8f-b435-54f65d835c1d, 947659fa-f20f-42bb-863c-50409d530394, dea63ffe-45b6-491a-9dec-ee38ead4f7a5]
protocols           : []
rstp_enable         : true
rstp_status         : {rstp_bridge_id="80:00:44:44:44:44:44:44", rstp_bridge_port_id="80:03", rstp_designated_id="70:00:22:22:22:22:22:22", rstp_designated_port_id="80:02", rstp_root_id="70:00:22:22:22:22:22:22", rstp_root_path_cost="00:00:07:D0"}
sflow               : []
status              : {}
stp_enable          : false
```

_OVS-bridge2_ will now send BPDUs saying to be the Root Bridge.

```
root@mininet-vm:/home/mininet# tcpdump -i s2-eth2 -X
tcpdump: WARNING: s2-eth2: no IPv4 address assigned
tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on s2-eth2, link-type EN10MB (Ethernet), capture size 65535 bytes
15:07:06.156597 STP 802.1w, Rapid STP, Flags [Learn, Forward], bridge-id 7000.22:22:22:22:22:22.8002, length 36
        0x0000:  4242 0300 0002 023c 7000 2222 2222 2222  BB.....<p.""""""
        0x0010:  0000 0000 7000 2222 2222 2222 8002 0000  ....p.""""""....
        0x0020:  1400 0200 0f00 00
```

### Faults
We simulate now the fault of the 1-2 link. RSTP reconfigures the network as shown in next figure.

![](img/fig4.png)

Before this fault, _OVS-bridge1_ reached the Root Bridge directly with a cost of 2000.
```
rstp_status         : {rstp_bridge_id="80:00:11:11:11:11:11:11", rstp_bridge_port_id="80:01", rstp_designated_id="70:00:22:22:22:22:22:22", rstp_designated_port_id="80:01", rstp_root_id="70:00:22:22:22:22:22:22", rstp_root_path_cost="00:00:07:D0"}
```

After the fault it can reach the Root Bridge from _OVS-bridge4_, with two hops and cost 4000.
```
rstp_status         : {rstp_bridge_id="80:00:11:11:11:11:11:11", rstp_bridge_port_id="80:03", rstp_designated_id="80:00:44:44:44:44:44:44", rstp_designated_port_id="80:04", rstp_root_id="70:00:22:22:22:22:22:22", rstp_root_path_cost="00:00:0F:A0"}
```

## Interoperability Testing
We perfomed an interoperability test between ovs-rstp and two commercial switches: a Cisco 3550 and a MikroTik Routerboard 750, connected as shown in next figure.

![](img/fig5.png)

We then monitored the Root Bridge election processRSTP configured the network as shown in Figure 6. The Cisco 3550 is elected as the Root Bridge, due to its lower ID.

![](img/fig6.png)

Next figure shows the Cisco information about the Spanning Tree. Being the Root Bridge, all its ports are Designated/Forwarding.

![](img/fig7.png)

The Mikrotik bridge configuration shows that the Cisco is the Root Bridge, reachable from the eth5 interface.

![](img/fig8.png)

_OVS-bridge1_ also shows the correct Root Bridge:
```
root@ipc001:/home/user/ovs17/openvswitch# ovs-vsctl list b
_uuid               : 1bfc1663-0f8d-4b1d-9348-2f19a63175ce
controller          : []
datapath_id         : "0000003018aae7ad"
datapath_type       : ""
external_ids        : {}
fail_mode           : []
flood_vlans         : []
flow_tables         : {}
ipfix               : []
mirrors             : []
name                : "br0"
netflow             : []
other_config        : {rstp-address="11:11:11:11:11:11"}
ports               : [33942e4e-929c-40ea-8dbc-4e1b7b165924, 590ff9d9-b7ef-41f3-a678-874dca5b1033, e832ae35-5eb6-493b-8c62-942724fc562a]
protocols           : []
rstp_enable         : true
rstp_status         : {rstp_bridge_id="80:00:11:11:11:11:11:11", rstp_bridge_port_id="80:04", rstp_designated_id="80:00:00:0D:BC:4B:B7:00", rstp_designated_port_id="80:02", rstp_root_id="80:00:00:0D:BC:4B:B7:00", rstp_root_path_cost="00:03:0D:40"}
sflow               : []
status              : {}
stp_enable          : false



root@ipc001:/home/user/ovs17/openvswitch# ovs-vsctl list p
_uuid               : e832ae35-5eb6-493b-8c62-942724fc562a
bond_downdelay      : 0
bond_fake_iface     : false
bond_mode           : []
bond_updelay        : 0
external_ids        : {}
fake_bridge         : false
interfaces          : [70b9a2c8-f14f-43b0-850a-ac6ee5ad4a87]
lacp                : []
mac                 : []
name                : "eth3"
other_config        : {rstp-port-num="3"}
qos                 : []
rstp_statistics     : {rstp_rx_count=3598, rstp_tx_count=0, rstp_uptime=7130}
rstp_status         : {rstp_port_id="80:03", rstp_port_role=Alternate, rstp_port_state=Discarding}
statistics          : {}
status              : {}
tag                 : []
trunks              : []
vlan_mode           : []

_uuid               : 590ff9d9-b7ef-41f3-a678-874dca5b1033
bond_downdelay      : 0
bond_fake_iface     : false
bond_mode           : []
bond_updelay        : 0
external_ids        : {}
fake_bridge         : false
interfaces          : [f134c23b-4bb8-4fcf-b183-b400a1561c7b]
lacp                : []
mac                 : []
name                : "eth4"
other_config        : {rstp-port-num="4"}
qos                 : []
rstp_statistics     : {rstp_rx_count=3607, rstp_tx_count=0, rstp_uptime=8842}
rstp_status         : {rstp_port_id="80:04", rstp_port_role=Root, rstp_port_state=Forwarding}
statistics          : {}
status              : {}
tag                 : []
trunks              : []
vlan_mode           : []
```

And so does _OVS-bridge2_:
```
root@b004:~/openvswitch# ovs-vsctl list b
_uuid               : 0cbf7e33-8aff-43a6-9d2f-e44aa62d63e6
controller          : []
datapath_id         : "000000101859baa1"
datapath_type       : ""
external_ids        : {}
fail_mode           : []
flood_vlans         : []
flow_tables         : {}
ipfix               : []
mirrors             : []
name                : "br0"
netflow             : []
other_config        : {rstp-address="22:22:22:22:22:22"}
ports               : [15b87663-51d6-47fc-ba9a-4bc6475513ff, a1ab9d51-0dd2-4a61-8ae9-a5a058663fbf, f9bf328e-4e88-4e96-8f0d-d36640c1b477]
protocols           : []
rstp_enable         : true
rstp_status         : {rstp_bridge_id="80:00:22:22:22:22:22:22", rstp_bridge_port_id="80:03", rstp_designated_id="80:00:00:0D:BC:4B:B7:00", rstp_designated_port_id="80:03", rstp_root_id="80:00:00:0D:BC:4B:B7:00", rstp_root_path_cost="00:03:0D:40"}
sflow               : []
status              : {}
stp_enable          : false



root@b004:~/openvswitch# ovs-vsctl list p
_uuid               : a1ab9d51-0dd2-4a61-8ae9-a5a058663fbf
bond_downdelay      : 0
bond_fake_iface     : false
bond_mode           : []
bond_updelay        : 0
external_ids        : {}
fake_bridge         : false
interfaces          : [d629a327-2e97-4eaa-b426-068b7b04e00b]
lacp                : []
mac                 : []
name                : "eth4"
other_config        : {rstp-port-num="4"}
qos                 : []
rstp_statistics     : {rstp_rx_count=3558, rstp_tx_count=0, rstp_uptime=7070}
rstp_status         : {rstp_port_id="80:04", rstp_port_role=Alternate, rstp_port_state=Discarding}
statistics          : {}
status              : {}
tag                 : []
trunks              : []
vlan_mode           : []

_uuid               : f9bf328e-4e88-4e96-8f0d-d36640c1b477
bond_downdelay      : 0
bond_fake_iface     : false
bond_mode           : []
bond_updelay        : 0
external_ids        : {}
fake_bridge         : false
interfaces          : [15893a9b-cd53-4cb9-8212-55267004d334]
lacp                : []
mac                 : []
name                : "eth3"
other_config        : {rstp-port-num="3"}
qos                 : []
rstp_statistics     : {rstp_rx_count=3209, rstp_tx_count=0, rstp_uptime=7070}
rstp_status         : {rstp_port_id="80:03", rstp_port_role=Root, rstp_port_state=Forwarding}
statistics          : {}
status              : {}
tag                 : []
trunks              : []
vlan_mode           : []
```

We set the Mikrotik Routerboard priority to 70:00, in order for it to be the Root Bridge. RSTP reconfigures the network as shown in next figure.

![](img/fig9.png)

The Mikrotik Routerboard information panel shows itself as the Root Bridge.

![](img/fig10.png)

The Cisco 3550 has updated its information as well:

![](img/fig11.png)

_OVS-bridge1_ shows the new Root Bridge information:
```
root@ipc001:/home/user/ovs17/openvswitch# ovs-vsctl list b
_uuid               : 1bfc1663-0f8d-4b1d-9348-2f19a63175ce
controller          : []
datapath_id         : "0000003018aae7ad"
datapath_type       : ""
external_ids        : {}
fail_mode           : []
flood_vlans         : []
flow_tables         : {}
ipfix               : []
mirrors             : []
name                : "br0"
netflow             : []
other_config        : {rstp-address="11:11:11:11:11:11"}
ports               : [33942e4e-929c-40ea-8dbc-4e1b7b165924, 590ff9d9-b7ef-41f3-a678-874dca5b1033, e832ae35-5eb6-493b-8c62-942724fc562a]
protocols           : []
rstp_enable         : true
rstp_status         : {rstp_bridge_id="80:00:11:11:11:11:11:11", rstp_bridge_port_id="80:03", rstp_designated_id="70:00:33:33:33:33:33:33", rstp_designated_port_id="80:02", rstp_root_id="70:00:33:33:33:33:33:33", rstp_root_path_cost="00:03:0D:40"}
sflow               : []
status              : {}
stp_enable          : false



root@ipc001:/home/user/ovs17/openvswitch# ovs-vsctl list p
_uuid               : e832ae35-5eb6-493b-8c62-942724fc562a
bond_downdelay      : 0
bond_fake_iface     : false
bond_mode           : []
bond_updelay        : 0
external_ids        : {}
fake_bridge         : false
interfaces          : [70b9a2c8-f14f-43b0-850a-ac6ee5ad4a87]
lacp                : []
mac                 : []
name                : "eth3"
other_config        : {rstp-port-num="3"}
qos                 : []
rstp_statistics     : {rstp_rx_count=3520, rstp_tx_count=0, rstp_uptime=6981}
rstp_status         : {rstp_port_id="80:03", rstp_port_role=Root, rstp_port_state=Forwarding}
statistics          : {}
status              : {}
tag                 : []
trunks              : []
vlan_mode           : []

_uuid               : 590ff9d9-b7ef-41f3-a678-874dca5b1033
bond_downdelay      : 0
bond_fake_iface     : false
bond_mode           : []
bond_updelay        : 0
external_ids        : {}
fake_bridge         : false
interfaces          : [f134c23b-4bb8-4fcf-b183-b400a1561c7b]
lacp                : []
mac                 : []
name                : "eth4"
other_config        : {rstp-port-num="4"}
qos                 : []
rstp_statistics     : {rstp_rx_count=3529, rstp_tx_count=0, rstp_uptime=8693}
rstp_status         : {rstp_port_id="80:04", rstp_port_role=Alternate, rstp_port_state=Discarding}
statistics          : {}
status              : {}
tag                 : []
trunks              : []
vlan_mode           : []
```

And so does _OVS-bridge2_:
```
root@b004:~/openvswitch# ovs-vsctl list b
_uuid               : 0cbf7e33-8aff-43a6-9d2f-e44aa62d63e6
controller          : []
datapath_id         : "000000101859baa1"
datapath_type       : ""
external_ids        : {}
fail_mode           : []
flood_vlans         : []
flow_tables         : {}
ipfix               : []
mirrors             : []
name                : "br0"
netflow             : []
other_config        : {rstp-address="22:22:22:22:22:22"}
ports               : [15b87663-51d6-47fc-ba9a-4bc6475513ff, a1ab9d51-0dd2-4a61-8ae9-a5a058663fbf, f9bf328e-4e88-4e96-8f0d-d36640c1b477]
protocols           : []
rstp_enable         : true
rstp_status         : {rstp_bridge_id="80:00:22:22:22:22:22:22", rstp_bridge_port_id="80:04", rstp_designated_id="70:00:33:33:33:33:33:33", rstp_designated_port_id="80:03", rstp_root_id="70:00:33:33:33:33:33:33", rstp_root_path_cost="00:03:0D:40"}
sflow               : []
status              : {}
stp_enable          : false



root@b004:~/openvswitch# ovs-vsctl list p
_uuid               : a1ab9d51-0dd2-4a61-8ae9-a5a058663fbf
bond_downdelay      : 0
bond_fake_iface     : false
bond_mode           : []
bond_updelay        : 0
external_ids        : {}
fake_bridge         : false
interfaces          : [d629a327-2e97-4eaa-b426-068b7b04e00b]
lacp                : []
mac                 : []
name                : "eth4"
other_config        : {rstp-port-num="4"}
qos                 : []
rstp_statistics     : {rstp_rx_count=3511, rstp_tx_count=0, rstp_uptime=6985}
rstp_status         : {rstp_port_id="80:04", rstp_port_role=Root, rstp_port_state=Forwarding}
statistics          : {}
status              : {}
tag                 : []
trunks              : []
vlan_mode           : []

_uuid               : f9bf328e-4e88-4e96-8f0d-d36640c1b477
bond_downdelay      : 0
bond_fake_iface     : false
bond_mode           : []
bond_updelay        : 0
external_ids        : {}
fake_bridge         : false
interfaces          : [15893a9b-cd53-4cb9-8212-55267004d334]
lacp                : []
mac                 : []
name                : "eth3"
other_config        : {rstp-port-num="3"}
qos                 : []
rstp_statistics     : {rstp_rx_count=3163, rstp_tx_count=0, rstp_uptime=6985}
rstp_status         : {rstp_port_id="80:03", rstp_port_role=Alternate, rstp_port_state=Discarding}
statistics          : {}
status              : {}
tag                 : []
trunks              : []
vlan_mode           : []
```

We now simulate a fault on the eth5 interface of the Mikrotik bridge. The Cisco will lose direct connection with the Root Bridge and RSTP will provide an alternative path to reach it.

RSTP reconfigures the network as shown in next figure.

![](img/fig12.png)

The Mikrotik configuration does not change, while the Cisco 3550 updates its own configuration:

![](img/fig13.png)

_OVS-bridge1_ and _OVS-bridge2_ offer alternative paths towards the Root Bridge to the Cisco 3550, which chooses the one offered from _OVS-bridge1_, because the Cisco 3550 has a lower ID.

```
root@ipc001:/home/user/ovs17/openvswitch# ovs-vsctl list b
_uuid               : 1bfc1663-0f8d-4b1d-9348-2f19a63175ce
controller          : []
datapath_id         : "0000003018aae7ad"
datapath_type       : ""
external_ids        : {}
fail_mode           : []
flood_vlans         : []
flow_tables         : {}
ipfix               : []
mirrors             : []
name                : "br0"
netflow             : []
other_config        : {rstp-address="11:11:11:11:11:11"}
ports               : [33942e4e-929c-40ea-8dbc-4e1b7b165924, 590ff9d9-b7ef-41f3-a678-874dca5b1033, e832ae35-5eb6-493b-8c62-942724fc562a]
protocols           : []
rstp_enable         : true
rstp_status         : {rstp_bridge_id="80:00:11:11:11:11:11:11", rstp_bridge_port_id="80:03", rstp_designated_id="70:00:33:33:33:33:33:33", rstp_designated_port_id="80:02", rstp_root_id="70:00:33:33:33:33:33:33", rstp_root_path_cost="00:03:0D:40"}
sflow               : []
status              : {}
stp_enable          : false



root@ipc001:/home/user/ovs17/openvswitch# ovs-vsctl list p
_uuid               : e832ae35-5eb6-493b-8c62-942724fc562a
bond_downdelay      : 0
bond_fake_iface     : false
bond_mode           : []
bond_updelay        : 0
external_ids        : {}
fake_bridge         : false
interfaces          : [70b9a2c8-f14f-43b0-850a-ac6ee5ad4a87]
lacp                : []
mac                 : []
name                : "eth3"
other_config        : {rstp-port-num="3"}
qos                 : []
rstp_statistics     : {rstp_rx_count=3343, rstp_tx_count=0, rstp_uptime=6632}
rstp_status         : {rstp_port_id="80:03", rstp_port_role=Root, rstp_port_state=Forwarding}
statistics          : {}
status              : {}
tag                 : []
trunks              : []
vlan_mode           : []

_uuid               : 590ff9d9-b7ef-41f3-a678-874dca5b1033
bond_downdelay      : 0
bond_fake_iface     : false
bond_mode           : []
bond_updelay        : 0
external_ids        : {}
fake_bridge         : false
interfaces          : [f134c23b-4bb8-4fcf-b183-b400a1561c7b]
lacp                : []
mac                 : []
name                : "eth4"
other_config        : {rstp-port-num="4"}
qos                 : []
rstp_statistics     : {rstp_rx_count=3349, rstp_tx_count=1, rstp_uptime=8344}
rstp_status         : {rstp_port_id="80:04", rstp_port_role=Designated, rstp_port_state=Forwarding}
statistics          : {}
status              : {}
tag                 : []
trunks              : []
vlan_mode           : []
```

```
root@b004:~/openvswitch# ovs-vsctl list b
_uuid               : 0cbf7e33-8aff-43a6-9d2f-e44aa62d63e6
controller          : []
datapath_id         : "000000101859baa1"
datapath_type       : ""
external_ids        : {}
fail_mode           : []
flood_vlans         : []
flow_tables         : {}
ipfix               : []
mirrors             : []
name                : "br0"
netflow             : []
other_config        : {rstp-address="22:22:22:22:22:22"}
ports               : [15b87663-51d6-47fc-ba9a-4bc6475513ff, a1ab9d51-0dd2-4a61-8ae9-a5a058663fbf, f9bf328e-4e88-4e96-8f0d-d36640c1b477]
protocols           : []
rstp_enable         : true
rstp_status         : {rstp_bridge_id="80:00:22:22:22:22:22:22", rstp_bridge_port_id="80:04", rstp_designated_id="70:00:33:33:33:33:33:33", rstp_designated_port_id="80:03", rstp_root_id="70:00:33:33:33:33:33:33", rstp_root_path_cost="00:03:0D:40"}
sflow               : []
status              : {}
stp_enable          : false




root@b004:~/openvswitch# ovs-vsctl list p
_uuid               : a1ab9d51-0dd2-4a61-8ae9-a5a058663fbf
bond_downdelay      : 0
bond_fake_iface     : false
bond_mode           : []
bond_updelay        : 0
external_ids        : {}
fake_bridge         : false
interfaces          : [d629a327-2e97-4eaa-b426-068b7b04e00b]
lacp                : []
mac                 : []
name                : "eth4"
other_config        : {rstp-port-num="4"}
qos                 : []
rstp_statistics     : {rstp_rx_count=3290, rstp_tx_count=0, rstp_uptime=6547}
rstp_status         : {rstp_port_id="80:04", rstp_port_role=Root, rstp_port_state=Forwarding}
statistics          : {}
status              : {}
tag                 : []
trunks              : []
vlan_mode           : []

_uuid               : f9bf328e-4e88-4e96-8f0d-d36640c1b477
bond_downdelay      : 0
bond_fake_iface     : false
bond_mode           : []
bond_updelay        : 0
external_ids        : {}
fake_bridge         : false
interfaces          : [15893a9b-cd53-4cb9-8212-55267004d334]
lacp                : []
mac                 : []
name                : "eth3"
other_config        : {rstp-port-num="3"}
qos                 : []
rstp_statistics     : {rstp_rx_count=3114, rstp_tx_count=1, rstp_uptime=6547}
rstp_status         : {rstp_port_id="80:03", rstp_port_role=Designated, rstp_port_state=Forwarding}
statistics          : {}
status              : {}
tag                 : []
trunks              : []
vlan_mode           : []
```


