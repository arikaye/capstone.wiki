## Ari's Capstone Project

## Guacamole
* Apache Guacamole is a free open source software that allows remote connection to other computers and VMs. By integrating an Apache Guacamole web server in the Champlain network, IT students will have much easier time accessing their VMs from on and off campus. The original purpose of this service project was to configure apache guacamole for students to connect to a web browser hosted on the Champlain network in order to make accessing VMs much easier for the students and professors for various reasons. However after reaching a point in its development, Guacamole was deemed not suitable for our needs and it lacked support for any form of automation.     


### Introduction resources

[abstract, problem and purpose](https://github.com/arikaye/capstone/wiki/Capstone-abstract-problem-and-purpose)

[background and history](https://github.com/arikaye/capstone/wiki/Background-and-History)

[mind map and outline](https://github.com/arikaye/capstone/wiki/Apache-guacamole-mindmap-and-outline)

[Implementation Dependencies](https://github.com/arikaye/capstone/wiki/Implementation-Dependencies)

### Setup guides

[setting up apache guacamole](https://github.com/arikaye/capstone/wiki/setting-up-apache-guacamole-on-centos7-minimal-VM)

[establishing SSH connections](https://github.com/arikaye/capstone/wiki/Setting-up-SSH-connections-with-guacamole)

[establishing RDP connections](https://github.com/arikaye/capstone/wiki/Setting-up-RDP-connections-with-guacamole)

[setting up a reverse proxy](https://github.com/arikaye/capstone/wiki/installing-a-reverse-proxy)

[SSH connection to a windows server core](https://github.com/arikaye/capstone/wiki/SSH-connection-to-Windows-server-core)

[Installing LDAP on Guacamole](https://github.com/arikaye/capstone/wiki/Installing-LDAP-on-Guacamole)

[Creating a LDAP user profile in MySQL Database](https://github.com/arikaye/capstone/wiki/Creating-LDAP-user-profiles-in-MySQL-database)

## MeshCentral
* After Apache Guacamole was deemed unusable, the project shifted to locating an application similar to apache guacamole that can meet two specific criteria: 1. Be able to connect to a Active Directory, and 2.Be capable of automation. The result of the search was finding "MeshCentral". Like Apache Guacamole, MeshCentral is a free open source software that allows remote connection to other computers and VMs. However unlike Apache Guacamole, MeshCentral has the potential to be automated through its command line tool: Meshctrl. unfortunately, MeshCentral came with its own set of problems. For one thing, The development team is currently working on MeshCentral-2, and it is currently unclear what will happen to MeshCentral once MeshCentral-2 is fully released. Another thing is that MeshCentral seems unstable, there isn't much documentation outside of the official PDF guides, and is not as well built as Guacamole . Putting that aside, MeshCentral meets all the criteria that we are looking for.    

### Setup Guides

[Installing MeshCentral](https://github.com/arikaye/capstone/wiki/Installing-Meshcentral)

[Using Meshctrl](https://github.com/arikaye/capstone/wiki/Using-Meshctrl)

## Resources

[work cited](https://github.com/arikaye/capstone/wiki/References)

[Research on alternative software](https://github.com/arikaye/capstone/wiki/Reaserch-notes-on-alternate-software)

### Refection notes

[Refections](https://github.com/arikaye/capstone/wiki/reflection-notes)

[Second Semester Refections](https://github.com/arikaye/capstone/wiki/Second-Semester-Reflections)          