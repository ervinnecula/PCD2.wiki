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
* **NFS Version 4** released in 2000
