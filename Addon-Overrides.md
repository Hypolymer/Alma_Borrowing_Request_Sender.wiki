There are Addon overrides that you can perform by adding notes to the transaction:

1.  **Print Override**
* If you have selected _PreferElectronicOverPrintForHoldRequests = true_ in your Addon configuration, you can make it so that the Addon will select a print item before it selects an electronic item by adding a note to your transaction.  The note needs to be:  **print override**
2.  **Electronic Override**
* If you have selected _PreferElectronicOverPrintForHoldRequests = false_ in your Addon configuration, you can make it so that the Addon will select an electronic item before it selects a print item by adding a note to your transaction.  The note needs to be:  **electronic override**
3.  **Allow Duplicate Hold Request**
* If your patron has a hold request in place already, and you want to allow the Addon to place a duplicate hold request (either because the original request has been recalled, or their current copy can't be renewed), you can add a note to the transaction to allow for the duplicate request.  The note needs to be:  **allow duplicate hold request**
4.  **Allow Duplicate Loan Request**
* If your patron has a loan request in place already, and you want to allow the Addon to place a duplicate borrowing request (either because the original request has been recalled, or their current copy can't be renewed), you can add a note to the transaction to allow for the duplicate request.  The note needs to be:  **allow duplicate loan request**

The notes are not case sensitive.  The Addon will automatically take the note that matches the text and it will convert the note to all lowercase.