# Overview
Most inputs require an Azure AD App Registration to authenticate to Azure. An Azure AD App Registration is similar to a username and password, except an Azure AD App Registration has a client ID and client secret.  Refer to the [Create an Azure AD App Registration](Create-an-Azure-AD-App-Registration) for a detailed walkthrough.

After the Azure AD App Registration is created, it must be granted the necessary permissions in order to retrieve. Most inputs only require Reader access to the subscription; however, some inputs will require additional API permissions.  [Refer to this document](http://bit.ly/Splunk_Azure_Permissions) for specific permissions required for each input in this add-on and others.

After creating the Azure AD App Registration, enter the Client ID and Client Secret in the Configuration section of the add-on.