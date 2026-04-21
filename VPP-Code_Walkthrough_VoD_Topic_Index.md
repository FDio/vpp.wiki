## Contents

* [1 vpp code walkthrough index and notes](#vpp-code-walkthrough-index-and-notes)
  * [1.1 @0:09:15 - @0:43:50 VPP initialization](#00915-04350-vpp-initialization)
    * [1.1.1 vpp/vnet/main.c:main()](#vppvnetmaincmain)
    * [1.1.2 vlib/unix/main.c::vlib\_unix\_main()](#vlibunixmaincvlib-unix-main)
    * [1.1.3 vlib/unix/main.c::thread0()](#vlibunixmaincthread0)
    * [1.1.4 vlib/main.c::vlib\_main()](#vlibmaincvlib-main)
    * [1.1.5 vlib/main.c::vlib\_main\_loop()](#vlibmaincvlib-main-loop)
  * [1.2 @0:43:50 - @1:02:00 Performance and Measurements by Maciek Konstantynowicz](#04350-10200-performance-and-measurements-by-maciek-konstantynowicz)
  * [1.3 @1:02:55 - @1:15:30 VPP bring-up plus a simple ping test by Dave Barach](#10255-11530-vpp-bring-up-plus-a-simple-ping-test-by-dave-barach)
  * [1.4 @1:16:05 - @1:30:00 VPP API by Dave Barach](#11605-13000-vpp-api-by-dave-barach)
  * [1.5 @1:30:00 - @1:45:00 Build and deploy a plug-in by Dave Barach](#13000-14500-build-and-deploy-a-plug-in-by-dave-barach)
  * [1.6 @1:45:00 - @2:09:10 Deep-dive into one of the sample plug-in by Dave Barach](#14500-20910-deep-dive-into-one-of-the-sample-plug-in-by-dave-barach)
  * [1.7 @2:09:10 - @2:29:30 VPP Binary API by Dave Barach](#20910-22930-vpp-binary-api-by-dave-barach)
  * [1.8 @2:29:30 - @2:35:00 Detour to explain more of VPP API test program by Dave Barach](#22930-23500-detour-to-explain-more-of-vpp-api-test-program-by-dave-barach)
  * [1.9 @2:37:00 - @2:43:43 Q & A by Dave Barach](#23700-24343-q-a-by-dave-barach)
  * [1.10 @2:43:43 - @3:07:00 Thread support in VPP by Damjan Marion](#24343-30700-thread-support-in-vpp-by-damjan-marion)
  * [1.11 @3:07:00 - @3:14:38 Misc Discussions](#30700-31438-misc-discussions)
  * [1.12 @3:14:38 - @3:33:30 DPDK + VPP interaction by Dave Barach](#31438-33330-dpdk-vpp-interaction-by-dave-barach)
  * [1.13 @3:33:30 - @3:45:45 Discussion on rte\_mbuf structure](#33330-34545-discussion-on-rte-mbuf-structure)
  * [1.14 @3:45:45 - @3:47:13 How DPDK is patched and compiled in VPP by Damjan Marion](#34545-34713-how-dpdk-is-patched-and-compiled-in-vpp-by-damjan-marion)
  * [1.15 @3:47:13 - @3:57:00 Q & A](#34713-35700-q-a)
  * [1.16 @3:57:00 - @3:58:00 Thank You by Mike O'Gorman](#35700-35800-thank-you-by-mike-ogorman)

## vpp code walkthrough index and notes

### @0:09:15 - @0:43:50 VPP initialization

Constructors are declared using VLIB\_INIT\_FUNCTION macro. These
constructors add functions passed via this macro to a global linked
list: vlib\_main\_t->init\_function\_registrations.

This implies that this linked list is created before main() is called.
However, the function themselves are invoked later by
vlib/vlib/init.c::vlib\_call\_all\_init\_functions() before
vlib\_main\_loop() is executed. Similarly global linked lists are
created by constructors declared by macros such as:

* VLIB\_API\_INIT\_FUNCTION
* VLIB\_CLI\_COMMAND
* VLIB\_CONFIG\_FUNCTION
* VLIB\_EARLY\_CONFIG\_FUNCTION
* VLIB\_MAIN\_LOOP\_ENTER\_FUNCTION
* VLIB\_MAIN\_LOOP\_EXIT\_FUNCTION
* VLIB\_REGISTER\_NODE

#### vpp/vnet/main.c:main()

This is the executable entry point. Sets a function pointer to
vnet/main.c::vnet\_get\_handoff\_structure(), in vlib\_plugin\_main called
handoff\_structure\_get\_cb. This function gets invoked
vlib/unix/plugin.c::vnet\_get\_handoff\_structure() is invoked.

vnet\_get\_handoff\_structure() declares a static variable that contains
pointers to main data structures like vlib\_main, vnet\_main and
ethernet\_main. This hand-off structure is passed to each plug-in via
vlib\_plugin\_register() function, defined in each plug-in when the
plug-ins are registered.

It then invokes vlib\_unix\_main().

#### vlib/unix/main.c::vlib\_unix\_main()

Invoke vlib\_plugin\_early\_init() that loads all the plug-ins by
performing dlopen for all the libraries found in plug-in directory
that can be specified via command line. The default plugin path is
/usr/lib/vpp\_plugins.

For each plug-in dlopen-ed, VPP gets the symbol address of a function
named "vlib\_plugin\_register". This means each plug-in must implement
this function. It passes important data structures as explained above.

Parses all the command line option in function
vlib\_call\_all\_config\_functions() and also performs any early
configurations that are required.

Creates thread stacks for the following types of threads. Mainly
there are 3 types of threads are implemented.

1. Regular pthreads: Ex: Stats collector.
2. EAL threads: These are workers that process packets
3. Processes: These are co-operating multitasking threads

that gets executed periodically. For example, DHCP
lease renewal thread, etc. These are scheduled by
the main VPP thread if its timer has expired.

Performs a long jump to thread0().

#### vlib/unix/main.c::thread0()

Invokes vlib/main.c::vlib\_main()

#### vlib/main.c::vlib\_main()

Graph nodes are created (not linked) by
vlib/node.c::vlib\_register\_all\_static\_nodes() by walking
a linked list. This linked list itself is created by
constructors declared via VLIB\_REGISTER\_NODE macro.

Once these nodes are created, they are connected appropriately
by vlib/node.c::vlib\_node\_main\_init(). Before this, all the
initialization routines declared via VLIB\_INIT\_FUNCTION are
invoked by vlib\_call\_all\_init\_functions().

Invokes vlib\_call\_all\_main\_loop\_enter\_functions() that invokes
functions by walking a linked list that are registered via
VLIB\_MAIN\_LOOP\_ENTER\_FUNCTION.

Calls vlib\_main\_loop()

#### vlib/main.c::vlib\_main\_loop()

Creates all the co-operative multitasking process explained
earlier. Now the main while(1) loop starts. Processes different
types different types of graph nodes.

* VLIB\_NODE\_TYPE\_PRE\_INPUT: These are nodes like DBG\_CLI

* VLIB\_NODE\_TYPE\_INPUT: These are the main nodes which inject frames of packets extracted from network interfaces, or from hardware accelerators

* Processes pending signals. This is important as all clients communicate

to VPP via shared memory. This means, that the client puts some API
messages in shared memory area and sends a signal (SIGUSR1) to VPP.

Input nodes form frames of packets, and dispatch them to appropriate intermediate nodes. These partially
processed packets are further processed by dispatch\_pending\_node().

### @0:43:50 - @1:02:00 Performance and Measurements by Maciek Konstantynowicz

### @1:02:55 - @1:15:30 VPP bring-up plus a simple ping test by Dave Barach

### @1:16:05 - @1:30:00 VPP API by Dave Barach

During start, VPP spins memclnt\_process thread that is used
to process any incoming API messages. This includes all API
messages sent from any client.

Whenever a client starts, it has to spin a thread to receive any
responses asynchronously from VPP. Instantiation of this thread
is done as a side-effect of connecting to vpp in connect\_to\_vpe()
function.

The client puts an API message in a unidirectional shared memory queue and sends
SIGUSR1 to VPP if the VPP input queue just transitioned from empty to non-empty. The main thread that sent the API will
call W; that waits until the side-effect thread either sets
vam->reply\_ready or will timeout after 1 second.

VPP's memclnt\_process invokes appropriate handler and replies via the client's unidirectional shared memory queue. Again, if the queue transitions from empty to non-empty, vpp signals the client RX thread. The client RX thread
invokes appropriate handler, which sets vam->reply\_ready.

### @1:30:00 - @1:45:00 Build and deploy a plug-in by Dave Barach

Explain how a plug-in can be built and how to access it via DBG\_CLI or
API. Additionally, he explains how plug-in interfaces such as enable/disable etc
(not network interfaces) are exposed that can be controlled via VPP API.

### @1:45:00 - @2:09:10 Deep-dive into one of the sample plug-in by Dave Barach

A mac-swap sample plug-in is used for explanation and Dave takes this
opportunity to explain how a graph node works as the plug-in itself is
seen as a graph node by VPP.

### @2:09:10 - @2:29:30 VPP Binary API by Dave Barach

* Initialization of binary APIs
* How to hook up a binary API
* Enabling and disabling APIs programatically
* Registering API to be accessible by VPP API Test program

### @2:29:30 - @2:35:00 Detour to explain more of VPP API test program by Dave Barach

### @2:37:00 - @2:43:43 Q & A by Dave Barach

* Request for VPP DPDK interaction, which was done separately.
* Vincent Jardin asked about performance number between DPDK s ENIC driver and VPP s VIC driver
* Maciek and Dave Barach opined that they will publish those when available.
* Vincent Jardin suggested tools to test VPP subsystem via DPDK test framework.

### @2:43:43 - @3:07:00 Thread support in VPP by Damjan Marion

### @3:07:00 - @3:14:38 Misc Discussions

* Comparison of HW and SW RSS that is being implemented in VPP.
* Configuration with IO threads and workers threads is referred as SW-RSS.

### @3:14:38 - @3:33:30 DPDK + VPP interaction by Dave Barach

### @3:33:30 - @3:45:45 Discussion on rte\_mbuf structure

Suggestions for reorganization for better performance as current structure organization leads to cachet thrashing. The "next" field in the structure currently causes an additional cache-line fetch.

### @3:45:45 - @3:47:13 How DPDK is patched and compiled in VPP by Damjan Marion

### @3:47:13 - @3:57:00 Q & A

Topics covered:

1. Mailing List
2. Running Coverity
3. DPDK's ENIC driver vs VPP's VIC driver
4. Request to provide pictorial representation of VPP
5. Why autoconf tools  ?
6. Vhost drivers

### @3:57:00 - @3:58:00 Thank You by Mike O'Gorman
