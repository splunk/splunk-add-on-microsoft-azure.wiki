After an Azure AD App registration has been created, it must be given appropriate permissions to access Azure resources.  Some inputs will require [granting permissions to specific APIs](#Add-permissions-to-access-an-API). Other inputs will require [adding the Azure AD App registration to specific Identity and Access Management (IAM) roles](#Add-an-Azure-AD-App-Registration-to-an-IAM-Role).

# Add permissions to access an API

Execute the following steps for the inputs in the add-on that require specific API permissions.

> Refer to the [Azure/O365 Splunk Add-on Required Permissions matrix](http://bit.ly/Splunk_Azure_Permissions) for complete details on required API and role permissions.

1. Login to the [Azure Portal](https://portal.azure.com/)

2. Type <b>azure active directory</b> in the search bar and click the <b>Azure Active Directory</b> service.

[[images/Search Azure AD.png|width=500px]]

3. Select <b>App registrations</b>.

[[images/Azure AD app registration.png|width=500px]]

4. Select your App registration

5. Select **API permissions** > **Add a permission**

[[images/Azure AD app API permissions.jpg|width=500px]]

6. Select the appropriate API. 

> For example, choose `Microsoft Graph` to gather Azure Active Directory Users data.

> Refer to the [Azure/O365 Splunk Add-on Required Permissions matrix](http://bit.ly/Splunk_Azure_Permissions) to determine which API is needed for each input you want to use in the add-on.

[[images/Azure AD app API Graph.jpg|width=500px]]

7. Choose Application or Deletegated permissions.  Most inputs will require `Application` permissions.

> We will choose `Application` for our Azure Active Directory Users data example.

8. Select the necessary permission(s).

> We will choose `User.Read.All` for our Azure Active Directory Users data example.

[[images/Azure AD app user.read.all.jpg|width=500px]]

9. Repeat the above steps for each necessary API permission.

10. Select the **Add permissions** button.

## Grant API Consent
Some API permissions require an Azure administrator to consent to the requested permissions.

1. From the **API permissions** section of your Azure AD App registration, click the button labeled  **Grant admin consent for <your tenant>**.

> Note: if this button is disabled, you may not have the necessary permissions to grant API consent. Contact your Azure admin to grant the API permissions.

[[images/Azure AD app consent needed.jpg|width=800px]]

2. After granting permissions, the **Status** column should say "Granted for <your tenant".

[[images/Azure AD app consent granted.jpg|width=800px]]

# Add an Azure AD App Registration to an IAM Role

Execute the following steps for the inputs in the add-on that require specific IAM roles.

> Refer to the [Azure/O365 Splunk Add-on Required Permissions matrix](http://bit.ly/Splunk_Azure_Permissions) for complete details on required API and role permissions.
