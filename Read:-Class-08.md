# AAA (Authentication, Authorization and Accounting)
1. Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.

* Authentication is for example when a person wants to enter their office building it needs to pass their employee card on a card reader so it can open the entrance doors, if the user has the right authentication card it is then authorized to enter the building, this last part is known as authorization and determines to which floor or rooms the user has access to.
Accounting is a way of monitoring for example which floors or rooms the user has accessed too or the entrance and exits of the building.

2. What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?

* The administrator should use the local database of the device as a backup to implement AAA 

3. What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.

![NAS](https://external-content.duckduckgo.com/iu/?u=http%3A%2F%2Fsupport.novell.com%2Ftechcenter%2Farticles%2Fimg%2Fnc1998_1202.gif&f=1&nofb=1&ipt=00c4f03d2a1882b35776a96682a8ce50b031d795f5f75ec5f3590a6383585ce4&ipo=images)

# RADIUS Concepts
1. What are the benefits of using RADIUS for authentication and authorization?

* Allows for unique credentials for each user, which lessens the threat of hackers infiltrating a network since there is no unified password shared among a number of people;
* IT admins have one point of contact for user management when it comes to authentication, authorization, and password management;
* Makes it easier to control who or what has access and when. When it comes to hundreds or thousands of users in large corporations, only the correct, authorized people have access to a network of sensitive information;
* 802.1x uses the Extensible Authentication Protocol (EAP) framework for moving authentication packets between two components. EAP is extremely flexible, making it easy to add into your existing infrastructure;
* RADIUS authentication not only securely connects users to WiFi networks, but it also works with VPNs.

2. What is RADIUS and what does it stand for?

* Remote Authentication Dial-In User Service is a networking protocol that provides centralized authentication, authorization, and accounting (AAA) management for users who connect and use a network service.



3. Research: What encryption algorithms does RADIUS use?

* RADIUS uses 802.1x protocol which uses the Extensible Authentication Protocol (EAP).