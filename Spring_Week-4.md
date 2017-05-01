**Nathaniel:**
This week, I worked on finalizing the series of experiments designed to look at the run time of inserting a 10 million row table into a 200 million row table. The goal is to see how different indexing and partitioning strategies effect performance, in hopes to figure out the most appropriate method of inserts for nightly job performance.

**Problems:**
I began setting up this series of scripts like we had set up the initial experiments (ie. PGA, BT Cache, and IMCS), however, the scripts quickly became to long and likely prone to human introduced error. In order to resolve this I made additional scripts to contain only the various tests I needed to run. Six scripts were needed, the first three for when the data loader table has only rows not existing in data reader, and the other three for overlapping data in data loader which already exists in data reader. The purpose of the test types are defined below:
* No or Non-unique index
* Prefix as date for unique and primary key
* Prefix as ID for unique and primary key

**Progress:**
Friday morning at 12:21am I started up the test automation suite and began executing the index experiments on the server at HP. I confirmed that the resource monitoring loop was writing run time data from the experiment to our collections tables. The experiment completed at 7:15pm, if all the tests completed without any syntax errors the entire experiment took nearly 19 hours to complete.

**Plans:**
Going forward I need to confirm there were no issues with any of the tests which were run, which can be done by comparing the number of entries in the data collection tables to the number of tests which should have completed. Also, I will begin gathering data so that we can visualize the results.

***

**Nic:**

**Problems:**
No significant problems this week. 

**Progress:**
Started working on a web based visualization tool that serves as an extension to our poster for our Expo presentation. It's something that is outside the scope of our project but would be nice to have. The idea is that we can use it to further elaborate on the experiments that are mentioned on our poster. For each test there will be a description that briefly describes the experiment and also any associated graphs to help visualize the results.

**Plans:**
In our next meeting with our clients we will hopefully have some time to go over what information and graphs we want to show for each test. Once those aspects are decided it should not take long to get the web app completed.
