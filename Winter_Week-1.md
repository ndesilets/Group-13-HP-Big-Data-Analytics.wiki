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

**Progress:**

We met twice with our clients during our first week of the term. During our first meeting, we had a discussion on what we all did over the break and presented our findings. We also more formally went over our overall research plan and broke it up into areas that were assigned to each of us (mentioned by Nathaniel above). I was assigned to documenting and creating visual diagrams of the PGA and its relationships with its various subcomponents.

In between our two meeting we all did some beginning research on our respective topics. I was able to document the components within the PGA and identify some internal database parameters that govern them. We each presented our findings during the second meeting. By the end of the second meeting we came up with a list of parameters to focus on that were related to PGA. 

These parameters are:
- PGA_AGGREGATE_LIMIT 
- PGA_AGGREGATE_TARGET
- _PGA_MAX_SIZE
- _SMM_MAX_SIZE
- _SMM_PX_MAX_SIZE

**Problems:**

My primary problem with my assigned area was I was at first a little unsure of the exact requirements of what I was supposed to be doing (as in how to create the diagrams and such) after the end of the first meeting. This turned out to be a non-issue after confirming my results with our clients during the second meeting. The main issue now is still the fact that we don’t have much time left to get this all figured out, but at least we have a better idea of what to focus on now.

**Plan:**

The plan now is to further explore the relationship between PGA and its subcomponents and also experiment with the parameters above. I hope to have some material ready for our next meeting detailing how the parameters affect the subcomponents within the PGA and ultimately how they affect performance. 

***

**James:**

**Progress:**
This week we divided up and worked individually on specific pieces of our current research topic. Nathan is focusing on traces which are used to gather diagnostic information, Nic is documenting the PGA and its sub components, and I am researching degree of parallelism.  Degree of parallelism(DOP) is an attribute that can be associated with tables or queries and determines the number of parallel process used. The server we are using is not fully utilizing the parallel potential the server has, so the first step is to investigate if the calculated and used DOPs are correct. I did research into how oracle determines DOP as well as how it affects execution. The DOP directly determines how many parallel process are spun up to execute a query. The smallest DOP of all the objects or tables associated with a query is the DOP used at run time. 

**Problems:**
The main problem I faced with this topic is that oracle and many experts strongly recommend using an automatic mode for calculating and determining actual DOP used. We are trying to investigate how the DOP is actually calculated to verify that it is correct and for some reason there is not much documentation how the automatic mode works "under the hood" so to speak. Eventually I found a list of factors that go into determining the DOP but no actual algorithm. 

**Plans:**
Going forward the plan is to experiment with some initialization settings that determine how DOP is calculated and determined. The hope is that I can determine which settings can be adjusted to try and change the degree of parallelism up or down for a query.  Eventually this will help database administrators adjust settings to try and improve run time by increasing or decreasing parallelism.

The settings I am going to start with are
* parallel_degree_policy
* parallel_degree_limit
* parallel_min_time_threshold
* parallel_force_local
