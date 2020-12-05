# Gaming Interface Command Server (Windows/Future?)
## Installation
* [Download Zip](https://github.com/Terence-D/GamingInterfaceCommandServer/releases)
## Starting and running the Server
**Note:  I am attempting to get around this, however it _might_ require Admin access rights to start a Network Server.  One of the many reasons I wanted this open source so people can verify this software is all above board. :)**
1.  Extract the files from above to a location of your choosing (I'll look at adding an installer)
1.  Run the Application.  If asked, approve running it as Administrator.
1.  Three fields to be entered:
*  Port:  This is the port the server is running at.  The GIC Client will need to use the same value, these numbers need to match, you should be able to use the default of 8091.
*  Password:  This is the password to prevent just anyone from connecting to the server.  The GIC Client needs to use the same password, and must be at least 6 characters long
*  Application:  This is the "name" of the application window.  For example Star Citizen uses "Star Citizen" (without quotes).  Notepad by default is "Untitled - Notepad"  You can also select from the drop down list at the bottom left to see all running applications.

**Click Start to begin!**  You can now use the GIC Client - located here: https://github.com/Terence-D/GamingInterfaceClientAndroid
## Notes

### IP Address ###
The Client will also need to know your computers IP Address - This app will let you see all possible IP Addresses that your computer uses.  **The most likely value to use is at the top.**  if you are unsure how to get that, try this link below - I'll look at adding that information to the server itself in the future.
https://www.groovypost.com/howto/find-windows-10-device-ip-address/
### Firewall ###
If you are running a firewall, and I hope that you are, you may need to open up the port (see above) to allow the client to see this server.  If so, try the information in this link:
https://www.tomshardware.com/news/how-to-open-firewall-ports-in-windows-10,36451.html