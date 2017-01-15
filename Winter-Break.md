**Nathaniel:** 
During the break most of my efforts were spent on implementing trace functionality within our toolkit app. Additionally, I set up an external tablespace within the Oracle DB that launches a preprocesssor script that runs the recent tracefile through a summary tool called tkprof, the result can then be queried. The plan is to use the summarized output to display a diagnostic report within the toolkit app interface.

More work was done that focused on how we can make stored procedures available to the app, options considered include:
* Storing the procedures on the remote file system in a specific directory for utilities
* Create stored procedures that can be executed from the query workspace

We meet with the client one time during break, and all the work that was done in terms of development and research was done remotely. Now that winter term has started, our team needs to hit the ground running. Our clients will be giving a presentation at an Oracle convention in Texas during the window of February 27th to March 2nd. They plan on using some of the research that we have provided during the presentation, we also need to provided quantitative evidence of different system configurations. 

**Problems:** Some of the major problems that I dealt with during break included:
* Issues with JS asynchronous callbacks and wrapping a trace wrapper around the user query
* Figuring out a way to move all the tracefiles from one session into a specific directory and giving the summary a unique stamp
* Figuring out how to use the external tablespace concept to help us display reports to the user

**Progress:** All of the issues that were run into were resolved. In the current state, the user can submit a query, choose optional trace event codes, and select from a list of performance metrics. The output needs to be reformatted so that each desirable result can be displaying in a dashboard style.

**Plan:** Moving forward, we are not going to be spending any more time on developing the toolkit app. All efforts will be placed on initial research of configurable parameters that may help optimize PGA usage, in turn reducing the need to swap to temp. These parameters will then be adjusted and the runtime analysis will be used to quantify the improvements from the base configuration with default values. 

In terms of the toolkit app, we need to consider:
* Preventing malicious SQL execution (ie. reject DROP/INSERT/UPDATE clauses)
* Update the results page to better display the final output, including the diagnostic reports and statistics
* Move procedures to server file system, or create stored procedures within the DB that can be called from the SQL workspace
***

**Nic:** 

**Progress:**

At the beginning of Winter break we had met with our clients at HP to discuss topics to research and focus on over the break. I also showed our clients the beginnings of our toolkit that we were going to create as part of our deliverable. Our main area of interest over break was to experiment and get familiar with the various trace events within the database. These trace events will be useful to us in our research since they help detail how the database makes decisions internally when it comes to executing user queries. We were thinking of integrating trace event functionality into the toolkit to facilitate obtaining trace results. Near the end of the meeting I had an idea to help temporarily alleviate the issue of excessive temporary table usage (swapping to disk) for certain types of queries.

I spent the first half of Winter break mostly focusing on making progress in our toolkit and also experimenting with a ramdisk for the database. The ramdisk that I created was to be used for the temp tablespace for the dataspace. The temp tablespace is what is used for when the individual database server processes run out of memory and so they can essentially swap to disk by swapping to the temp tablespace. My idea was to move the temp tablespace off disk and into memory by using a ramdisk as a stopgap solution until we find the real solution through experimenting with internal database parameters. This idea proved to be very effective in improving response time for queries which originally spent a large portion of time swapping to and from temp. 

Later on in the break it was determined that we should stop focusing on the toolkit and to really start focusing on database research. This is primarily because our clients are going to be presenting our collective findings (between us and our clients) at an Oracle convention by the end of February. This only leaves us a little less than two months to figure out why the database isn’t performing optimally, document our solutions, and create publically reproducible test cases.

**Problems:**

I had some problems with the toolkit early on, mainly stemming from some design issues. Originally the toolkit that I created was meant to be a quick demo and so naturally some aspects of it were rushed and looked over. My primary problem with the toolkit was the server returning non-descriptive results which were displayed in a hard-coded fashion in the actual web application. I fixed this by redesigning how the server returns results back to the web interface so that it is more generalized. The server can now return named datasets each containing some metadata on how the results should be processed and shown to the user. However, after we decided to halt progress on the toolkit, our main problem is now time and the fact that we still don’t really know how the database works internally.

**Plan:**

The plan now (as of the end of Winter break) is to focus on figuring out how the database works so that we can tune it to perform more optimally for our client. Some key research points will be figuring out how parallelism works, how database processes use memory, and how to best optimize these two.

***

**James:**