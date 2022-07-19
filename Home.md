# Splunk Add-on for Microsoft Azure

***

**BREAKING CHANGE**: version 4.0.x removed the deprecated event hub input. Use the [Splunk Add-on for Microsoft Cloud Services](https://splunkbase.splunk.com/app/3110/) to collect event hub data. Refer to the [CHANGELOG](https://github.com/splunk/splunk-add-on-microsoft-azure/blob/main/CHANGELOG.md) for more detail.

***


The Splunk Add-on for Microsoft Azure collects data from Microsoft Azure including the following:

* [[Azure Active Directory Data|Configure-Azure-Active-Directory-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]]
  - [[Users|Configure-Azure-Active-Directory-Users-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]] - Azure AD user data
  - [[Interactive Sign-ins|Configure-Azure-Active-Directory-Sign-in-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]] - Azure AD sign-ins including conditional access policies and MFA
  - [[Directory audits|Configure-Azure-Active-Directory-Audit-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]] - Azure AD directory changes including old and new values
  - [[Devices|Configure-Azure-Active-Directory-Devices-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]] - Registered devices in Azure AD
  - [[Groups|Configure-Azure-Active-Directory-Groups-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]] - Azure AD group data
  - [[Risk Detections|Configure-Azure-Active-Directory-Identity-Protection-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]] - Risky users and risk events
* [[Azure Log Analytics (KQL)|Configure-Azure-KQL-Log-Analytics-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]]
* [[Metrics|Configure-Azure-Metrics-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]]
* [[Estimated billing and consumption|Configure-Azure-Billing-and-Consumption-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]]
  - [[VM Reservation Recommendations|Configure-Azure-Reservation-Recommendation-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]]
* Inventory metadata
  - [[Resource Groups|Configure-Azure-Resource-Groups-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]] - Resource group configuration
  - [[Virtual Machines|Configure-Azure-Compute-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]] - VM, Disk, Image, and Snapshot configurations
  - [[Virtual Networks|Configure-Azure-Virtual-Network-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]] - VNET, NSG, and Public IP configurations
  - [[Subscriptions|Configure-Azure-Subscriptions-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]] - Subscription name, ID, and type
  - [[Topology|Configure-Azure-Topology-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]] - IaaS relationships
* [[Azure Security Center|Configure-Azure-Security-Center-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]] - Alerts and Tasks
* [[Azure Resource Graph|Configure-Azure-Resource-Graph-inputs-for-the-Splunk-Add-on-for-Microsoft-Azure]]

This add-on contains the following alert actions:

- Stop Azure VM - stops an Azure Virtual Machine.
- Add member to group - adds a user to a group. This can be useful if you need to enable additional policies like MFA based on search results.
- Dismiss Azure Alert - dismisses an Azure Security Center alert.


Note:

    Version 3.0.0 and later of the Microsoft Azure Add-on for Splunk is compatible only with Splunk Enterprise version 8.0.0 and above.

# Privacy
Use of this add-on is permitted subject to your obligations, including data privacy obligations, under your agreement with Splunk and [Splunk's Privacy Policy](https://www.splunk.com/en_us/legal/privacy/privacy-policy.html).