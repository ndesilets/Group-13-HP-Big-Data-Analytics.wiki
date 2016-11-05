**Nathaniel:**Tuesday evening I spent time working on the Requirements Document as well as spent some time getting used to running queries on my VM. Some problems that I have run into include hunting for formatting options for LaTeX. Though I am familiar with getting a basic document laid out in LaTeX, there is a huge amount of scripting functions that exist and sometimes it can be a pain finding examples and then isolating the part that you need. One of the sources which has been extremely helpful is the, "[Not So Short Introduction to LaTeX](https://tobi.oetiker.ch/lshort/lshort.pdf)".

It was hard for each of us to find time to work on the Requirements Document at the same time, but as of Friday morning we finished up a working version of the document. There are so many sections that seem redundant so there is a sense of repetition through the document. 

Problems that I faced this week were in formatting the LaTeX output. I was trying to force formatting on the document to fit the picture I had in my mind, however, trying to override the IEEEtran.cls defaults was causing nothing but trouble. Luckily, our T.A. Jon Dodge was quick to respond to an email that I sent out Thursday evening. He mentioned that looking through the .cls file for areas of the code that pertain to a specific element you are trying to modify (ie. section, subsubsection, etc.) and see what is available through the class options. I was trying to force the subsection headings to have arabic values when they had alpha characters, the method I was using was something I found on stackoverflow and I should not have tried to use it without understanding the effects. Thanks to Jon I will be looking through .cls files for formatting commands.

Moving forward we will be reading [The Oracle  Optimizer Explain the Explain Plan](http://www.oracle.com/technetwork/database/bi-datawarehousing/twp-explain-the-explain-plan-052011-393674.pdf). This should give us a basic understanding of sorting and merge operations within the database environment so that we can build on some hands on examples with Andy next week.

***

**Nic:** 
As mentioned earlier, it was difficult to find for all of us to work together on the requirements document which was a pretty big undertaking of it's own due to the complexity of the document. Personally, I was busy with a midterm from another class that coincided with the due date of the requirements document so I was unable to devote a whole lot of time to it. Some progress that I did manage to make this week was to setup a Slack channel for all of us, including our clients, in hopes of being able to establish a better means of communications for when we need a place to all discuss things and collaborate concurrently. Email and texting is generally sufficient but sometimes an instant messaging service is more convenient. I was also able to help a little bit with the requirements document earlier in the week. Going forward, I need to go over the paper that Nathan linked above in order to gain a better understanding of how Oracle 12c sets up execution plans when it receives queries. Knowing this will aid in developing the toolkit that we need to create in order to measure performance of queries.

***

**James:**

