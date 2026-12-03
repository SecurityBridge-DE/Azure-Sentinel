# SecurityBridge App for Microsoft Sentinel

The SecurityBridge App solution ingests SecurityBridge Threat Detection events and HyperLogging session data from on-premise and cloud based SAP systems into Microsoft Sentinel.

## Content

| Type | Name |
| --- | --- |
| Data connector | SecurityBridge Solution for SAP (push connector, Logs Ingestion API) |
| Analytic rule | SecurityBridge: A critical event occurred |
| Workbook | SecurityBridge App |

## Tables

| Table | Content |
| --- | --- |
| `SecurityBridge_CL` | SecurityBridge Threat Detection events |
| `ABAPAuditLog` | SAP security audit log for Microsoft Sentinel for SAP, including the HyperLogging Security Audit Log (`SourceSystem` = `SecurityBridge HyperLogging`) |
| `SBHyperLogSystemLog_CL` | HyperLogging – System Log |
| `SBHyperLogTableLog_CL` | HyperLogging – Table Log |
| `SBHyperLogChangeDocs_CL` | HyperLogging – Change Documents |
| `SBHyperLogStatistics_CL` | HyperLogging – Statistics |
| `SBHyperLogHanaAudit_CL` | HyperLogging – HANA Audit Log |
| `SBHyperLogFioriActivity_CL` | HyperLogging – Fiori Activity Log |
| `SBHyperLogEvents_CL` | HyperLogging – SecurityBridge Events |

## Installation

1. In Microsoft Sentinel, open **Content hub**, search for **SecurityBridge App** and install the solution.
2. Open **Data connectors** > **SecurityBridge Solution for SAP** > **Open connector page**.
3. Click **Deploy push connector resources**. This creates the data collection endpoint, the data collection rule, the tables and a Microsoft Entra app registration with permission to send data.
4. Copy the values shown in steps 2 to 4 of the connector page into the SecurityBridge REST Push configuration:
   - authentication settings, used by all channels
   - URLs for the SIEM-REST channel (`ABAPAuditLog`, `SecurityBridge_CL`)
   - one URL per data source of the HyperLogging output channel

For details on the SecurityBridge side, see the [REST Push Interface](https://abap-experts.atlassian.net/wiki/spaces/SB/pages/4099309579/REST+Push+Interface) documentation.

## Support

SecurityBridge – <support@securitybridge.com> – <https://securitybridge.com/contact/>
