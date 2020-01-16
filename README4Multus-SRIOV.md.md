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

```
#ip link set enp8s0f0np0 up
#cat /sys/class/net/enp8s0f0np0/device/sriov_totalvfs
#echo 16 > /sys/class/net/enp8s0f0np0/device/sriov_numvfs
```

For SRIOV CNI with DPDK type drivers, such as vfio-pci, uio_pci_generic, please bind the driver by dpdk-devbind besides creating the VFs, for example:
`dpdk-devbind.py -b vfio-pci enp12s2`
The 'enp12s2' is the name of one of VFs of a ethernet NIC.

For more information, please refer the above links in the [Introduction](#Introduction).



## Other References
[Advanced Networking Features in
Kubernetes and Container Bare Metal](https://builders.intel.com/docs/networkbuilders/adv-network-features-in-kubernetes-app-note.pdf)

[Kubernetes: Multus + SRIOV quickstart](https://zshisite.wordpress.com/2018/11/15/kubernetes-multus-sriov-quickstart/)

