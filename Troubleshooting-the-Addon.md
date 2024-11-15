# Enabling Ultimate Debug

Within the configuration settings of the Addon, there is a configuration called "UltimateDebug".  When this setting is set to <b>true</b>, the Addon will leave detailed notes in the transaction about:
* The Alma API Hold Message encoded in XML
* The Alma API URL for the Hold Message


# Viewing ILLiad Server Addon Errors

Some errors will be stored in the notes of the ILLiad transaction, while other errors will need to be retrieved from an ILLiad log file.  In order to view any errors for this Server Addon from the error log, you will need to have access to your ILLiad server.

The error log containing the Server Addon errors is stored in this file:

C:\illiad\Logs\SystemManager.log

This is a rolling log file that stores the log history across five separate .log files.  If you need to look at somewhat older System Manager logs, you can open any of these five .log files, with SystemManager.5.log being the oldest of the set:

* SystemManager.1.log
* SystemManager.2.log
* SystemManager.3.log
* SystemManager.4.log
* SystemManager.5.log

