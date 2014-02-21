## ovs-rstp  functional testing

**ovs-rstp** is an implementation of the Rapid Spanning Tree Protocol (RSTP) on the Open vSwitch virtual switch.  RSTP is defined [IEEE 802.1D-2004](http://standards.ieee.org/getieee802/download/802.1D-2004.pdf) as a set state machines that interoperates using shared variables.

**ovs-rstp**  source code is available on [GitHub](https://github.com/M3S/ovs-rstp/).

We describe here a set of functional tests on **ovs-rstp**: the first is performed by interconnecting several instances of ovs-rstp on a Mininet simulator, the second being an interoperability test with commercial switches. The document is based on ovs-rstp release [tag].

## Mininet testing
Our first tests have been carried out by interconnecting several PCs running ovs-rstp to check the correct negotiation of RSTP port roles and states both at startup and after the addition or the removal of links and switches.

The need to test our implementation on more complex networks drove us towards the use of [Mininet](http://mininet.org/) simulator with our modified Open vSwitch on nodes, which enabled us to create more complex topologies, with an arbitrary number of nodes and endpoints.

### Test topology
Figure 1 show the test network topology. There are four nodes, connected by five links and two endpoints, all the bridges and ports have the same priority The default priority for a bridge is 80:00, while for a port is 80.

![](img/m3s_logo.jpg)
