### Week 1 Reflection:
* Everything is going much slower than I thought. On my local VMs I could copy and paste code. Now since I am on the Vcenter VMs I need to copy and write each command and config file by hand. Its starting to strain my eyes. Knowing my luck (and my disabilities), I will miss some small typo that will take me a while to find.
* Well it happened, I messed up while eyeballing text. This typo is going to be a pain to find.    

### Week 2 Reflection:
* Everything is working now. Guacamole is up and running with a reverse proxy.
* Setup has been going a lot more slowly than would of liked simply because of all prerequisites required for AD, LDAP, and Guacamole to work together. I am worried that I will fall behind.
* Finally managed to set up a AD and Vyos firewall, in addition I installed the required features for LDAP on the AD server(not going to go though the set up wizard yet until I know how it works.). I realized that I messed up when creating my network and almost had to start the AD process all over. Now I need to make sure things are able to though the firewall and that includes guacamole and its connection types, I don't have any internet on the VMs and I need to to fix that.
* Not sure what the issue is, But I can't seem to get access to the internet. Going to talk to Devin and ask for some assistance.   

### Week 3 Reflection:
* Thanks to Devin, we were able to fix my firewall and the VMs are all connected to the guac domain and have internet. 
* Devin has added the ability to create screenshots for the guacamole vm and the AD server. Truthfully, I didn't want to proceed with any kind of implementation until I had a screenshot in the likely event that something breaks.
* There are a handful of different guides on how to put LDAP on Guacamole and link LDAP to AD, but they are all different from each other and are pretty vague or I don't understand their process. Fortunately I found one that goes step by step of the process with screenshots. 
* well I got LDAP to work on Apache Guacamole, but at the same time not. I am able to log in to the guacamole webpage using accounts in the OS I created in the AD, but the guacamole user database is not being populated with names from the AD. According to the guide I found if I create a guacadmin user in the AD and log in with those credentials that account will be authenticated as a LDAP user and names from the AD will populate the database. well I tried logging that way and I didn't work. going to keep trying to figure out what the issue is. 


### Week 4 Reflection:
* I figured out why I couldn't authenticate a LDAP user, apparently you can't use turn a account into a ldap account if you have previously logged into the account recorded on the database prior. So I create a new admin user on guacamole and one on the AD and logged into it with AD credentials first to create a LDAP user.
* I have successfully created and applied the new group policy. Its funny, back when I first learned how to setup a group policy, it was the hardest thing. Now I did it no sweat, but I had a guide to help with the setup so maybe I'll practice more with GPs later.
* I have reported to Devin and he is happy with progress, now he wants we to build on top of what I did with LDAP, and find a way to Automate LDAP user permissions.
* This is going to be a bit harder than I thought. After a bit of research, I found out that there is no command or configuration that will allow the auto distributions of user permissions for LDAP users. But I think I may of come up with a work around. There is a way to automate assigning LDAP users to groups. If an LDAP admin user creates groups with permissions, then all users assigned to that group will have the same permissions as the group. not sure if it will work but I can try.    

### Week 5 Reflection:
* Turns out I was wrong, apparently the configuration LDAP code I found was not for Groups in Guacamole but for groups in the AD. So now I need to find another way to automate user permissions.
* I've hit a roadblock. I've been going through the MariaDB and apparently there are no LDAP records at all stored there. If there are no user records stored their then it would make VM assignment automation imposable.
* I have found a MYSQL configuration setting that allows for LDAP users to have a profile automatically created in the MariaDB. Now that I can populate the database with user accounts when something with the account has been done, I need to find a way to automate permissions and hopefully VMs
* after reading about how connection data is stored, I'm not sure if it is possible to automate VM assignment. Connection data is not stored under a user but under a group. Unless a user were to create a connection on their own connection, automating would be difficult as the database will not be able to assign who has access as no user data will be available in the group assigned to the connection.
* Apparently the connection connection data is stored into pieces. from what I can see, basic connection data, connection parameters, connection group, connection permissions, and connection group permissions all have a piece of the connection data.
* Any and all data from within the database is based on numbers, a user with user-id#1 will have any and all data and permissions associated with user-id#1. when looking at the entity-ids, there is no particular order/pattern that I can recognize for database organization.     

### Week 6 Reflection:
* Well I met with Devin and he deemed Guacamole was not what he was looking for. He wanted me to record a video about my experience with guacamole discussing strengths, weaknesses, etc.
* Devin would like me to do some research on four different alternatives for sprint 2: MeshCentral, Myrtille, Remotely, NoVNC. 
* Devin also said that for sprint 3, he would like me to pick 2 of the programs he listed and try to build them on VMs. I don't know if I can do all of this work, it seems like a huge undertaking in this short amount of time and judging by how long it took me to figure out how to get guacamole installed, but I can try.
* after researching both MeshCentral and Myrtille, I think that MeshCentral might have the capabilities that we are looking for by use of other means than automating with ansible code. Myrtille on the other hand I don't think it is what we are after as I can't find any kind of documentation or blog post regarding automation. 

### Week 7 Reflection:
* Remotely Dose not seem like it is quite what we want, However NoVNC on the other hand might be what we want in a way. from what I have seen, it isn't a web server, but rather an application that can be use to login to other computers on the same network.
* When recording my wrap-up video for Guacamole there were points where I was bumbling about, but still I feel like I covered all my basis in the video in terms of its strengths and weaknesses and my overall outlook of it.  

### Week 8 Reflection:
* Been doing some additional research on the basic relationship between mass automation and Remote access applications. I have noticed a trend where a lot of these application don't have the ability to be automated at all and those that seem to be able to be automated can be automated internal rather than external code. It would seem that many do not support mass automation because they are designed to be as manual as possible because of security. My theory is that these applications are made to be manual because they want accounts to be fully managed by an admin. If these applications did have the ability to be automated remotely from a script like ansible code, it provides hackers a unnoticeable method for getting in as a admin will not be able to know if an account has been added or not, or if any permissions were changed. The purpose of these applications is to provide a user access to a remote computer, which would be devastating if hackers were given a method to directly remote into a computer, so I understand if remote access applications providers want these to be as manual and free from outside configuring as possible.
* I feel like I am putting up roadblocks unintentionally. I don't know how else to put it but it feels like these Remote access applications were not meant to do the the things or have the abilities that meet Devin's goals for their use.              

### Week 9 Reflection:
* The install set up of Meshcenteral was very easy. The wizard tool did everything.
* The drawback back is using Meshcentral. console is very confusing and you will need to install a Meshcentral client first or send a invite. but the strange thing is when I try to add another device, it will not show up on Meshcentral. I need to do some more research on how to use/navigate Meshcentral.
* Never mind, the other VM I tried to add earlier came though, apparently it takes some time for the entry to appear on the web browser.  

### Week 10 Reflection:
* Figuring out how to get the a meshcentral agent onto the centos 7 VM wasn't to hard, the hard part is actually doing it. The wget command for the agent is too long to copy over by hand and the only way I am seeing it is from the agent creator.
* The MeshCtrl node was more difficult to find than anything else. When researching it online there was almost no mention of it or how to get to it from the command prompt, the only piece of information that I was able to find was a MeshCtrl user guide which only explained the command to run it and not the directory it was under to do so. Because of this I had to scan the the hard drive through file manager to find where this was being kept. after I knew where it was running it was much more successful.   

### Week 11 Reflection:
* Turns out I am an idiot, I was trying so hard to figure out a way to send the wget command to the centos VM that I didn't think of the obvious. I sshed from the workstation to the centos VM and copy-pasted the command.
* While I managed to get the agent installed on the centOS vm, it will not appear on the MeshCentral web browser. I don't know why it isn't registering and to make matters worse I can't seem to find any useful or even relevant sources about how to fix this problem. The only source I found that is close to this issue, is a github blog post about entries for MAC computers not appearing. while this might not the ideal page (given the different OS and there operations), it might give me a hint.
* I tried to have a meeting with Devin, but he never showed up to it.
* Finally had a meeting with Devin after a brief demo of Meshctrl and the issue with the centOS vm, We have decided to investigate Meshcentral. If meshcentral is no longer being worked on by the developer then we are going to stop Meshcentral and investigate NoVNC.  

### Week 12 Reflection:
* After some reaserch it terns out that Meshcentral is still getting updates by the developer however the developer is currently working on Meshcentral-2. Meshcentral 2 is currently in beta testing and the developers made it available for download so the public can report issues for the development team to fix. I emailed Devin about this and he said to continue using Meshcentral. I am not so sure if it is worth it for us to continue with using Meshcentral as is it unclear what will happen once Mecscentral2 is released.
* I managed to fix the issue on the centOS VM. the quac vm is now visible on the Meshcentral we browser. Now another issue has popped up while the entry is there on the web browser, I can't do anything. this is a pain and it doesn't help that there is very little documentation for Meshcentral. I'm getting most of my information from github issue posts. 
* I am honestly starting to think that it might not be a a good idea at all. with the lack of documentation, the development of Meshcentral-2, and Meshcentral over all feels unstable and not made that well (at least compared to Apache Guacamole). I know it has everything that Devin is looking for but I still don't know if it is worth using inspite of these aspects of it.

### Week 13 Reflection:
* When I put the agent on the Xubuntu VM there were no issues at all. The VM appeared instantly on the Meshenteral web page and I was able to RDP into it. I still don't know what went wrong with the centOS VM but this linux box worked fine. I know from several posts that Meshcentral supports terminal based machines so why it is having such a hard time with centOS. It could be that something I put on there previously from working on guacamole is blocking it somehow.
* While looking for documents regarding Meshcentral I am finding a lot more for meshcentral-2 than Meshcentral. Even pages that say Meshcentral lead to something about Meshcentral-2. this could mean that A. the functionality/operations is the same between the two, B. Meshcentral is going to be replaced completely with Meshcentral-2, or C. there is less documentation than I thought on Meshcentral.  
* With the current state of Meshcentral (Lack of documentation, Meshcentral-2, etc...), I feel like Meshcentral is worth taking a look at at another point in the near future, specifically when meshcentral-2 is out of beta. With the development team working on Meshcentral-2, they may be trying to fix aspects that were in Meshcentral, and that might clear up some of the issues I ran into while testing Meshcentral.

### Week 14 Reflection: 