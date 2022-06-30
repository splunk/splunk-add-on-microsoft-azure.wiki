Configure your inputs on the Splunk platform instance responsible for collecting data for this add-on, usually a heavy forwarder. You can configure inputs using Splunk Web, which is a best practice, or by using the configuration files.

# Azure Active Directory Inputs
The Splunk Add-on for Microsoft Azure includes the following Azure Active Directory inputs:

* Interactive Sign-ins
* Directory Audit
* Users
* Group
* Devices
* Identity Protection (Risky Detections & Risky Users)

# Configure inputs using Splunk Web
Configure your inputs using Splunk Web on the Splunk platform instance responsible for collecting data for this add-on, usually a heavy forwarder.

1. In the Splunk Add-on for Microsoft Azure, click Inputs.


---
# Azure Active Directory Input Notes

## Sign-in Data Collected
The [API that the Azure Active Directory Sign-in input uses](https://docs.microsoft.com/en-us/graph/api/signin-list) only returns sign-ins that are interactive in nature (where a username/password is passed as part of the auth token) and successful federation sign-ins.  To collect sign-in data like non-interactive sign-ins, service principal sign-ins, managed identity sing-ins, etc., [stream the Azure Active Directory data to an Event Hub](https://docs.microsoft.com/en-us/azure/active-directory/reports-monitoring/tutorial-azure-monitor-stream-logs-to-event-hub).  The [Splunk Add-on for Microsoft Cloud Services](https://splunkbase.splunk.com/app/3110/) can be used to retrieve Event Hub data.

## Throttling Guidance
The Azure Active Directory Sign-in and Audit inputs in this add-on utilize [Azure AD activity reports available in the Microsoft Graph API](https://docs.microsoft.com/en-us/graph/api/resources/azure-ad-auditlog-overview).  Microsoft Graph imposes [service-specific limits](https://docs.microsoft.com/en-us/graph/throttling) to prevent the overuse of resources.  These limits affect the scalability and throughput of the Azure Active Directory Sign-in and Audit inputs in this add-on.  Refer to the [identity and access reports service limits](https://docs.microsoft.com/en-us/graph/throttling#identity-and-access-reports-service-limits) for specific imposed limits.

## Identifying Throttling in your Splunk Environment
When throttling happens, an HTTP response code 429 is returned.  Run the following search to determine if throttling is impacting your data ingestion:

    index=_internal 429 client error

## Paging
When a request is made to Microsoft Graph, only the first 1,000 records are returned.  If there are more than 1,000 records available, a continuation token is returned along with the data.  In this scenario, Splunk will index the 1,000 records returned and then follow the continuation token to retrieve the next 1,000 records.  Each 1,000 record request counts toward the throttling limits.

## Recommendation
To overcome throttling and collect non-interactive sign-in data, send Azure Active Directory Sign-in and Audit data to an Event Hub.  The [Splunk Add-on for Microsoft Cloud Services](https://splunkbase.splunk.com/app/3110/) can be utilized to collect Event Hub data.

---