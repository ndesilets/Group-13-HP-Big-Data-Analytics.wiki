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
Problems:

Progress:


Plan:


***

**James:**