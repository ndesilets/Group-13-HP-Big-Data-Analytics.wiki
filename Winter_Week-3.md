**Nathaniel:** 
This weekend I read through the Oracle whitepaper on In-Memory. Many of the insights and notes that were taken have been placed in our OneNote workbook. 

**Problems:**
There were no major problems that I encountered this week.

**Progress:**
Initial research was completed on the topics that will be the focus of experimentation during week 4. As stated above, the notes taken from the research process have been documented on the OneNote workbook.

**Plans:**
Next week I would like to begin some targeted experimentation to test if we can exercise the benefits of In-Memory storage (or In-Memory Parallel Execution). Additionally, it would be nice to experiment with Automatic Big Table Caching.
***

**Nic:**

**Progress:**
I spent some time detailing the various components in the SGA in order to identify which components are involved in parallel query processing. One of the components of the SGA that stands out is the Database Cache which contains individual caches for blocks of data based on block size, as well as an optional Big Table Cache. The Big Table Cache can store entire tables and partitions rather than individual blocks. Additionally, I read more into the In-Memory Column Store and performed some testing on that. At first my results were inconclusive and using the In-Memory Column Store did not seem to offer any performance benefits. However, after testing different schemas and queries I was able to get about a 60% performance increase in my preliminary testing.

**Problems:**
I don't recall any significant problems other than initially not seeing any performance increases with the In-Memory Column Store.

**Plans:**
The plans for next week are to hopefully get some early slides made for SGA and continue testing the In-Memory Column Store.

***

**James:**
**Progress:**
This week we focused on trying to figure out what parameters and at what settings to try and start experimenting on. We are mostly focusing on memory management and degree of parallelism settings. Nate and Nic are focusing on memory management and how that affects the sga and pga. I am spending most of my time on the degree of parallelism but occasionally Nate contributes to this as well. 

**Problems:**
The primary problem I am facing with understanding the DOP is that oracle largely seems to suggest using the automatic mode for the DOP calculations. This is making it very difficult to find credible sources to help understand how the machine works under the hood. We want to understand specifically how the machine is deciding parallelism and to check if that determination is being made correctly. 

**Plans:**
The plan moving forward is to try and better nail down which parameters for the DOP we will be designing experiments for. 