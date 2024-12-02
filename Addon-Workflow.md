The Alma Borrowing Request Sending Addon performs on Borrowing Loan transactions within the queue specified stored in the value for "Settings.ItemSearchQueue" in the Addon configuration. The Addon performs these steps in the following order:
1. Runs rerun_checker function
* If the Addon has not run on the TN before, it will leave a note
* If the function finds a note that it ran on the TN before, it will not continue to run, and it will leave a note like 'The ALMA BORROWING REQUEST SENDER Addon: " .. Settings.AddonWorkerName .. " ran on this transaction'
* To have the Addon run on the TN again, please remove the note.
2. The Addon will determine whether or not you allow for duplicate requests
* To allow for duplicate hold requests, add the note '[allow duplicate hold request](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Addon-Overrides)' to the TN.  If the note is present on the TN, the Addon will adjust the URL for sending the Hold request
* To allow for duplicate loan requests, add the note '[allow duplicate loan request](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Addon-Overrides)' to the TN.  If the note is present on the TN, the Addon will adjust the URL for sending the Loan (Borrowing) request
3. The Addon will check to see if you have any PIDs stored in the field specified for 'ILLiad_Field_to_Store_PIDs'
* If you have PIDs stored in ILLiad_Field_to_Store_PIDs, the Addon will attempt to [send Hold requests for those PID(s)](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Sending-Requests-using-PIDs)
4. The Addon will determine whether or not there is a [valid ISBN](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Validating-an-ISBN) in the ISBN field of the TN
* If there is a value in the ISBN field that is not valid, the Addon will attempt to extract a valid ISBN, revalidate the extracted ISBN, overwrite the ISBN field, and leave a note in the TN about the ISBN overwrite containing the original ISBN value
5. The Addon will attempt to send a Hold Request
* The Addon will use the ISBN or OCLC Number to perform an [SRU Lookup](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Setting-up-your-SRU-Lookup#two-methods-for-creating-an-sru-lookup) to retrieve the MMSID of the item, with preference over the ISBN
* The Addon will attempt to find the print item first, unless the configuration setting PreferElectronicOverPrintForHoldRequests has been set to <b>true</b>
* If the Addon fails to send a hold request, errors will be reported in the notes, and if the configuration for EnableSendingBorrowingRequests is set to true, the Addon will attempt to send a Borrowing request through the Alma Users API
6. The Addon will attempt to send a Borrowing request
* The Addon will use the sublibraries.txt document to perform a crosswalk between the user's NVTGC and the Alma Institution code
* The Addon will collect bibliographic information to include in the XML to send to the Alma Users API

More details to come

