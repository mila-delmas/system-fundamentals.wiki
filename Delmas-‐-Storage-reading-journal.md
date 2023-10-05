Storage Devices Overview

* Storage devices hold various types of data, including photos, PDFs, movies, documents, and spreadsheets.
* Data is stored on different types of media: optical, flash, and magnetic (hard drives).
* Data can also be stored "in the cloud" via the internet.
* Cloud storage providers offer data backup and redundancy through their servers.
* This type of storage is known as cloud storage or offsite storage.
* Microsoft, Google, Apple, and other companies offer easy ways to store and synchronize data to the cloud.
* "In the cloud" essentially refers to remote locations with numerous hard drives, servers, and other devices.

Hard Drive Overview

* Hard drives are popular for data storage.
* They can be mounted inside a computer case or attached externally via various ports (USB, IEEE 1394, eSATA, eSATAp).
* Hard drives offer larger storage capacities compared to flash drives and faster data transfer speeds than tape drives.
* Modern hard drives can have capacities in the terabytes.
* Regular upgrades and understanding technical aspects are important.
* Hard drives come in different physical sizes or form factors.
* For desktop and small server models, 5.25-inch and 3.5-inch drives are available.
* The 2.5-inch form factor is designed for laptops and ultrabooks.
* A 1.8-inch form factor is used in SSDs, ultrabooks, and portable devices like MP3 players.
* Hard drives can be placed inside external enclosures.
* They can be connected using various ports like USB, eSATA, eSATAp (USB/SATA combo), or IEEE 1394.
* Some external enclosures, like the Sabrent example shown, may include cooling fans with dust filters.

SSD Overview

* Use DRAM or nonvolatile flash memory technology instead of hard drive technology.
* Have no moving parts, making them more reliable.
* Use flash memory, offering benefits like low heat, reliability, quiet operation, security, longevity, and speed.
* Can be installed in laptops, desktops, tablets, mobile devices, and industrial environments.
* Often used in conjunction with mechanical hard drive storage.
* SSDs employ write amplification and wear leveling techniques.
* Write amplification refers to the minimum amount of memory storage affected by a write request.
* Wear leveling ensures even usage of memory blocks to prolong SSD lifespan.
* NAND flash memory structure is used, with SLC (Single-Level Cell) and MLC (Multi-Level Cell) technologies.
* SLCs are more durable but costlier, while MLCs are cheaper but have slower transfer speeds.
* Higher cost compared to traditional hard drives.
* A finite number of reads and writes per memory block.
* Some SSDs include software to estimate the end of life.
* SSHDs combine flash memory with traditional mechanical drives.
* SSHDs store frequently used data in flash memory, providing a balance between speed and storage space.
* FCM is a similar technology that predicts and caches frequently used data on a separate SSD.
* Specific Intel chipsets may be required for FCM technology.

Hard Drive Interfaces Overview

* Hard drive systems operate based on specific rules, which define various parameters.
* These rules collectively form an interface that governs communication with the hard drive.
* Two major hard drive interfaces are Integrated Drive Electronics (IDE) and Small Computer System Interface (SCSI).
* IDE is common in home and office computers, while SCSI is more prevalent in network servers.
* Other interfaces, such as USB and Thunderbolt, are used for external storage devices.
* Both IDE and SCSI initially used parallel architectures, where multiple bits were sent over multiple paths.
* Parallel IDE (PATA) supports two devices, while parallel SCSI supports more.
* In parallel architectures, devices on the same bus must contend for access, leading to configuration challenges.
* Modern trends favor serial architectures, which include Serial ATA (SATA) for IDE and Serial Attached SCSI (SAS) for SCSI.
* Serial architectures use a point-to-point bus with single connections for each device, allowing for easier scalability and configuration.
* SATA, a serial architecture, is commonly used in laptops and desktops for internal storage.
* M.2 is an interface that replaces SATA in laptops and is suitable for mobile devices and SSDs.
* M.2 connectors can accommodate modules of varying sizes, providing flexibility in device design.
* Hard Drive Preparation Overview Defintions

Cluster
* is the smallest amount of space reserved for one file and is made up of a specific number of sectors
* Sector
* is how tracks are separated into smaller pieces
* Cylinder
* is the same track on all platters

Fault Tolerance

* A drive array involves two or more hard drives configured for speed, redundancy or both.
* RAID (Redundant Array of Independent Disks) enables reading from and writing to multiple hard drives for larger storage, improved performance, and fault tolerance.
* Fault tolerance means the system can continue to function after a hardware or software failure.
* RAID can be implemented through hardware or software.
* Hardware RAID is configured through the BIOS.
* Enable the desired motherboard ports.
* Ensure you have RAID drivers for the hard drives used.
* Physically install and cable the hard drives.
* Enter the BIOS/UEFI and enable RAID.
* Configure RAID in BIOS/UEFI or via a special key sequence to access the RAID BIOS configuration.
* Install Windows on the RAID using the Custom (Advanced) Installation option.
* Software RAID is configured through Windows or software provided by the RAID adapter manufacturer.
* It allows control of the RAID through Windows and offers flexibility for resizing volumes and adjustments.
* RAID can also be implemented with flash cache modules (FCMs) and traditional mechanical hard drives.
* Specific processors and chipsets from Intel support RAID configurations.
* RAID levels in the Windows environment typically include 0, 1, and 5, with some motherboards supporting nested RAID.
* RAID 0 alternates data blocks across drives.
* RAID 1 duplicates data blocks on two drives.
* RAID 5 uses one drive for parity information, enhancing fault tolerance.
* Windows Vista Business and higher support simple, spanned, and striped volumes.
* Windows 7/8/10 Professional and higher support simple spanned striped, and mirrored volumes.
* Spanned volumes lack redundancy and fault tolerance compared to most RAID levels.
* RAID drives are often hot-swappable, allowing for removal or installation while the computer is powered on.
* USB, SATA, and SAS interfaces support hot swapping, but RAID support depends on hardware.
* RAID rebuilds are time and I/O intensive, potentially causing downtime based on drive size and RAID type.
* Many modern motherboards support RAID, as do Windows Vista, 7, 8, and 10 operating systems.
* Configuring RAID in the motherboard BIOS/UEFI is often part of the initial setup.

