Server BIOS Setup Changes
	- For Enabling NUMA Node ensure that "Node Interleaving" is set to Disabled in BIOS
		○ 
	- Enable Virtualization Technology as shown below
	- For enabling multi-threading ensure that "Logical Processor" setting is set to Enabled in BIOS as shown below
		○ 
	- For SR-IOV capable NICs ensure that from the BIOS, the Virtualization Mode for the NIC is set to SR-IOV as show below
		○ 
	
Operating System Changes
	- Verify numa topology by executing command "numactl --hardware". The output shows distribution of cpus and memory per node.
		○ 
	- Verify socket count, core count per socket and threads per core using the commad "lscpu"
		○ 
	- Configuring Huge Pages, isolating CPUs and enabling SR-IOV.
		○ The "/etc/default/grub" file has to be modified to enable the above
			§ Example of an entry for enabling Huge Pages looks like below:
				□ GRUB_CMDLINE_LINUX_DEFAULT="quiet splash default_hugepagesz=1G hugepagesz=1G hugepages=8 hugepagesz=2048kB hugepages=4096"
			§ Example of an entry for isolating CPUs look like below:
				□ GRUB_CMDLINE_LINUX_DEFAULT="quiet splash isolcpus=8-19"
			§ Example of an entry for enabling SR-IOV is below:
				□ GRUB_CMDLINE_LINUX="intel_iommu=on"
			§ Example of an entry that configures all the three looks like below:
				□  GRUB_CMDLINE_LINUX_DEFAULT="quiet splash isolcpus=8-19 default_hugepagesz=1G hugepagesz=1G hugepages=8 hugepagesz=2048kB hugepages=4096"
				□ GRUB_CMDLINE_LINUX="intel_iommu=on"
		○ Execute the below commands in order after editing the /etc/default/grub
			§ "sudo update-grub"
			§ "sudo reboot"
		○ After reboot, execute command "cat /proc/meminfo | grep HugePages" to verify huge pages are reserved
		○ Configure SR-IOV virtual functions
			§ Create /etc/modprobe.d/ixgbe.conf with below contents
				□ "options ixgbe max_vfs =7"
			§ Execute command below
				□ “sudo update-initramfs –k all –t –u” && sudo reboot
			§ After reboot, check if intel virtual function driver is loaded by executing below command, if it is not loaded follow steps at link http://ask.xmodulo.com/download-install-ixgbe-driver-ubuntu-debian.html to compile and load driver
				□ "sudo modinfo ixgbevf | less"
			§ Execute "sudo lspci -vvv | grep -i ethernet" to ensure virtual functions are showing up
			§ Ensure that the SR-IOV nic link status is UP by executing command "ip link show <INTERFACE_NAME>", if the link status is down, use the command "ip link set <INTERFACE_NAME> up"
	- Install OpenStack/Devstack on controller and compute nodes
		○ Configure support for Huge Pages, CPU Pinning, vCPU topology and NUMA Nodes
			§ Pre-requisites on compute nodes for HugePages, CPU Pinning, NUMA Nodes, vCPU topology:
				□ Use "virsh version" to get libvirt version, Huge pages is supported only from versions later than 1.2.6
				□ Use "virsh capabilities" command to ensure that huge pages show up under capabilities->host->cpu->pages
				□ To update to a later version of libvirt, use below commands
					sudo apt-get install software-properties-common
					sudo add-apt-repository cloud-archive:liberty
					sudo apt-get update && sudo apt-get dist-upgrade
				□ Create or edit file /etc/default/qemu-kvm and set below entry
					® KVM_HUGEPAGES=1
				□ Restart below services
					“sudo service qemu-kvm restart” 
					“sudo service libvirt-bin restart”
			§ Controller node changes
				□ Edit /etc/nova/nova.conf file as follows for nova-scheduler changes
					® [DEFAULT]
					® scheduler_default_filters=RetryFilter,AvailabilityZoneFilter,RamFilter,ComputeFilter,ComputeCapabilitiesFilter,ImagePropertiesFilter,CoreFilter,NUMATopologyFilter,AggregateInstanceExtraSpecsFilter
				□ Restart nova-api and nova-scheduler services
			§ Compute node changes
				□ Edit /etc/nova/nova.conf file as follows
				[DEFAULT]
				vcpu_pin_set = 8-19
				cpu_allocation_ration = 1.0
				reserved_host_memory_mb = 25600
				[libvirt]
				virt_type=kvm
				□ Restart nova-compute services
			§ Create aggregates for hosts and flavors for the different performance parameters as illustrated below
				nova aggregate-create performance
				nova aggregate-set-metadata 1 nfv=true
				nova aggregate-create normal
				nova aggregate-set-metadata 2 nfv=false
				nova aggregate-add-host 1 bgp-test-1
				
				for FLAVOR in `nova flavor-list | cut -f 2 -d ' ' | grep -o [0-9]`; \
				     do nova flavor-key ${FLAVOR} set \
				             "aggregate_instance_extra_specs:nfv"="false"; \
				  done
				 
				nova flavor-create m1.small.hugepages 6 2048 20 2
				nova flavor-key 6 set hw:mem_page_size=1048576 aggregate_instance_extra_specs:nfv=true
				 
				nova flavor-create m1.small.numanodes 7 2048 20 2 
				nova flavor-key 7 set hw:numa_nodes=2 aggregate_instance_extra_specs:nfv=true
				 
				nova flavor-create m1.small.cpupin 8 2048 20 2
				nova flavor-key 8 set hw:cpu_policy=dedicated aggregate_instance_extra_specs:nfv=true
		○ Configure support for SR_IOV
			§ Pre-requisites
				□ Gather PCI Vendor ID of the SR-IOV card using command
					® "lspci –nn | grep –i Virtual"
					® The output in my case was for PCI Vendor ID was  8086:10ed
				□ Obtain the SR-IOV device name using command 
					® "ip a | less"
					® The output in my case was p1p2
				□ Verify that there are VFs assigned to SR-IOV device by executing the command
					® “sudo ls -l /sys/class/net/p1p1/device/virtfn*"
			§ Controller/Network node configuration changes
				□ Edit /etc/nova/nova.conf as below
					® [DEFAULT]
					® scheduler_default_filters=RetryFilter,AvailabilityZoneFilter,RamFilter,ComputeFilter,ComputeCapabilitiesFilter,ImagePropertiesFilter,CoreFilter,NUMATopologyFilter,AggregateInstanceExtraSpecsFilter,PciPassthroughFilter
					scheduler_available_filters = nova.scheduler.filters.all_filters
				□ Restart nova-api and nova-scheduler services
				□ Edit /etc/neutron/plugins/ml2/ml2_conf.ini as below
					® [ml2]
					® tenant_network_types = vlan, flat, vxlan
					® type_drivers = local,flat,vlan,gre,vxlan
					® mechanism_drivers = openvswitch,l2population,sriovnicswitch
					® [ml2_type_vlan]
					® network_vlan_ranges = sriovnet1:2:100
					® [ovs]
					® bridge_mappings = sriovnet1:br-sriov
				□ "sudo ovs-vsctl add-br br-sriov"
				□ "sudo ovs-vsctl add-port br-sriov p1p2"
				□ Edit /etc/neutron/plugins/ml2/ml2_conf_sriov.ini as below to add supported for PCI vendor ids and set agent_required=False for Intel SR-IOV nics
					® [ml2_sriov]
					® supported_pci_vendor_devs = 8086:10ed
					® agent_required = False
				□ Neutron server should be restarted with the two configuration files /etc/neutron/plugins/ml2/ml2_conf.ini and /etc/neutron/plugins/ml2/ml2_conf_sriov.ini
				□ Restart neturon ovs agent as well 
				
			§ Compute Node configuration changes
				□ Edit /etc/nova/nova.conf file to provide whitelist of SR-IOV PCI devices
					® [DEFAULT]
					® pci_passthrough_whitelist = [{"devname":"p1p2","physical_network":"sriovnet1"}]
				□ Edit /etc/neutron/plugins/ml2/ml2_conf_sriov.ini
					® [sriov_nic]
					® physical_device_mappings = sriovnet1:p1p2
					
			§ Create VLAN networks from provider network
				- neutron net-create sr2 –-provider:network_type=vlan –-provider:physical_network=sriovnet1 –-provider:segmentation_id=2
				- neutron subnet-create sr2 10.100.0.0/24
				- neutron port-create <net-id> --binding:vnic-type direct
				- nova boot --flavor m1.medium --image ubuntu --nic port-id=450bd821-fcf5-4ff6-ae60-b3e6598b7eaf --nic net-name=net0 sriovvm --user-data ~/userdata
				
				
				
				
				


Devstack controller changes
=======================
	- Local.conf file for controller
		[[local|localrc]]
		
		ADMIN_PASSWORD=devstack
		MYSQL_PASSWORD=devstack
		RABBIT_PASSWORD=devstack
		SERVICE_PASSWORD=$ADMIN_PASSWORD
		SERVICE_TOKEN=devstack
		
		# Pip
		PIP_USE_MIRRORS=False
		USE_GET_PIP=1
		
		#OFFLINE=False
		#RECLONE=True
		
		ENABLED_SERVICES+=,q-sriov-agt
		
		ENABLE_TENANT_TUNNELS=False
		ENABLE_TENANT_VLANS=True
		TENANT_VLAN_RANGE=3001:4000
		PHYSICAL_NETWORK=sriovnet
		#OVS_PHYSICAL_BRIDGE=br-p1p2
		#PUBLIC_INTERFACE=p1p2
		OVS_BRIDGE_MAPPINGS+=,sriovnet:br-p1p2,p1p2:br-p1p2
		#VLAN_INTERFACE=p1p2
		#FLAT_INTERFACE=p1p2
		Q_USE_PROVIDER_NETWORKING=False
		Q_L3_ENABLED=True
		
		# Logging
		LOGFILE=$DEST/logs/stack.sh.log
		SCREEN_LOGDIR=$DEST/logs/screen
		VERBOSE=True
		ENABLE_DEBUG_LOG_LEVEL=True
		ENABLE_VERBOSE_LOG_LEVEL=True
		
		SYSLOG=False
		LOG_COLOR=True
		LOGDAYS=1
		
		# Neutron ML2 with OpenVSwitch
		
		Q_PLUGIN=ml2
		Q_AGENT=openvswitch
		Q_ML2_PLUGIN_MECHANISM_DRIVERS=openvswitch,sriovnicswitch
		Q_ML2_PLUGIN_TYPE_DRIVERS=vlan,flat,local
		Q_ML2_TENANT_NETWORK_TYPE=vlan
		
		# Required for l3-agent to connect to external-network-bridge
		#PUBLIC_BRIDGE=br-ext
		
		enable_plugin tacker https://github.com/openstack/tacker master
		enable_plugin neutron git://git.openstack.org/openstack/neutron.git
		
		disable_service tempest
		IMAGE_URLS+="http://uec-images.ubuntu.com/releases/14.04/release/ubuntu-14.04-server-cloudimg-amd64-disk1.img"
		
		[[post-config|$NOVA_CONF]]
		[DEFAULT]
		scheduler_default_filters=RetryFilter,AvailabilityZoneFilter,RamFilter,ComputeFilter,ComputeCapabilitiesFilter,ImagePropertiesFilter,CoreFilter,NUMATopologyFilter,PciPassthroughFilter
		pci_passthrough_whitelist = [{\\"devname\\":\\"p1p2\\",\\"physical_network\\":\\"sriovnet\\"}]
		
		[[post-config|/$Q_PLUGIN_CONF_FILE]]
		[ml2_sriov]
		supported_pci_vendor_devs = 8086:10ed
		agent_required=False
		[sriov_nic]
		physical_device_mappings=sriovnet:p1p2
		
		

	- Next create ovs bridges and add ports
		○ "sudo ovs-vsctl add-br br-sriov"
		○ "sudo ovs-vsctl add-port br-sriov p1p2"
	- Next edit ml2_conf.ini file and restart q-svc and q-agt
		[ovs]
		"bridge_mappings = sriovnet:br-sriov"
	- Next edit sriov_agent.ini file to append below and restart q-sriov-agt
		[ml2_sriov]
		supported_pci_vendor_devs = 8086:10ed
		agent_required = False
		
		[sriov_nic]
		physical_device_mappings = sriovnet:p1p2
		
	- Create VLAN networks from provider network
		- neutron net-create sr3010 –-provider:network_type=vlan –-provider:physical_network=sriovnet –-provider:segmentation_id=3010
		- neutron subnet-create sr3010 10.100.0.0/24
		- neutron port-create <net-id> --binding:vnic-type <direct | macvtap | normal>
		
		- nova boot --flavor m1.medium --image ubuntu --nic port-id=450bd821-fcf5-4ff6-ae60-b3e6598b7eaf --nic net-name=net0 sriovvm --user-data ~/userdata
