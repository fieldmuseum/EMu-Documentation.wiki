# Current Systems Specifications
* Axiell Admins Anonymous [server documentation](https://docs.google.com/document/d/1RTKmSpab9_yG1Y6Rw0qJPSh2CciYeYYhuHxQfQFPMic)

## Servers

### shackleton - Purchased 2023 (IN PRODUCTION)
* **Operating System**: AlmaLinux release 9.8 (Olive Jaguar)(GNU/Linux 5.14.0-687.15.1.el9_8.x86_64)
* **Base Unit**: HPE ProLiant DL380 Gen10 Plus
* **Processor**:  2 processors - Intel(R) Xeon(R) Gold 5320 CPU @ 2.20GHz - 26 cores; 52 threads
* **Memory**:  512 GB DDR4 3200MHz RAM
* **Hard Drive**: 
    * 2 - 240GB NVME SSD drives in RAID 1 for OS
    * 5 - 2.4TB SAS HDD drives in RAID 5 for scratch space
    * 1 - 6TB HPE NVMe storage device for home folder
* Adapter 1 - Broadcom NetXtreme-E Quad 25Gb SFP28 PCIe Ethernet
* Adapter 2 - Intel Eth Adptr I350T4 OCPv3
* Bonded connection to switch providing 40Gb throughput

#### Operating System used during migration testing only
* Ubuntu 22.04.5 LTS (GNU/Linux 5.15.0-163-generic x86_64)


### old-shackleton - Purchased 2020 (WILL BECOME ROSS)
* **Operating System**: Ubuntu 18.04.6 LTS (GNU/Linux 4.15.0-213-generic x86_64)
* **Base Unit**: HPE ProLiant DL380 Gen10
* **Processor**:  2 processors - Intel(R) Xeon(R) Gold 5220 CPU @ 2.20GHz - 18 cores; 36 threads
* **Memory**:  512 GB DDR4 2666MHz RAM
* **Hard Drive**: 
    * 2 - 240GB SSD SATA drives in RAID 1 for OS
    * 6 - 2TB SSD SATA drives in RAID 6 for scratch space
    * 1 - 3.2TB HPE NVMe storage device for EMu
* Adapter 1 - HPE Eth 10/25Gb 2p 640FLR-SFP28 Adapter
* Adapter 2 - HPE Ethernet 10Gb 2-port 562SFP+ Adapter
* Bonded connection to switch providing 40Gb throughput

### ross - Purchased 2014 (BEING RETIRED)
* **Operating System**: CentOS Linux release 7.5.1804 (Core) 
* CTO UCS C240 M3 SFF W/O CPU MEM HD PCIE: Cisco Systems - Part#: UCSC-C240-M3S
* 3.50 GHZ E5-2643 V2/130W 6C/25MB CACHE: Cisco Systems - Part#: UCS-CPU-E52643B
* 32GB DDR3-1866-MHZ LR DIMM/PC3-14900: Cisco Systems - Part#: UCS-ML-1X324RZ-A
* MEGARAID 9271 W/ 2 X4 INT SAS PORTS: Cisco Systems - Part#: UCS-RAID9271CV-8I
* CTO QLOGIC QLE2562 8GB DUAL PT FC HBA: Cisco Systems - Part#: N2XX-AQPCI05
* CTO 650W POWER SUPPLY FOR C-SERIES RACK: Cisco Systems - Part#: UCSC-PSU-650W
* 300GB 6GB SAS 10K RPM HD: Cisco Systems - Part#: UCS-EZ7-300GB-HDD1
* UCS 785GB MLC FUSION IODR 2 FOR C-SERIES: Cisco Systems - Part#: UCSC-F-FIO-785M=

## SAN/Network Storage:

* Filer03 - N4050-27fex Hardware Filer - Purchased 2024
* Hybrid Cloud storage device used for EMu Multimedia (currently 112.1 TB)
* 1 Local server with 10TB of local cache and cloud snapshots taken every hour



# Past Specifications
## Servers
### shackleton - Purchased 2016

* PowerEdge R730 Server (210-ACXU) 1
* PowerEdge R730/R730xd Motherboard (591-BBCH) 1
* Dell Hardware Limited Warranty Plus On Site Service (976-8706) 1
* Basic Hardware Services: Business Hrs (5X10) Next Business Day On Site Hardware Warranty Repair 3 Yr (976-8778) 1
* R730/xd PCIe Riser 2, Center (330-BBCO) 1
* R730 PCIe Riser 3, Left (330-BBCQ) 1
* R730 PCIe Riser 1 Filler Blank, Right (374-BBHS) 1
* Broadcom 5719 QP 1Gb Network Interface Card (540-BBCW) 1
* Intel X710 Quad Port 10Gb DA/SFP+ Ethernet, Network Daughter Card (555-BCKP) 1
* 3.2T SanDisk FusionIO SX Series PCIe Solid State Storage Card, Drop in Box, Limited Warranty (405-AAGS) 1
* iDRAC8 Express, integrated Dell Remote Access Controller, Express (385-BBHN) 1
* Chassis with up to 8, 2.5" Hard Drives (350-BBEN) 1
* Bezel (350-BBEJ) 1
* Performance BIOS Settings (384-BBBL) 1
* RAID 5 for H330/H730/H730P (3-16 HDDs or SSDs) (780-BBJV) 1
* PERC H730 Integrated RAID Controller, 1GB Cache (405-AAEG) 1
* SanDisk DAS Cache, 90 Day Trial License (632-BBDC) 1
* Intel Xeon E5-2650 v3 2.3GHz,25M Cache,9.60GT/s QPI,Turbo,HT,10C/20T (105W) Max Mem 2133MHz (338-BFFF) 1
* Upgrade to Two Intel Xeon E5-2650 v3 2.3GHz,25M Cache,9.60GT/s QPI,Turbo,HT,10C/20T (105W) (374-BBGM) 1
* 32GB RDIMM, 2133 MT/s, Dual Rank, x4 Data Width (370-ABVW) 16
* 2133MT/s RDIMMs (370-ABUF) 1
* Performance Optimized (370-AAIP) 1
* 1TB 7.2K RPM SATA 6Gbps 2.5in Hot-plug Hard Drive,13G (400-AEFC) 3
* Electronic System Documentation and OpenManage DVD Kit, PowerEdge R730/xd (631-AAJG) 1
* DVD ROM, SATA, INTERNAL (429-AAPU) 1
* ReadyRails Sliding Rails Without Cable Management Arm (770-BBBQ) 1
* Dual, Hot-plug, Redundant Power Supply (1+1), 495W (450-ADWQ) 1
* NEMA 5-15P to C13 Wall Plug, 125 Volt, 15 AMP, 10 Feet (3m), Power Cord, North America (450-AALV) 2
* DIMM Blanks for System with 2 Processors (370-ABWE) 1
* Standard Heatsink for PowerEdge R730/R730xd (374-BBHM) 1
* Standard Heatsink for PowerEdge R730/R730xd (374-BBHM) 1

### cornelia - Purchased 2010

* Manufacturer/Model: Dell R510
* Support contract: Dell Enterprise Support
* Drive Information: SDA: 300GB OS Partition (partition of the 4 2TB SAS Disk RAID 0 set) SDB: 71450GB Storage Partition (the remainder of the 4 2TB SAS Disk RAID 0 set)
* SDC: 275GB SSD Partition (6 50GB SSD Disks in RAID 0 configuration)
* toby.fieldmuseum.org  - Purchased 2009
* Live server specifications
* Base Unit: PowerEdge R710 with Chassis for Up to Eight 2.5-Inch Hard Drives (224-4845)
* Processor: PowerEdge R710 Shipping (330-4124)
* Memory: 12GB Memory (6x2GB), 1333MHz Dual Ranked UDIMMs for 2 Processors, Optimized (317-0361)
* Hard Drive: 50GB Solid State Drive SATA Mainstream 2.5in HotPlug Hard Drive (341-9356)
* Hard Drive Controller: PERC 6/i SAS RAID Controller 2x4 Connectors, Internal, PCIe256MB Cache, x8 Chassis (341-8712)

**Additional Storage Products:**
* 50GB Solid State Drive SATA Mainstream 2.5in HotPlug Hard Drive (341-9356)
* RAID 5 for H700 or PERC 6/i Controllers, SSD Hard Drives (341-9147)
* Sliding Ready Rails With CableManagement Arm (330-3477)

**Service:** 
* Mission Critical Package: 4-Hour 7x24 On-Site Service with Emergency Dispatch, 2 Year Extended (992-8162)
* ProSupport for IT: 7x24 HW / SW Tech Support and Assistance for Certified IT Staff, 3 Year (992-8352)
* Mission Critical Package: 4-Hour 7x24 On-Site Service with Emergency Dispatch, Initial Year (993-2200)
* Dell Hardware Limited Warranty Plus On Site Service Initial Year (993-8447)
* Dell Hardware Limited Warranty Extended Year (993-8458)
* MISSION CRITICAL PACKAGE: Enhanced Services, 3 Year (993-8518)

**Misc:**
* High Output Power Supply Redundant, 870W (330-3475)
* Power Cord, NEMA 5-15P to C13, 15 amp, wall plug, 10 feet / 3 meter (310-8509) - Quantity 2
* 50GB Solid State Drive SATA Mainstream 2.5in HotPlug Hard Drive (341-9356) - Quantity 4
* Qlogic 2460 4GB Optical Fiber Channel HBA, PCI-E Card (341-9093) - Quantity 2


### fmnhdigir - Purchased 2008

* Base Unit: Processor: Quad Core Xeon E5430 Processor2x6MB Cache, 2.66GHz, 1333MHz FSB, PE2950 (223-4489)
* Memory: 4GB 667MHz (4X1GB), Dual Ranked Fully Buffered DIMMs (311-6154)
* Video Card: LOM NICs are TOE Ready (430-2968)
* Video Memory: Riser with 3 PCIe Slots for PowerEdge 2950 (320-4607)
* Hard Drive: 73GB 15K RPM Serial-Attach SCSI 3Gbps 3.5-in HotPlug HardDrive (341-3029)
* Hard Drive Controller: PERC6i SAS RAID Controller, 2x4 Connectors, Int, PCIe, 256MB cache, x6 Bkpl (341-5734)
* NIC: ONBOARD BROADCOM 5708 1GBE NETWORKING (430-1764)
* CD-ROM or DVD-ROM Drive: 24X IDE CD-RW/DVD ROM Drive for PowerEdge 2950 (313-3934)
* Sound Card: Bezel for PE 2950 (313-3920)
* Speakers: 1x6 Backplane for 3.5-inch Hard Drives (311-7936)
* Documentation Diskette: Electronic Documentation and OpenManage DVD Kit (310-7415)
* Additional Storage Products: 73GB 15K RPM Serial-Attach SCSI 3Gbps 3.5-in HotPlug HardDrive (341-3029)

*** Feature**
* Integrated SAS/SATA RAID 1, PERC 6/i Integrated/SAS6/iR (341-5722)
* Universal Sliding Rapid/Versa Rails, includes Cable Management Arm (310-7412)

*** Service: **
* Dell Hardware Warranty Plus Onsite Service Inital YR (984-1399)
* Dell Hardware Warranty, Extended Year(s) (984-1417)
* Mission Critical Package: 4-Hour 7x24 On-Site Service with Emergency Dispatch, 2 Year Extended (986-8232)
* ProSupport for IT: 7x24 HW / SW Tech Support and Assistance for Certified IT Staff, 3 Year (986-8422)
* Mission Critical Package: 4-Hour 7x24 On-Site Service with Emergency Dispatch, Initial Year (987-2830)


## Storage
### Davinci/Dell Compellent SC040 - Purchased 2011
* Storage device used for EMu Multimedia, Field Museum File Storage, VMWare Datastore
* 9 Drive enclosures controlled by two SC040 controllers in primary/secondary redundancy
* 124TB of usable space
* Required external 3rd party backup array (Exagrid)

***

# Historical Overview
## EMu Servers
- Toby (pre 2014)
- Ross (2014 - 2016)
- Shackleton (2016 - present)

## EMu Web Servers
- emuweb
- Cornelia
- Ross (2016 - present)

## EMu Data Sharing Servers 
- fmnh-digir
- fmnh-ipt

## SAN/Network Storage
- Filer02/Nasuni NF440-11 Gen2
- Davinci/Dell Compellent SAN

