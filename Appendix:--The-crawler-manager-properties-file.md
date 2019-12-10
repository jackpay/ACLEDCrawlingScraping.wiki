This file is predominantly used to store the crawler polling manager configuration. 
An example of this file, named `crawlmanager.properties` can be found in this project. 

The three main properties of this file are as follows:

com.enioka.jqm.ws.url - The server url and port to communicate with JQM.
casm.jqm.polling.job.restart - Whether or not to attempt a restart of JQM jobs which fail. 
casm.jqm.polling.time - The time, in seconds, to wait before polling the queue again.
