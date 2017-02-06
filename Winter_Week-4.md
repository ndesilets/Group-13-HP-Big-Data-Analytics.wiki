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

**Progress:**
Read up some on how our queries could potentially benefit from enabling the In-Memory Column Store. The primary advantages are that the IMCS format is optimized to take advantage of SIMD vector processing which allows the CPU to perform operations on multiple values at once (similar to a GPU, but much smaller scale). The most often used columns within the most commonly accessed tables could be set into the IMCS and offer us better query performance. I have done some preliminary testing that showed about 60% of an improvement in query response time when enabling the IMCS for a particular table and query. During our last meeting of the week I got the development server at HP setup with NGINX and NodeJS in order to host our web based toolkit. My plan is to have the web based toolkit wrap around and utilize Nathan's bash and SQL scripts.

**Problems:**
Did not encounter significant problems this week, other than initially having some trouble getting HP's development server setup with NGINX and NodeJS. The server sits behind a proxy which I was not initially aware of, so that caused issues with trying to download anything until I specified the correct proxy to use.

**Plans:**
My plan for now is to put a bit more work into the web based toolkit and then we will probably all start focusing on testing SQL query performance with varying database configurations.

***

**James:**
**Problems:**

**Progress:**

**Plans:**
