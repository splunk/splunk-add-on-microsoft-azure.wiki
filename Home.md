<table>
    <tr>
        <td>Version</td>
        <td>4.0.0</td>
    </tr>
    <tr>
        <td>Vendor Products</td>
        <td>Microsoft Azure Active Directory Sign-ins, Audit, and Users, Microsoft Azure Consumption API, Microsoft Azure Virtual Machine, Disks, Network Watcher</td>
    </tr>
    <tr>
        <td>Add-on has a web UI</td>
        <td>Yes. This add-on contains views for configuration.</td>
    </tr>
</table>

The Splunk Add-on for Microsoft Azure collects data from Microsoft Azure including the following:

* Azure AD Data
  - Users - Azure AD user data
  - Interactive Sign-ins - Azure AD sign-ins including conditional access policies and MFA
  - Directory audits - Azure AD directory changes including old and new values
  - Devices - Registered devices in Azure AD
  - Risk Detections
* Metrics
* *Estimated* billing and consumption
* Inventory metadata
  - Resource Groups - Resource group configuration
  - Virtual Machines - VM, Disk, Image, and Snapshot configurations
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