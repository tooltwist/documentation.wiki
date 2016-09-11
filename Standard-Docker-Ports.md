Every project has a unique project Id, which we'll call PID (not to be confused with a Unix Process ID).

Port numbers used in Docker take the PID as a prefix followed by a suffix:

**Infrastructure**  
11 - database
12 - database web interface
13 - cache (REDIS, Elastic Cache)
14 - search (SOLR, Elastic Search)
15 - TTAuth
16 - Crowdhound
17 - TEA

20 - Prometheus monitoring
21 - Selenium