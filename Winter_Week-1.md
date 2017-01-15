**Nathaniel:** This week we focused on breaking our research efforts into a few high level questions, the three we came up with Wednesday were:
* How is the DOP of a query executions actually determined? (James)
* Explain the relationship of the PGA and its sub-components. (Nic)
* Figure out how to extract clear diagnostic information from a query. (Me)

**Problems:** There are two trace event codes 10390 and 10391 that generate run time information about parallel processing. Since the system we are working on nearly always runs in parallel, it is important to try to extrapolate this info so that it can be used to validate our run time model between the PGA use, wall time, and DB time. Though I have been able to successfully generate reports for many of the other trace event codes, 10390/391 has it's levels of granularity expressed in hex, where all of the others are expressed in decimal. One of my tasks was to profile all of the individual levels of both problematic trace events. I ran into major issues getting output files from the trace request.

**Progress:** In order to try and resolve this I converted the hex values to decimal and tried that. The other available trace event codes have a flagged numbering system that resolves to a decimal. A value of 0 is basically off, 1 value initializes the trace, a 2 value sometimes adds a layer of complexity, and 12 value run both of the previous layers. This is not something that I am giving up on, but it is been a major pain.

**Plans:** Plans going forward will be to finish reading the Oracle whitepaper on parallel execution, the goal is to pull out some important factoids that Kirby and Andy can use in their presentation. Also, I want to experiment with the query that Kirby put together to grab run time statistics from a query. Then I would like to make a couple parameters of choice and run then at various values to track the effect on the query performance, the initialization parameters we are most interested are:
* _pga_max_size
* _smm_max_size
* _smm_px_max_size

and possibly:
* sort_area_size
* hash_area_size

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
