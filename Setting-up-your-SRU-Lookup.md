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

Base64 encoding is accomplished by using this lua code:

```
-- https://devforum.roblox.com/t/base64-encoding-and-decoding-in-lua/1719860

function to_base64(data)  
    local b = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/'  
    return ((data:gsub('.', function(x)  
        local r,b='',x:byte()  
        for i=8,1,-1 do r=r..(b%2^i-b%2^(i-1)>0 and '1' or '0') end  
        return r;  
    end)..'0000'):gsub('%d%d%d?%d?%d?%d?', function(x)  
        if (#x < 6) then return '' end  
        local c=0  
        for i=1,6 do c=c+(x:sub(i,i)=='1' and 2^(6-i) or 0) end  
        return b:sub(c+1,c+1)  
    end)..({ '', '==', '=' })[#data%3+1])  
end
```
## Two Methods for Creating an SRU Lookup

[SRU](http://www.loc.gov/standards/sru) (Search/Retrieve via URL) is a standard search protocol for Internet search queries, utilizing CQL (Contextual Query Language, previously known as Common Query Language) and standard query syntax for representing queries. In the context of libraries, SRU is mainly used for search and retrieval of bibliographic records from the catalog.

This Addon uses either the ISBN or OCLC Number to create an SRU Lookup.  Below are two URL examples for both methods.

### ISBN for SRU Lookup

`sru_url = Settings.Full_Alma_URL .. "/view/sru/" .. Settings.Alma_Institution_Code .. "?version=1.2&operation=searchRetrieve&recordSchema=marcxml&query=alma.isbn=" .. isbn .. "&maximumRecords=3";`

### OCLC Number for SRU Lookup

`sru_url = Settings.Full_Alma_URL .. "/view/sru/" .. Settings.Alma_Institution_Code .. "?version=1.2&operation=searchRetrieve&recordSchema=marcxml&query=alma.oclc_control_number_035_a=" .. oclc_number .. "&maximumRecords=3";`

For information on setting up your SRU Connection at your institituion, please visit the wiki page [Setting up your SRU Lookup](https://github.com/Hypolymer/Alma_Borrowing_Request_Sender/wiki/Setting-up-your-SRU-Lookup)
  
  
