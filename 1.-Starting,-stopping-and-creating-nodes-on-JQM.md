The script `acled-crawler-restart.sh` is used to start, stop and create multiple nodes/engines in JQM.

NB: Configuring and mapping these nodes to queues etc.. is done within the JQM admin console.

This is simply a convenience script for managing multiple nodes which share a purpose (e.g. multiple crawler nodes and/or multiple scraper nodes). 

The parameters for this script are as follows:
1. The number of nodes 
2. The name of the node - e.g. 'crawler' or 'scraper'
3. The action - [start|stop|restart|createnode] 

   