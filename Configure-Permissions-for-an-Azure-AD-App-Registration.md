After an Azure AD App registration has been created, it must be given appropriate permissions to access Azure resources.  Some inputs will require granting permissions to specific APIs. Other inputs will require adding the Azure AD App registration to specific Identity and Access Management (IAM) roles.

> Refer to the [Azure/O365 Splunk Add-on Required Permissions matrix](http://bit.ly/Splunk_Azure_Permissions) for complete details on required API and role permissions.

# Add permissions to access an API

1. Login to the [Azure Portal](https://portal.azure.com/)

2. Type <b>azure active directory</b> in the search bar and click the <b>Azure Active Directory</b> service.

[[images/Search Azure AD.png|width=500px]]

3. Select <b>App registrations</b>.

[[images/Azure AD app registration.png|width=500px]]

4. Select your App registration

5. Select **API permissions** > **Add a permission**

[[images/Azure AD app API permissions.jpg|width=500px]]

4. Refer to the [Azure/O365 Splunk Add-on Required Permissions matrix](http://bit.ly/Splunk_Azure_Permissions) to determine which API is needed for each input you want to use in the add-on.  For example, to gather Azure Active Directory Users, choose the Microsoft Graph API.

