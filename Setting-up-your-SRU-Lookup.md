# How to enable Alma SRU (Search/Retrieval via URL) Lookup


### Go to Config > General > External Systems > Integration Profiles > Add Integration Profile

<img width="851" alt="image" src="https://github.com/user-attachments/assets/76f6c0cc-ef4f-44b1-8b18-dc5cadc464c4">

  
  
### Give the Integration Profile a Code and a Name

<img width="1101" alt="image" src="https://github.com/user-attachments/assets/5547b41c-9243-4d34-8eb8-0f008caa878c">

  
  
### Set your configuration for the SRU under ‘Actions’

Once your SRU Lookup is setup, you can test your SRU Lookup by clicking on the 'Test SRU' link under Bibliographic Options.  

<img width="906" alt="image" src="https://github.com/user-attachments/assets/b9e1252b-fdb5-4cf5-ae82-9ce782d7e8b2">


### Setting up your SRU Username and Password

Within the Addon, there is a configuration for 'SRU_Lookup_Username' and 'SRU_Lookup_Password'.  If these values are blank, the Addon will assume that you do not use a username and password to perform an SRU Lookup.  If you put values within the 'SRU_Lookup_Username' and 'SRU_Lookup_Password' configuration fields, the Addon will use these as part of the WebClient headers within the request.  SRU Lookups with username and password use a Basic authentication type with Base64 encoding.
 
  
  
