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

# Alma Users API - Create User Request Call Errors:

401890 - 'User with identifier X of type Y was not found.'

401129 - 'No items can fulfill the submitted request.'

401895 - 'Pickup circulation desk with code X and library code Y was not found.'

401136 - 'Failed to save the request: Patron has active request for selected item.'

60308 - 'Delivery to personal address is not supported.'

60309 - 'User does not have address for personal delivery.'

60310 - 'Delivery is not supported for this type of personal address.'

60324 - 'Fulfillment network is not configured.'

60325 - 'Fulfillment network institution is not valid.'

60326 - 'Fulfillment network pickup library or pickup circulation desk is not valid.'

60327 - 'Fulfillment network pickup library or pickup circulation desk is required.'

401684 - 'Search for request physical item failed.'

60328 - 'Item for request was not found.'

60330 - 'Invalid partial digitization volume or issue.'

60331 - 'Failed to create request.'

401652 - 'General Error: An error has occurred while processing the request.'

60340 - 'The request is API Restricted by library.'

60258 - 'The API Restricted profile is not valid.'

# Alma Users API - Create User Request for Resource Sharing Call Errors:

401890 - 'User with identifier X of type Y was not found.'

401604 - 'Warning: The institutional inventory has services for the requested title.'

401652 - 'General Error: An error has occurred while processing the request.'

402039 - 'Could not create request, default item location is not defined for the resource sharing library'

401768 - 'Patron is not affiliated with a resource sharing library'

402362 - 'Failed to save the request: Patron has duplicate request'

401607 - 'Resource sharing library (owner) is missing'

401608 - 'The given resource sharing library (owner) is not defined in the patron record'

60340 - 'The request is API Restricted by library.'

60258 - 'The API Restricted profile is not valid.'
