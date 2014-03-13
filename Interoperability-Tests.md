We perfomed a set of interoperability tests between **ovs-rstp** and two commercial switches: a _Cisco Catalyst 3550_ and a _MikroTik Routerboard 750_, connected as shown in the next figure.

![](img/fig5.png)

We then monitored the Root Bridge election process. RSTP configured the network as shown in the next figure. The Cisco 3550 is elected as the Root Bridge, due to its lower ID. The MikroTik Routerboard reaches the Root Bridge with cost 10, while _OVS-bridge1_ and _OVS-bridge2_ reach it with cost 200000, so they set their ports towards the MikroTik Routerboard in the Alternate role.

![](img/fig6.png)

The next figure shows the Cisco information about the Spanning Tree. Being the Root Bridge, all its ports are Designated/Forwarding.

![](img/fig7.png)

The MikroTik bridge configuration shows that the Cisco is the Root Bridge, reachable from the eth5 interface.

![](img/fig8.png)

_OVS-bridge1_ also shows the correct Root Bridge:
```
root@ipc001:/home/user/ovs17/openvswitch# ovs-vsctl list b
...
other_config        : {rstp-address="11:11:11:11:11:11"}
ports               : [33942e4e-929c-40ea-8dbc-4e1b7b165924, 590ff9d9-b7ef-41f3-a678-874dca5b1033, e832ae35-5eb6-493b-8c62-942724fc562a]
protocols           : []
rstp_enable         : true
rstp_status         : {rstp_bridge_id="80:00:11:11:11:11:11:11", rstp_bridge_port_id="80:04", rstp_designated_id="80:00:00:0D:BC:4B:B7:00", rstp_designated_port_id="80:02", rstp_root_id="80:00:00:0D:BC:4B:B7:00", rstp_root_path_cost="00:03:0D:40"}


root@ipc001:/home/user/ovs17/openvswitch# ovs-vsctl list p
...
name                : "eth3"
other_config        : {rstp-port-num="3"}
rstp_statistics     : {rstp_rx_count=3598, rstp_tx_count=0, rstp_uptime=7130}
rstp_status         : {rstp_port_id="80:03", rstp_port_role=Alternate, rstp_port_state=Discarding}
...
name                : "eth4"
other_config        : {rstp-port-num="4"}
rstp_statistics     : {rstp_rx_count=3607, rstp_tx_count=0, rstp_uptime=8842}
rstp_status         : {rstp_port_id="80:04", rstp_port_role=Root, rstp_port_state=Forwarding}
```

And so does _OVS-bridge2_:
```
root@b004:~/openvswitch# ovs-vsctl list b
other_config        : {rstp-address="22:22:22:22:22:22"}
ports               : [15b87663-51d6-47fc-ba9a-4bc6475513ff, a1ab9d51-0dd2-4a61-8ae9-a5a058663fbf, f9bf328e-4e88-4e96-8f0d-d36640c1b477]
protocols           : []
rstp_enable         : true
rstp_status         : {rstp_bridge_id="80:00:22:22:22:22:22:22", rstp_bridge_port_id="80:03", rstp_designated_id="80:00:00:0D:BC:4B:B7:00", rstp_designated_port_id="80:03", rstp_root_id="80:00:00:0D:BC:4B:B7:00", rstp_root_path_cost="00:03:0D:40"}

root@b004:~/openvswitch# ovs-vsctl list p
...
name                : "eth3"
other_config        : {rstp-port-num="3"}
rstp_statistics     : {rstp_rx_count=3209, rstp_tx_count=0, rstp_uptime=7070}
rstp_status         : {rstp_port_id="80:03", rstp_port_role=Root, rstp_port_state=Forwarding}
...
name                : "eth4"
other_config        : {rstp-port-num="4"}
rstp_statistics     : {rstp_rx_count=3558, rstp_tx_count=0, rstp_uptime=7070}
rstp_status         : {rstp_port_id="80:04", rstp_port_role=Alternate, rstp_port_state=Discarding}
```

### Changing the root bridge
We now set the MikroTik Routerboard priority to `70:00`, in order for it to become the Root Bridge. RSTP reconfigures the network as shown in the next figure.

![](img/fig9.png)

The MikroTik Routerboard information panel shows itself as the Root Bridge.

![](img/fig10.png)

The Cisco 3550 has updated its information as well:

![](img/fig11.png)

_OVS-bridge1_ and _OVS-bridge2_ update their configurations with the new Root Bridge information.

```
root@ipc001:/home/user/ovs17/openvswitch# ovs-vsctl list b
other_config        : {rstp-address="11:11:11:11:11:11"}
ports               : [33942e4e-929c-40ea-8dbc-4e1b7b165924, 590ff9d9-b7ef-41f3-a678-874dca5b1033, e832ae35-5eb6-493b-8c62-942724fc562a]
protocols           : []
rstp_enable         : true
rstp_status         : {rstp_bridge_id="80:00:11:11:11:11:11:11", rstp_bridge_port_id="80:03", rstp_designated_id="70:00:33:33:33:33:33:33", rstp_designated_port_id="80:02", rstp_root_id="70:00:33:33:33:33:33:33", rstp_root_path_cost="00:03:0D:40"}

root@ipc001:/home/user/ovs17/openvswitch# ovs-vsctl list p
...
name                : "eth3"
other_config        : {rstp-port-num="3"}
rstp_statistics     : {rstp_rx_count=3520, rstp_tx_count=0, rstp_uptime=6981}
rstp_status         : {rstp_port_id="80:03", rstp_port_role=Root, rstp_port_state=Forwarding}
...
name                : "eth4"
other_config        : {rstp-port-num="4"}
rstp_statistics     : {rstp_rx_count=3529, rstp_tx_count=0, rstp_uptime=8693}
rstp_status         : {rstp_port_id="80:04", rstp_port_role=Alternate, rstp_port_state=Discarding}
```

```
root@b004:~/openvswitch# ovs-vsctl list b
other_config        : {rstp-address="22:22:22:22:22:22"}
ports               : [15b87663-51d6-47fc-ba9a-4bc6475513ff, a1ab9d51-0dd2-4a61-8ae9-a5a058663fbf, f9bf328e-4e88-4e96-8f0d-d36640c1b477]
protocols           : []
rstp_enable         : true
rstp_status         : {rstp_bridge_id="80:00:22:22:22:22:22:22", rstp_bridge_port_id="80:04", rstp_designated_id="70:00:33:33:33:33:33:33", rstp_designated_port_id="80:03", rstp_root_id="70:00:33:33:33:33:33:33", rstp_root_path_cost="00:03:0D:40"}

root@b004:~/openvswitch# ovs-vsctl list p
...
name                : "eth3"
other_config        : {rstp-port-num="3"}
qos                 : []
rstp_statistics     : {rstp_rx_count=3163, rstp_tx_count=0, rstp_uptime=6985}
rstp_status         : {rstp_port_id="80:03", rstp_port_role=Alternate, rstp_port_state=Discarding}
...
name                : "eth4"
other_config        : {rstp-port-num="4"}
qos                 : []
rstp_statistics     : {rstp_rx_count=3511, rstp_tx_count=0, rstp_uptime=6985}
rstp_status         : {rstp_port_id="80:04", rstp_port_role=Root, rstp_port_state=Forwarding}
```
### Faults
We now simulate a fault on the eth5 interface of the MikroTik bridge. The Cisco will lose direct connection with the Root Bridge and RSTP will provide an alternative path to reach it.

RSTP reconfigures the network as shown in the next figure.

![](img/fig12.png)

The MikroTik configuration does not change, while the Cisco 3550 updates its own configuration:

![](img/fig13.png)

_OVS-bridge1_ and _OVS-bridge2_ offer alternative paths towards the Root Bridge to the Cisco 3550, which chooses the one offered from _OVS-bridge1_, because the Cisco 3550 has a lower ID.

```
root@ipc001:/home/user/ovs17/openvswitch# ovs-vsctl list b
...
other_config        : {rstp-address="11:11:11:11:11:11"}
ports               : [33942e4e-929c-40ea-8dbc-4e1b7b165924, 590ff9d9-b7ef-41f3-a678-874dca5b1033, e832ae35-5eb6-493b-8c62-942724fc562a]
rstp_enable         : true
rstp_status         : {rstp_bridge_id="80:00:11:11:11:11:11:11", rstp_bridge_port_id="80:03", rstp_designated_id="70:00:33:33:33:33:33:33", rstp_designated_port_id="80:02", rstp_root_id="70:00:33:33:33:33:33:33", rstp_root_path_cost="00:03:0D:40"}
...
root@ipc001:/home/user/ovs17/openvswitch# ovs-vsctl list p
...
name                : "eth3"
other_config        : {rstp-port-num="3"}
rstp_statistics     : {rstp_rx_count=3343, rstp_tx_count=0, rstp_uptime=6632}
rstp_status         : {rstp_port_id="80:03", rstp_port_role=Root, rstp_port_state=Forwarding}
...
name                : "eth4"
other_config        : {rstp-port-num="4"}
rstp_statistics     : {rstp_rx_count=3349, rstp_tx_count=1, rstp_uptime=8344}
rstp_status         : {rstp_port_id="80:04", rstp_port_role=Designated, rstp_port_state=Forwarding}
```

```
root@b004:~/openvswitch# ovs-vsctl list b
...
other_config        : {rstp-address="22:22:22:22:22:22"}
ports               : [15b87663-51d6-47fc-ba9a-4bc6475513ff, a1ab9d51-0dd2-4a61-8ae9-a5a058663fbf, f9bf328e-4e88-4e96-8f0d-d36640c1b477]
rstp_enable         : true
rstp_status         : {rstp_bridge_id="80:00:22:22:22:22:22:22", rstp_bridge_port_id="80:04", rstp_designated_id="70:00:33:33:33:33:33:33", rstp_designated_port_id="80:03", rstp_root_id="70:00:33:33:33:33:33:33", rstp_root_path_cost="00:03:0D:40"}
...
root@b004:~/openvswitch# ovs-vsctl list p
...
name                : "eth3"
other_config        : {rstp-port-num="3"}
rstp_statistics     : {rstp_rx_count=3114, rstp_tx_count=1, rstp_uptime=6547}
rstp_status         : {rstp_port_id="80:03", rstp_port_role=Designated, rstp_port_state=Forwarding}
...
name                : "eth4"
other_config        : {rstp-port-num="4"}
rstp_statistics     : {rstp_rx_count=3290, rstp_tx_count=0, rstp_uptime=6547}
rstp_status         : {rstp_port_id="80:04", rstp_port_role=Root, rstp_port_state=Forwarding}
```


