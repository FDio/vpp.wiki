## Contents

* [1 VPP NAT implementation](#vpp-nat-implementation)
  * [1.1 Introduction](#introduction)
  * [1.2 Requirements](#requirements)
  * [1.3 Work list](#work-list)
  * [1.4 NAT44](#nat44)
    * [1.4.1 API](#api)
    * [1.4.2 CLI](#cli)
      * [1.4.2.1 Enable NAT44 feature example](#enable-nat44-feature-example)
      * [1.4.2.2 Enable NAT44 as an interface output feature (postrouting in2out translation) example](#enable-nat44-as-an-interface-output-feature-postrouting-in2out-translation-example)
      * [1.4.2.3 NAT44 add pool address example](#nat44-add-pool-address-example)
      * [1.4.2.4 NAT44 add pool address for specific tenant](#nat44-add-pool-address-for-specific-tenant)
      * [1.4.2.5 1:1 NAT example](#11-nat-example)
      * [1.4.2.6 1:1 NAT with ports example](#11-nat-with-ports-example)
      * [1.4.2.7 Set NAT plugin workers example](#set-nat-plugin-workers-example)
      * [1.4.2.8 Enable NAT plugin IPFIX logging example](#enable-nat-plugin-ipfix-logging-example)
      * [1.4.2.9 Add NAT44 pool address from specific (DHCP addressed) interface example](#add-nat44-pool-address-from-specific-dhcp-addressed-interface-example)
      * [1.4.2.10 1:1 NAT for DHCP addressed interface example](#11-nat-for-dhcp-addressed-interface-example)
      * [1.4.2.11 Service load balancing using NAT44](#service-load-balancing-using-nat44)
      * [1.4.2.12 Delete NAT44 session](#delete-nat44-session)
      * [1.4.2.13 Port set NAT44](#port-set-nat44)
      * [1.4.2.14 Identity NAT44](#identity-nat44)
      * [1.4.2.15 Twice (double) NAT44](#twice-double-nat44)
      * [1.4.2.16 Enable or disable forwarding](#enable-or-disable-forwarding)
    * [1.4.3 Startup config](#startup-config)
    * [1.4.4 NAT44 packet path](#nat44-packet-path)
      * [1.4.4.1 in2out (receive non-translated packet)](#in2out-receive-non-translated-packet)
        * [1.4.4.1.1 Node nat44-in2out-worker-handoff](#node-nat44-in2out-worker-handoff)
        * [1.4.4.1.2 Node nat44-in2out](#node-nat44-in2out)
        * [1.4.4.1.3 Node nat44-in2out-slow-path](#node-nat44-in2out-slow-path)
      * [1.4.4.2 out2in (receive translated packet)](#out2in-receive-translated-packet)
        * [1.4.4.2.1 Node nat44-out2in-worker-hadoff](#node-nat44-out2in-worker-hadoff)
        * [1.4.4.2.2 Node nat44-out2in](#node-nat44-out2in)
      * [1.4.4.3 Data structures](#data-structures)
        * [1.4.4.3.1 snat\_main\_t](#snat-main-t)
        * [1.4.4.3.2 snat\_main\_per\_thread\_data\_t](#snat-main-per-thread-data-t)
        * [1.4.4.3.3 snat\_user\_t](#snat-user-t)
        * [1.4.4.3.4 snat\_session\_t](#snat-session-t)
        * [1.4.4.3.5 snat\_session\_key\_t](#snat-session-key-t)
        * [1.4.4.3.6 snat\_user\_key\_t](#snat-user-key-t)
  * [1.5 NAT IPFIX logging](#nat-ipfix-logging)
  * [1.6 CGN - deterministic NAT](#cgn-deterministic-nat)
    * [1.6.1 IPFIX templates](#ipfix-templates)
    * [1.6.2 Startup config](#startup-config-2)
    * [1.6.3 CLI](#cli-2)
    * [1.6.4 Example configuration](#example-configuration)
    * [1.6.5 API](#api-2)
    * [1.6.6 Memory requirements](#memory-requirements)
  * [1.7 DS-Lite](#ds-lite)
    * [1.7.1 CLI](#cli-3)
    * [1.7.2 Example configuration AFTR element](#example-configuration-aftr-element)
    * [1.7.3 Example configuration B4 element (CE)](#example-configuration-b4-element-ce)
    * [1.7.4 API](#api-3)
  * [1.8 Stateful NAT64](#stateful-nat64)
    * [1.8.1 TODO list](#todo-list)
    * [1.8.2 CLI](#cli-4)
    * [1.8.3 Example configuration](#example-configuration-2)
    * [1.8.4 API](#api-4)
  * [1.9 464XLAT](#464xlat)
    * [1.9.1 Example setup](#example-setup)
  * [1.10 NAT plugin virtual fragmentation reassembly](#nat-plugin-virtual-fragmentation-reassembly)
    * [1.10.1 CLI](#cli-5)
    * [1.10.2 API](#api-5)
  * [1.11 YANG model](#yang-model)
  * [1.12 References](#references)

# VPP NAT implementation

## Introduction

The VPP NAT is an implementation of NAT44 and NAT64. It is a plugin and is meant to replace the VCGN component.
The target use case is a general IPv4 CPE NAT, a CGN and to act as a NAT44 in a Openstack deployment.

It is intended to be pluggable, in the sense that it should be possible to plug the NAT44 function together with the MAP-E IPv4 to IPv6 translator to create a MAP-E CE, likewise one can plug the NAT44 together with MAP-T to create a MAP-T CE or 464XLAT.

NAT44 features are tracked as they are developed in the following [VPP-441](https://jira.fd.io/browse/VPP-441) and NAT64 [VPP-707](https://jira.fd.io/browse/VPP-707).

## Requirements

* Scale to millions of bindings
* Performance goal of 10Mpps/core.
* Configurable address and port selection algorithm.
* User quotas for sessions.
* Thread safe
* Efficient port utilisation. Endpoint independent for applications requiring it, address and port filtering otherwise
* No ALGs
* Configurable IP address pooling behavour
* Plugable with MAP-E/T to create MAP-E/T CE, 464XLAT
* Stateful NAT64
* Support for NAT on a stick (single inside / outside interface)

## Work list

| Task | Owner | Planned Release | Status | Description |
| --- | --- | --- | --- | --- |
| 1:1 NAT | Matus | 0 | Committed | [VPP-339](https://jira.fd.io/browse/VPP-339) |
| 1:1 NAT with ports | Matus | 0 | Committed | [VPP-339](https://jira.fd.io/browse/VPP-339) |
| 1:1 NAT with disabled dynamic translation | Matus | 0 | Committed | [VPP-339](https://jira.fd.io/browse/VPP-339) add "static mapping only [connection tracking]" to snat startup config. |
| VRF awareness | Matus | 0 | Committed | [VPP-339](https://jira.fd.io/browse/VPP-339) One tenant == One VRF. One VRF == multiple interfaces / multiple subnets, add vrf to static mapping API/CLI. |
| 1:1 NAT delete and dump API | Matus | 0 | Committed | [VPP-339](https://jira.fd.io/browse/VPP-339) |
| SNAT: Delete and dump addresses | Matus | 0 | Committed | [VPP-453](https://jira.fd.io/browse/VPP-453) |
| Multiple inside interface - Multiple subnets | Matus | 0 | DONE | [VPP-447](https://jira.fd.io/browse/VPP-447) Multiple inside interfaces for the same "tenant" with non-overlapping address space. |
| Inside overlapping interfaces | Matus | 0 | Committed | [VPP-446](https://jira.fd.io/browse/VPP-446) Tenants on separate interfaces, separate VRFs with overlapping address space. |
| Thread safe | Matus | 0 | Committed | [VPP-443](https://jira.fd.io/browse/VPP-443) All traffic corresponding to a specific session to be handled by a CPU core. |
| SNAT: Dump API for in and out interfaces | Matus | 0 | Committed | [VPP-459](https://jira.fd.io/browse/VPP-459) |
| SNAT: Address range overlapping | Matus | 0 | Committed | [VPP-478](https://jira.fd.io/browse/VPP-478) |
| API (Java and Python) |  | 0 | Done | [HONEYCOMB-135](https://jira.fd.io/browse/HONEYCOMB-135) SNAT - Honeycomb |
| SNAT: make test | Matus |  | [DONE](https://gerrit.fd.io/r/#/c/4147/) |  |
| Hairpinning | Matus | 1 | DONE | [VPP-444](https://jira.fd.io/browse/VPP-444) Hosts communicating behind the same NAT using the external representation of their address. [hairpinning](https://tools.ietf.org/html/rfc4787#section-6) |
| Logging | Matus | 17.04 | DONE | [VPP-445](https://jira.fd.io/browse/VPP-445) Netflow - IPFix |
| CGN: Deterministic NAT | Matus | 17.04 | DONE | [VPP-623](https://jira.fd.io/browse/VPP-623) |
| Port allocation per protocol | Matus | 17.04 | DONE | CGN [VPP-622](https://jira.fd.io/browse/VPP-622) |
| SNAT: static mappings for dhcp addressed interfaces | Matus | 17.04 | DONE | home gateway [VPP-590](https://jira.fd.io/browse/VPP-590) |
| SNAT: Add outside addresses to FIB | Matus | 17.04 | DONE | FDS [VPP-613](https://jira.fd.io/browse/VPP-613) |
| SNAT: Add setting of tenant VRF id for NAT pool addresses | Juraj | 17.04 | DONE | Openstack [VPP-641](https://jira.fd.io/browse/VPP-641) |
| SNAT: Performance | Matus | 17.10, 18.01 | WIP | 10Mpps/core. Linear scaling with number of cores. [VPP-832](https://jira.fd.io/browse/VPP-832) (some performance improvements in 17.10) |
| Scale |  |  |  | 10 million sessions. |
| Input ACL support before NAT |  |  |  |  |
| Multiple outside interfaces |  |  |  |  |
| ICMP error packet translation | Juraj | 17.04 | DONE | [VPP-629](https://jira.fd.io/browse/VPP-629) |
| DS-lite | Matus | 18.01 | DONE | [VPP-1040](https://jira.fd.io/browse/VPP-1040) |
| NAT64 | Matus | 17.07 | DONE | [VPP-699](https://jira.fd.io/browse/VPP-699), some stuff done [details here](https://wiki.fd.io/view/VPP/SNAT#TODO_list) |
| IP fragmentation | Matus | 18.01 | DONE | [VPP-890](https://jira.fd.io/browse/VPP-890) |
| PCP |  | No plan. |  |  |
| SNAT: Fallback to 3-tuple key for non TCP/UDP sessions | Matus | 17.10 | DONE | [VPP-884](https://jira.fd.io/browse/VPP-884) |
| Syslog: Log sessions | Matus |  |  |  |
| One armed NAT | Matus | 18.01 | DONE | [VPP-1035](https://jira.fd.io/browse/VPP-1035) |
| TCP MSS clamping |  | ? |  |  |
| Fragmentation of Outgoing Packets |  | ? |  | [RFC4787 section 10](https://tools.ietf.org/html/rfc4787#section-10) |
| in2out translation as an output feature on the outside interface | Matus | 17.10 | DONE | fix for [VPP-903](https://jira.fd.io/browse/VPP-903), [hairpinning](https://jira.fd.io/browse/VPP-913) |
| Destination NAT44 with load-balancing | Matus | 17.10 | DONE | [VPP-954](https://jira.fd.io/browse/VPP-954) |
| Rename snat plugin | Matus | 17.10 | DONE | [VPP-955](https://jira.fd.io/browse/VPP-955) |
| Twice NAT44 | Matus | 18.01 | DONE | [VPP-969](https://jira.fd.io/browse/VPP-969) |
| delete NAT44 session API/CLI | Matus | 18.01 | DONE | [VPP-1041](https://jira.fd.io/browse/VPP-1041) |
| CGN: VRF awareness |  |  |  |  |
| NAT44: port restricted allocation mode | Matus | 18.01 | DONE | For the MAP-T/E/LW46 CPE limit port choice based on PSID [VPP-1048](https://jira.fd.io/browse/VPP-1048) |
| DHCPv6 option for DS-Lite |  |  |  |  |

## NAT44

From 18.07 release NAT44 code has been splitted to vanilla NAT44 and extra features NAT44 - endpoint dependent mode.

NAT44 endpoint dependent mode enables endpoint dependent filtering and mapping for all sessions needed by some features. Some existing functionality such as service load balancing, twice nat, out2in-only static mappings, unknown protocol dynamic translations and forwarding feature with dynamic translations are now available only in endpoint dependent mode. Endpoint dependent mode use 6-tuple (source IP address, source port, target IP address, target port, protocol, FIB table index) session hash table key instead of 4-tuple (source IP address, source port, protocol, FIB table index).

To enable NAT plugin endpoint dependent mode add following to statrup config:

```
nat { endpoint-dependent }
```

### API

show NAT plugin startup config:

```
define nat_show_config {
 u32 client_index;
 u32 context;
};
define nat_show_config_reply {
 u32 context;
 i32 retval;
 u8 static_mapping_only;
 u8 static_mapping_connection_tracking;
 u8 deterministic;
 u32 translation_buckets;
 u32 translation_memory_size;
 u32 user_buckets;
 u32 user_memory_size;
 u32 max_translations_per_user;
 u32 outside_vrf_id;
 u32 inside_vrf_id;
};
```

set NAT plugin workers:

```
define nat_set_workers {
 u32 client_index;
 u32 context;
 u64 worker_mask;
};
```

dump NAT plugin workers:

```
define nat_worker_dump {
 u32 client_index;
 u32 context;
};
define nat_worker_details {
 u32 context;
 u32 worker_index;
 u32 lcore_id;
 u8 name[64];
};
```

enable/disable NAT IPFIX logging:

```
define nat_ipfix_enable_disable {
 u32 client_index;
 u32 context;
 u32 domain_id;
 u16 src_port;
 u8 enable;
};
```

add/delete NAT44 address range (twice\_nat endpoint dependent mode only):

```
define nat44_add_del_address_range {
 u32 client_index;
 u32 context;
 u8 first_ip_address[4];
 u8 last_ip_address[4];
 u32 vrf_id;
 u8 twice_nat;
 u8 is_add;
};
```

dump NAT44 addresses:

```
define nat44_address_dump {
 u32 client_index;
 u32 context;
};
define nat44_address_details {
 u32 context;
 u8 ip_address[4];
 u8 twice_nat;
 u32 vrf_id;
};
```

enable/disable NAT44 feature on the interface:

```
define nat44_interface_add_del_feature {
 u32 client_index;
 u32 context;
 u8 is_add;
 u8 is_inside;
 u32 sw_if_index;
};
```

dump interfaces with NAT44 feature:

```
define nat44_interface_dump {
 u32 client_index;
 u32 context;
};
define nat44_interface_details {
 u32 context;
 u8 is_inside;
 u32 sw_if_index;
};
```

add/delete 1:1 NAT (twice\_nat/out2in\_only endpoint dependent mode only):

```
define nat44_add_del_static_mapping {
 u32 client_index;
 u32 context;
 u8 is_add;
 u8 addr_only;
 u8 local_ip_address[4];
 u8 external_ip_address[4];
 u8 protocol;
 u16 local_port;
 u16 external_port;
 u32 external_sw_if_index;
 u32 vrf_id;
 u8 twice_nat;
 u8 out2in_only;
 u8 tag[64];
};
```

dump 1:1 NAT:

```
define nat44_static_mapping_dump {
 u32 client_index;
 u32 context;
};
define nat44_static_mapping_details {
 u32 context;
 u8 addr_only;
 u8 local_ip_address[4];
 u8 external_ip_address[4];
 u8 protocol;
 u16 local_port;
 u16 external_port;
 u32 external_sw_if_index;
 u32 vrf_id;
 u8 twice_nat;
 u8 out2in_only;
 u8 tag[64];
};
```

add/delete NAT44 pool address from specific interface (twice\_nat endpoint dependent mode only):

```
define nat44_add_del_interface_addr {
 u32 client_index;
 u32 context;
 u8 is_add;
 u8 twice_nat;
 u32 sw_if_index;
};
```

dump NAT44 pool addresses interfaces:

```
define nat44_interface_addr_dump {
 u32 client_index;
 u32 context;
};
define nat44_interface_addr_details {
 u32 context;
 u32 sw_if_index;
 u8 twice_nat;
};
```

dump NAT44 users:

```
nat44_user_dump {
 u32 client_index;
 u32 context;
};
define nat44_user_details {
 u32 context;
 u32 vrf_id;
 u8 ip_address[4];
 u32 nsessions;
 u32 nstaticsessions;
};
```

dump NAT44 user's sessions:

```
define nat44_user_session_dump {
 u32 client_index;
 u32 context;
 u8 ip_address[4];
 u32 vrf_id;
};
define nat44_user_session_details {
 u32 context;
 u8 outside_ip_address[4];
 u16 outside_port;
 u8 inside_ip_address[4];
 u16 inside_port;
 u16 protocol;
 u8 is_static;
 u64 last_heard;
 u64 total_bytes;
 u32 total_pkts;
 u8 is_twicenat;
 u8 ext_host_valid;
 u8 ext_host_address[4];
 u16 ext_host_port;
 u8 ext_host_nat_address[4];
 u16 ext_host_nat_port;
};
```

enable/disbale NAT44 as an interface output feature (postrouting in2out translation):

```
define nat44_interface_add_del_output_feature {
 u32 client_index;
 u32 context;
 u8 is_add;
 u8 is_inside;
 u32 sw_if_index;
};
```

dump interfaces with NAT44 output feature:

```
define nat44_interface_output_feature_dump {
 u32 client_index;
 u32 context;
};
define nat44_interface_output_feature_details {
 u32 context;
 u8 is_inside;
 u32 sw_if_index;
};
```

Add/delete NAT44 static mapping with load balancing (endpoint dependent mode only):

```
typeonly define nat44_lb_addr_port {
 u8 addr[4];
 u16 port;
 u8 probability;
};
define nat44_add_del_lb_static_mapping {
 u32 client_index;
 u32 context;
 u8 is_add;
 u8 external_addr[4];
 u16 external_port;
 u8 protocol;
 u32 vrf_id;
 u8 twice_nat;
 u8 out2in_only;
 u8 tag[64];
 u8 local_num;
 vl_api_nat44_lb_addr_port_t locals[local_num];
};
```

Dump NAT44 static mapping with load balancing:

```
define nat44_lb_static_mapping_dump {
 u32 client_index;
 u32 context;
}; 
define nat44_lb_static_mapping_details {
 u32 context;
 u8 external_addr[4];
 u16 external_port;
 u8 protocol;
 u32 vrf_id;
 u8 twice_nat;
 u8 out2in_only;
 u8 tag[64];
 u8 local_num;
 vl_api_nat44_lb_addr_port_t locals[local_num];
};
```

Delete NAT44 session:

```
define nat44_del_session {
 u32 client_index;
 u32 context;
 u8 is_in;
 u8 address[4];
 u8 protocol;
 u16 port;
 u32 vrf_id;
 u8 ext_host_valid;
 u8 ext_host_address[4];
 u16 ext_host_port;
};
```

Add/delete NAT44 identity mapping:

```
define nat44_add_del_identity_mapping {
 u32 client_index;
 u32 context;
 u8 is_add;
 u8 addr_only;
 u8 ip_address[4];
 u8 protocol;
 u16 port;
 u32 sw_if_index;
 u32 vrf_id;
 u8 tag[64];
};
```

Dump NAT44 identity mappings:

```
define nat44_identity_mapping_dump {
 u32 client_index;
 u32 context;
};
define nat44_identity_mapping_details {
 u32 context;
 u8 addr_only;
 u8 ip_address[4];
 u8 protocol;
 u16 port;
 u32 sw_if_index;
 u32 vrf_id;
 u8 tag[64];
};
```

### CLI

```
set interface nat44 in <intfc> out <intfc> [output-feature] [del]
show nat44 interfaces
nat44 add address <ip4-range-start> [- <ip4-range-end>] [tenant-vrf <vrf-id>] [twice-nat] [del]
show nat44 addresses
nat44 add static mapping tcp|udp|icmp local <ip4-addr> [<port>] external (<ip4-addr>|<intfc>) [<port>] [vrf <table-id>] [twice-nat] [out2in-only] [del]
nat44 add load-balancing static mapping protocol tcp|udp external <addr>:<port> local <addr>:<port> probability <n> [vrf <table-id>] [twice-nat] [out2in-only] [del]
nat44 add identity mapping <interface>|<ip4-addr> [<protocol> <port>] [vrf <table-id>] [del]
show nat44 static mappings
set nat workers <workers-list>
show nat workers
nat ipfix logging [domain <domain-id>] [src-port <port>] [disable]
nat44 add interface address <interface> [twice-nat] [del]
show nat44 interface address
nat44 del session in|out <addr>:<port> tcp|udp|icmp [vrf <id>] [external-host <addr>:<port>]
show nat44 sessions [detail]
nat addr-port-assignment-alg default | map-e psid <n> psid-offset <n> psid-len <n> | port-range <start-port> - <end-port>
nat44 forwarding enable|disable
```

#### Enable NAT44 feature example

To enable NAT44 feature with local network interface GigabitEthernet0/8/0 use:

```
vpp# set interface nat44 in GigabitEthernet0/8/0
```

To enable NAT44 feature with external network interface GigabitEthernet0/a/0 use:

```
vpp# set interface nat44 out GigabitEthernet0/a/0
```

#### Enable NAT44 as an interface output feature (postrouting in2out translation) example

To enable NAT44 as an interface output feature with local network interface GigabitEthernet0/8/0 and external network interface GigabitEthernet0/a/0 use:

```
vpp# set interface nat44 in GigabitEthernet0/8/0 out GigabitEthernet0/a/0 output-feature
```

#### NAT44 add pool address example

To add NAT44 pool address use:

```
vpp# nat44 add address 172.16.1.3
vpp# nat44 add address 172.16.2.2 - 172.16.2.24
```

#### NAT44 add pool address for specific tenant

To add NAT44 pool address for specific tenant (identified by VRF id) use:

```
vpp# nat44 add address 172.16.1.3 tenant-vrf 10
vpp# nat44 add address 172.16.2.2 - 172.16.2.24 tenant-vrf 20
```

#### 1:1 NAT example

To create static mapping between local address 10.0.0.3 and external address 4.4.4.4 use:

```
vpp# nat44 add static mapping local 10.0.0.3 external 4.4.4.4
```

#### 1:1 NAT with ports example

If not running "static mapping only" NAT plugin mode first use:

```
vpp# nat44 add address 4.4.4.4
```

To create static mapping between local host address 10.0.0.3 port 6303 and external address 4.4.4.4 port 3606 for TCP protocol use:

```
vpp# nat44 add static mapping tcp local 10.0.0.3 6303 external 4.4.4.4 3606
```

#### Set NAT plugin workers example

To set NAT plugin workers (2 or more workers available, by default NAT plugin use all available worker threads) use:

```
vpp# set nat workers 0-1
```

#### Enable NAT plugin IPFIX logging example

To set IPFIX exporter use:

```
vpp# set ipfix exporter collector 10.10.10.3 src 10.10.10.1
```

To enable NAT plugin IPFIX logging use:

```
vpp# nat ipfix logging
```

#### Add NAT44 pool address from specific (DHCP addressed) interface example

To add NAT44 pool address from specific interface use:

```
vpp# nat44 add interface address GigabitEthernet0/8/0
```

#### 1:1 NAT for DHCP addressed interface example

To add static mapping for DHCP addressed interface use (First you need to add interface to NAT44 pool when using static mapping with port):

```
vpp# nat44 add static mapping tcp local 10.0.0.3 6303 external GigabitEthernet0/a/0 3606
```

#### Service load balancing using NAT44

Users that access the local service from external network will access the service using a single IP address and TCP/UDP port number, however NAT plugin is used to load share traffic to multiple servers based on the probability distribution you give it.

First add external address to NAT44 pool:

```
vpp# nat44 add address 1.2.3.4
```

To add static mapping with load balancing for service with external IP address 1.2.3.4 and TCP port 80 and mapped to 2 local servers 10.100.10.10:8080 and 10.100.10.20:8080 with probability 80% resp. 20% use:

```
vpp# nat44 add load-balancing static mapping protocol tcp external 1.2.3.4:80 local 10.100.10.10:8080 probability 80 local 10.100.10.20:8080 probability 20
```

Note: endpoint dependent mode only

#### Delete NAT44 session

To administratively delete NAT44 session by inside address and port use:

```
vpp# nat44 del session in 10.0.0.3:6303 tcp
```

To administratively delete NAT44 session by outside address and port use:

```
vpp# nat44 del session out 1.0.0.3:6033 udp
```

#### Port set NAT44

The port set is used to restrict the external port numbers used by NAT plugin.

For the MAP-E CE limit port choice based on PSID use:

```
vpp# nat addr-port-assignment-alg map-e psid 10 psid-offset 6 psid-len 6
```

To set standard (range 1025-65535) address and port assignment algorithm use:

```
vpp# nat addr-port-assignment-alg default
```

#### Identity NAT44

Identity mapping translate an IP address to itself.

To create identity mapping for address 10.0.0.3 port 6303 for TCP protocol use:

```
vpp# nat44 add identity mapping 10.0.0.3 tcp 6303
```

To create identity mapping for DHCP addressed interface use:

```
vpp# nat44 add identity mapping GigabitEthernet0/a/0 tcp 3606
```

#### Twice (double) NAT44

Twice NAT lets you translate both the source and destination address in a single rule. Currently twice NAT44 is supported only for local network service session initiated from outside network.

External host address is translated to address from twice NAT44 address pool, you can use manually configured address or obtain address from selected interface.
To add twice NAT44 pool address use:

```
vpp# nat44 add address 10.20.30.72 twice-nat
```

To add twice NAT44 pool address from specific interface use:

```
vpp# nat44 add interface address GigabitEthernet0/8/0 twice-nat
```

Next you need to add external address for local service:

```
vpp# nat44 add address 169.10.10.1
```

At last you define static mapping for local service (standard or load balancing) with enabled twice NAT44. To add twice NAT44 static mapping for local service use:

```
vpp# nat44 add static mapping tcp local 10.100.3.8 8080 external 169.10.10.1 80 twice-nat
```

To add twice NAT44 static mapping with load balancing for local service use:

```
vpp# nat44 add load-balancing static mapping protocol tcp external 169.10.10.1:80 local 10.100.3.8:8080 probability 80 local 10.100.3.9:8080 probability 20 twice-nat
```

Let's walk through what will happen:

* An external user e.g. 192.168.127.50 makes a request to the external IP of the service 169.10.10.1 and port 80 (SRC 192.168.127.50:12345 DST 169.10.10.1:80)
* Source address (external user) is translated to 10.20.30.72 and some random available port is used
* Destination address is translated to 10.100.3.8 and port to 8080
* Traffic makes it way to the local network host where service is running (SRC 10.20.30.72:23456 DST 10.100.3.8:8080)
* Service replies to the connection (SRC 10.100.3.8:8080 DST 10.20.30.72:23456)
* Source address is translated to external IP of the service 169.10.10.1 and port 80
* Destination address is translated to 10.20.30.72 (external user address) and port to 12345
* The user making the request receive reply (SRC 169.10.10.1:80 DST 192.168.127.50:12345)

Note: endpoint dependent mode only

#### Enable or disable forwarding

To forward packets which don't match existing translation or static mapping instead of dropping them use:

```
vpp# nat44 forwarding enable
```

Note: in combination with dynamic translations works only for endpoint dependent mode, otherwise works only with static mappings

### Startup config

```
translation hash buckets <n> - default 1024 (maximum sessions = 10 x <n>), number of buckets in session lookup hash tables
translation hash memory <n> - default 128<<20, memory size of session lookup hash tables
user hash buckets <n> - default 128, number of buckets in NAT user lookup hash table
user hash memory <n> - default 64<<20, memory size of NAT user lookup hash table
max translations per user <n> - default 100
outside VRF id <table-id> - default 0
inside VRF id <table-id> - default 0
static mapping only [connection tracking] - default dynamic traslations enabled
deterministic - deterministic NAT/CGN
endpoint-dependent - endpoint dependent mode (6-tuple session key)
```

A good rule of thumb is that "user hash buckets" is set as expected\_number\_of\_users/4 and "translation hash buckets" as (expected\_number\_of\_users \* max\_translation\_per\_user)/4. The amount of memory selected should easily contain all of the records, with a generous allowance for hash collisions. Hash memory is allocated separately from the main heap, and won't cost anything except kernel PTE's until touched, so it's OK to be reasonably generous.

### NAT44 packet path

#### in2out (receive non-translated packet)

[![VPP graph node path for NAT44 in2out](Images-Folder/vpp_graph_node_path_for_nat44_in2out.png)](Images-Folder/vpp_graph_node_path_for_nat44_in2out.png)

##### Node nat44-in2out-worker-handoff

Determine corresponding worker index

* hash source address

Distribute packet to the worker

* If worker index is same as current worker index get to nat44-in2out node
* Else do handoff

##### Node nat44-in2out

Determine corresponding session

* Key – source address, source port, L4 protocol, Rx fib index
* Hash table (bihash\_8\_8) in2out
* If session not exists next node = nat44-in2out-slowpath

Perform source address and port translation

* Next node = ip4-lookup
* Update session counters
* Update LRU per user session list

##### Node nat44-in2out-slow-path

Create new session
Determine corresponding user

* Key – source address, L4 protocol, Rx fib index
* Hash table (bihash\_8\_8) user\_hash
* If not exist create new

Check number of sessions for corresponding user

* If over quota recycle the last recently used (per user session list)

Create session

* Use static mapping (1:1 NAT) or select address and port from NAT pool
* Per thread pool of sessions
* Create per user translation list element (dlist)
* Create session lookup hash entry (in2out, out2in)

Perform source address and port translation

* Next node = ip4-lookup
* Update session counters
* Update LRU per user session list

#### out2in (receive translated packet)

[![VPP graph node path for NAT44 out2in](Images-Folder/vpp_graph_node_path_for_nat44_out2in.png)](Images-Folder/vpp_graph_node_path_for_nat44_out2in.png)

##### Node nat44-out2in-worker-hadoff

Determine corresponding worker index

* Key - destination address, destination port

Distribute packet to the worker

* If worker index is same as current worker index get to nat44-out2in node
* Else do handoff

##### Node nat44-out2in

Determine corresponding session

* Key – source address, source port, L4 protocol, Rx fib index
* Hash table (bihash\_8\_8) out2in
* If session not exists try to match static mapping (1:1 NAT) otherwise next node = error-drop

Perform source address and port translation

* Next node = ip4-lookup
* Update session counters
* Update LRU per user session list

#### Data structures

##### snat\_main\_t

```
/* Static mappings (1:1 NAT) lookup hash tables */
clib_bihash_8_8_t static_mapping_by_local;
clib_bihash_8_8_t static_mapping_by_external;
/* Per thread data */
snat_main_per_thread_data_t * per_thread_data;
```

##### snat\_main\_per\_thread\_data\_t

```
/* Session lookup hash tables */
clib_bihash_8_8_t out2in;
clib_bihash_8_8_t in2out;
/* User lookup hash table */
clib_bihash_8_8_t user_hash;
/* User pool */
snat_user_t * users;
/* Session pool */
snat_session_t * sessions;
/* Pool of double-linked list elements (per user session list) */
dlist_elt_t * list_pool;
```

##### snat\_user\_t

```
ip4_address_t addr;
u32 fib_index;
u32 sessions_per_user_list_head_index;
u32 nsessions;
u32 nstaticsessions;
```

##### snat\_session\_t

```
snat_session_key_t out2in;
snat_session_key_t in2out;
u32 flags;
u32 per_user_index;
u32 per_user_list_head_index;
f64 last_heard;
u64 total_bytes;
u32 total_pkts;
u32 outside_address_index;
ip4_address_t ext_host_addr;
u16 ext_host_port;
```

##### snat\_session\_key\_t

```
ip4_address_t addr;
u16 port;
u16 protocol:3, fib_index:13;
```

##### snat\_user\_key\_t

```
ip4_address_t addr;
u32 fib_index;
```

## NAT IPFIX logging

Supported NAT events:

| Event Name | Value |
| --- | --- |
| NAT Addresses exhausted | 3 |
| NAT44 Session create | 4 |
| NAT44 Session delete | 5 |
| Quota Exceeded Events | 13 |

Supported NAT quota exceeded events:

| Event Name | Value |
| --- | --- |
| Maximum Session Entries Exceeded | 1 |

Address Exhausted event template:

| Field Name | Size (bits) |
| --- | --- |
| observationTimeMilliseconds | 64 |
| natEvent | 8 |
| natPoolId | 32 |

NAT44 Session delete/create template:

| Field Name | Size (bits) |
| --- | --- |
| observationTimeMilliseconds | 64 |
| natEvent | 8 |
| sourceIPv4Address | 32 |
| postNATSourceIPv4Address | 32 |
| protocolIdentifier | 8 |
| sourceTransportPort | 16 |
| postNAPTSourceTransportPort | 16 |
| ingressVRFID | 32 |

Maximum Session Entries Exceeded template:

| Field Name | Size (bits) |
| --- | --- |
| observationTimeMilliseconds | 64 |
| natEvent | 8 |
| natQuotaExceededEvent | 32 |
| maxSessionEntries | 32 |

## CGN - deterministic NAT

Inside user is statically mapped to a set of outside ports with the purpose of enabling deterministic NAT to reduce logging and to achieve high scale/high performance in CGN deployments. Support endpoint dependent mapping to deal with overloading of the outside ports. Prealocate 1000 session slots for each inside user. Use sequential port range assignment algorithm (the first block goes to address 1, the second block to address 2, etc.)

Supported protocols:

* TCP
* UDP
* ICMP

NAT Session Refresh:

* NAT Outbound refresh behavior
* default UDP idle-timeout 5 minutes
* default TCP established connection idle-timeout 2 hours 4 minutes
* default TCP transitory connection idle-timeout 4 minutes
* default ICMP idle-timeout 60 seconds
* TCP session close detection
* configurable idle-timeouts

TODO:

* additional port range assignment algorithms

Supported IPFIX NAT events:

* Quota exceeded - Maximum entries per user exceeded (NAT Event Type = 13, NAT Quota Exceeded Event Type = 3

### IPFIX templates

Maximum entries per user exceeded:

| Field Name | Size (bits) |
| --- | --- |
| observationTimeMilliseconds | 64 |
| natEvent | 8 |
| natQuotaExceededEvent | 32 |
| sourceIPv4Address | 32 |

### Startup config

To enable NAT plugin deterministic mode add following to statrup config:

```
nat { deterministic }
```

To verify NAT plugin mode use:

```
vpp# show nat44
NAT plugin mode: deterministic mapping
```

### CLI

Supported CLI commands:

```
set interface nat44 in <intfc> out <intfc> [del]
nat44 deterministic add in <addr>/<plen> out <addr>/<plen> [del]
show nat44 deterministic mappings
nat44 deterministic forward <addr>
nat44 deterministic reverse <addr>:<port>
set nat44 deterministic timeout [udp <sec> | tcp-established <sec> | tcp-transitory <sec> | icmp <sec> | reset]
show nat44 deterministic timeouts
nat44 deterministic close session out|in <addr>:<port> <ext_endp_addr>:<ext_endp_port>
show nat44 deterministic sessions
```

### Example configuration

To enable NAT feature (local network interface GigabitEthernet0/8/0 and external network interface GigabitEthernet0/a/0) use:

```
vpp# set int nat44 in GigabitEthernet0/8/0 out GigabitEthernet0/a/0
```

To create deterministic mapping between inside network 10.0.0.0/18 and outside address range 1.1.1.0/30 use:

```
vpp# nat44 deterministic add in 10.0.0.0/18 out 1.1.1.1/30
```

To show deterministic mapping information use:

```
vpp# show nat44 deterministic mappings
NAT44 deterministic mappings:
 in 10.0.0.0/24 out 1.1.1.1/32
  outside address sharing ratio: 256
  number of ports per inside host: 252
  sessions number: 0
```

To obtain outside address and port range of the inside host 10.0.0.2 use:

```
vpp# nat44 deterministic forward 10.0.0.2
1.1.1.0:<1054-1068>
```

To obtain inside host address from outside address 1.1.1.1 and port 1276 use:

```
vpp# nat44 deterministic reverse 1.1.1.1:1276
10.0.16.16
```

To set values of timeouts use:

```
vpp# set nat44 deterministic timeout udp 120 tcp-established 7500 tcp-transitory 250 icmp 90
```

To reset default values of timeouts use:

```
vpp# set nat44 deterministic timeout reset
```

To close session using outside address and port and external endpoint address and port use:

```
vpp# nat44 deterministic close session out 1.1.1.1:1276 2.2.2.2:2387
```

To close session using inside address and port and external endpoint address and port use:

```
vpp# nat44 deterministic close session in 3.3.3.3:3487 2.2.2.2:2387
```

### API

Add/delete deterministic NAT mapping:

```
define nat_det_add_del_map {
 u32 client_index;
 u32 context;
 u8 is_add;
 u8 is_nat44;
 u8 addr_only;
 u8 in_addr[16];
 u8 in_plen;
 u8 out_addr[4];
 u8 out_plen;
};
```

Get outside address and port range from inside address:

```
define nat_det_forward {
 u32 client_index;
 u32 context;
 u8 is_nat44;
 u8 in_addr[16];
};
define nat_det_forward_reply {
 u32 context;
 i32 retval;
 u16 out_port_lo;
 u16 out_port_hi;
 u8 out_addr[4];
};
```

Get inside address from outside address and port:

```
define nat_det_reverse {
 u32 client_index;
 u32 context;
 u16 out_port;
 u8 out_addr[4];
};
define nat_det_reverse_reply {
 u32 context;
 i32 retval;
 u8 is_nat44;
 u8 in_addr[16];
};
```

Dump deterministic NAT mappings:

```
define nat_det_map_dump {
 u32 client_index;
 u32 context;
};
define nat_det_map_details {
 u32 context;
 u8 is_nat44;
 u8 in_addr[16];
 u8 in_plen;
 u8 out_addr[4];
 u8 out_plen;
 u32 sharing_ratio;
 u16 ports_per_host;
 u32 ses_num;
};
```

Set values of timeouts for deterministic NAT (in seconds, 0 = default value):

```
define nat_det_set_timeouts {
 u32 client_index;
 u32 context;
 u32 udp;
 u32 tcp_established;
 u32 tcp_transitory;
 u32 icmp;
};
```

Get values of timeouts for deterministic NAT (in seconds):

```
define nat_det_get_timeouts {
 u32 client_index;
 u32 context;
};
define nat_det_get_timeouts_reply {
 u32 context;
 i32 retval;
 u32 udp;
 u32 tcp_established;
 u32 tcp_transitory;
 u32 icmp;
};
```

Close deterministic NAT using outside address and port:

```
define nat_det_close_session_out {
 u32 client_index;
 u32 context;
 u8 out_addr[4];
 u16 out_port;
 u8 ext_addr[4];
 u16 ext_port;
};
```

Close deterministic NAT using inside address and port:

```
define nat_det_close_session_in {
 u32 client_index;
 u32 context;
 u8 is_nat44;
 u8 in_addr[16];
 u16 in_port;
 u8 ext_addr[16];
 u16 ext_port;
};
```

Dump deterministic NAT sessions:

```
define nat_det_session_dump {
 u32 client_index;
 u32 context;
 u8 is_nat44;
 u8 user_addr[16];
};
define nat_det_session_details {
 u32 client_index;
 u32 context;
 u16 in_port;
 u8 ext_addr[4];
 u16 ext_port;
 u16 out_port;
 u8 state;
 u32 expire;
};
```

### Memory requirements

Deterministic NAT prealocate vector with 1000 session slots (one session 15B) for each host from inside network range. Heap size is configured via [heapsize](https://wiki.fd.io/view/VPP/Command-line_Arguments#.22heapsize.22_parameter) parameter.

## DS-Lite

Dual-Stack Lite enables a broadband service provider to share IPv4 addresses among customers by combining two well-known technologies: IPv4-in-IPv6 and NAT.

### CLI

Supported CLI commands:

```
dslite add pool address <ip4-range-start> [- <ip4-range-end>] [del]
show dslite pool
dslite set aftr-tunnel-endpoint-address <ip6>
show dslite aftr-tunnel-endpoint-address
dslite set b4-tunnel-endpoint-address <ip6>
show dslite b4-tunnel-endpoint-address
show dslite sessions
```

### Example configuration AFTR element

To add DS-Lite pool address use:

```
vpp# dslite add pool address 10.1.1.3
vpp# dslite add pool address 10.1.1.5 - 10.1.1.7
```

To show NAT64 pool addresses use:

```
vpp# show dslite pool
DS-Lite pool:
10.0.0.3
```

To set AFTR tunnel endpoint address use:

```
vpp# dslite set aftr-tunnel-endpoint-address 2001:db8:85a3::8a2e:370:1
```

To show AFTR tunnel endpoint address use:

```
vpp# show dslite aftr-tunnel-endpoint-address
2001:db8:85a3::8a2e:370:1
```

To show DS-Lite sessions use:

```
vpp# show dslite sessions
B4 fd01:2::2 1 sessions
  in 192.168.1.1:20000 out 10.0.0.3:16253 protocol udp
    total pkts 2, total bytes 136
B4 fd01:2::3 2 sessions
  in 192.168.1.1:20001 out 10.0.0.3:18995 protocol tcp
    total pkts 2, total bytes 160
  in 192.168.1.1:4000 out 10.0.0.3:53893 protocol icmp
    total pkts 2, total bytes 136
```

### Example configuration B4 element (CE)

To enable DS-Lite CE mode add following to statrup config:

```
nat { dslite ce }
```

To set B4 tunnel endpoint address use:

```
vpp# dslite set aftr-tunnel-endpoint-address 2001:db8:62aa::375e:f4c1:1
```

To show B4 tunnel endpoint address use:

```
vpp# show dslite aftr-tunnel-endpoint-address
2001:db8:62aa::375e:f4c1:1
```

To set AFTR tunnel endpoint address use:

```
vpp# dslite set aftr-tunnel-endpoint-address 2001:db8:85a3::8a2e:370:1
```

To show AFTR tunnel endpoint address use:

```
vpp# show dslite aftr-tunnel-endpoint-address
2001:db8:85a3::8a2e:370:1
```

### API

Add/delete address range to DS-Lite pool:

```
define dslite_add_del_pool_addr_range {
 u32 client_index;
 u32 context;
 u8 start_addr[4];
 u8 end_addr[4];
 u8 is_add;
};
```

Set AFTR address:

```
define dslite_set_aftr_addr {
 u32 client_index;
 u32 context;
 u8 ip4_addr[4];
 u8 ip6_addr[16];
};
```

Get AFTR address:

```
define dslite_get_aftr_addr {
 u32 client_index;
 u32 context;
};
define dslite_get_aftr_addr_reply {
 u32 context;
 i32 retval;
 u8 ip4_addr[4];
 u8 ip6_addr[16];
};
```

Set B4 address:

```
define dslite_set_b4_addr {
 u32 client_index;
 u32 context;
 u8 ip4_addr[4];
 u8 ip6_addr[16];
};
```

Get B4 address:

```
define dslite_get_b4_addr {
 u32 client_index;
 u32 context;
};
define dslite_get_b4_addr_reply {
 u32 context;
 i32 retval;
 u8 ip4_addr[4];
 u8 ip6_addr[16];
};
```

## Stateful NAT64

VPP stateful NAT64 implementation support TCP,UDP and ICMP translation.

### TODO list

| Task | Status |
| --- | --- |
| hairpinning | DONE (17.07) |
| custom prefix | DONE (17.07) |
| documentation | DONE (17.07) |
| multi thread | DONE (18.01) |
| IPFix | DONE (18.04) |
| unsolicited inbound SYN packet |  |
| address-dependent filtering |  |
| fragmented packets translation | DONE (18.01) |
| add NAT64 pool address from specific (DHCP addressed) interface | DONE (18.01) |

### CLI

Supported CLI commands:

```
nat64 add pool address <ip4-range-start> [- <ip4-range-end>] [tenant-vrf <vrf-id>] [del]
show nat64 pool
set interface nat64 in|out <intfc> [del]
show nat64 interfaces
nat64 add static bib <ip6-addr> <port> <ip4-addr> <port> tcp|udp|icmp [vfr <table-id>] [del]
show nat64 bib all|tcp|udp|icmp|unknown
set nat64 timeouts udp <sec> icmp <sec> tcp-trans <sec> tcp-est <sec> tcp-incoming-syn <sec> | reset
show nat64 timeouts
show nat64 session table all|tcp|udp|icmp|unknown
nat64 add prefix <ip6-prefix>/<plen> [tenant-vrf <vrf-id>] [del]
show nat64 prefix
nat64 add interface address <interface> [del]
```

### Example configuration

To enable NAT64 feature with local (IPv6) network interface GigabitEthernet0/8/0 use:

```
vpp# set interface nat64 in GigabitEthernet0/8/0
```

To enable NAT64 feature with external (IPv4) network interface GigabitEthernet0/a/0 use:

```
vpp# set interface nat64 out GigabitEthernet0/a/0
```

To show interfaces with NAT64 feature use:

```
vpp# show nat64 interfaces
NAT64 interfaces:
 GigabitEthernet0/8/0 in
 GigabitEthernet0/a/0 out
```

To add NAT64 pool address use:

```
vpp# nat64 add pool address 10.1.1.3
vpp# nat64 add pool address 10.1.1.2 - 10.1.1.5
```

To add NAT64 pool address for specific tenant use:

```
vpp# nat64 add pool address 10.1.1.10 tenant-vrf 10
```

To show NAT64 pool addresses use:

```
vpp# show nat64 pool
NAT64 pool:
 10.0.0.3
```

To add NAT64 static BIB entry use:

```
vpp# nat64 add static bib 2001:db8:85a3::8a2e:370:7334 1234 10.1.1.3 5678 tcp
vpp# nat64 add static bib 2001:db8:85a3::8a2e:370:7333 1234 10.1.1.3 5679 udp vrf 10
```

To show NAT64 BIBs use:

```
vpp# show nat64 bib tcp
NAT64 tcp BIB:
 fd01:1::2 6303 10.0.0.3 62303 tcp vrf 0 dynamic 1 sessions
vpp# show nat64 bib udp
NAT64 udp BIB:
 fd01:1::2 6304 10.0.0.3 10546 udp vrf 0 dynamic 1 sessions
vpp# show nat64 bib icmp
NAT64 icmp BIB:
 fd01:1::2 6305 10.0.0.3 63209 icmp vrf 0 dynamic 1 sessions
 fd01:1::2 1234 10.0.0.3 21300 icmp vrf 0 dynamic 1 sessions
```

To show NAT64 session tables use:

```
vpp# show nat64 session table tcp
NAT64 tcp session table:
 fd01:1::2 6303 64:ff9b::ac10:202 20 10.0.0.3 62303 172.16.2.2 20 tcp vrf 0
vpp# show nat64 session table udp
NAT64 udp session table:
 fd01:1::2 6304 64:ff9b::ac10:202 20 10.0.0.3 10546 172.16.2.2 20 udp vrf 0
vpp# show nat64 session table icmp
NAT64 icmp session table:
 fd01:1::2 64:ff9b::ac10:202 6305 10.0.0.3 172.16.2.2 63209 icmp vrf 0
```

To set NAT64 session timeouts use (in seconds):

```
vpp# set nat64 timeouts udp 200 icmp 30 tcp-trans 250 tcp-est 7450 tcp-incoming-syn 10
```

To reset NAT64 session timeouts to default values use:

```
vpp# set nat64 timeouts reset
```

To show NAT64 session timeouts use:

```
vpp# show nat64 timeouts
NAT64 session timeouts:
 UDP 300sec
 ICMP 60sec
 TCP transitory 240sec
 TCP established 7440sec
 TCP incoming SYN 6sec
```

To set NAT64 global prefix use:

```
vpp# nat64 add prefix 2001:db8::/32
```

To set NAT64 prefix for specific tenant use:

```
vpp# nat64 add prefix 2001:db8:122:300::/56 tenant-vrf 10
```

To show NAT64 prefix use:

```
vpp# show nat64 prefix
NAT64 prefix:
 2001:db8::/32 tenant-vrf 0
 2001:db8:122:300::/56 tenant-vrf 10
```

To add NAT64 pool address from specific interface use:

```
vpp# nat64 add interface address GigabitEthernet0/8/0
```

### API

Add/delete address range to NAT64 pool:

```
define nat64_add_del_pool_addr_range {
 u32 client_index;
 u32 context;
 u8 start_addr[4];
 u8 end_addr[4];
 u32 vrf_id;
 u8 is_add;
};
```

Dump NAT64 pool addresses:

```
define nat64_pool_addr_dump {
 u32 client_index;
 u32 context;
};
```

```
define nat64_pool_addr_details {
 u32 context;
 u8 address[4];
 u32 vrf_id;
};
```

Enable/disable NAT64 feature on the interface:

```
define nat64_add_del_interface {
 u32 client_index;
 u32 context;
 u32 sw_if_index;
 u8 is_inside;
 u8 is_add;
};
```

Dump interfaces with NAT64 feature:

```
define nat64_interface_dump {
 u32 client_index;
 u32 context;
};
```

```
define nat64_interface_details {
 u32 context;
 u8 is_inside;
 u32 sw_if_index;
};
```

Add/delete NAT64 static BIB entry:

```
define nat64_add_del_static_bib {
 u32 client_index;
 u32 context;
 u8 i_addr[16];
 u8 o_addr[4];
 u16 i_port;
 u16 o_port;
 u32 vrf_id;
 u8 proto;
 u8 is_add;
};
```

Dump NAT64 BIB:

```
define nat64_bib_dump {
 u32 client_index;
 u32 context;
 u8 proto;
};
```

```
define nat64_bib_details {
 u32 context;
 u8 i_addr[16];
 u8 o_addr[4];
 u16 i_port;
 u16 o_port;
 u32 vrf_id;
 u8 proto;
 u8 is_static;
 u32 ses_num;
};
```

Set values of timeouts for NAT64 (in seconds, 0 = default):

```
define nat64_set_timeouts {
 u32 client_index;
 u32 context;
 u32 udp;
 u32 icmp;
 u32 tcp_trans;
 u32 tcp_est;
 u32 tcp_incoming_syn;
};
```

Get values of timeouts for NAT64 (in seconds):

```
define nat64_get_timeouts {
 u32 client_index;
 u32 context;
};
```

```
define nat64_get_timeouts_reply {
 u32 context;
 i32 retval;
 u32 udp;
 u32 icmp;
 u32 tcp_trans;
 u32 tcp_est;
 u32 tcp_incoming_syn;
};
```

Dump NAT64 session table:

```
define nat64_st_dump {
 u32 client_index;
 u32 context;
 u8 proto;
};
```

```
define nat64_st_details {
 u32 context;
 u8 il_addr[16];
 u8 ol_addr[4];
 u16 il_port;
 u16 ol_port;
 u8 ir_addr[16];
 u8 or_addr[4];
 u16 r_port;
 u32 vrf_id;
 u8 proto;
};
```

Add/del NAT64 prefix:

```
define nat64_add_del_prefix {
 u32 client_index;
 u32 context;
 u8 prefix[16];
 u8 prefix_len;
 u32 vrf_id;
 u8 is_add;
};
```

Dump NAT64 prefix:

```
define nat64_prefix_dump {
 u32 client_index;
 u32 context;
};
```

```
define nat64_prefix_details {
 u32 context;
 u8 prefix[16];
 u8 prefix_len;
 u32 vrf_id;
};
```

Add/delete NAT64 pool address from specific interfce:

```
define nat64_add_del_interface_addr {
 u32 client_index;
 u32 context;
 u8 is_add;
 u8 is_inside;
 u32 sw_if_index;
};
```

## 464XLAT

### Example setup

```
/--------------\            /--------------\            /--------------\            /--------------\
|              |            |              |            |              |            |              |
|    client  enp0s8 ---- GE0/8/0   CE   GE0/9/0 ---- GE0/9/0   PE   GE0/a/0 ---- enp0s10  server   |
|              |            |              |            |              |            |              |
\--------------/            \--------------/            \--------------/            \--------------/

               192.168.5.0/24                  9::/64                  192.168.50.0/24
```

client (Linux):

```
sudo ifconfig enp0s8 up
sudo ifconfig enp0s8 192.168.5.1/24
sudo ip route add 192.168.50.0/24 via 192.168.5.2
```

server (Linux):

```
sudo ifconfig enp0s10 up
sudo ifconfig enp0s10 192.168.50.1/24
sudo ip route add 192.168.40.0/24 via 192.168.50.2
```

CE (VPP):

```
set int state GigabitEthernet0/8/0 up
set int state GigabitEthernet0/9/0 up
set int ip address GigabitEthernet0/8/0 192.168.5.2/24
set int ip address GigabitEthernet0/9/0 9::1/64
ip route add ::/0 via 9::2
map add domain ip4-pfx 0.0.0.0/0 ip6-pfx 1:2:3::/96 ip6-src 2001:db8::/96 ea-bits-len 0 psid-offset 0 psid-len 0 rfc6052
```

CE (VPP) additional config for NAT44:

```
create loopback interface instance 0
set int state loop0 up
set interface nat44 out loop0
set interface nat44 in GigabitEthernet0/8/0
nat44 add address 172.16.1.1 interface loop0
nat44 translate-all on
```

PE (VPP):

```
set int state GigabitEthernet0/9/0 up
set int state GigabitEthernet0/a/0 up
set int ip address GigabitEthernet0/9/0 9::2/64
set int ip address GigabitEthernet0/a/0 192.168.50.2/24
ip route add ::/0 via 9::1
set int nat64 in GigabitEthernet0/9/0
set int nat64 out GigabitEthernet0/a/0
nat64 add prefix 1:2:3::/96
nat64 add pool address 192.168.40.1 - 192.168.40.254
```

## NAT plugin virtual fragmentation reassembly

Non-initial fragments do not have the Layer 4 header because it usually travels with the initial fragments. Due to this, NAT is unable to gather port information from the packet. VPP NAT plugin support receiving in-order and out-of-order fragments.

Default maximum threshold values:

* maximum number of fragmets per reassembly: 5
* maximum number of concurrent reassemblies: 1024
* reassembly timeout: 2sec

### CLI

Supported CLI commands:

```
nat virtual-reassembly ip4|ip6 [max-reassemblies <n>] [max-fragments <n>] [timeout <sec>] [enable|disable]
show nat virtual-reassembly
```

### API

Set NAT virtual fragmentation reassembly:

```
define nat_set_reass {
 u32 client_index;
 u32 context;
 u32 timeout;
 u16 max_reass;
 u8  max_frag;
 u8  drop_frag;
 u8  is_ip6;
};
```

Get NAT virtual fragmentation reassembly configuration:

```
define nat_get_reass {
 u32 client_index;
 u32 context;
};
```

```
define nat_get_reass_reply {
 u32 context;
 i32 retval;
 u32 ip4_timeout;
 u16 ip4_max_reass;
 u8  ip4_max_frag;
 u8  ip4_drop_frag;
 u32 ip6_timeout;
 u16 ip6_max_reass;
 u8  ip6_max_frag;
 u8  ip6_drop_frag;
};
```

Dump NAT virtual fragmentation reassemblies:

```
define nat_reass_dump {
 u32 client_index;
 u32 context;
};
```

```
define nat_reass_details {
 u32 context;
 u8 is_ip4;
 u8 src_addr[16];
 u8 dst_addr[16];
 u32 frag_id;
 u8 proto;
 u8 frag_n;
};
```

## YANG model

[RFC8512](https://tools.ietf.org/html/rfc8512) - A YANG Data Model for NAT and NPT

[RFC8513](https://tools.ietf.org/html/rfc8513) - A YANG Data Model for DS-Lite

## References

* [The original NAT paper](http://www.cs.cornell.edu/People/francis/tsuchiya93extending.pdf)
* [RFC2663](http://tools.ietf.org/html/rfc2663) - NAT terminology and considerations
* [RFC4787](http://tools.ietf.org/html/rfc4787) - NAT requirements for UDP
* [RFC5382](http://tools.ietf.org/html/rfc5382) - NAT requirements for TCP
* [RFC5508](http://tools.ietf.org/html/rfc5508) - NAT requirements for ICMP
* [RFC6333](https://tools.ietf.org/html/rfc6333) - Dual-Stack Lite
* [RFC6334](https://tools.ietf.org/html/rfc6334) - DHCPv6 option for DS-Lite
* [RFC6146](http://tools.ietf.org/html/rfc6146) - Stateful NAT64: Network Address and Protocol Translation from IPv6 Clients to IPv4 Servers
* [RFC6888](http://tools.ietf.org/html/rfc6888) - CGN requirements - qualify and plan dev sequence:
* [RFC7422](http://tools.ietf.org/html/rfc7422) - Deterministic address mapping
* [RFC7269](http://tools.ietf.org/html/rfc7269) - NAT64 Deployment Options and Experience
* [RFC7857](https://tools.ietf.org/html/rfc7857) - Updates to Network Address Translation (NAT) Behavioral Requirements
* [RFC8158](https://tools.ietf.org/html/rfc8158) - IPFIX Information Elements for logging NAT Events
