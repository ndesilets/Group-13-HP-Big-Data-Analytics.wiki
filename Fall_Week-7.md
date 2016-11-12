**Nathaniel:**This morning I finished up reading the Oracle white paper called "Explaining the Explain Plan". It was an insightful document that discussed methods of viewing a list of estimated procedural steps the database optimizer will perform during query execution. This can be a helpful tool to use in order to gauge the efficiency of the optimizer and/or where some specific bottlenecks in the processing may be.

This morning I ran into an issue remembering what password I set up for the sys user profile within the 12c environment in my VM. I was not sure if it was set to something default because we were not worried about security, but it turned out I made the password the same as the oracle OS user account password. After getting that squared away I was able to use a SQL script provided by Kirby Sand to generate fake data. The next step we should focus on is identifying the various tables within the V$ view. After we locate the tables which contain performance results, we can start developing the performance analysis toolkit.

 

***

**Nic:** 
Progress: The primary task for this week was to read Explain the Explain Plan which describes how the database optimizer breaks down and processes queries. This document contains a lot of important information and will prove useful later on when we get to configuring the database to perform more optimally for our given data sets. At our meeting on Wednesday we were all given a script which will generate a data set for us to work with in the future.

Next Week: Our plans for next week will be to continue to read and understand how the database optimizer works. Additionally, we should also become more familiar with all the V$ and X$ tables within the database. These tables are what hold all the information that we will need for generating performance metrics.

Problems: I do not recall running into any significant problems this week.

***

**James:**

