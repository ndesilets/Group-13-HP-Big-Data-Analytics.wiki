**Nathaniel:**
This week most of my focus was place on implementing the series of shell scripts that work together to facilitate test suites that will be run during the evening. We will be using this tool to run nightly experiments in the following three experiments:
* PGA Experiment: Focused on altering the values of '_pga_max_size' and monitoring the potential spill over to temp during operations such as sort, hash, and window sort

* Big Table Cache Experiment: Focused on altering the percentage of the buffer cache that caches large objects in memory and monitoring potential read performance

* In-Memory Experiment: Focused on enabling In-Memory column store and monitoring the potential performance improvements

**Problems:**
The problems that surfaced this week included the initial version of the test automation scripts ended up not working as planned. One connection is established to run a monitoring loop in the background, when another connection is established and the command is issued to close the pluggable database the monitoring loop was terminated.

**Progress:**
During the meeting we talked about the logic needed to resolve this problem and began modularizing the sql experiment scripts so that they can be run in two phases: if there is a parameter file then run that in a separate connection, run sql file.
 
**Plans:**
My plans moving forward are to finish and test the test automation script and run all three experiments before Monday so that we can look at the data during the meeting Wednesday during the meeting. The data must be graphed and prepared before that time as well.
***

**Nic:**

**Problems:**
No significant problems for me personally, however as a group we ran into issues with previously ran tests where were getting some unexpected results (ex: enabling features to increase performance sometimes led to sharp unexpected decreases in performance or no improvements at all).

**Progress:**
This week I primarily worked with Nathaniel a little bit to help get the script working in some parts. I also refactored one of our tests (IMCS) to fit a newer more modular format to work with the updated testing script. As the team captain I also got the expo registration details sorted out. 

**Plans:**
I don't have any immediate plans as of this moment, however as a group our plan is to continue creating, performing, and analyzing tests using our test automation script. After we look over the results of the IMCS test we will probably end up devising further tests to test both the IMCS and Big Table Cache concurrently (since they are designed to work in tandem with each other). Right now we are only testing them separately to help gauge their individual effects before we start looking at their combined effects. 

***

**James:**
**Problems:** The main problem we focused on this week is modulating the sql experiments. We are trying to create scripting that will allow users to run a series of experiments on a query using different starting parameters.
The goal is to create a user interface that will let a user adjust the settings on these experiments. This week we spent a lot of time working through the logic of how this script will function.


**Progress:** This week we split the script for the experiment into three scripts, one for each experiment. Also we split the parameter initialization into separate files so the different setups can be loaded independently. The idea being that each experiment can now be ran independent with any or all of the different initial settings.

**Plans:** Looking forward the plans are most of the same. We still to finish modulating and implementing the experiments. Once we actually get these experiments running and gathering data then we can being analyzing the results. We are still a week or two off from this step but this is now in the foreseeable future.
