# Overview
At a high level, the configuration consists of 3 steps.

## Step 1 - Create an Azure AD App Registration

An Azure AD App Registration is used to authenticate to Azure. An Azure AD App Registration is similar to a username and password, except an Azure AD App Registration has a client ID and client secret.

After the Azure AD App Registration is created, it must be granted the necessary permissions in order to retrieve. Most inputs only require Reader access to the subscription; however, some inputs will require additional API permissions.  [Refer to this document](http://bit.ly/Splunk_Azure_Permissions) for specific permissions required for each input in this add-on and others. 

After creating the Azure AD App Registration, enter the Client ID and Client Secret in the Configuration section of the add-on.

Walkthrough with screenshots: [Create an Azure AD App Registration](Create-an-Azure-AD-App-Registration)

## Step 2 - Connect to your Azure App Account with Splunk Add-on for Microsoft Azure

## Step 3 - Create Inputs to Retrieve Data

The individual inputs will use the Azure AD App Registration details to authenticate and retrieve data.  Each input may require different permissions, and the minimum required permissions are noted in this [spreadsheet](http://bit.ly/Splunk_Azure_Permissions) as well as on the input's documentation page.
