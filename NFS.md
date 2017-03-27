## Keywords: NFS, RPC

### What is NFS?
It is a distributed file system protocol that allows a user on a computer to access files over a network the same way that he would on local storage. It was first developed by Sun Microsystems in 1984, but now it is an open standard defined in RFC, so you can start implementing the protocol if you want. :laughing: 

### What is RFC? (second year was ages ago...)
Stands for Request For Comments, it is a type of publication from the Internet Engineering Task Force and the Internet Society - both are groups of engineers and computer scientists. It is written in the form of a memorandum, describing methods, concepts, behaviours, research or innovations applicable to the Internet. Basically they are official documents that describe specifications, communication, protocols, procedures, events and so on.

Some examples: 
* RFC821 - SMTP 
* [RFC1094 - NFSv2](https://www.ietf.org/rfc/rfc1094.txt) in 1989
* [RFC1813 - NFSv3](https://www.ietf.org/rfc/rfc1813.txt) in 1995
* [RFC3010 - NFSv4](https://www.ietf.org/rfc/rfc3010.txt) in 2000
* [RFC3530 - NFSv4rev1](https://www.ietf.org/rfc/rfc3530.txt) in 2003
* [RFC7530 - NFSv4rev2](https://www.ietf.org/rfc/rfc7530.txt) in 2015
* RFC5531 - RPC

### Versions of NFS
* **NFS Version 1** started as an in-house experiment of Sun Microsystems. 
* **NFS Version 2** released in March 1989, originally used UDP. Limitations on NFSv2 are related to the fact that it only allows up to 2GB of a file to be read, due to 32-bit constaints.
* **NFS Version 3** adds support to handle files larger than 2GB. **Added support for asynchronous writes on server**. Added TCP support as a transport for NFS. This way, it made NFS over WAN(Wide Area Network) more feasible.
* **NFS Version 4** released in 2000, was influenced by Andrew File System(AFS) and includes performance improvements, stronger security and introduces a stateful protocol.
* **NFS Version 4.1 and 4.2** are written as we speak by the Internet Engineering Task Force

### Implementation of NFS

Imagine a simple Client-Server model interaction where the client needs that that is currently stored on the Server. This is what happens in NFS: 
1. The server has daemon processes running as nfsd.
2. The server administrator determines what to make available, what will the client be able to mount, what directories. For example ``/etc/folder`` using the ``exportfs`` command.
3. The server has to ensure that the client can connect through its firewall.
4. The client can mount locally, the previously exported server folder, using ``mount`` command.
5. If all goes well, the client should be able to use the mounted folder and subfolders as if it were a local directory.

![](http://www.redhatlinuxsysadmin.com/redhat-linux-system-administration/module5/images/nfs.gif)

### Deeper details

* When someone accesses a file over NFS, the kernel places a RPC call (synchronous - client waiii...ts) to the nfs Daemon (nfsd) on the server machine.
* Now the Daemon will check the filename, user and group id rights. 
* If user and group ids are the same on both Server and Client machines, then user gets access to the file.
* A lot of user ids
* Problems can appear when scaling, performance is not that great.
* Maintaining a true distributed system can be a little difficul if a lot of machines supply data.
* NFS is stateless -> server knows nothing about clients (daemon actually does).
* Recovery is a matter of seconds/minutes since server doesn't keep track of past requests.
* Major goal is archieved: provide a distributed file system allowing machine/system independence.

### Example
Imagine a server has this configuration:

| Device | Mount directory |  
|-----------|-----------------|
| /dev/sdb1 | /home | 
| /dev/sdc1 | /data | 

Rule is that everything must be exported under a single directory, so follow these steps:

1. ``mkdir /export``
2. ``mkdrid /export/home`` and ``mkdir /export/data``
3. ``mount --bind /home /export/home`` and ``mount --bind /data /export/data``
4. Now that server should specify in file ``/etc/exports`` under this format:


| /export |   192.168.0.0/24 |
|-------------|------------------|
| /export/home  |  192.168.0.0/24 |
| /export/data  |  192.168.0.0/24 |

  This will grant the client 192.168.0.0/24 full access to ``/export/home`` and ``/export/data/``. If you want to grant access to all clients, use ``*`` character.

5. You can now propagate the changes in the ``/etc/exports`` file using ``exportfs -rv``
6. The Daemon can be configured via ``/etc/conf.d/nfs`` (number of threads, version of NFS available)
7. Start the service by typing ``/etc/init.d/nfs start``
8. Start the client service by typing ``rc-service nfsclient start``
9. Now you can mount a remote directory and subdirectories using ``mount 192.168.0.1:/home /home`` and ``mount 192.168.0.1:/data /data`` (you have to provide the full path for NFSv3, no need otherwise)
10. If you mount directories on IPv6 then use ``mount [2001::215:c5ff:fb3e:e2b1]:home /home`` instead of ``mount 192.168.0.1:/home /home``.