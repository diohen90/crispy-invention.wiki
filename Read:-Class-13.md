1. What exactly is “Active Directory” and are the key services it provides?
* Active Directory (AD) is Microsoft’s directory and identity management service for Windows domain networks. It was introduced in Windows 2000, is included with most MS Windows Server operating systems, and is used by a variety of Microsoft solutions like Exchange Server and SharePoint Server, as well as third-party applications and services.

* Authentication: Active Directory provides a centralized authentication service that allows users to log in to the network using a single set of credentials. This simplifies password management and helps to ensure network security.

* Authorization: Active Directory also provides authorization services that control user access to network resources based on their assigned permissions. This ensures that users only have access to the resources they need to perform their job functions.

* Directory Services: Active Directory is a hierarchical directory service that organizes resources in a logical and structured manner. This makes it easier to manage and locate network resources.

* Group Policy: Active Directory provides a way to manage and enforce policies across the network. This includes setting security policies, managing user and computer settings, and deploying software to network resources.

* Domain Name System (DNS): Active Directory includes a DNS service that allows for the resolution of domain names to IP addresses, which is necessary for communication between network resources.

2. What are the differences between a domain, forest, and tree in Active Directory?

* A domain is a collection of objects (e.g. users, devices) that share the same Active Directory database. A domain is identified by a DNS name like company.com.

* A tree is a collection of one or more domains with a contiguous namespace (they have a common DNS root name like marketing.company.com, engineering.company.com, and sales.company.com).

* A forest is a collection of one or more trees that share a common schema, global catalog, and directory configuration—but aren’t part of a contiguous namespace. The forest typically serves as the security boundary for an enterprise network.

3. How can objects (e.g. users, devices) within a domain be grouped?

* Objects can be grouped based on their function or role within the domain;
* Objects can be grouped based on their physical location within the domain;
* Objects can be grouped based on their ownership;
* Objects can be grouped based on their attributes;
* Objects can be grouped based on their security requirements.

4. Explain the benefits of Active Directory, as you would to a family member.

* We can think of Active Directory as a really big phone book for all the computers and users in a network. It helps keep everything organized and secure. Makes it easier for people to access the resources they need on the network, like files and printers. This is because Active Directory keeps track of who's allowed to access what, so users can be given permission to access certain resources based on their role or job function is.