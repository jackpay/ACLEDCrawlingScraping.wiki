## The CrawlerPollingManager is an instance of IndependentCrawlerPollingManager which monitors crawler jobs running on a JQM instance and restarts those that have completed. 

This program also allows for the killing of all running jobs on the queue. 

The main classes for the CrawlerPollingManager can be found in the project `blah`. 

This is a service that once begun will periodically poll (based on user param or a default of 2hrs) the JQM queue and restart those which have completed.

The main parameters for the CrawlerPollingManager are as follows:


 