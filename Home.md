# Welcome to the Alma Borrowing Request Sender Installation Wiki!

**Learn about the ILLiad Addon Workflow**
- [Alma Borrowing Request Sender Workflow](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Addon-Workflow)

**Setup Preliminary Tasks**

- [Setting up your SRU Lookup in Alma](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Setting-up-your-SRU-Lookup)
- [Get Your Alma BIBs Key](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Getting-your-Alma-Bibs-API-Key)
- [Get Your Alma Users API Key](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Getting-your-Alma-Users-API-Key)

**Addon Installation**

- Download the Server Addon [zip folder](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/archive/refs/heads/main.zip)
- Update the ([sublibraries.txt](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/blob/main/sublibraries.txt)) file to create your patrons' NVTGC and Alma code crosswalk (you can list multiple NVTGCs/Alma Codes if you have multiple sites)
- Install the Server Addon through the ILLiad Customization Manager
- Update the Server Addon's configuration values through the Customization Manager (this can also be done directly in the [config.xml](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/blob/main/config.xml) file)

**Further Addon Configuration**

- Exclude specific library locations for holds through the [excluded_locations.txt](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/blob/main/excluded_locations.txt) file
- Route to specific queues for particular Alma API errors through the [error_routing.txt](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/blob/main/error_routing.txt) file
- Route to specific queues for particular process_type values that come back from the BIBs API Lookup through the [process_type_router.txt](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/blob/main/process_type_router.txt) file

**Troubleshooting Tips**

- [Troubleshooting the Addon](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Troubleshooting-the-Addon) GitHub wiki page
- [[Alma Users API > Create User Request](https://developers.exlibrisgroup.com/alma/apis/docs/users/UE9TVCAvYWxtYXdzL3YxL3VzZXJzL3t1c2VyX2lkfS9yZXF1ZXN0cw==/) errors from Ex Libris
- [[Alma Users API > Create User Request for Resource Sharing](https://developers.exlibrisgroup.com/alma/apis/docs/users/UE9TVCAvYWxtYXdzL3YxL3VzZXJzL3t1c2VyX2lkfS9yZXNvdXJjZS1zaGFyaW5nLXJlcXVlc3Rz/) errors from Ex Libris

**Questions**

Please reach out to us if you have any questions about the Addon!

* Bill Jones (SUNY Geneseo) [jonesw@geneseo.edu](mailto:jonesw@geneseo.edu)
* Tim Jackson (SUNY Libraries Shared Services) [Timothy.Jackson@suny.edu](mailto:Timothy.Jackson@suny.edu)
* Angela Persico (University at Albany) [apersico@albany.edu](mailto:apersico@albany.edu)