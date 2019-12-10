# Updating the JEF configuration with new crawl indexes


### Prerequisites
To update the JEF crawler monitor an instance needs to be installed on the host server. 
Instructions on how to do this can be found here https://www.norconex.com/jef/monitor/.

### Updating the JEF monitor with new crawl databases.
The file `build_jef_config.py`, provided in this project, can be used to list all existing instances of crawl indexes within a directory and update the JEF configuration file with their location. 

This process is a required step as JEF does not do this automatically and cannot be configured with multiple indexes at once within its admin console. 

The steps needed to update JEF with new crawl indexes are as follows.

#### 1. Stop any existing running instance of JEF:
Stop whichever process ran the JEF script `jef-monitor.sh`.

#### 2. Update the JEF config:
Run the script `build_jef_config.py` with the parameters:
1. The path to original or template configuration file `jefconfig.xml`
* This can be found in `<JEF_ROOT>/conf'
2. The path where all crawl databases to be monitored are stored

#### 3. Restart JEF:
Restart JEF using `jef-monitor.sh`.