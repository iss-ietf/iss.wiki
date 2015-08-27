ISS (Internet Storage Sync) aims to define the standard and efficient Internet storage sync protocol in [IETF](http://ietf.org/).

**Introduction**

In the recent years, Internet-based storage services have gained huge success. It enables the user to synchronize local files or folders with servers in the cloud. Currently, there are existing many Internet storage services, such as Dropbox, Google Drive, OneDrive and others. Almost all existing Internet storage services use their own proprietary sync protocols. The proprietary formats impede the development of the Internet storage service. For example, One of the challenging problem is how to achieve complete sharing function among different Internet storage services. In addition, it will cause high cost for the new comers to develop their new proprietary Internet storage sync protocols. Besides, according to our [QuickSync] (http://www.4over6.edu.cn/cuiyong/lunwen/QuickSync%20Improving%20Synchronization%20Efficiency%20for%20Mobile%20Cloud%20Storage%20Services.pdf) and [A First Look at Mobile Cloud Storage Services] (http://www.4over6.edu.cn/cuiyong/lunwen/A%20First%20Look%20at%20Mobile%20Cloud%20Storage%20Services%20Architecture%20Experimentation%20and%20Challenge.pdf) measurement results, the current technology is not efficient that cannot make full use of the available bandwidth, and generate a large amount of unnecessary sync traffic.

The proposed ISS (Internet Storage Sync) aims to effectively solve the problems by defining open and standard sync protocols. 

**Current Problems**

 - Complicated support for APIs;
 - Unavailable Cross-server Sync;
 - Redundant Similar Clients;
 - Different Capability Configurations and Implementations;
 - Challenges in Mobile and Wireless Environments;

An Internet draft outlines those problems could be found:
http://datatracker.ietf.org/doc/draft-cui-iss-problem/

**Existing Technology Comparison**

 - **Related IETF WG**

   - [DECADE](http://datatracker.ietf.org/wg/decade/charter/)

     The DECADE (Decoupled Application Data Enroute) tries to access in-network storage by using open and standard protocols for P2P applications. 

 - **Related Other Standard Organization**
   
   - [SNIA](http://www.snia.org/)

     The SNIA (Storage Networking Industry Association) has develope the CDMI (Cloud Data Mamangement Interface) protocol;
 
 - **Related Open Source Project**
 
   - [rsync] (https://en.wikipedia.org/wiki/Rsync)

     rsync is an open source utility to provide the fast incremental file transfer. rsync is freely available under the GNU General Public License. Currently, Rsync 2.6.0 has been released. The rsync can be download: https://rsync.samba.org/.
     The rsync utility use the the rsync algorithm, a classical type of delta encoding is used to minimize the network usage. The rsync algorithm achieves efficiently transmitting a structure (such as a file) across a communication link when the destination computer already has a similar, but not identical version of the same structure.
     The rsync utility is typically used to synchronize files and directions between two different systems. And currently, there has been many rsync applications, such as Acrosync, Cwrsync, Grsync and so on.  
         
   - [WebDAV] (http://www.webdav.org/)
    
     WebDAV (Web-based Distributed Authoring and Versioning) extends the HTTP protocol to enable users to collaboratively edit and manage files on the remote web servers. The WebDAV protocol specification has been approved by the Internet Engineering Task Force as [RFC4918] (http://www.ietf.org/rfc/rfc4918.txt). WebDAV protocol is an extension to the HTTP/1.1 to allow clients to perform remote Web content authoring operations. The related open source and project can be download: http://www.webdav.org/projects/. 
     
   - [Seafile](https://www.seafile.com/)

     Seafile is a file hosting software system, which is free and open-source. Users are enabled to host their own Seafile servers.

 - **Selected Third Party Client**
   
   - [ExpanDrive] (http://www.expandrive.com/)

   - [IFTTT] (http://ifttt.com/)

**Q&A**
 - **What are the differences between ISS and rsync/WebDAV**

  The ISS (Internet Storage Sync) may seem similar to the previous work WebDAV in the IETF. First, We have to thank Marc and Julian for raising the issue in Prague. And we will explain the differences from two aspects: concept and technical field.

  First off, from the concept, ISS mainly provides users with remote storage capability. It focuses more on the data storage and backup. While WebDAV mainly focuses on the collaborative work on files. This does not mean ISS could not allow collaborative work or WebDAV cannot provide storage capability. But the different emphases do make their applicable data different. ISS may handle large data files more frequently while WebDAV is more appropriate for some kind of structured data (e.g. CalDAV is for some kind of scheduling data). In addition, WebDAV has a better performance on version control which is an important feature of collaborative work.

  Secondly, from the technical field, both ISS and WebDAV are related to the HTTP. ISS are built on the HTTP and could implement several useful capabilities (i.e. chunking, bundling, deduplication, delta-encoding and compression) on it to improve the sync efficiency. However, WebDAV is a direct extension to the HTTP which misses the 5 typical capabilities. That explains why WebDAV does not behave well in large data file transfer. It is a wise choice to employ rsync over WebDAV since rsync is a well-known delta-encoding algorithm that implements the incremental sync. Due to rsync has already been implemented as an open source project, it is easy to achieve rsync over WebDAV. However, rsync over WebDAV still misses the remaining 4 key capabilities which are critical to the efficiency.

**References**
  
 - [Decoupled Application Data Enroute (decade)](http://datatracker.ietf.org/wg/decade/charter/)
 - [QuickSync: Improving Synchronization Efficiency for Mobile Cloud Storage Services](http://www.4over6.edu.cn/cuiyong/lunwen/QuickSync%20Improving%20Synchronization%20Efficiency%20for%20Mobile%20Cloud%20Storage%20Services.pdf)
 - [A First Look at Mobile Cloud Storage Services: Architecture, Experimentation and Challenge] (http://www.4over6.edu.cn/cuiyong/lunwen/A%20First%20Look%20at%20Mobile%20Cloud%20Storage%20Services%20Architecture%20Experimentation%20and%20Challenge.pdf)
 - [Storage Networking Industry Association (SNIA)](http://www.snia.org/)
 - [Seafile](https://www.seafile.com/)
 - [Seafile Wikipadia] (https://en.wikipedia.org/wiki/Seafile)
 - [rsync Wikipedia] (https://en.wikipedia.org/wiki/Rsync)
 - [rsync Download Link] (https://rsync.samba.org/)
 - [Web-based Distributed Authoring and Versioning (WebDAV)] (http://www.webdav.org/)
 - [HTTP Extensions for Web Distributed Authoring and Versioning (WebDAV), RFC4918] (http://www.ietf.org/rfc/rfc4918.txt)
 - [ExpanDrive - Network Drive for the Cloud] (http://www.expandrive.com/)
 - [IFTTT - Connect the apps you love] (http://ifttt.com/)

**Contact Information**

 - If you have any comments, please feel free to contact us: yong[AT]csnet1.cs.tsinghua.edu.cn
 - We also have a Non-WG mailing list for this topic, any interested people are welcome to subscribe it.

   - List address: storagesync@ietf.org
   - Archive: https://mailarchive.ietf.org/arch/search/?email_list=storagesync
   - To subscribe: https://www.ietf.org/mailman/listinfo/storagesync