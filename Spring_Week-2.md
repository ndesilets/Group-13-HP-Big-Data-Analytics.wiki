**Nathaniel:** This week most of our efforts were focused on finishing the experiments focused on indexing and partitioning strategies. The initial design of experiment that we put together has been complexified by our clients, they would also like us to focus on the different methods of uploading overlapping data.

**Problems:**
The only issues that I ran into this week was not having enough memory on our test server to create the two billion record table that our clients requested. It seems like the issue is a physical memory limitation, rather than a disk space issue.

**Progress:**
During the terminal weekend for this period I spent quite a bit of time writing up the indexing experiments for each of the unique partitioning strategies, which were put together by Nic. I was able to run quick and dirty experiments to log the runtime of the different configurations, however, I will need to configure the resource monitor package to track the data points I am interested in monitoring for these experiments.
 
**Plans:**
Going forward, I plan on altering the resource monitoring loop and completing the modifications requested by our mentors to the four scripts which represent the different partition strategies that we will be evaluating.

***

**Nic:**

**Problems:**
I do not recall running into any significant issues this week. 

**Progress:**
Nathan has been doing most of the work involving the script to test our experiments. I started to look into clustering to cluster related blocks of data together on disk. There are options to cluster based on columns or join conditions. Additionally blocks can be clustered linearly with each other or interleaved in a zig-zag type order. However, I feel like that would add too many dimensions to our test script and potentially go beyond our scope, especially since we only have a couple weeks left for "development" until the code freeze before expo.

**Plans:**
We have our testing plan (what we're testing) more or less complete, now we just need to focus on the monitoring script so that we can gather the relevant data that we need to evaluate the performance of our options.