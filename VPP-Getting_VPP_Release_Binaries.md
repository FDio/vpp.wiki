## Contents

* [1 Intro](#intro)
* [2 Getting the Source](#getting-the-source)
* [3 Getting Binary Packages](#getting-binary-packages)
  * [3.1 Ubuntu](#ubuntu)
    * [3.1.1 Package Descriptions](#package-descriptions)
    * [3.1.2 Install and run on Ubuntu 16.04 (Xenial)](#install-and-run-on-ubuntu-16-xenial)
  * [3.2 CentOS](#centos)
    * [3.2.1 Package Descriptions](#package-descriptions-2)
    * [3.2.2 CentOS Release Packages](#centos-release-packages)
    * [3.2.3 Installing and running on CentOS 7](#installing-and-running-on-centos-7)
  * [3.3 openSUSE](#opensuse)
    * [3.3.1 Package Descriptions](#package-descriptions-3)
    * [3.3.2 openSUSE Leap 15 Release Packages](#opensuse-leap-15-release-packages)
* [4 Getting jvpp jar](#getting-jvpp-jar)
  * [4.1 Directly downloading jvpp.jar](#directly-downloading-jvppjar)
  * [4.2 Getting jvpp via maven](#getting-jvpp-via-maven)

# Intro

# Getting the Source

[Download a vpp tarball](https://git.fd.io/cgit/vpp/tag/?h=v18.10)

Or check out via git:

```
git clone https://gerrit.fd.io/r/vpp
git checkout v18.10
```

# Getting Binary Packages

## Ubuntu

### Package Descriptions

* **vpp** - Description: Vector Packet Processing--executables. This package provides VPP executables: vpp, vpp\_api\_test, vpp\_json\_test
  * vpp - the vector packet engine
  * vpp\_api\_test - vector packet engine API test tool
  * vpp\_json\_test - vector packet engine JSON test tool
* **vpp-dbg** - Description: Vector Packet Processing--debug symbols
* **vpp-dev** - Description: Vector Packet Processing--development support. This package contains development support files for the VPP libraries
* **vpp-dpdk-dev** - Description: Vector Packet Processing--development support. This package contains dpdk header files which match the dpdk version compiled into the vpp executable
* **vpp-dpdk-dkms** - Description: DPDK 2.1 igb\_uio\_driver. This package contains Linux kernel modules distributed with DPDK.
* **vpp-lib** - Description: Vector Packet Processing--runtime libraries. This package contains the VPP shared libraries, including:
  * vppinfra - foundation library supporting vectors, hashes, bitmaps, pools, and string formatting.
  * dpdk - Intel DPDK library
  * svm - vm library
  * vlib - vector processing library
  * vlib-api - binary API library
  * vnet - network stack library

### Install and run on Ubuntu 16.04 (Xenial)

`echo "deb [trusted=yes] https://nexus.fd.io/content/repositories/fd.io.ubuntu.xenial.main/ ./" | sudo tee -a /etc/apt/sources.list.d/99fd.io.list`

sudo apt update

sudo apt install vpp vpp-lib vpp-dpdk-dkms

 # Optional, suggested / required for plugin development

 sudo apt install vpp-dev vpp-dpdk-dev vpp-dbg

sudo systemctl start vpp

## CentOS

### Package Descriptions

* **vpp** - Description: Vector Packet Processing--executables. This package provides VPP executables: vpp, vpp\_api\_test, vpp\_json\_test
  * vpp - the vector packet engine
  * vpp\_api\_test - vector packet engine API test tool
  * vpp\_json\_test - vector packet engine JSON test tool
* **vpp-lib** - Description: Vector Packet Processing--runtime libraries. This package contains the VPP shared libraries, including:
* **vpp-devel** - Description: Vector Packet Processing--development support. This package contains development support files for the VPP libraries
  * vppinfra - foundation library supporting vectors, hashes, bitmaps, pools, and string formatting.
  * dpdk - Intel DPDK library
  * svm - vm library
  * vlib - vector processing library
  * vlib-api - binary API library
  * vnet - network stack library

### CentOS Release Packages

To install development release packages on updated 7.4 Centos system:

```
sudo yum install centos-release-fdio
```

then

```
sudo yum install vpp
sudo systemctl start vpp
```

### Installing and running on CentOS 7

Create a file /etc/yum.repos.d/fdio-master.repo with contents:

```
[fdio-master]
name=fd.io master branch latest merge
baseurl=https://nexus.fd.io/content/repositories/fd.io.centos7/
enabled=1
gpgcheck=0
```

Then:

```
sudo yum install vpp
```

```
sudo systemctl start vpp
```

## openSUSE

### Package Descriptions

* **vpp** - Description: Vector Packet Processing--executables. This package provides VPP executables: vpp, vpp\_api\_test, vpp\_json\_test
  * vpp - the vector packet engine
  * vpp\_api\_test - vector packet engine API test tool
  * vpp\_json\_test - vector packet engine JSON test tool
* **vpp-lib** - Description: Vector Packet Processing--runtime libraries. This package contains the VPP shared libraries, including:
* **vpp-devel** - Description: Vector Packet Processing--development support. This package contains development support files for the VPP libraries
  * vppinfra - foundation library supporting vectors, hashes, bitmaps, pools, and string formatting.
  * dpdk - Intel DPDK library
  * svm - vm library
  * vlib - vector processing library
  * vlib-api - binary API library
  * vnet - network stack library

### openSUSE Leap 15 Release Packages

To install development release packages on Leap 15 system:

```
curl -s https://packagecloud.io/install/repositories/fdio/master/script.rpm.sh | sudo bash
```

Then:

```
sudo zypper install vpp vpp-plugins
```

```
sudo systemctl start vpp
```

# Getting jvpp jar

## Directly downloading jvpp.jar

vpp provides java bindings which can be [downloaded](https://nexus.fd.io/content/repositories/fd.io.release/io/fd/vpp/jvpp/16.06/jvpp-16.06.jar)

## Getting jvpp via maven

Add the following to the repositories section in your ~/.m2/settings.xml to pick up the fd.io maven repo:

`<repository>`

```
 <id>fd.io-release</id>
 <name>fd.io-release</name>
 <url>https://nexus.fd.io/content/repositories/fd.io.release/</url>
 <releases>
   <enabled>false</enabled>
 </releases>
 <snapshots>
   <enabled>true</enabled>
 </snapshots>
```

</repository>

[More information on setting up maven repositories in settings.xml](https://maven.apache.org/guides/mini/guide-multiple-repositories.html).

Then you can get jvpp by putting in the dependencies section of your pom.xml file:

`<dependency>`

```
 <groupId>io.fd.vpp</groupId>
 <artifactId>jvpp-core</artifactId>
 <version>18.10</version>
```

</dependency>
<dependency>

```
 <groupId>io.fd.vpp</groupId>
 <artifactId>jvpp-registry</artifactId>
 <version>18.10</version>
```

</dependency>

[More information on maven dependency managment](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html)
