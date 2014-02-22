We perfomed an interoperability test between ovs-rstp and two commercial switches: a Cisco 3550 and a MikroTik Routerboard 750, connected as shown in the next figure.

![](img/fig5.png)

We then monitored the Root Bridge election process. RSTP configured the network as shown in Figure 6. The Cisco 3550 is elected as the Root Bridge, due to its lower ID.

![](img/fig6.png)

The next figure shows the Cisco information about the Spanning Tree. Being the Root Bridge, all its ports are Designated/Forwarding.

![](img/fig7.png)

The MikroTik bridge configuration shows that the Cisco is the Root Bridge, reachable from the eth5 interface.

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

We set the MikroTik Routerboard priority to 70:00, in order for it to be the Root Bridge. RSTP reconfigures the network as shown in the next figure.

![](img/fig9.png)

The MikroTik Routerboard information panel shows itself as the Root Bridge.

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

We now simulate a fault on the eth5 interface of the MikroTik bridge. The Cisco will lose direct connection with the Root Bridge and RSTP will provide an alternative path to reach it.

RSTP reconfigures the network as shown in the next figure.

![](img/fig12.png)

The MikroTik configuration does not change, while the Cisco 3550 updates its own configuration:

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


