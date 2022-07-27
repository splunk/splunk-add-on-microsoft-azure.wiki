The following table lists the APIs that the Splunk Add-on for Microsoft Azure uses:

<table>
    <tr>
        <td>Input Name</td>
        <td>Method</td>
        <td>Description (Link to Microsoft site)</td>
    </tr>
    <tr>
        <td>Azure Active Directory Interactive Sign-ins</td>
        <td>List Sign-ins</td>
        <td><a href="https://docs.microsoft.com/graph/api/signin-list">https://docs.microsoft.com/graph/api/signin-list</a></td>
    </tr>
    <tr>
        <td>Azure Active Directory Users</td>
        <td>List Users</td>
        <td><a href="https://docs.microsoft.com/graph/api/user-list">https://docs.microsoft.com/graph/api/user-list</a></td>
    </tr>
    <tr>
        <td>Azure Active Directory Groups</td>
        <td>List Groups</td>
        <td><a href="https://docs.microsoft.com/graph/api/group-list">https://docs.microsoft.com/graph/api/group-list</a></td>
    </tr>
    <tr>
        <td>Azure Active Directory Audit</td>
        <td>List Directory Audits</td>
        <td><a href="https://docs.microsoft.com/graph/api/directoryaudit-list">https://docs.microsoft.com/graph/api/directoryaudit-list</a></td>
    </tr>
    <tr>
        <td rowspan="2">Azure Active Directory Identity Protection</td>
        <td>List Risk Detections</td>
        <td><a href="https://docs.microsoft.com/graph/api/riskdetection-list">https://docs.microsoft.com/graph/api/riskdetection-list</a></td>
    </tr>
    <tr>
        <td>List Risky Users</td>
        <td><a href="https://docs.microsoft.com/graph/api/riskyuser-list">https://docs.microsoft.com/graph/api/riskyuser-list</a></td>
    </tr>
    <tr>
        <td>Azure Active Directory Devices</td>
        <td>List Devices</td>
        <td><a href="https://docs.microsoft.com/graph/api/device-list">https://docs.microsoft.com/graph/api/device-list</a></td>
    </tr>
    <tr>
        <td>Azure Metrics</td>
        <td>List Metrics</td>
        <td><a href="https://docs.microsoft.com/rest/api/monitor/metrics/list">https://docs.microsoft.com/rest/api/monitor/metrics/list</a></td>
    </tr>
    <tr>
        <td rowspan="2">Azure Security Center Alerts & Tasks</td>
        <td>List Alerts</td>
        <td><a href="https://docs.microsoft.com/rest/api/securitycenter/alerts/list">https://docs.microsoft.com/rest/api/securitycenter/alerts/list</a></td>
    </tr>
    <tr>
        <td>List Tasks</td>
        <td><a href="https://docs.microsoft.com/rest/api/securitycenter/tasks/list">https://docs.microsoft.com/rest/api/securitycenter/tasks/list</a></td>
    </tr>
    <tr>
        <td>Azure Subscriptions</td>
        <td>List Subscriptions</td>
        <td><a href="https://docs.microsoft.com/rest/api/resources/subscriptions/list">https://docs.microsoft.com/rest/api/resources/subscriptions/list</a></td>
    </tr>
    <tr>
        <td>Azure Resource Groups</td>
        <td>List Resource Groups</td>
        <td><a href="https://docs.microsoft.com/rest/api/resources/resource-groups/list">https://docs.microsoft.com/rest/api/resources/resource-groups/list</a></td>
    </tr>
    <tr>
        <td rowspan="4">Azure Virtual Network</td>
        <td>Virtual Network - List All</td>
        <td><a href="https://docs.microsoft.com/rest/api/virtualnetwork/virtual-networks/list-all">https://docs.microsoft.com/rest/api/virtualnetwork/virtual-networks/list-all</a></td>
    </tr>
    <tr>
        <td>Network Interface - List All</td>
        <td><a href="https://docs.microsoft.com/rest/api/virtualnetwork/network-interfaces/list-all">https://docs.microsoft.com/rest/api/virtualnetwork/network-interfaces/list-all</a></td>
    </tr>
    <tr>
        <td>Network Security Groups - List All</td>
        <td><a href="https://docs.microsoft.com/rest/api/virtualnetwork/network-security-groups/list-all">https://docs.microsoft.com/rest/api/virtualnetwork/network-security-groups/list-all</a></td>
    </tr>
    <tr>
        <td>Public IP Address - List All</td>
        <td><a href="https://docs.microsoft.com/rest/api/virtualnetwork/public-ip-addresses/list-all">https://docs.microsoft.com/rest/api/virtualnetwork/public-ip-addresses/list-all</a></td>
    </tr>
    <tr>
        <td rowspan="4">Azure Compute</td>
        <td>Virtual Machines - List All</td>
        <td><a href="https://docs.microsoft.com/rest/api/compute/virtual-machines/list-all">hhttps://docs.microsoft.com/rest/api/compute/virtual-machines/list-all</a></td>
    </tr>
    <tr>
        <td>Disks - List</td>
        <td><a href="https://docs.microsoft.com/rest/api/compute/disks/list">https://docs.microsoft.com/rest/api/compute/disks/list</a></td>
    </tr>
    <tr>
        <td>Images - List</td>
        <td><a href="https://docs.microsoft.com/rest/api/compute/images/list">https://docs.microsoft.com/rest/api/compute/images/list</a></td>
    </tr>
    <tr>
        <td>Snapshots - List</td>
        <td><a href="https://docs.microsoft.com/rest/api/compute/snapshots/list">https://docs.microsoft.com/rest/api/compute/snapshots/listl</a></td>
    </tr>
    <tr>
        <td>Azure KQL Log Analytics</td>
        <td>Query - Get</td>
        <td><a href="https://docs.microsoft.com/rest/api/loganalytics/dataaccess/query/get">https://docs.microsoft.com/rest/api/loganalytics/dataaccess/query/get</a></td>
    </tr>
    <tr>
        <td>Azure Billing and Consumption</td>
        <td>Usage Details - List</td>
        <td><a href="https://docs.microsoft.com/rest/api/consumption/usagedetails/list">https://docs.microsoft.com/rest/api/consumption/usagedetails/list</a></td>
    </tr>
    <tr>
        <td>Azure Reservation Recommendation</td>
        <td>Reservation Recommendations - List</td>
        <td><a href="https://docs.microsoft.com/rest/api/consumption/reservation-recommendations/list">https://docs.microsoft.com/rest/api/consumption/reservation-recommendations/list</a></td>
    </tr>
    <tr>
        <td>Azure Resource Graph</td>
        <td>Resources - Resources</td>
        <td><a href="https://docs.microsoft.com/rest/api/azureresourcegraph/resourcegraph(2021-03-01)/resources/resources">https://docs.microsoft.com/rest/api/azureresourcegraph/resourcegraph(2021-03-01)/resources/resources</a></td>
    </tr>
    <tr>
        <td rowspan="3">Azure Topology (auto)</td>
        <td>Network Watchers - List All</td>
        <td><a href="https://docs.microsoft.com/rest/api/network-watcher/network-watchers/list-all">https://docs.microsoft.com/rest/api/network-watcher/network-watchers/list-all</a></td>
    </tr>
    <tr>
        <td>Resource Groups - List</td>
        <td><a href="https://docs.microsoft.com/rest/api/resources/resource-groups/list">https://docs.microsoft.com/rest/api/resources/resource-groups/list</a></td>
    </tr>
    <tr>
        <td>Network Watchers - Get Topology</td>
        <td><a href="https://docs.microsoft.com/rest/api/network-watcher/network-watchers/get-topology">https://docs.microsoft.com/rest/api/network-watcher/network-watchers/get-topology</a>
    </tr>
    <tr>
        <td>Azure Topology (manual)</td>
        <td>Network Watchers - Get Topology</td>
        <td><a href="https://docs.microsoft.com/rest/api/network-watcher/network-watchers/get-topology">https://docs.microsoft.com/rest/api/network-watcher/network-watchers/get-topology</a>
    </tr>
</table>