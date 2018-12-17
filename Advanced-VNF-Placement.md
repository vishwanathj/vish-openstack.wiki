http://redhatstackblog.redhat.com/2015/05/05/cpu-pinning-and-numa-topology-awareness-in-openstack-compute/

http://redhatstackblog.redhat.com/2015/04/29/red-hat-enterprise-linux-openstack-platform-6-sr-iov-networking-part-ii-walking-through-the-implementation/

https://networkbuilders.intel.com/docs/openStack_Kilo_wp_v2.pdf

https://www.youtube.com/watch?v=rqMc9DqtMfs

https://wiki.openstack.org/wiki/VirtDriverGuestCPUMemoryPlacement
http://people.redhat.com/berrange/kvm-forum-2014/

http://en.community.dell.com/techcenter/extras/m/white_papers/20266946

http://frankdenneman.nl/2010/12/28/node-interleaving-enable-or-disable/

https://kimizhang.wordpress.com/2013/08/26/openstack-zoning-regionavailability-zonehost-aggregate/

https://libvirt.org/formatdomain.html#elementsCPU

http://www.dpdk.org/doc/guides/linux_gsg/sys_reqs.html

https://wiki.openstack.org/wiki/Heat/Blueprints/dynamic-flavors

https://www-01.ibm.com/support/knowledgecenter/linuxonibm/liaat/liaattunconfighp.htm

http://www.dpdk.org/doc

Notes from Video - OpenStack Performance Optimization with NUMA, Huge Pages and CPU Pinning 
======
	- Topic/Agenda: 
		○ Work on OpenStack and Libvirt related to performance optimization
		○ Introduction to OpenStack
		○ NUMA config
		○ Large page config
		○ CPU pinning
		○ I/O devices
	- Nova approach
		○ Cloud infrastructure administrators
			§ Flavors for VM instance policy
			§ Minimal host provisioning / setup
			§ No involvement in per-VM setup
		○ Guest instance users
			§ Preferences via image metadata
			§ No visibility of compute hosts/hardware
		○ 
	- Current VM Scheduling
		○ VM scheduler has multiple filters
		○ Filters applied to pick compute host
		○ Overcommit of RAM and CPUs
		○ VMs float across shared resources
		○ Assignment of I/O devices (PCI)
	- Scheduling goals
		○ Motivation: NFV
			§ Support "dedicated resource" guest
			§ Support predictable / low latency
		○ Motivation: Maximize hardware utilization
			§ Avoid inefficient memory access on NUMA
	- NUMA (support in JUNO release)
		○ Factors for placement
			§ Memory bandwidth and access latency
			§ Cache efficiency
			§ Locality of I/O devices
		○ Goal - small guests
			§ Fit entirely within single host node
		○ Goal - large guests
			§ Define virtual NUMA topology
			§ Fit each guest node within single host node
	- 
	- Nova NUMVA config 
		○ Property for number of guest nodes
			§ Default: 1 node
			§ hw:numa_nodes=2
		○ Property to assign vCPUs/RAM to guest nodes
			§ Assume symmetric by default
			§ "hw:numa_cpu.-=0,1"
			§ "hw:numa_cpu.1=2,3,4,5"
			§ "hw:numa_mem.0=500"
			§ "hw:numa_mem.1=1500"
		○ NO choice of host node assignment
		○ (Speaker notes:  1.Properties can be set against flavor or image metadata 2. User flavor in public cloud and metadata in private cloud where its more secure)
	- NUMA impl
		○ Scheduling
			§ Hosts NUMA topology recorded in DB
			§ VM instance placement recorded in DB
			§ Filter checks host load to identify target
			§ Scheduler records NUMA topology in DB
			§ Compute node starts VM with NUMA config
	- Libvirt NUMA config
		○ 
			
	- 
	
	- 
	
	- 
	- Large page impl
		○ Scheduling
			§ Cloud admin sets up host group
			§ NUMA record augmented with large page info
			§ Filter refines NUMA decision for page size
	
	
	
	- 
	
	- 
	- 
	
	- 
	
	- 
	
	- 
	
	- 
