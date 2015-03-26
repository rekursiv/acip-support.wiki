### Overview

Because ACIP's input centers are in places like India and Mongolia, the networking system needs to be tolerant of periodic network outages and slow data rates.  The system is designed to "buffer" data so that a network outage does not interrupt the input operators.  The idea is to take full advantage of the network while it is available, and synchronize with a master database here in the United States.

### Headquarters

The server in the United States, called the Headquarters Server (HQ for short) holds the "master copy" of the data, to the extent that it is allowed by the functioning of the network.  CouchDB is the perfect database to make this possible, because it has built-in "master-master replication" that keeps data in sync using the concept of "eventual consistency."  (More information about this can be found [here](http://guide.couchdb.org/editions/1/en/consistency.html).)

### Input Center

The input center, usually located overseas, has a workstation computer set up for each worker (plus a few spares.)  On the connection level, these workstations can be thought of as "peers" that all connect to one another via the LAN.  On the data level, one workstation holds what is considered the "master copy" of the database for all users.  This dual-layered system allows 


