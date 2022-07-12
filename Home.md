# Splunk Add-on for Microsoft Azure

***

**BREAKING CHANGE**: version 4.0.0 removed the deprecated event hub input. Use the [Splunk Add-on for Microsoft Cloud Services](https://splunkbase.splunk.com/app/3110/) to collect event hub data. Refer to the [CHANGELOG](https://github.com/splunk/splunk-add-on-microsoft-azure/blob/main/CHANGELOG.md) for more detail.

***


The Splunk Add-on for Microsoft Azure collects data from Microsoft Azure including the following:

* [[Azure Active Directory Data|Configure-Azure-Active-Directory-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]]
  - [[Users|Configure-Azure-Active-Directory-Users-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]] - Azure AD user data
  - [[Interactive Sign-ins|Configure-Azure-Active-Directory-Sign-in-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]] - Azure AD sign-ins including conditional access policies and MFA
  - [[Directory audits|Configure-Azure-Active-Directory-Audit-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]] - Azure AD directory changes including old and new values
  - [[Devices|Configure-Azure-Active-Directory-Devices-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]] - Registered devices in Azure AD
  - [[Risk Detections|Configure-Azure-Active-Directory-Identity-Protection-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]] - Risky users and risk events
* [[Azure Log Analytics (KQL)|Configure-Azure-KQL-Log-Analytics-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]]
* Metrics
* Estimated billing and consumption
* Inventory metadata
  - Resource Groups - Resource group configuration
  - Virtual Machines - [VM](https://docs.microsoft.com/rest/api/compute/virtualmachines), [Disk](https://docs.microsoft.com/rest/api/compute/disks/list), [Image](https://docs.microsoft.com/rest/api/compute/images/list), and [Snapshot](https://docs.microsoft.com/rest/api/compute/snapshots/list) configurations
  - [Network Watcher](https://docs.microsoft.com/rest/api/network-watcher/network-watchers/get-topology)
  - Virtual Networks - VNET, NSG, and Public IP configurations
  - Managed Disks
  - Subscriptions - Subscription name, ID, and type
  - Topology - IaaS relationships
* Azure Security Center
  - Alerts
  - Tasks
* Azure Resource Graph

This add-on contains the following alert actions:

- Stop Azure VM - stops an Azure Virtual Machine.
- Add member to group - adds a user to a group. This can be useful if you need to enable additional policies like MFA based on search results.
- Dismiss Azure Alert - dismisses an Azure Security Center alert.


Note:

    Version 3.0.0 and later of the Microsoft Azure Add-on for Splunk is compatible only with Splunk Enterprise version 8.0.0 and above.