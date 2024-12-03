## Get your Alma Users API key!

Contact your Alma systems administrator and ask them to provide you with an Alma Users API key with READ and WRITE access.  For more information on setting up Alma API Keys, please see this Ex Libris documentation:

https://developers.exlibrisgroup.com/alma/apis/#defining

For more information about the Alma Users API, please visit:

https://developers.exlibrisgroup.com/alma/apis/users/

## Uses of Alma Users API

The Alma Users API is used by this Addon for the following:
* Checking current User Loans
* Checking current User Holds
* Submitting a Borrowing Request in Alma
* Submitting a Hold Request in Alma



## Making an Alma Users API Call

In order to gather a user's current holds and loans, the Alma Users API works by connecting to the Users API URL using specific data in the URL.  In order to submit a hold request, the Alma Users API uses the Create User Request call URL and sends a small XML package.  To submit a borrowing request, the Alma Users API uses the Create User Request for Resource Sharing call URL and sends a detailed XML package.  Each distinct Users API call uses a different URL structure and XML package, with additional options.  Please refer to the Ex Libris [Users and Fulfillment](https://developers.exlibrisgroup.com/alma/apis/users/) API documentation.

### Submitting an Alma Hold Request (Alma Users API > Create User Request):

Alma Users API URL for Hold Request:

`local alma_url = Settings.Alma_Base_URL .. '/users/' .. user .. '/requests?user_id_type=all_unique&mms_id=' .. MMSID .. '&allow_same_request=false&apikey=' .. Settings.Alma_Users_API_Key;`

Alma Users API XML for Hold Request:

`hold_message = '<?xml version="1.0" encoding="ISO-8859-1"?><user_request><request_type>HOLD</request_type><pickup_location_type>' .. pickup_location_type .. '</pickup_location_type><pickup_location_library>' .. pickup_location_library .. '</pickup_location_library><pickup_location_institution>' .. Settings.Alma_Institution_Code .. '</pickup_location_institution><comment>' .. note_for_alma .. '</comment></user_request>';`

### Submitting an Alma Borrowing Request (Alma Users API > Create User Request for Resource Sharing):

Alma Users API URL for Borrowing Request:

`local alma_url = Settings.Alma_Base_URL .. '/users/' .. user .. '/resource-sharing-requests?user_id_type=all_unique&override_blocks=true&apikey=' .. Settings.Alma_Users_API_Key;`

Alma Users API XML for Borrowing Request:
```
        local ml = '<?xml version="1.0" encoding="ISO-8859-1"?><user_resource_sharing_request>';
	ml = ml .. '<format desc="string">';
	ml = ml .. '<xml_value>PHYSICAL</xml_value>';
	ml = ml .. '</format>';
	ml = ml .. '<pickup_location_type>' .. pickup_location_type .. '</pickup_location_type>';
	ml = ml .. '<pickup_location desc="string">';
	ml = ml .. '<xml_value>' .. pickup_location_library .. '</xml_value>';
	ml = ml .. '</pickup_location>';
	ml = ml .. '<citation_type desc="string">';
	ml = ml .. '<xml_value>BK</xml_value>';
	ml = ml .. '</citation_type>';
	if usernotes == "" then
	ml = ml .. '<note>Request created from ILLiad TN: ' .. transactionNumber_int .. '</note>';
	end
	if usernotes ~= "" then 
	ml = ml .. '<note>Request created from ILLiad TN: ' .. transactionNumber_int .. '. Note from Patron: ' .. usernotes .. '</note>';
	end
	if loan_title ~= nil then
	loan_title = cleanup_field(loan_title);
	ml = ml .. '<title>' .. loan_title .. '</title>';
	end
	if isbn ~= nil then
	ml = ml .. '<isbn>' .. isbn .. '</isbn>';
	end
	if loan_author ~= nil then
	loan_author = cleanup_field(loan_author);
	ml = ml .. '<author>' .. loan_author .. '</author>';
	end
	if loan_date ~= nil then
	ml = ml .. '<year>' .. loan_date .. '</year>';
	end
	if loan_publisher ~= nil then
	loan_publisher = cleanup_field(loan_publisher);
	ml = ml .. '<publisher>' .. loan_publisher .. '</publisher>';
	end
	if loan_place ~= nil then
	loan_place = cleanup_field(loan_place);
	ml = ml .. '<place_of_publication>' .. loan_place .. '</place_of_publication>';
	end
	if loan_edition ~= nil then
	ml = ml .. '<edition>' .. loan_edition .. '</edition>';
	end
	ml = ml .. '<call_number>Imported from ILLiad</call_number>';	
	if oclc_number ~= nil then
	ml = ml .. '<oclc_number>' .. oclc_number .. '</oclc_number>';
	end
	ml = ml .. '</user_resource_sharing_request>';
```


### Retrieving User's Holds and Loans:

Alma Users API URL for Holds (Alma Users API > Retrieve User Requests):

`local user_holds_url = Settings.Alma_Base_URL .. '/users/' .. user .. '/requests?request_type=HOLD&user_id_type=all_unique&limit=50&offset=0&status=active&apikey=' .. Settings.Alma_Users_API_Key;`

Alma Users API URL for Loans (Alma Users API > Retrieve User Loans):

`local user_loans_url = Settings.Alma_Base_URL .. '/users/' .. user .. '/loans?user_id_type=all_unique&limit=10&offset=0&order_by=id&direction=ASC&loan_status=Active&apikey=' .. Settings.Alma_Users_API_Key;`