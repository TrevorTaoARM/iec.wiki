# Multus/SRIOV CNI&Device Plugin Support for IEC

## Introduction
This commit provides Kubernetes networking support for Multus with SRIOV CNI support both on arm64 and amd64. A special configuration file for Broadcom smartNIC Stingray PS225 is provided as an example. So it could not only be used as a sample container networking support for Stingray PS225, but also a generic SRIOV support for various ethernet NICs.

It's based on the following open source projects:
1. [Multus](https://github.com/intel/multus-cni)
1. [SRIOV Device Plugin](https://github.com/intel/sriov-network-device-plugin)
1. [SRIOV CNI](https://github.com/intel/sriov-cni)

For Broadcom Stingray PS225, please refer:
https://github.com/CCX-Stingray/Documentation

## Initial setup

The SRIOV interfaces should be created before using the SRIOV CNI, for example, if the name of one of the Stingray PS225 ethernet NICs in your system is enp8s0f0np0, then you can create the VFs with the command:

`#ip link set enp8s0f0np0 up`

`#cat /sys/class/net/enp8s0f0np0/device/sriov_totalvfs`

`#echo 16 > /sys/class/net/enp8s0f0np0/device/sriov_numvfs`

For SRIOV CNI with DPDK type drivers, such as vfio-pci, uio_pci_generic, please bind the driver by dpdk-devbind besides creating the VFs, for example:
`dpdk-devbind.py -b vfio-pci enp12s2`
The 'enp12s2' is the name of one of VFs of a ethernet NIC.

For more information, please refer the above links in the [Introduction](#Introduction).



## Other References
[Advanced Networking Features in
Kubernetes and Container Bare Metal](https://builders.intel.com/docs/networkbuilders/adv-network-features-in-kubernetes-app-note.pdf)

[Kubernetes: Multus + SRIOV quickstart](https://zshisite.wordpress.com/2018/11/15/kubernetes-multus-sriov-quickstart/)
https://builders.intel.com/docs/networkbuilders/adv-network-features-in-kubernetes-app-note.pdf)


If you want to [override](https://github.com/ovn-org/ovn-kubernetes/blob/master/docs/config.md)the default values for some config options, then the file available in this repo (etc/ovn_k8s.conf) must be copied to the following locations:

on Linux:
/etc/openvswitch/ovn_k8s.conf
The following command copies the config file if it is run from inside the repo:

cp etc/ovn_k8s.conf /etc/openvswitch/ovn_k8s.conf
on Windows:
C:\etc\ovn_k8s.conf
The following PowerShell command copies the config file if is run from inside the repo:

Copy-Item ".\etc\ovn_k8s.conf" -Destination (New-Item "C:\etc" -Type container -Force)
Config values
The config file contains common configuration options shared between the various ovn-kubernetes programs (ovnkube, ovn-k8s-cni-overlay, etc). All configuration file options can also be specified as command-line arguments which override config file options; see the -help output of each program for more details.

[default] section
The following config option represents the MTU value which should be used for the overlay networks.

mtu=1400
The following option affects only the gateway nodes. This value is used to track connections that are initiated from the pods so that the reverse connections go back to the pods. This represents the conntrack zone used for the conntrack flow rules.

conntrack-zone=64000
The following option only affects ovn-controller. This is the maximum number of milliseconds of idle time on connection to the server before sending an inactivity probe message. As a client connects to the server over TCP, it may take a while for the kernel to figure out if the connection is broken. But the client can overcome this by periodically sending probes over the TCP connection to make sure that the connection is up. On the flip side, when there are hundreds of nodes, the server can get bogged down by client probe messages.

The default value is set as 100000ms. But can be changed with this config option

inactivity-probe=600000

[logging] section
The following config values control what verbosity level logging is written at and to what file (if any).

loglevel=5
logfile=/var/log/ovnkube.log
[cni] section
The following config values are used for the CNI plugin.

conf-dir=/etc/cni/net.d
plugin=ovn-k8s-cni-overlay
[kubernetes] section
Kubernetes API options are stored in the following section.

apiserver=https://1.2.3.4:6443
token=TG9yZW0gaXBzdW0gZG9sb3Igc2l0IGFtZXQsIGNvbnNlY3RldHVyIGFkaXBpc2NpbmcgZWxpdC4gQ3JhcyBhdCB1bHRyaWNpZXMgZWxpdC4gVXQgc2l0IGFtZXQgdm9sdXRwYXQgbnVuYy4K
cacert=/etc/kubernetes/ca.crt
[ovnnorth] section
This section contains the address and (if the 'ssl' method is used) certificates needed to use the OVN northbound database API. Only the the ovn-kubernetes master needs to specify the 'server' options.

address=ssl://1.2.3.4:6641
client-privkey=/path/to/private.key
client-cert=/path/to/client.crt
client-cacert=/path/to/client-ca.crt
server-privkey=/path/to/private.key
server-cert=/path/to/server.crt
server-cacert=/path/to/server-ca.crt
[ovnsouth] section
This section contains the address and (if the 'ssl' method is used) certificates needed to use the OVN southbound database API. Only the the ovn-kubernetes master needs to specify the 'server' options.

address=ssl://1.2.3.4:6642
client-privkey=/path/to/private.key
client-cert=/path/to/client.crt
client-cacert=/path/to/client-ca.crt
server-privkey=/path/to/private.key
server-cert=/path/to/server.crt
server-cacert=/path/to/server-ca.crt