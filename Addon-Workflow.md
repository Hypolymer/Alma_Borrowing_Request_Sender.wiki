The [Alma Borrowing Request Sender](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender) ILLiad Server Addon performs on Borrowing Loan transactions within the queue name specified in the value for "Settings.ItemSearchQueue" in the Addon configuration. The Server Addon performs these steps in the following order:
### 1. The Addon runs the rerun_checker function
* If the Addon has not run on the TN before, it will leave a note like 'The ALMA BORROWING REQUEST SENDER Addon: " .. Settings.AddonWorkerName .. " ran on this transaction'
* If the function finds a note that it ran on the TN before, it will not continue to run, and it will leave a note like "ERROR: The ALMA BORROWING REQUEST SENDER Addon: " .. Settings.AddonWorkerName .. " already ran on this transaction and it has been sitting in the " .. Settings.ItemSearchQueue .. " processing queue. The TN is being routed to " .. Settings.ItemFailHoldRequestQueue .. ". Please remove the note that says 'The ALMA BORROWING REQUEST SENDER Addon: " .. Settings.AddonWorkerName .. " ran on this transaction.' and re-route the TN to the " .. Settings.ItemSearchQueue .. " queue in order to reprocess the TN."
* To have the Addon run on the TN again, please remove the note that says 'The ALMA BORROWING REQUEST SENDER Addon: " .. Settings.AddonWorkerName .. " ran on this transaction'
### 2. The Addon will determine whether or not you allow for duplicate requests
* To allow for duplicate hold requests, add the note '[allow duplicate hold request](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Addon-Overrides)' to the TN.  If the note is present on the TN, the Addon will adjust the URL for sending the Hold request.
* To allow for duplicate loan requests, add the note '[allow duplicate loan request](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Addon-Overrides)' to the TN.  If the note is present on the TN, the Addon will adjust the URL for sending the Loan (Borrowing) request.
### 3. The Addon will check to see if you have any PIDs stored in the field specified for 'ILLiad_Field_to_Store_PIDs'
* If you have PIDs stored in ILLiad_Field_to_Store_PIDs, the Addon will attempt to [send Hold requests for those PID(s)](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Sending-Requests-using-PIDs).
### 4. The Addon will determine whether or not there is a [valid ISBN](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Validating-an-ISBN) in the ISBN field of the transaction
* If there is a value in the ISBN field that is not valid, the Addon will attempt to extract a valid ISBN, revalidate the extracted ISBN, overwrite the ISBN field, and leave a note in the TN about the ISBN overwrite containing the original ISBN value.
### 5. The Addon will attempt to send a Hold Request (if EnableSendingHoldRequests is set to **true**)
* The Addon will use the ISBN or OCLC Number to perform an [SRU Lookup](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Setting-up-your-SRU-Lookup#two-methods-for-creating-an-sru-lookup) to retrieve the MMSID of the item, with preference over the ISBN.
* From the SRU Lookup return, the Addon will analyze the AVA tag (for print) or the AVE tag (for electronic) and look at the following XML fields:
```
<subfield code="0"> -- for MMSID
<subfield code="e"> -- for Availability
<subfield code="c"> -- for Location
```
* The Addon will analyze the user's current holds (Using the Alma Users API - [Retrieve User Requests](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Getting-your-Alma-Users-API-Key#retrieving-users-holds-and-loans) call) and current loans (Using the Alma Users API - [Retrieve User Loans](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Getting-your-Alma-Users-API-Key#retrieving-users-holds-and-loans) call) to see if they have an active duplicate MMSID, and to see if they have an active duplicate title.
* To allow for duplicate hold requests, add the note '[allow duplicate hold request](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Addon-Overrides)' to the TN.  If the note is present on the TN, the Addon will adjust the URL for sending the Hold request to Alma.
* The Addon will gather the Location from the SRU Lookup and check to see if the Location is on the [excluded_locations.txt](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/blob/main/excluded_locations.txt) file, and if there is a 'bypass' note in the transaction to bypass excluded locations.  If you would like to bypass the excluded locations list, add the note [bypass](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Addon-Overrides) to the ILLiad transaction
* From the SRU Lookup, the Addon will attempt to find the print item first, unless the configuration setting PreferElectronicOverPrintForHoldRequests has been set to <b>true</b>.
* For individual transactions, you can override the configuration PreferElectronicOverPrintForHoldRequests = true by adding the note [print override](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Addon-Overrides) to the ILLiad TN notes to have the Addon prefer Print over Electronic.  You can override the configuration PreferElectronicOverPrintForHoldRequests = false by adding the note [electronic override](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Addon-Overrides) to the ILLiad TN notes to have the Addon prefer Electronic over Print.
* If the item is available and in a location permitting holds, the Addon will attempt to send a hold request using the [Alma Users API > Create User Request](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Getting-your-Alma-Users-API-Key#submitting-an-alma-hold-request-alma-users-api--create-user-request) call.
* The Addon will use the [sublibraries.txt](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/blob/main/sublibraries.txt) document to perform a crosswalk between the user's NVTGC and the Alma Institution code.
* If the Addon successfully places a hold request in Alma, the ILLiad transaction will be routed to the configurable ItemSuccessHoldRequestQueue queue.
* If the Addon fails to send a hold request, Addon errors and [API errors](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Troubleshooting-the-Addon#alma-users-api---create-user-request-call-errors) will be reported in the ILLiad TN notes.  If the configuration for EnableSendingBorrowingRequests is set to true, the Addon will attempt to send a Borrowing request through the Alma Users API - [Create User Request for Resource Sharing](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Getting-your-Alma-Users-API-Key#submitting-an-alma-borrowing-request-alma-users-api--create-user-request-for-resource-sharing) call.
* If the Addon is has EnableSendingBorrowingRequests set to false, the Addon will route the transaction to the configurable ItemFailHoldRequestQueue queue.
### 6. Handing hold requests for items that are electronically available
* If the requested item is available as an electronic eBook, the Addon will assemble a URL for the item and paste that URL into the configurable field for ILLiadFieldforElectronicItemURL.
* The URL will point the user to the electronic record in your Primo instance, using the following pattern:

`Settings.PrimoPermalinkPrefix + MMSID`

`Example URL:`  [https://glocat.geneseo.edu/permalink/01SUNY_GEN/1q0kkbr/alma995352970804833](https://glocat.geneseo.edu/permalink/01SUNY_GEN/1q0kkbr/alma995352970804833)

* If the Addon is successful in creating a URL to send to the user, the Addon will route the transaction to the configurable queue ElectronicItemSuccessQueue.
* An ILLiad Email Routing Rule can be set up to monitor that configurable ElectronicItemSuccessQueue queue and notify the user immediately
### 7. Handling hold requests for Multivolume items
* If the Alma hold request using the [Alma Users API > Create User Request](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Getting-your-Alma-Users-API-Key#submitting-an-alma-hold-request-alma-users-api--create-user-request) call returns the error codes 401122 or 4018992, this means that the XML message sent with the API call did not include a description tag, and the Addon will perform a [BIBs API](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Getting-your-Alma-BIBs-API-Key#making-an-alma-bibs-api-call) call to gather a description tag value if only one item with a description tag is available.
* The Addon will recreate the XML chunk to include the gathered description tag value, and the Addon will attempt to resend the hold request using [Alma Users API > Create User Request](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Getting-your-Alma-Users-API-Key#submitting-an-alma-hold-request-alma-users-api--create-user-request) call.
* If the Addon fails to send a hold request, Addon errors and [API errors](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Troubleshooting-the-Addon#alma-users-api---create-user-request-for-resource-sharing-call-errors) will be reported in the notes.
* If there is more than one item with a description tag value, the Addon will route the ILLiad transaction to the configured MultiVolumeRewiewQueue queue.
### 8. The Addon will attempt to send a Borrowing request (if EnableSendingBorrowingRequests is set to **true**)
* The Addon will use the [sublibraries.txt](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/blob/main/sublibraries.txt) document to perform a crosswalk between the user's NVTGC and the Alma Institution code.
* The Addon will collect bibliographic information from the ILLiad transaction to include in the [XML](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Getting-your-Alma-Users-API-Key#submitting-an-alma-borrowing-request-alma-users-api--create-user-request-for-resource-sharing) to send to the Alma Users API, including:
```
LoanTitle
ISSN
LoanAuthor
LoanDate
LoanPublisher
LoanPlace
LoanEdition
ESPNumber
```
* The Addon will analyze the user's current holds (Using the Alma Users API - [Retrieve User Requests](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Getting-your-Alma-Users-API-Key#retrieving-users-holds-and-loans) call) and current loans (Using the Alma Users API - [Retrieve User Loans](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Getting-your-Alma-Users-API-Key#retrieving-users-holds-and-loans) call) to see if they have an active duplicate MMSID, and to see if they have an active duplicate title.
* To allow for duplicate loan requests, add the note '[allow duplicate loan request](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Addon-Overrides)' to the TN.  If the note is present on the TN, the Addon will adjust the URL for sending the Loan (Borrowing) request to Alma.
* The Addon will attempt to send a borrowing request to Alma using the [Alma Users API > Create User Request for Resource Sharing](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Getting-your-Alma-Users-API-Key#submitting-an-alma-borrowing-request-alma-users-api--create-user-request-for-resource-sharing) call.
* If the Addon fails to send a borrowing request to Alma, Addon errors and [API errors](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Troubleshooting-the-Addon#alma-users-api---create-user-request-for-resource-sharing-call-errors) will be reported in the ILLiad TN notes and the ILLiad transaction will be routed to the configurable ItemFailQueue queue.