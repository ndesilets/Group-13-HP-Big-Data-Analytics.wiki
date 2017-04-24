**Nathaniel:**
This week we spent time working on cleaning up the content in our poster. One of the major changes we made was writing the intro to be more succinct. We still need to wrap up the conclusion and get a picture of us, as well as get a signature from our clients.
 
**Problems:**
No issues were encountered during this period.

**Progress:**
The last draft of the poster we submitted was also sent to our clients so that they have ample time to look over and suggest any changes. We still need to talk with them about an approved company logo.

**Plans:**
Moving forward I plan on finishing the indexing and partitioning experiments Nic and I put together and collect the results of the database and wall time it took for DML operations. Monday at our meeting Nic and I will get a picture together for the poster, and I will ask Kirby about a company logo. We will likely spend some time finishing up the parts of the poster that still needs work.

***

**Nic:**

**Problems:**
No big issues during this week other than fixing a small mistake I made in one of the subpartitioning schemes. Originally I had a table partitioned by device id and then subpartitioned by date using hash buckets which didn't make sense. I fixed this so that the dates were subpartitioned into a predefined list of days spanning from the oldest timestamp to newest timestamp. This should be a much more effective partitioning scheme. 

**Progress:**
Aside from fixing one of the partitioning schemes, we mainly just worked on the poster this week to clean some areas of it. The introduction of the poster was a little verbose so we tried to shorten it down some. We also sent the poster to our clients for feedback. 

**Plans:**
Plans for next week are to start working on a simple web app that we can use at Expo to help visualize some of our experiments. Also we still need to get a picture for our expo poster and finalize the poster before 4/28.