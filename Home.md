<table class="page-title-banner" role="presentation">
  <tr>
    <td><a href="https://lf-networking.atlassian.net/wiki/spaces/FDio/overview?homepageId=908887007"><img src="Images-Folder/fd.io-logo.png" alt="FD.io" height="96" /></a></td>
    <td><h1>VPP</h1></td>
  </tr>
</table>
<hr />
<table class="wikitable" style="color:#C95000; background-color:#FFE6CD; margin-left: 10px;" align="right" border="1">
<tr>
<td align="center"><b>VPP Facts</b>
</td></tr>
<tr>
<td>
<p><b>Project Lead:</b> Damjan Marion<br />
<b>Committers:</b><br />
</p>
<ul>
<li> Dave Barach
</li>
<li> Florin Coras
</li>
<li> Benoit Ganne
</li>
<li> Mohammed Hawari
</li>
<li> John Lo
</li>
<li> Chris Luke
</li>
<li> Damjan Marion
</li>
<li> Neale Ranns
</li>
<li> Matthew Smith
</li>
<li> Ole Trøan
</li>
<li> Paul Vinciguerra
</li>
<li> Dave Wallace
</li>
<li> Ed Warnicke
</li>
<li> Andrew Yourtchenko
</li>
<li> Fan Zhang <br />
</li>
</ul>
<p><b>Repository:</b> git clone <a rel="nofollow" class="external free" href="https://gerrit.fd.io/r/vpp">https://gerrit.fd.io/r/vpp</a> <br />
<b>Mailing List:</b> <a rel="nofollow" class="external text" href="https://lists.fd.io/mailman/listinfo/vpp-dev"><span class="__cf_email__">[email protected]</span></a> <br />
<b>Jenkins:</b> <a rel="nofollow" class="external text" href="https://jenkins.fd.io/vpp/">jenkins silo</a> <br />
<b>Gerrit Patches:</b> <a rel="nofollow" class="external text" href="https://gerrit.fd.io/r/#/q/project:vpp">code patches/reviews</a> <br />
<b>Bugs:</b> <a rel="nofollow" class="external text" href="https://jira.fd.io/projects/VPP">VPP bugs</a> <br />
</p>
</td></tr></table>

<div id="toc" class="toc">
<div id="toctitle"><h2>Contents</h2></div>
<ul>
<li class="toclevel-1 tocsection-1"><a href="#Summary"><span class="tocnumber">1</span> <span class="toctext">Summary</span></a></li>
<li class="toclevel-1 tocsection-2"><a href="#Get-Involved"><span class="tocnumber">2</span> <span class="toctext">Get Involved</span></a></li>
<li class="toclevel-1 tocsection-3"><a href="#VPP-Documentation"><span class="tocnumber">3</span> <span class="toctext">VPP Documentation</span></a></li>
<li class="toclevel-1 tocsection-4"><a href="#Getting-started-with-VPP-development"><span class="tocnumber">4</span> <span class="toctext">Getting started with VPP development</span></a></li>
<li class="toclevel-1 tocsection-5"><a href="#Dive-Deeper"><span class="tocnumber">5</span> <span class="toctext">Dive Deeper</span></a></li>
<li class="toclevel-1 tocsection-6"><a href="#Reference-Material"><span class="tocnumber">6</span> <span class="toctext">Reference Material</span></a></li>
<li class="toclevel-1 tocsection-7"><a href="#Tutorials"><span class="tocnumber">7</span> <span class="toctext">Tutorials</span></a></li>
<li class="toclevel-1 tocsection-8"><a href="#Use-Cases"><span class="tocnumber">8</span> <span class="toctext">Use Cases</span></a></li>
<li class="toclevel-1 tocsection-9"><a href="#VPP-Committer-Tasks"><span class="tocnumber">9</span> <span class="toctext">VPP Committer Tasks</span></a></li>
<li class="toclevel-1 tocsection-10"><a href="#Release-Milestones"><span class="tocnumber">10</span> <span class="toctext">Release Milestones</span></a></li>
<li class="toclevel-1 tocsection-11"><a href="#Miscellaneous"><span class="tocnumber">11</span> <span class="toctext">Miscellaneous</span></a></li>
<li class="toclevel-1 tocsection-12"><a href="#Projects"><span class="tocnumber">12</span> <span class="toctext">Projects</span></a></li>
<li class="toclevel-1 tocsection-13"><a href="#Starter-Tasks"><span class="tocnumber">13</span> <span class="toctext">Starter Tasks</span></a></li>
<li class="toclevel-1 tocsection-14"><a href="#Previous-Release-Plans"><span class="tocnumber">14</span> <span class="toctext">Previous Release Plans</span></a></li>
</ul>
</div>

## Summary
[[What is VPP?|VPP-What_is_VPP]] - An introduction to the open-source Vector Packet Processing (VPP) platform

[[VPP - Working Environments|VPP_Working_Environments]] - Environments/distributions, etc... that VPP builds/run on.

[[Feature Summary|VPP-Features]] - A list of features included in VPP

## Get Involved
- [[VPP Meeting|VPP-Meeting]]
- [Join the VPP Mailing List](https://lists.fd.io/mailman/listinfo/vpp-dev)
- [[26.06 Release Plan|VPP-Release_Plans-Release_Plan_26.06]]
- [[Committer subject matter expert list - who should I add as a reviewer to review my patch?|VPP-Committers/SMEs]]
- [[Working with Throttle Branches|VPP-Working_with_the_16.06_Throttle_Branch]]
- [[Getting the Current Release|VPP-Installing_VPP_binaries_from_packages]]
- [[Coding Style|VPP-CodeStyleConventions]]
- Static Analysis, see [Latest Coverity Run Results](https://scan.coverity.com/projects/fd-io-vpp)
- Gerrit Code Review, see [Open VPP Gerrit Changes](https://gerrit.fd.io/r/q/project:vpp+is:open) or [Daily VPP Gerrit Report sorted by status](https://github.com/vpp-dev/vpp-gerrit-report)

## VPP Documentation
VPP is the core technology behind the FD.io Project. The best place to learn how VPP fits in to the larger FD.io project is the [FD.io Main Site](https://fd.io).

The [VPP User Documents](https://fd.io/docs/vpp/master) is the most complete and up to date description of VPP. To get started as a user of VPP look at the **Getting Started **section. For developer guidance, look at the **Developer Documentation **section. To contribute to the user documents look at the **Contributing **section.

More VPP related documents:

- CSIT Test Reports: [by VPP version](https://fd.io/documentation/csit)

- [VPP design and implementation overview (Powerpoint)](images/d/d6/Fd.io_vpp_overview_29.03.17.pptx)

- [Code Contribution Metrics](http://stackalytics.com/?release=all&project_type=fdio-group&metric=commits&module=vpp)

## Getting started with VPP development
[[Installing VPP binaries from packages|VPP-Installing_VPP_binaries_from_packages]] - using APT/YUM to install VPP

[[Pulling, Building, Hacking, and Pushing VPP Code|VPP-Pulling,_Building,_Running,_Hacking_and_Pushing_VPP_Code]] - Explains how to get up and going with the vpp code base.

[[Building and Installing A VPP Package|VPP-Build,_install,_and_test_images]] - Explains how to build, install and test a VPP package

[[VPP CI Build Artifact Retention Policy|VPP-BuildArtifactRetentionPolicy]] - Retention policy for VPP build artifacts uploaded to [Packagecloud.io/fdio](https://packagecloud.io/fdio) by CI jobs

[Reporting Bugs](https://fd.io/docs/vpp/master/contributing/reportingissues/index.html) - Explains how to report a bug, specifically: how to gather the required information

[[Python Version Policy|VPP-PythonVersionPolicy]] - Explains the selection and support of Python in use for many of the development tools.

## Dive Deeper
[[The VPP API|VPP-The_VPP_API]] - design and implementation of the VPP API

[[API Change Process|VPP-ApiChangeProcess]] - Change your production-grade APIs in a compatible way without inhibiting innovation

[[Build System Deep Dive|VPP-Build_System_Deep_Dive]] - A close look at the components of the build system.

[[Introduction To IP Adjacency|VPP-Introduction_To_IP_Adjacency]] - An explanation of the characteristics of IP adjacency and its uses.

[[Introduction To N-tuple Classifiers|VPP-Introduction_To_N_tuple_Classifiers]] - An explanation of classifiers and how to create classifier tables and sessions.

[[Modifying The Packet Processing Directed Graph|VPP-Modifying_The_Packet_Processing_Directed_Graph]] - An explanation of how a directed node graph processes packets, and possible ways to change the node graph.

[[Using VPP In A Multi-thread Model|VPP-Using_VPP_In_A_Multi_thread_Model]] - An explanation of multi-thread modes, configurations, and setup.

[[Using VPP as a VXLAN Tunnel Terminator|VPP-Using_VPP_as_a_VXLAN_Tunnel_Terminator]] - An explanation of the VXLAN tunnel terminator, its features, architecture, and API support.

[[Adding a VPP tunnel encapsulation|VPP-How_to_add_a_tunnel_encapsulation]] - How to add a tunnel encapsulation type to vpp.

[[Using VPP IPSec and IKEv2|VPP-IPSec_and_IKEv2]] - An explanation of IPSec and IKEv2 configuration.

## Reference Material
[[VPP Software Architecture|VPP-Software_Architecture]]

[VPP debug Command-line Interface (CLI) User Guide](https://fd.io/docs/vpp/master/cli-reference/gettingstarted/index.html)

[[VPP debug CLI arguments and startup configuration|VPP-Command_line_Arguments]]

[[Writing VPP Documentation|VPP-Documentation]]

[[Performance Analysis Tools|VPP-Performance_Analysis_Tools]]

[[How to spot missing prefetches|VPP-Missing_Prefetches]]

[[Feature Arc infrastructure|VPP-Feature_Arcs]]

[[DPOs and Feature Arcs|VPP-DPOs_and_Feature_Arcs]]

[[Per-feature Notes|VPP-Per_feature_Notes]]

[[VPP Host Stack|VPP-HostStack]]

[[Bounded-index extensible hash infrastructure|VPP-Bihash]]

[[Make Test Framework|VPP-MakeTestFramework]]

## Tutorials
[[Deep dive code walkthrough VoDs|VPP-Code_Walkthrough_VoDs]] (recorded at 2016 FD.io pre-launch Event)

[[VPP video tutorials|VPP-Tutorials]] (collection of short video tutorials).

[[VPP Howtos|VPP-Howtos]] (collection of step-by-step howto guides).

[[VPP training events|VPP-Training_Events]] (videos of VPP training events).

[Progressive Tutorial in Using VPP](https://fd.io/docs/vpp/master/gettingstarted/progressivevpp/index.html)

## Use Cases
[[Use VPP as a Router Between Namespaces|VPP-Configure_VPP_As_A_Router_Between_Namespaces]] - An example configuration of the VPP platform as a router.

[[Use VPP with dynamic TAP interfaces as a Router Between Containers|VPP-Configure_VPP_TAP_Interfaces_For_Container_Routing]] - Another example of inter-namespace/inter-container routing, using TAP interfaces.

[[Use VPP to Connect VMs Using Vhost-User Interface|VPP-Use_VPP_to_connect_VMs_Using_Vhost_User_Interface]] - An example of connecting two virtual machines using VPP L2 Bridge and vhost-user interfaces.

[[Use VPP to Chain VMs Using Vhost-User Interface|VPP-Use_VPP_to_Chain_VMs_Using_Vhost_User_Interface]] - An example of chaining two virtual machines and connecting to physical interface.

[[Use VPP as an LW46 (MAP-E) Terminator|VPP-Configure_an_LW46_MAP_E_Terminator]] - An example configuration of the VPP platform as an lw46 (MAP-E) terminator.

[[Use VPP for IPv6 Segment Routing|VPP-Segment_Routing_for_IPv6]] - An example of how to leverage SRv6 to create an overlay VPN with underlay optimization.

[[Use VPP MPLS|VPP-MPLS_FIB]] - Examples for programming VPP for MPLS P/PE support..

[[Use VPP IP Multicast|VPP-MFIB]] - Examples for programming VPP for IP Multicast..

[[Use VPP BIER|VPP-MFIB]] - Examples for programming VPP for BIER..

[[Use VPP for Policy Based Routing|VPP-ABF]] - Examples for programming VPP for PBR support..

[[Interconnecting vRouters with VPP|VPP-Interconnecting_vRouters_with_VPP]] - An example to interconnect vRoutes (xrv9000) with VPP using vhost-user feature and VLAN tagging

[[Use user mode TCP stack with VPP|VPP-Using_mTCP_user_mode_TCP_stack_with_VPP]] - An example to use user mode TCP stack with VPP using netmap virtual interfaces

[[Use VPP as a Home Gateway|VPP-VPP_Home_Gateway]] - Configure VPP as a classic ipv4 NAT home gateway

[[Setup Bi-directional Forwarding Detection|VPP-VPP_BFD_Nexus]] - An example on how to setup BFD between VPP and a Cisco Nexus switch

[[VPP on EC2 instance with SR-IOV support|VPP-EC2_instance_with_SRIOV]] - An example of how to use VPP on EC2 instance with SR-IOV support

[[How to deploy VPP in an EC2 instance and use it to connect two different VPCs with SR functionalities|VPP-How_to_deploy_VPP_in_EC2_instance_and_use_it_to_connect_two_different_VPCs]] - How to deploy VPP in an EC2 instance and how use it as router to connect two different VPCs with SR functionalities

## VPP Committer Tasks

### Release Milestones
- [[Release Plan|VPP-CommitterTasks/ReleasePlan]]

- [[F0: API Freeze|VPP-CommitterTasks/ApiFreeze]]

- [[RC1: Pulling a Throttle Branch|VPP-CommitterTasks/PullThrottleBranch]]

- [[RC2: Final Release Candidate|VPP-CommitterTasks/FinalReleaseCandidate]]

- [[Formal Release|VPP-CommitterTasks/CutRelease]]

- [[Point Release (post Formal Release)|VPP-CommitterTasks/CutPointRelease]]

### Miscellaneous
- [[Pushing and Testing a Tag|VPP-Pushing_and_Testing_a_Tag]]

## Projects
[[NAT plugin|VPP-NAT]] - VPP CGN, NAT44, stateful NAT64 project

[[Security Groups|VPP-SecurityGroups]] - ACLs, Security Groups, Group Based Policy

[[VPP-IPFIX|VPP-IPFIX]] - IP Flow Information Export

[[VPP-AArch64|VPP-AArch64]] - VPP on ARM64

[[VPP-DHCPv6|VPP-DHCPv6]] - DHCPv6

[[VPP-VOM|VPP-VOM]] - VPP Object Model

## Starter Tasks
If you are looking for tasks to pick up as 'Starter Tasks' to start contributing, we keep a [list of those in Github Issues](https://github.com/fdio/vpp/issues).

## Previous Release Plans
- [[Archived Release Plans|VPP-Release_Plans_Archive]]
