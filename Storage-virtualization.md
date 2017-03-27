
## Basic concepts: Storage, PV, LV, LVM

### What is a **P**hysical **V**olume (PV)?
  Usually a _hard disk_, but can be any 'similar' device.

### What is a **L**ogical **V**olume (LV)?
  A disk partition, a standard block device. For example, the LV can contain a whole file system.

### What is a **L**ogical **V**olume **M**anager (LVM)?
  A device mapper that offers LV management over Linux OS. Provides a higher level of view  of the disk storage on a computer or a network of computers. All LVs managed by LVM can be resized, moved around at will. 
 For example, it allows the System Administrator to deal with groups such as "development" and "sales" rather than PVs like the usual "sda" or "sdb".
  
  
     
![](https://www.howtoforge.com/images/lvm/lvm_scheme_full.png)
      
     
As you can see in this example, _/dev/sdb1_, _/dev/sdc1_ , _/dev/sdd1_ , _/dev/sde1_ are all PV's grouped under a common fileserver. The top level is the Logical Volume that manages the Volume Group as a whole. 

> Q: A good practice is to not allocate the full space to LV but leave some unused space. **WHY?**

> A: You can enlarge the logical volume later, as soon as more Phyisical Volumes are added.

### Kinds of LVMs:
* LVM 1 - A mature product that has been considered stable for some years now. You can find it in the 2.4 series kernel.
* LVM 2 - Latest and greatest version of LVM for Linux. Offers backward compatibility with LVM1 - excepting system snapshots

### Implementation for a LVM:
The first megabyte of each PV contains a special structure called the *LVM Header*. Originally, the LVM Header used to be written also on the last megabyte, in case of partial hardware failure, for redundancy. Later it was changed to only the first megabyte. Each PV's header contains the Volume Group layout, the UUIDs of all other PVs and LVs. 
> Q: Why all this trouble?

> A: This simplifies a lot data recovery in case a PV is lost.

### Example of LVM Header

![](https://upload.wikimedia.org/wikipedia/commons/0/0d/Example_LVM_head.png)

### LVM 1 vs. LVM 2 - Most relevant (among others):
* Max number of PVs: 256 vs 2^32 PVs (4.294.967.296)
* Max number of LVs: 256 vs 2^32 PVs (4.294.967.296)
* Max device size: 2 Terabytes vs 8 Exabytes

### Common usages of LVM
* Works great as manager for storage farms - cloud storage for example. You can add PVs, change, remove without causing downtime. 
* Can also be used on your own laptop. **HOW?** Have you installed an OS and failed to calculate the necessary amount of space? If this has happened to you, then you should know that LVM allows you resizing later allocated space, you can add PVs later and integrated them into the LV, ending this nightmare.
* Are used to offer backup: a snapshot of the current status can be performed. Helps us keep a healthy status, in case something goes wrong, we can restore it.
* **Best usage I have found**: LVM works in a shared storage cluster, where PV on different machines across a network.
> *Problem*: could require a daemon to mediate access via some form of locking.


### Examples

 Physical disks
                  
     
     Disk1 (/dev/sda):

       _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 
      |Partition1 50GB (Physical volume) |Partition2 80GB (Physical volume)     |
      |/dev/sda1                         |/dev/sda2                             |
      |_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ |_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ |
   
     Disk2 (/dev/sdb):

        _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
       |               Partition1 120GB (Physical volume)                  |
       |                           /dev/sdb1                               |
       |_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _|
               
           
     LVM logical volumes (/dev/MyStorage/ = /dev/sda1 + /dev/sda2 + /dev/sdb1):
       _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 
      |Logical volume1 15GB  |Logical volume2 35GB      |Logical volume3 200GB               | 
      |/dev/MyStorage/rootvol|/dev/MyStorage/homevol    |/dev/MyStorage/mediavol             |
      |_ _ _ _ _ _ _ _ _ _ _ |_ _ _ _ _ _ _ _ _ _ _ _ _ |_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ |

### Installation steps
1. All tools to work with LVM: `sudo apt-get install lvm2`
2. Start the service `sudo service lvm2 start`
3. If you want to use the graphical tool: `sudo apt-get install system-config-lvm`
4. Otherwise, create a PV: `sudo pvcreate /dev/sda2`
5. To remove a PV: `pvmove /dev/sda2` move all data to other PV. Then remove it from the Volume Group: `sudo vgreduce myVirtualGroup1 /dev/sda2`. Last step, remove the PV: `sudo pvremove /dev/sda2`
6. Create a Volume Group of PVs: `sudo vgcreate myVirtualGroup1 /dev/sda2`
7. Extend an existing Volume Group, first declare another PV: `sudo pvcreate /dev/sda3` then add it to an existing Volume Group `sudo vgextend myVirtualGroup1 /dev/sda3`

**Check that you have enough space, a LV of 100GB won't fit in a 10GB Virtual Group!!!**

8. Let's create a LV: `sudo lvcreate -n myLogicalVolume1 -L 10g myVirtualGroup1`
9. Format the LV to the filesystem you want (ext4, xfs...): `sudo mkfs -t ext4 /dev/myVirtualGroup1/myLogicalVolume1`
10. Check everything is working: `sudo lvdisplay`
11. Remove the LV if you don't need it anymore: `sudo lvremove myVirtualGroup1/myLogicalVolume1`