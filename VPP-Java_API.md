Java APIs provide a way for a JVM application to access and manage VPP.

## Contents

* [1 JVpp](#jvpp)
  * [1.1 Using JVpp](#using-jvpp)
    * [1.1.1 Samples](#samples)
  * [1.2 Plugin support](#plugin-support)

## JVpp

JVpp is a VPP module providing Java APIs for VPP.   
[Documentation for JVpp](https://gerrit.fd.io/r/gitweb?p=vpp.git;a=blob;f=vpp-api/java/jvpp/Readme.txt;h=9b759e09a4449e9750eeddc0a3652b0373e378b5;hb=HEAD) can be found within the code. Codebase is located under vpp in folder: /vpp-api/java/jvpp/

### Using JVpp

JVpp is publicly accessible in [fd.io's nexus](https://nexus.fd.io/#nexus-search;quick~jvpp).

#### Samples

The best samples can be found in Honeycomb's codebase. Since Honeycomb relies heavily on JVpp to access VPP.   
Honeycomb's module using JVpp to manage VPP: <https://gerrit.fd.io/r/gitweb?p=honeycomb.git;a=tree;f=v3po/v3po2vpp;hb=HEAD>

### Plugin support

VPP plugins are currently not supported.
JVpp redesign is in progress, see:  [[jVPP plugin support|VPP-Java_API-Plugin_support]]
