# Meeting with the client and generating a Problem Statement

**Nathaniel:** The initial meeting of the client went smooth. Our project mentors are Kirby, he has a background in chemical engineering and does a lot of the data analytic work in the team, and Andy, who is an Oracle database administrator. As a team they support the database and provide summary statistics of WebPress performance data. 

During the first official week meeting that we had at the HP campus, we were forced to abandon our conference room. The reason was because another group had previously had a reoccurring room booking through Outlook that must have expired and was not re-booked. Since there were more of them than there were us, we fled the room to a end-of-isle cubicle meeting area for an hour. This was a trivial hiccup in the ~3 hour meeting, during the rest of the meeting we discussed an overview of the unique "areas" located in a Oracle database instance (ie. PGA and SGA). We also talked a lot about the data dictionary, which is an essential concept in an Oracle system. The data dictionary is a read-only set of tables which provides useful information about the current database instance. Some of the important features of the data dictionary we are interested in is:
* Definitions for each schema object, so every table, view, index, ...
* The amount of space allocated for each schema object and how much it is utilizing
* Information about the users logged in and the privileges they have been granted
* General database information

Most of our group efforts so far have been focused on preparing the Problem Statement document which is due Friday October 14th at noon. After that, each of use will install Oracle 12c on our personal computers. We will be given test data and our goal will be to figure out how to write a toolkit, composed of PL/SQL queries that target a specific table in the database (note sure here, we talked about v$ and x$). This will allow us to gather metrics on the server hardware performance after we run a work heavy query.

***

**Nic:** I had pretty much the same experience as Nathan as we all went to the same meeting and got the same information. We were able to further discuss exactly what our project entails with our clients and got a good understanding of what is expected of us. Our clients also gave us a rundown of their current processes, a little bit of how it works, and what isn't currently working/what we are going to fix. Our goal before our next meeting is to get Oracle 12c installed locally on our machines so that we're ready to dive into it during our next meeting. From there, we will be begin working on further familiarizing ourselves with the database and start developing a toolkit to record metrics on database performance.

***

**James:**

