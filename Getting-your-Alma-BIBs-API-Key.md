## Get your Alma BIBs API key!

Contact your Alma systems administrator and ask them to provide you with an Alma BIBs API key with READ-ONLY access.  For more information on setting up Alma API Keys, please see this Ex Libris documentation:

https://developers.exlibrisgroup.com/alma/apis/#defining

For more information about the Alma BIBs API, please visit:

https://developers.exlibrisgroup.com/alma/apis/bibs/

## Uses of Alma BIBs API

The Alma BIBs API is used by this Addon for the following:
* Checking Item Process Type for status (and matching status for [process_type_router.txt](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/blob/main/process_type_router.txt)
* Gathering Item Description field for single items belonging to a multivolume set

## Making an Alma BIBs API Call

The Alma BIBs API works by connecting to the BIBs API URL and retrieving XML.

Sample URL:

`local bibs_url = Settings.Alma_Base_URL .. "/bibs/" .. MMSID .. "/holdings/ALL/items?limit=10&offset=0&order_by=none&direction=desc&view=brief&apikey=" .. Settings.Alma_Bibs_API_Key;`




