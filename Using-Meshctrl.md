### MeshCtrl
* Meshctrl (Mesh Control) is a command line based tool that comes already implemented in Meshcental.
* run a mesh central command open up a command prompt on the VM hosting the Meshcentral server
* go to the following directory:
###### C:\Program Files\Opensource\meshcentral
* once there run the following command:
###### node ./node_modules/meshcentral/meshctrl

* when ran like that you should see a output of all the various operattions/peramiters listed like the ones listed below
    
***
* No action specified, use MeshCtrl like this:
*  meshctrl [action] [arguments]
* Supported actions:
*  Help [action] - Get help on an action.
*  ServerInfo - Show server information.
*  UserInfo - Show user information.
*  ListUsers - List user accounts.
*  ListDevices - List devices.
*  ListDeviceGroups - List device groups.
*  ListUsersOfDeviceGroup - List the users in a device group.
*  AddUser - Create a new user account.
*  RemoveUser - Delete a user account.
*  AddDeviceGroup - Create a new device group.
*  RemoveDeviceGroup - Delete a device group.
*  AddUserToDeviceGroup - Add a user to a device group.
*  RemoveUserFromDeviceGroup - Remove a user from a device group.
*  SendInviteEmail - Send an agent install invitation email.
*  Broadcast - Display a message to all online users.
* Supported login arguments:
*  --url [wss://server] - Server url, wss://localhost:443 is default.
*  --loginuser [username] - Login username, admin is default.
*  --loginpass [password] - Login password.
*  --token [number] - 2nd factor authentication token.
*  --loginkey [hex] - Server login key in hex.
*  --loginkeyfile [file] - File containing server login key in hex.
*  --domain [domainid] - Domain id, default is empty.
    `

