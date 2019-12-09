#### This uses the CrawlerSubmissionService to submit a potentially large number of seed urls to crawl using JQM
This is achieved by running the CrawlerSubmissionService java program.
To run this program navigate to the `m52BLAHJ` jar with the necessary input parameters.

The parameters required to submit seeds to JQM are as follows.

### Parameter 1: The seeds to be crawled.
#### Preparing the seed urls for submission. 
The process expects a json file containing at minimum a collection of seed urls, with potentially any desired metadata.
An example of what form this json file should take can be found in the file 'seed.json'

### Parameter 2: The crawler manager properties file.
This file contains the properties used to configure JQM. 
An example of this file can be found in `crawlmanager.properties`. 
The most important parameter for the submission service is the property `jqm url` which represents the url and port used to send job requests to JQM. 
 