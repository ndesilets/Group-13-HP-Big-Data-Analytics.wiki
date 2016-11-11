**Nathaniel:**This morning I finished up reading the Oracle white paper called "Explaining the Explain Plan". It was an insightful document that discussed methods of viewing a list of estimated procedural steps the database optimizer will perform during query execution. This can be a helpful tool to use in order to gauge the efficiency of the optimizer and/or where some specific bottlenecks in the processing may be.

This morning I ran into an issue remembering what password I set up for the sys user profile within the 12c environment in my VM. I was not sure if it was set to something default because we were not worried about security, but it turned out I made the password the same as the oracle OS user account password. After getting that squared away I was able to use a SQL script provided by Kirby Sand to generate fake data. The next step we should focus on is identifying the various tables within the V$ view. After we locate the tables which contain performance results, we can start developing the performance analysis toolkit.

 

***

**Nic:** 

***

**James:**

