In order to consume data from Microsoft Azure, some sort of authentication needs to happen. This is typically done via an [Azure AD Application Registration](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-how-applications-are-added).  An Azure AD App Registration is similar to a username and password, except an Azure AD App Registration has a client ID and client secret.

1. Login to the [Azure Portal](https://portal.azure.com/)
1. Type <b>azure active directory</b> in the search bar and click the <b>Azure Active Directory</b> service.<br />
<a href="https://raw.githubusercontent.com/wiki/splunk/splunk-add-on-microsoft-azure/images/Search%20Azure%20AD.png" target="_blank">[[images/Search Azure AD.png|width=400px]]</a>

1. Select <b>App registrations</b>.
[[images/Azure AD app registration.png]]

1. Click the <b>New registration</b> button.
[[images/Azure AD new app registration.png]]

1. Give the application registration a name, choose <b>Single-tenant</b> as the account type, and click the <b>Register</b> button. The Redirect URI is not needed.
[[images/Azure AD app registration register.png]]

1. After the application is registered, an overview screen will appear. Copy the <b>Application (client) ID</b> and <b>Directory (tenant) ID</b>.
[[images/Azure AD app and tenant ID.png]]

1. Click <b>Certificates & secrets</b> as shown in the screenshot in step 5, above. Then click the <b>New client secret</b> button.
[[images/Azure AD New Client Secret.png]]

1. Provide a <b>description</b> and <b>expiration date</b>, and then click the <b>Add</b> button.
1. After the secret is created, the value will be displayed in the Azure portal. The Secret ID is not used. This is the only time you will see the value in plain text, so make a copy of it now as you will need it later. If you lose this value, you will need to create a new secret.
[[images/Azure AD secret value.png]]