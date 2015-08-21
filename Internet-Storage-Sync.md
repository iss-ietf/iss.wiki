ISS (Internet Storage Sync) aims to define the standard and efficient Internet storage sync protocol.

**Introduction**

In the recent years, Internet-based storage services have gained huge success. It enables the user to synchronize local files or folders with servers in the cloud. Currently, there are existing many Internet storage services, such as Dropbox, Google Drive, OneDrive and others. Almost all existing Internet storage services use their own proprietary sync protocols. The proprietary formats impede the development of the Internet storage service. For example, One of the challenging problem is how to achieve complete sharing function among different Internet storage services. In addition, it will cause high cost for the new comers to develop their new proprietary Internet storage sync protocols. Besides, according to our [QuickSync] (http://www.4over6.edu.cn/cuiyong/lunwen/QuickSync%20Improving%20Synchronization%20Efficiency%20for%20Mobile%20Cloud%20Storage%20Services.pdf) and other previous measurement results, the current technology is not efficient that cannot make full use of the available bandwidth, and generate a large amount of unnecessary sync traffic.

The proposed ISS (Internet Storage Sync) aims to effectively solve the problems by defining open and standard sync protocols. 

**Current Problems**

 - Complicated support for APIs;
 - Unavailable Cross-server Sync;
 - Redundant Similar Client;
 - Different Capability Configurations and Implementations;
 - Challenges in Mobile and Wireless Environments;

An Internet draft outlines those problems could be found:
http://datatracker.ietf.org/doc/draft-cui-iss-problem/

**Existing Technology Comparison**

 - **Related WG**

   - [DACADE](http://datatracker.ietf.org/wg/decade/charter/)

     The DECADE (Decoupled Application Data Enroute) tries to access in-network storage by using open and standard protocols for P2P applications. 

 - **Related Standard Organization**
   
   - [SNIA](http://www.snia.org/)

     The SNIA (Storage Networking Industry Association) has develope the CDMI (Cloud Data Mamangement Interface) protocol;
 
 - **Related Open Source Project**
 
   - [rsync] (https://en.wikipedia.org/wiki/Rsync)

     rsync is a free software system to sync the files and directories the two computer systems.

   - [WebDAV] (http://www.webdav.org/)
    
     WebDAV (Web-based Distributed Authoring and Versioning) extends the HTTP protocol to enable users to collaboratively edit and manage files on the remote web servers.
 
   - [Seafile](https://www.seafile.com/)

     Seafile is a file hosting software system, which is free and open-source. Users are enabled to host their own Seafile servers.

 - **Existing Third Party Client**
   
   - [ExpanDrive] (http://www.expandrive.com/)

   - [IFTTT] (http://ifttt.com/)

**Q&A**

**References**
  
 - [Decoupled Application Data Enroute (dacade)](http://datatracker.ietf.org/wg/decade/charter/)
 - [QuickSync: Improving Synchronization Efficiency for Mobile Cloud Storage Services](http://www.4over6.edu.cn/cuiyong/lunwen/QuickSync%20Improving%20Synchronization%20Efficiency%20for%20Mobile%20Cloud%20Storage%20Services.pdf)
 - [SNIA](http://www.snia.org/)
 - [Seafile](https://www.seafile.com/)
 - [Seafile wiki] (https://en.wikipedia.org/wiki/Seafile)
 - [rsync] (https://en.wikipedia.org/wiki/Rsync)
 - [WebDAV] (http://www.webdav.org/)
 - [ExpanDrive] (http://www.expandrive.com/)
 - [IFTTT] (http://ifttt.com/)