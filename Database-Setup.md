### Bootstrap

The first thing the software does is locate the "bootstrap database" and load information from it that is needed to get things going.  The bootstrap also serves an important function in determining which of the workstations at an input center is acting as the "server."  (See [Network Topology](Network-Topology) for details.)  Right now the only information in the bootstrap is the name of the input center, located in a field named "center-code" in a documents named "settings."  This code is used as a prefix for all the other databases used by the system.  Other initialization information could also be stored in this bootstrap database if it becomes necessary.  Here is what it looks like in Futon:
![acip-center-bootstrap -> settings -> center-code:"test"](images/db-bootstrap.png)

### Users

The user database contains a document for each user, where the document ID is the user name.  Other information for each user could also be stored here (passwords, full name, settings, etc.) but this is not yet implemented.  Note that the prefix of the database name consists of the application name and the name of the center (in this case "test") separated by a dash.  All other databases used by the system follow the same format.  Simple example in Futon:
![acip-center-test-users -> username](images/db-users.png)

