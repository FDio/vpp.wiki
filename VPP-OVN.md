## Contents

* [1 Project HotDog](#project-hotdog)
  * [1.1 Introduction](#introduction)
  * [1.2 Work list](#work-list)
  * [1.3 Testing](#testing)
  * [1.4 Contacts](#contacts)
  * [1.5 Useful links](#useful-links)

## Project HotDog

### Introduction

Integration of OVN and VPP. The initial phase is to integrate VPP as a VTEP gateway to OVN.
ovn-controller-vtep is a simple agent written in Python that uses the VTEP OVSDB database on one side and programs the VPP data-plane on the other.

The agent uses the <https://github.com/openvswitch/ovs/tree/master/python/ovs> OVS Python language binding to communicate with the hardware\_vtep database over OVSDB.

ovs.db manages a cached copy of the OVSDB database. We can do something similar for VPP, where the VPP side of the agent maintains a local cached copy of VPP's interfaces, interface state, VLANs etc.

[ovn-controller-vpp git repository](https://github.com/vpp-dev/ovn-controller-vpp)

### Work list

| Task | Owner | Planned Release | Status | Description |
| --- | --- | --- | --- | --- |
| Integration Bridge |  |  |  | VPP configured to participate in OVN integration bridge. VPP configured separately from agent? |
| Initialise connection to OVSDB |  |  |  | Register in the Physical\_Switch table (ports, tunnels) in hardware\_vtep database. Populate Physical\_Port table. |
| VPP Python interface abstraction |  |  |  | Cache and monitor VPP's interface table, VLAN mapping, ACLs etc. |
| Logical\_Switch and Logical\_Binding table |  |  |  |  |
| Ucast\_Macs\_Local and Ucast\_Mcast\_Remote tables |  |  |  |  |
| ACL integration |  |  |  | Monitor VTEP ACL table and populate ACLs in VPP |
| BFD to tunnel endpoint |  |  |  | Monitor remote tunnel endpoints using BFD. BFD parameters and configuration from the VTEP Tunnel table. |
| Logical\_Router Table |  |  |  | Bridge to VRF |
| Support for multicast MACs? |  |  |  |  |
| Arp\_Sources\_Local and Arp\_Sources\_Remote tables |  |  |  |  |
| Geneve support |  |  |  |  |

### Testing

Integration tests will be achieved by extending the existing testing tool coming with ovs/ovn (*make check TESTSUITEFLAGS='-k ovn'*). Specific tests cases will be built for that purpose.

### Contacts

* Jerome Tollet: email
* Ole Troan: email

### Useful links

* [vtep.5](http://openvswitch.org/support/dist-docs/vtep.5.html)
* [ovn-controller-vtep.8](http://openvswitch.org/support/dist-docs/ovn-controller-vtep.8.html)
* [ovn-architecture.7](http://openvswitch.org/support/dist-docs/ovn-architecture.7.html)
