If you get an error "AttributeValueMustBeUnique" or "Attribute Value Must Be Unique" when trying to use the synchronization service manager on a domain controller or other server that is syncing the on-prem passwords with Azure Active Directory, where the sync isn't working because it hasn't connected in a long time or other issues, use these three commands to establish and correct the ImmutableID Immutable ID.

Command: get-aduser beth | fl userprincipalname,objectguid

**Result**
userprincipalname : Beth@domain.com
objectguid        : 60a***-c4d9-***-9497-********

Command: [Convert]::ToBase64String([guid]::New("{insert objectguid from above without the brackets}").ToByteArray())

**Result**
**********************{ImmutableID}

Command: set-azaduser -objectid beth@domain.com -onpremisesimmutableid **********************{ImmutableID}

Information obtained from:

https://www.easy365manager.com/how-to-convert-immutableid-to-objectguid-and-back/
https://www.reddit.com/r/PowerShell/comments/jiksqq/unable_to_change_immutable_id_with_msol_service/


You will need to use from Powershell 7
Install-Module AzureAD
Import-Module AzureAD
Connect-AzAccount



![image](https://github.com/user-attachments/assets/aa128edc-3fcc-41a2-9280-be6791f9b1cd)
![image](https://github.com/user-attachments/assets/e8ed68fe-2a84-46e9-a2e9-69e9b9ad61b8)

