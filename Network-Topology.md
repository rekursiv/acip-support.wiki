### Overview

Because ACIP's input centers are in places like India and Mongolia, the networking system needs to be tolerant of periodic network outages and slow data rates.  The system is designed to "buffer" data so that a network outage does not interrupt the input operators.  The idea is to take full advantage of the network while it is available, and synchronize with a master database here in the United States.

### Headquarters

The server in the United States, called the Headquarters Server (HQ for short) holds the "master copy" of the data, to the extent that it is allowed by the functioning of the network.  CouchDB is the perfect database to make this possible, because it has built-in "master-master replication" that keeps data in sync using the concept of "eventual consistency."  (More information about this can be found [here](http://guide.couchdb.org/editions/1/en/consistency.html).)

### Input Center

The input center, usually located overseas, has a workstation computer set up for each worker (plus a few spares.)  On the connection level, these workstations can be thought of as "peers" that all connect to one another via the LAN.  On the data level, one workstation holds what is considered the "local copy" of the database for all users at that center, and continuously tries to synchronize that data with the "master copy" at HQ.

### Redundancy

Each workstation at an input center is set up in the same basic way as all the other workstations.  Each workstation has CouchDB and the custom input software installed.  There is a difference in what is stored in the database on each workstation.  One workstation has all the data for everyone else.  Because the workflow is rather complicated and what happens next for one user can entirely depend on what another user has done, the data must be consolidated in a central location.  If the workstation acting as the "server" goes down, data that has not been uploaded to HQ may be lost.  But now any other workstation can easily become the new "server."  All that needs to be done is to copy the data from HQ onto any workstation, set up the "bootstrap database," and the entire center is up and running again.  This can all be done remotely and fully automated from the US, assuming the LAN is connected to the Internet.

If an input center has a very unreliable connection, and there is routinely data being stored on a single workstation that could be lost due to hardware failure, it is possible set up CouchDB to continuously back up its data to another workstation on the LAN.  In fact, there is no reason that every other workstation could not hold a backup of the server.  Because the lag in data backup is very short over the LAN, the data lost in nearly any malfunction would be minimal.

### Security

[Meraki](https://meraki.cisco.com/) equipment set up at HQ and each input center uses [VPN](http://en.wikipedia.org/wiki/Virtual_private_network) to create a secure network where input centers can communicate to each other and to HQ as if they were on their own private LAN.  (Note that SSH tunnels could also be used if the Meraki licensing becomes too expensive.  It would just take a lot more work to set up.)

### Dispatch

Data is exchanged between each input center (IC) and HQ.  Scans of pecha and instructions about what to do with them are uploaded from HQ to each IC.  Pages that have been typed in and corrected are downloaded from each IC to HQ.  The software that handles this task will run on the HQ server.  Here is the source code:  [org.asianclassics.center.input.dispatch](../tree/master/org.asianclassics.center.input.dispatch)






