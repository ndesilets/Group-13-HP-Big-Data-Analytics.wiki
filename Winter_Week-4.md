**Nathaniel:** This week I spent a lot of time reading though In-Memory white papers from Oracle, links to both papers can be found below. My focus was on gaining an understanding of how Oracle 12c In-Memory works under the hood. Besides gaining a basic understanding of how In-Memory works, I also focused on identifying areas to experiment with for potential performance gains. 

* [In-Memory Overview](http://www.oracle.com/technetwork/database/in-memory/overview/twp-oracle-database-in-memory-2245633.html)

* [When to use In-Memory](http://www.oracle.com/technetwork/database/in-memory/overview/twp-dbim-usage-2441076.html)

During our Friday meeting we were asked to put together a series of scripts that would facilitate a test suite and resource monitor package. Andy outlined what he had in mind on the board, I started trying to implement his vision with shell scripts and Nic began developing in node.js. By the end of the meeting we both had a basic working system. 

**Problems:**
The main problems that I ran into were in getting an initial connection set up to the capstone database with bash. After a bit of troubleshooting the problem was resolved.

**Progress:**
By the end of the meeting I had a three scripts put together driver.sh, runMonitor.sh, and runTest.sh.
* driver.sh: Prepares the environment and calls the two run scripts
* runMonitor.sh: Establishes connection to capstone server and executes resource monitor package loop
* runTest.sh: Establishes connection to capstone server and executes test suite

On Saturday I spent more time cleaning up and commenting what I had originally. I also set up an issue in the issue tracker that outlines my To Do list for this script.

**Plans:**
I plan on getting feedback from the group and our mentors. These test facilitators will be used to run nightly tests to gather data we will use to validate our performance goals/claims.

***

**Nic:**
**Problems:**

**Progress:**

**Plans:**

***

**James:**
**Problems:**

**Progress:**

**Plans:**
