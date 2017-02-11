**Nathaniel:**
This week most of my focus was place on implementing the series of shell scripts that work together to facilitate test suites that will be run during the evening. We will be using this tool to run nightly experiments in the following three experiments:
* PGA Experiment: Focused on altering the values of '_pga_max_size' and monitoring the potential spill over to temp during operations such as sort, hash, and window sort

* Big Table Cache Experiment: Focused on altering the percentage of the buffer cache that caches large objects in memory and monitoring potential read performance

* In-Memory Experiment: Focused on enabling In-Memory column store and monitoring the potential performance improvements

**Problems:**
The problems that surfaced this week included the initial version of the test automation scripts ended up not working as planned. One connection is established to run a monitoring loop in the background, when another connection is established and the command is issued to close the pluggable database the monitoring loop was terminated.

**Progress:**
During the meeting we talked about the logic needed to resolve this problem and began modularizing the sql experiment scripts so that they can be run in two phases: if there is a parameter file then run that in a separate connection, run sql file.
 
**Plans:**
My plans moving forward are to finish and test the test automation script and run all three experiments before Monday so that we can look at the data during the meeting Wednesday during the meeting. The data must be graphed and prepared before that time as well.
***

**Nic:**
**Problems:**

**Progress:**

**Plans:**

***

**James:**
**Problems:**

**Progress:**

**Plans:**
