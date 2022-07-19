In order to consume data from Microsoft Azure, some sort of authentication needs to happen. This is typically done via an [Azure AD Application Registration](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-how-applications-are-added).  An Azure AD App Registration is similar to a username and password, except an Azure AD App Registration has a client ID and client secret.

# Register an application

1. Login to the [Azure Portal](https://portal.azure.com/)

2. Type <b>azure active directory</b> in the search bar and click the <b>Azure Active Directory</b> service.

[[images/Search Azure AD.png|width=500px]]

3. Select <b>App registrations</b>.

[[images/Azure AD app registration.png|width=500px]]

4. Click the <b>New registration</b> button.

[[images/Azure AD new app registration.png|width=500px]]

5. Give the application registration a name, choose **Single-tenant** as the account type, and click the **Register** button.

> Note: the Redirect URI is not needed.

[[images/Azure AD app registration register.png|width=500px]]

6. After the application is registered, an overview screen will appear. Copy the **Application (client) ID** and **Directory (tenant) ID**.

[[images/Azure AD app and tenant ID.png|width=500px]]

# Add credentials

7. Click **Certificates & secrets** as shown in the screenshot in step 5, above. Then click the **New client secret** button.

[[images/Azure AD New Client Secret.png|width=500px]]

8. Provide a **description** and **expiration date**, and then click the **Add** button.

9. After the secret is created, the value will be displayed in the Azure portal. This is the only time you will see the value in plain text, so make a copy of it now as you will need it later. If you lose this value, you will need to create a new secret.

> Note: the `Secret ID` is not used.

[[images/Azure AD secret value.png|width=500px]]

# Next Steps
* [[Configure Permissions for an Azure AD App Registration]]