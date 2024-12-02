## Two Methods for Creating an SRU Lookup

[SRU](http://www.loc.gov/standards/sru) (Search/Retrieve via URL) is a standard search protocol for Internet search queries, utilizing CQL (Contextual Query Language, previously known as Common Query Language) and standard query syntax for representing queries. In the context of libraries, SRU is mainly used for search and retrieval of bibliographic records from the catalog.

This Addon uses either the ISBN or OCLC Number to create an SRU Lookup.  Below are two URL examples for both methods.

### ISBN for SRU Lookup

`sru_url = Settings.Full_Alma_URL .. "/view/sru/" .. Settings.Alma_Institution_Code .. "?version=1.2&operation=searchRetrieve&recordSchema=marcxml&query=alma.isbn=" .. isbn .. "&maximumRecords=3";`

### OCLC Number for SRU Lookup

`sru_url = Settings.Full_Alma_URL .. "/view/sru/" .. Settings.Alma_Institution_Code .. "?version=1.2&operation=searchRetrieve&recordSchema=marcxml&query=alma.oclc_control_number_035_a=" .. oclc_number .. "&maximumRecords=3";`

For information on setting up your SRU Connection at your institituion, please visit the wiki page [Setting up your SRU Lookup](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Setting-up-your-SRU-Lookup)