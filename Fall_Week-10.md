**Nathaniel:**
Progress: 
We started focusing on the topic of tracing a query. It is basically a process that documents the processing decisions in a log file. This can be used to generate additional statistics about file I/O and other useful metrics. We were able to get the design document done, but we were not able to get signatures, that will be taken care of Monday of finals week. 

Problems:
The deign document was pretty difficult to finish. I was having a hard time generating content for some of the design viewpoint sections. It is nice that the design document was the last technical writing assignment for a while.

Plan:
Moving forward we will be focusing on the progress report and presentation. Since all that we have done is write papers, the paper will likely be pretty boring. In terms of development, I think we are going to focus more on tracing. 

***

**Nic:** 
Progress:
This week primarily consisted of working on the design document and getting it finished up. In our meeting with our clients this week we were introduced to tracing which is another method of monitoring database performance. Tracing involves turning on certain parameters in the database to enable verbose logging of different levels of activity depending on which parameters were enabled. Oracle 12c was designed from the ground up with logging in mind so tracing is a very powerful tool for monitoring what exactly the database is doing in addition to the built in performance tables. 

Problems:
We did not really have any new problems this week. We continued to struggle with creating the design document but we were able to get it done in time.

Plan:
The plan for now is to begin compiling our blog entries into our progress reports. After this is done, we are planning on creating a presentation from the compiled progress report. 

***

**James:**

For fall term I did not publish my blog posts as I was supposed to. I did attend meetings regularly and took notes during however I neglected to post those notes here on time. This post will contain my notes from when I first started taking them through fall week 10.
 
Fall Week 3: The first meetings with our project mentors at HP went well. The two HP employees we are working with are Kirby and Andy. Kirby is a chemical engineer that does data analytics and Andy is the data base administrator. The first meetings were spent explaining the problem and some of the context surrounding how databases work. One problem we as a group seem to be facing is that none of us have significant experience with data bases. The problems here go beyond the introduction to databases that all of us have taken at OSU. What we do understand is that the server seems to be not fully utilizing the resources of the machine it is on. We spent a significant amount of time talking about internal read only tables that contain performance information on the server. Using this data we will somehow try to determine how to improve the performance of the server. The first step we are working on is getting SQL developer and a test server installed on our personal machines. 

Fall Week 4: To begin I unfortunately forgot about our meeting with the TA and missed the meeting. My group members contacted me and I will make sure to attend future meetings with the TA or client on time. This week during the meeting Nathaniel and Nic began installing the test servers onto their personal laptops; unfortunately I do not have a personal laptop but will be setting up a server on my desktop at home. During the meeting I discussed with my mentors if I should try to find a laptop to use. They recommended if I could find one it would be useful but not necessarily needed. I will reach out to a friend to see if I can borrow a machine but in the mean time I will take notes and repeat the process at home. I now have a better understanding of what the deliverable will be, we are creating a tool kit that will retrieve performance data from internal tables. Andy taught us about v$ and x$ tables, which are internal read only tables on the database. These tables contain a vast array of information on how the database is performing.
 
Fall Week 5: This week I talked to my family and was able to get an old laptop to use for this project. My parents live in Portland and I will be driving home this weekend to get the machine. I have successfully set up an oracle server and SQL developer on my home machine and will do the same when I get the laptop. For the meeting this week we spent more time setting up and connecting to the server at HP. There are a lot of small technical difficulties that are making this process slow. 

Fall Week 6: This week we have spent a lot of time working on the requirements document. Out of the team I have the weakest skills when it comes to latex and Nathaniel and Nic are doing most of the formatting. I have been trying to provide content but the document is very dense and writing for it is difficult. During the week we had difficulty communicating, between other conflicts and latency in response we had a hard time getting organized. We may need to consider some kind of instant messenger or text message to communicate more quickly. For the next meeting we are to read an oracle document called Explain the explain plan it covers a basic understanding of how an oracle database executes and optimizes an SQL query. 

Fall Week 7: This week I have had several problems with the laptop I am using for this project. The oracle image I am using with virtual box is getting corrupted or lost somehow. I have installed a SQL server on a VM three times and each time when I go to resume the session the image is corrupted and unable to boot. I am planning on working with Andy the database administrator at HP and trying to solve this problem. Also this week we finished reading and then discussed Explain the explain plan. The article was very insightful but also very difficult to understand. We learned we need to try and access data on V$ and X$ tables to understand how the specific SQL queries are executed. Then using that we can try to make adjustments. 

Fall Week 8: This week we working mostly on the tech review. My portion for the tech review is the IDE in which we will be running SQL statements. Of the three categories we divided into mine is the least complex but we had a hard time coming up with technologies categories to consider. I still feel like we can and will do a good job on the tech review. Some of the difficult we are having with the tech review is probably because our project is fairly rigid in nature. The clients have dictated the database technology, IDE and many other decisions on the project, so finding technology choices to research is difficult. 

Fall Week 9: This week I was not feeling well and did not attend the meeting at HP. From what I heard from my team mates they continued to work on accessing V$ and X$ tables. The primary focus this week has been on the design document, which is proving extremely difficult because it does not fit the nature of our project. This project is focused on research rather than designing and implementing something which is making writing the design document very difficult. 

Fall Week 10 
Progress: This week we focused on getting the design document done. We had to meet with the TA more than once to try and understand how we should approach this document. The nature of our project made it very hard to write this document. However we did manage to finish the document and submit it on time. 
Problems: The design document was very difficult but we finished it on time. 
Plan: Moving forward we will be working on the progress report. 
