**Nathaniel:**
This week we I wrapped up the IMCS slides that I was putting together, as well as two graphs that detail the observed compression of each of our four tables at the various compression levels. After successfully getting data out of each of our five experiments, we are directing our efforts towards working through our documentation and preparing a progress report that details what the two of us have done since the end of fall term.
 
**Problems:**
The only problem that we ran into this week was in getting the statement queuing experiment to run correctly, the cause of the issue was a pga_aggregate_limit value that was to low to support the execution of 10 parent_child_analytics queries fired off at the same time.

**Progress:**
We were able to resolve the issues we were having with the statement queuing experiment, this was accomplished by increasing the pga_aggregate_limit value to 192G.

**Plans:**
We plan on working through our documentation and making any revisions that are needed, we need to be sure that the design document reflects the deliverable.

***

**Nic:**

**Problems:** We initially had some problems with getting our final test to run properly which was testing performance with Statement Queueing on and off. The short of it was statements were not getting queued which resulted in an extremely high system load and DOP downgrades. These issues got resolved though and we were able to continue with finishing our last test to wrap up the presentation.

**Progress:** This week was primarily finishing up all of our experimentation and helping with creating some more slides for our clients' presentation on the 27th. Our last test with Statement Queueing has shown that it is a good idea to queue statements if there are many queries competing for system resources. If Statement Queueing is not enabled, Oracle database will attempt to run as many queries as possible given the available resources which results in severe downgrades in parallel performance. When Statement Queueing is enabled, queued queries will instead wait until they can get its desired resources to run as quickly as possible. Despite having to wait for resources it is still much faster to wait than to try to execute queries with relatively few resources.

**Plans:** Up next is shifting our focus from helping to finalize the presentation to revising our documentation from the previous term.
