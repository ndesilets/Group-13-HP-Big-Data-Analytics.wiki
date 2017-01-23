**Nathaniel:** 
During this week we had our first T.A. meeting for the term. I brought up the fact that our efforts will be focused on research rather than actual product development. Jon Dodge, our T.A., requested that we get an email from our clients that outline the fact that they don't expect us to deliver them a software product, rather, they want us to put together a presentation with them and produce experimental evidence that supports our claims. After telling Kirby about this, he was happy to send out the email.

This week was somewhat slow. I read through Oracle documentation on Parallelism and Partitioning as well as looked through info on credible Oracle Ace or Oak Table sites. These sites are hosted by individuals with paid or non-paid support from the Oracle company.

**Problems:**
One problem that I ran into was getting false positives for 10390/391 trace events. I tried to wrap a series of trace headers around a query in hopes to generate series of different output, however, the 10046 output was just spread through the neighboring results.Also, on January 11th I had set an initialization parameter, Memory_Max, to a size larger than the available resources. In light of this, once the database was shutdown it would not start back up. Andy, one of our mentors at HP was able to help me get the issue resolved.

**Progress:**
This week I made a graph that outlines that effect setting pga_aggregate_target has on the _pga_max_size, _smm_max_size, and _smm_px_max_size parameters. Though this graph, we were able to derive formulas for how the later three parameters are calculated. This gives us a glimpse on what the desired ratio is in the native Oracle 12c setup.

**Plans:**
Going forward I will be writing two scripts, one that will reset the DB parameters back to the desired baseline values, and another that prompts the user for input. The latter script might be constructed first with substitution variables, but also I might make a command line version that will just accept a series of arguments. 

***

**Nic:**

**Progress:**

This week I was primarily focusing on cleaning up the slides that I had prepared last week. I was tasked with updating them with our newly found information regarding PGA parameters that Nate had found specifically for Oracle 12.1c. I was also adjusting the coloring a little so that the colors of certain elements were more consistent from slide to slide (e.g. if something is colored red on one slide, that same thing should still be red on the next slide). 

Additionally, I started looking into In-Memory Parallel Execution more to get a better idea of how to better set up the database to take advantage of parallel execution without having to resort to swapping to memory (which is a problem at the moment). I was able to find out some parallel execution related parameters that govern whether or not In-Memory Parallel Execution is used. Since I was on that topic I decided to look into other parallel parameters that determine additional parallel execution properties.

**Problems:**

I do not recall encountering any significant problems this week. 


**Plans:**

Our plans for next week are primarily to determine how the System Global Area (SGA) works within the database and also how it is used for parallel execution. I will probably get some slides set up detailing the components within SGA.

***

**James:**
**Problems:**

**Progress:**

**Plans:**
