Steps to enable SR-IOV on Ubuntu 14.04 with Intel NIC 
=============================================
	1. sudo vi /etc/default/grub and edit as below
           GRUB_CMDLINE_LINUX="intel_iommu=on"

	2. "sudo update-grub" && sudo reboot

	3. Create  /etc/modprobe.d/ixgbe.conf with below contents
	options ixgbe max_vfs=8 (Value of 8 is just an example, user can choose a different value)
	
	4. "sudo update-initramfs -k all -t -u" && sudo reboot


Steps to install "ixgbevf" driver on Ubuntu if missing
===========================================
http://ask.xmodulo.com/download-install-ixgbe-driver-ubuntu-debian.html

Install Pre-requisites
=================
$ sudo apt-get install linux-headers-$(uname -r)
$ sudo apt-get install gcc make 

Download and compile lxgbevf driver
==============================
$ wget "http://sourceforge.net/projects/e1000/files/ixgbevf%20stable/3.0.2/ixgbevf-3.0.2.tar.gz"
$ tar xvfvz ixgbevf-3.0.2.tar.gz
$ cd ixgbe-3.23.2/src
$ make

Check lxgbevf driver
=================
$ modinfo ./ixgbevf.ko

Test lxgbevf driver
===============
$ sudo insmod ./ixgbevf.ko

Check out /var/log/kern.log to see if ixgbevf driver is successfully activated. Look for the device name in the log.

Install lxgbevf driver
=================
$ sudo make install 

Setup to automatically load driver upon boot
=====================================
Edit /etc/modules and add 'ixgbevf'


Useful commands
===============
	- Checking to see if ixgbe and ixgbevf drivers are loaded
		○ "lsmod | grep ixgbe"
		○ "lsmod | grep ixgbevf"
	- Checking version of ixgbevf and ixgbe driver
		○ "modinfo ixgbe | less"
		○ "modinfo ixgbevf | less"

Verifying compute configuration to ensure Virtual Functions are available
============================================================
	- lspci -nn | grep -i Virtual

Capture highlighted PCI vendor ID (in vendor_id:product_id format) of network adapter
	- "lspci -nn | grep -i Virtual"
	- 04:10.0 Ethernet controller [0200]: Intel Corporation 82599 Ethernet Controller Virtual Function [8086:10ed] (rev 01)

Controller Node SR-IOV configuration
===============================
	- Edit /etc/nova/nova.conf to add 'PciPassthroughFilter' as below
		scheduler_default_filters = RetryFilter, AvailabilityZoneFilter, RamFilter, ComputeFilter, ComputeCapabilitiesFilter, ImagePropertiesFilter, PciPassthroughFilter
	- Edit /etc/neutron/plugins/ml2/ml2_conf.ini
		[ml2]
mechanism_drivers = openvswitch,sriovnicswitch
		[ml2_type_flat]
		flat_networks = public,external,sriovnet
		
	- Add supported PCI vendor VF devices, defined by vendor_id:product_id according to the PCI ID Repository in the /etc/neutron/plugins/ml2/ml2_conf_sriov.ini: 
	
	[ml2_sriov]
	supported_pci_vendor_devs = 8086:10ed
	
	- Neutron server should be run with the two configuration files /etc/neutron/plugins/ml2/ml2_conf.ini and /etc/neutron/plugins/ml2/ml2_conf_sriov.ini
		○ Edit /etc/default/neutron-server to add below entry
			§ NEUTRON_SRIOV_CONFIG="/etc/neutron/plugins/ml2/ml2_conf_sriov.ini"
		○ Edit /etc/init/neutron-server.conf to add below entry
			[ -r "$NEUTRON_PLUGIN_CONFIG" ] && DAEMON_ARGS="$DAEMON_ARGS --config-file=$NEUTRON_PLUGIN_CONFIG"
			 [ -r "$NEUTRON_SRIOV_CONFIG" ] && DAEMON_ARGS="$DAEMON_ARGS --config-file=$NEUTRON_SRIOV_CONFIG"
	- Restart neutron and compute services
	- Troubleshooting tip to check if ml2_conf_sriov.ini argument is picked up
		○ ps -ef | grep neutron-server
	
Compute Node SR-IOV configuration
==============================
	- Edit /etc/nova/nova.conf to add below entry and restart nova-compute service
		○ [Default]
		○ pci_passthrough_whitelist = {"address":"*:04:*","physical_network":"sriovnet"}

Create neutron network
	- neutron net-create sriovnet --provider:network_type=flat --provider:physical_network=sriovnet
