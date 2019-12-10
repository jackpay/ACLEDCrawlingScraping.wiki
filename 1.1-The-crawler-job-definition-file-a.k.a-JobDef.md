### Creating and using the JobDef

Any task or program run in JQM needs a job definition. 
An example of this file can be found in `blah`. 
The key properties that must be set in this file are as follows:

java = This is an absolute path to the program that is run by this job. 
In the example `blah` when this Job is posted to JQM the program `flimflam` is run.  

name = The application name is the identifier used to communicate what program should be run by a job request. 
For example, for a program to run the program specified in the example JobDef `blah` give in this project, it would post a Job Request for application named `blahblah`. 

### Submitting JobDef and program parameters 

The remaining parameters can be set in this JobDef, but can also be submitted programmatically when the Job Request is made. Which method is chosen depends on the task. 
For example, the example JobDef given in this project specifies the majority of parameters needed by a crawler instance. In does not however include the seed url, which is supplied when the program is called. 
This allows for uniform submission of multiple crawlers and a reduction in the number of parameters needing to be supplied each time a crawler is submitted.  

### JQM documentation
For more information refer to the JQM documentation found here https://jqm.readthedocs.io/en/jqm-all-2.1.0/.



