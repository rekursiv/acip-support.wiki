Bootstrap

The first thing the software does is locate the "bootstrap database" and load information from it that is needed to get things going.  Right now the only information in the bootstrap is the name of the input center, located in a field named "center-code" in a documents named "settings."  This code is used as a prefix for all the other databases used by the system.  Other initialization information could also be stored in this bootstrap database if it becomes necessary.  Here is what it looks like in Futon:


