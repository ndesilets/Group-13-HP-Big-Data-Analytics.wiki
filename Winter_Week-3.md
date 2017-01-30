**Nathaniel:**
**Problems:**

**Progress:**

**Plans:**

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
**Problems:**

**Progress:**

**Plans:**
