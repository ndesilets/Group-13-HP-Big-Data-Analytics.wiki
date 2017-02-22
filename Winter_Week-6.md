**Nathaniel:**
This week we were able to get all three of our experimental suites to run and collect valid data on all of them. I also spent time troubleshooting the test automation scripts as well as make slides that detail the memory pools within the In-Memory column store.

**Problems:**
Early in the week we ran into issues getting the IMCS experiment to run correctly. During our meeting on Friday we condensed the directory of parameter and sql files into three total files, one parameter file and two sql files. It turned out that all four of the experimental tables could not fit in the IMCS when it was set at 192G and the objects were flagged as NO MEMCOMPRESS.

**Progress:**
Sunday evening I finished up the rough draft of my IMCS pool slides and also made a couple of graphs that detail the effects of the six different compression levels offered in Oracle 12c. Additionally, I made a graph that shows the compression ratio for each of the four experimental tables.

**Plans:**
Moving forward Nic and I will be helping Kirby and Andy prepare anything else they need to make the presentation go smoothly. This will likely include generating more slides on the topics we experimented on, as well as some additional experimentation.

***

**Nic:**
**Problems:**
We had some issues with our script where the column store did not finish completing before any other scripts were ran.

**Progress:**
This week we were mainly focused on completing the IMCS test and making sure that the column store was being populated before the IMCS tests were ran.

**Plans:**
Our plan is to get the IMCS test finalized over the weekend, and then from there we can focus on creating some more slides. We are nearing the end of the critical point of our project and so really we just need to finalize everything (mainly presentation details). I'm going to focus on vector processing for slides.

