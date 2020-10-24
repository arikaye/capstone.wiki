## building the website
- setting up the guacamole webserver was easy. the video highlighted almost every step. the hard part was that some of the web download files were not available anymore (probably due to being out of date) so I had to backtrack my way to each file location can get the latest version.

- turns out when booting up the guacamole VM, It will take a couple minutes for the website to start up. Kind of annoying sometimes. 

## setting up connections
- this was more of a challenge. the guacamole connection creation setup is very large with many different configurations options to pick from. logging in with the user was not working but I was able to get in with   root.

- apparently the guacamole gui is very case sensitive when it comes to data inputted to create the connection.

## new direction
- After a meeting with Devin we decided that my capstone project will be about testing and experimenting to find the capabilities and limitations of Apache Guacamole. with this in mind, I am probably going to be creating a lot more vms, just hope my laptop can handle it, with 16gbs of ram I don't know.

## setting up nginx reverse proxy
- I followed the guide for installing the nginx reverse proxxy, however while the installion went ok the connection between nginx and guacmole is not working. I am able to get to the website normaly but when i try to use :80 i get an error and :433 does not work.   