There are Addon overrides that you can perform by adding notes to the transaction:

1. **Bypass Excluded Locations**
* If you would like to bypass the excluded locations listed in the [excluded_locations.txt](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/blob/main/excluded_locations.txt) file and be able to place a hold request for the item in the transaction, you can enter a bypass note to your transaction.  The note needs to be:  **bypass**
2.  **Print Override**
* If you have selected _PreferElectronicOverPrintForHoldRequests = true_ in your Addon configuration, you can make it so that the Addon will select a print item before it selects an electronic item by adding a note to your transaction.  The note needs to be:  **print override**
3.  **Electronic Override**
* If you have selected _PreferElectronicOverPrintForHoldRequests = false_ in your Addon configuration, you can make it so that the Addon will select an electronic item before it selects a print item by adding a note to your transaction.  The note needs to be:  **electronic override**
4.  **Allow Duplicate Hold Request**
* If your patron has a hold request in place already, and you want to allow the Addon to place a duplicate hold request (either because the original request has been recalled, or their current copy can't be renewed), you can add a note to the transaction to allow for the duplicate request.  The note needs to be:  **allow duplicate hold request**
5.  **Allow Duplicate Loan Request**
* If your patron has a loan request in place already, and you want to allow the Addon to place a duplicate borrowing request (either because the original request has been recalled, or their current copy can't be renewed), you can add a note to the transaction to allow for the duplicate request.  The note needs to be:  **allow duplicate loan request**

The notes are not case sensitive.  The Addon will automatically take the note that matches the text and it will convert the note to all lowercase.

## Details about identifying duplicate requests

The Addon will attempt to identify duplicate requests using two different methods:
1. The Addon will try to match the MMSID of the requested item in ILLiad against the user's holds and loans by using the Alma Users API.  The MMSID for the request was gathered during the initial stage of the build_hold_request function when the Addon performed an SRU Lookup using the ISBN or OCLC number from the transaction (ISBN preferred).  If the MMSID matches the user's current holds or loans, the request will be marked as a duplicate request and will require an override note (above) in order to send a hold request or loan (borrowing) request to Alma.
2.  The Addon will try to match the ILLiad LoanTitle field of the transaction to the user's holds and loans returned by the Alma Users API.  The Addon will perform the following actions to identify a matching title:
* Gather LoanTitle value from ILLiad transaction, and remove all punctuation and convert title to lowercase
* Send a Users Loans API call to gather current Loans (or Users Requests API  call to gather current Holds/Requests)
* For all titles returned by the API call, the Addon will clean the titles by removing all punctuation and converting the titles to lowercase
* Each cleaned title from the API calls will be compared against the cleaned LoanTitle value from the ILLiad transaction
* If there is a match, the Addon will identify the ILLiad transaction as a duplicate request
* Staff can place a duplicate hold by using the note **allow duplicate hold request** or duplicate loan by using the note **allow duplicate loan request**