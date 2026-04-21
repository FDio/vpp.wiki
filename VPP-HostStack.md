## Contents

* [1 Description](#description)
* [2 Documentation](#documentation)
* [3 Getting Started](#getting-started)
* [4 Tutorials/Test Apps](#tutorialstest-apps)
* [5 Tests](#tests)
* [6 Running List of Presentations](#running-list-of-presentations)

## Description

VPP's host stack is a user space implementation of a number of transport, session and application layer protocols that leverages VPP's existing protocol stack. It roughly consists of four major components:

* Session Layer that accepts pluggable transport protocols
* Shared memory mechanisms for pushing data between VPP and applications
* Transport protocol implementations (e.g. TCP, QUIC, TLS, UDP)
* Comms Library (VCL) and LD\_PRELOAD Library

[![VPP HostStack Arch](Images-Folder/350px-vpp_hoststack_arch.png)](Images-Folder/350px-vpp_hoststack_arch.png)

## Documentation

[[Set Up Dev Environment|VPP-Setting_Up_Your_Dev_Environment]] - Explains how to set up a VPP development environment and the requirements for using the build tools

[[Session Layer|VPP-HostStack-SessionLayerArchitecture]] - Goes over the main features of the session layer

[[VCL|VPP-HostStack-VCL]]  - Description and configuration

[[TLS Application|VPP-HostStack-TLS]] - Describes the TLS Application Layer protocol implementation

[[Host Stack Test Framework|VPP-HostStack-hs_test]] - Architecture description of host stack's test framework

## Getting Started

Applications can link against the following APIs for host-stack service:

* Builtin C API. It can only be used by applications hosted within VPP
* "Raw" session layer API. It does not offer any support for async communication
* VCL API that offers a POSIX-like interface. It comes with its own epoll implementation.
* POSIX API through LD\_PRELOAD

A number of test applications can be used to exercise these APIs. For many of the examples in the tutorials section  [below](VPP-HostStack#tutorialstest-apps), it is assumed that two VPP instances have been brought up and properly configured to ensure networking connectivity between them. To test that network connectivity is available, the builtin ping tool can be used. As a convention, we consider the first vpp instance (vpp1) to be the one the server is attached to and the second instance (vpp2) to be the one where the client application is attached. For illustrative purposes all examples use TCP as a transport protocol but other available protocols could be used.

One of the simplest ways to test that the host stack is running would be to use the builtin echo applications. On vpp1, from the cli do:

```
# test echo server uri tcp://vpp1_ip/port
```

and on vpp2:

```
# test echo client uri tcp://vpp1_ip/port
```

For more details on how to further configure the client/server apps to do throughput and CPS testing see  [[here|VPP-HostStack-EchoClientServer]] and for more examples check the  [tutorials section](VPP-HostStack#tutorialstest-apps).

## Tutorials/Test Apps

[[Test Builtin Echo Client/Server Apps|VPP-HostStack-EchoClientServer]]

[[Test External Echo Client/Server Apps|VPP-HostStack-ExternalEchoClientServer]]

[[Test VCL Echo Client/Server Apps|VPP-HostStack-VclEchoClientServer]]

[[Test HTTP Server App|VPP-HostStack-TestHttpServer]]

[[Test Proxy App|VPP-HostStack-TestProxy]]

[[iperf3 with LD\_PRELOAD|VPP-HostStack-LDP-iperf]]

[[sshd with LD\_PRELOAD|VPP-HostStack-LDP-sshd]]

[[nginx with LD\_PRELOAD|VPP-HostStack-LDP-nginx]]

## Tests

Make test VCL tests [source code](https://git.fd.io/vpp/tree/test/asf/test_vcl.py)

Unit tests for [tcp](https://git.fd.io/vpp/tree/src/plugins/unittest/tcp_test.c), [session layer](https://git.fd.io/vpp/tree/src/plugins/unittest/session_test.c) and [svm infra](https://git.fd.io/vpp/tree/src/plugins/unittest/svm_fifo_test.c)
CSIT [trending](https://csit.fd.io/trending/#eNqFUMsOgjAQ_Jp6MZvwFC8eRP7DlHaRBoRNWwj49RZiLByMl91kZ2dnZo3tNd4NtheW5izLWZQp6QqLr0fXRiKIO1Bigih9YEQhnsNgmkaQJBuoe2ON5aKBMDkFJYQC0NagKBkkldwgtJI0tj2Xboi6iqEks5yPbst5Odidlkeonj3y24EncI3cM77G_IJFsxH7Y9PTKs2faNQLPXfN6jeE--AGFHtJO9MG_aTPCpYWh67Xz_XtafEGPBpwqQ)

## Running List of Presentations

* [DPDK Summit North America 2017](Images-Folder/vpp-hoststack.pdf)
* [FD.io Mini Summit KubeCon 2017](Images-Folder/vpp-hoststack-kc.pdf)
* [FD.io Mini Summit KubeCon Europe 2018](Images-Folder/vpp-hoststack-kc-eu-18.pdf)
* FD.io Mini Summit KubeCon NA 2018  [slides](Images-Folder/fcoras-vpp-hoststack-kc-na18.pdf) and [video](https://www.youtube.com/watch?v=3Pp7ytZeaLk)
* FD.io Mini Summit KubeCon EU 2019  [slides](Images-Folder/vpp-hoststack-kc-eu19.pdf) and [video](https://youtu.be/5c5ymviBP7k)
* EnvoyCon 2020 [slides](Images-Folder/using_vpp_as_envoys_network_stack.pdf) and [video](https://youtu.be/AUVuUevPzZ4)
* EnvoyCon 2024 [video](https://youtu.be/GZUC-m5_xK0)
