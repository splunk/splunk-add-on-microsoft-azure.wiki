# Basic Input Setup

## Prerequisites
* An Azure tenant for Azure Active Directory inputs
* An active Azure Subscription for subscription-level inputs
* For Azure Active Directory Sign-in data, an Azure Active Directory Premium P1 or P2 edition
* An [Azure Active Directory Application Registration](Create-an-Azure-AD-App-Registration)

# Azure API Authentication
Most inputs require an [Azure AD App Registration](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-how-applications-are-added) to authenticate to Azure. An Azure AD App Registration is similar to a username and password, except an Azure AD App Registration has a client ID and client secret.


Instructions for creating an Azure AD App Registration can be found here.

The Azure AD App Registration must be granted the necessary permissions in order to retrieve the necessary data. Most inputs only require Reader access to the subscription; however, some inputs will require additional API permissions.

[Refer to this document](http://bit.ly/Splunk_Azure_Permissions) for specific permissions required for each input in this add-on and others.

After creating the Azure AD App Registration, enter the Client ID and Client Secret in the Configuration section of the add-on.