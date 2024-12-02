This Addon can send item level requests by submitting PIDs to Alma using the Users Requests API.

In order to send hold requests using PIDs, you will need to designate an ILLiad field to store PID values by setting the configuration value for **ILLiad_Field_to_Store_PIDs**.  This ILLiad field can store multiple PID values and use them to place multiple hold requests in Alma from a single ILLiad transaction.

Once you find the Alma PIDs that you would like to use in your ILLiad request to send to Alma, copy and paste those PID values into the ILLiad_Field_to_Store_PIDs configurable field, separated by a space for each value.

The Addon will check to see if there are any PID values stored in the ILLiad_Field_to_Store_PIDs field prior to performing any other hold or loan request functions.  If there are values stored in the PID field, the Addon will only attempt to place holds using the PID values and it will not attempt to place a hold request or a loan request using any other transaction data.

For each PID stored in the transaction, the Addon will send each PID to the Users Requests API using the Addon's build_hold_request_sender_for_pid function.  If a PID fails during the API call to place the request in Alma, the ILLiad transaction will be routed to the ItemFailHoldRequestQueue failure queue and a note will be left in the transaction noting which PIDs failed.

The build_hold_request_sender_for_pid function performs the following for each PID copied to the ILLiad_Field_to_Store_PIDs field:
1. Gathers the username from the GetUserName function using the FieldtoUseForUserNameFromUsersTable configuration value
2. Determines the Pick Up Location Library, Pick Up Location Institution, and Pick Up Location Type from the sublibraries.txt crosswalk
3. Assembles an XML message for the Users Requests API call with the following pattern:  

`local note_for_alma = "Request " .. i .. " of " .. x .. " from ILLiad TN: " .. transactionNumber_int .. " for RequestType: " .. ILLiad_Request_Type;`  

`local hold_message = '<?xml version="1.0" encoding="ISO-8859-1"?><user_request><request_type>HOLD</request_type><pickup_location_type>' .. pickup_location_type .. '</pickup_location_type><pickup_location_library>' .. pickup_location_library .. '</pickup_location_library><pickup_location_institution>' .. Settings.Alma_Institution_Code .. '</pickup_location_institution><comment>' .. note_for_alma .. '</comment></user_request>';`

4.  Assembles a URL for connecting to the Users Requests API:

`local alma_url = Settings.Alma_Base_URL .. '/users/' .. user .. '/requests?user_id_type=all_unique&item_pid=' .. single_pid .. '&allow_same_request=false&apikey=' .. Settings.Alma_Users_API_Key;`

5. If there is an error with any of the PIDs copied to the ILLiad transaction, the Addon will insert a note into the transaction with the failed PID numbers and route the transaction to the ItemFailHoldRequestQueue queue.
