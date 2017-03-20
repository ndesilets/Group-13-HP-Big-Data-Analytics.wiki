**Nathaniel:**
This week we started looking into two new features of interest for the clients, indexing and partitioning strategies. Our clients are experiencing slow DML operations during the nightly job. Approximately every seven days, a table called the data loader dumps its contents into a table called data reader. Data reader can be a 500GB compressed table with 500GB of indices. The problem is that inserts into an indexed table are extremely costly due to all of the write operations to the redo and undo tables. A rule of thumb is that for a table with two column index, an insert that would take a single instruction will take four on an indexed table, thus the root of the problem.
 
**Problems:**
The only problems that I ran into this week were in figuring out a reasonable way to try to simulated the data loader and data reader tables within our test environment. I also am still not entirely clear on how many columns in the data reader table are indexed, as each additional index adds a cost factor.

**Progress:**
I have created a data loader and data reader table, the data loader table has all rows from device id 17 from the last two months, and the data reader table had the remaining four months. Based on this quick and dirty experiment, I was able to observe the cost of inserts on an indexed table.

**Plans:**
Moving forward, I need to make sure I have a solid dataset prepared by Wednesday. Emphasis needs to be placed on getting a primary key relationship between the device id and timestamp, however, since our data was randomly generated with a tight range of values one could not be set up initially due to non unique entries.

***

**Nic:**
**Progress:**
With the presentation over with and bulk of our research done, we decided to keep on researching more aspects of the database that could further improve data performance for our clients' nightly jobs. Since the tables involved are very large and thus have very large indexes, it takes a while to insert new records into the database (part of the reason is maintaining these indexes). Two of the key areas that we are going to focus on now are partitioning and indexing in the context of bulk inserts (from nightly jobs) on very large tables. 

**Problems:**
The main problem that we are focusing on now is how to alleviate performance problems associated with bulk inserts on very large indexed tables.

**Plans:**
My plan is to research database partitioning and try to figure out an optimal way to partition the data. Right now the debate is partition by date and subpartition by device id and vice versa. 
