# Updating the JEF configuration with new crawl indexes

`build_jef_config.py`
This is used to update the JEF crawler monitoring with newly created crawler indexes. This is a required step as JEF does not do this automatically and cannot be configured with multiple indexes at once within its admin console. 

The steps need update JEF with new crawl indexes

**** 1. Stop any existing running instance of JEF:
Stop whichever process which ran the JEF script `jef-monitor.sh`.

**** 2. Update the JEF config:
Run the script `build_jef_config.py` with the parameters:
1. The path to original or template configuration file `jefconfig.xml`
* This can be found in `<JEF_ROOT>/conf'
2. The path where all crawl databases to be monitored are stored