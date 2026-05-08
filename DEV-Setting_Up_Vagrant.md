<div id="toc" class="toc">
<div id="toctitle"><h2>Contents</h2></div>
<ul>
<li class="toclevel-1 tocsection-1"><a href="#Introduction"><span class="tocnumber">1</span> <span class="toctext">Introduction</span></a></li>
<li class="toclevel-1 tocsection-2"><a href="#Install_Virtualbox_or_VMWare"><span class="tocnumber">2</span> <span class="toctext">Install Virtualbox or VMWare</span></a></li>
<li class="toclevel-1 tocsection-3"><a href="#Install_Vagrant_software"><span class="tocnumber">3</span> <span class="toctext">Install Vagrant software.</span></a></li>
<li class="toclevel-1 tocsection-4"><a href="#Install_vagrant-cachier"><span class="tocnumber">4</span> <span class="toctext">Install vagrant-cachier</span></a></li>
</ul>
</div>
<hr />

## Introduction
If you are working on a Mac or Windows you will need a Linux VM. Vagrant is one easy way to get a Linux VM quickly.

### Install Virtualbox or VMWare
The default configuration supports VMWare and VirtualBox. You will need to install *one* of them.

VirtualBox is free. You can download and install VirtualBox from [here](https://www.virtualbox.org/wiki/Downloads).

VMWare runs faster than VirtualBox (reference needed-- Burts12 ( talk) 15:28, 7 April 2017 (UTC)), but requires purchase. You can acquire [VMWare Fusion (Mac)](https://www.vmware.com/products/fusion) or [VMWare Workstation (Windows)](https://www.vmware.com/products/workstation)

VMware runs faster than VirtualBox (reference needed-- Burts12 ( talk) 15:28, 7 April 2017 (UTC)). To use VMware you will need to obtain a VMware plugin for Vagrant. You can learn more about support for VMware from the Vagrant documentation: [https://docs.vagrantup.com/v2/vmware/](https://docs.vagrantup.com/v2/vmware/).

### Install Vagrant software.
Install the Vagrant software: [https://docs.vagrantup.com/v2/installation/index.html](https://docs.vagrantup.com/v2/installation/index.html)

### Install vagrant-cachier
Optional: To cache apt/yum (for faster Vagrant VM rebuild), install vagrant-cachier.

At the unix command line run:

`$ vagrant plugin install vagrant-cachier `
