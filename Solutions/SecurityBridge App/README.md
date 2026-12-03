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

`TimeGenerated` contains the time of the event in SAP, not the time it arrived in Microsoft Sentinel. HyperLogging data is sent in batches, so records can arrive later than their `TimeGenerated`. To see what arrived recently, filter on `ingestion_time()` and pick a wide time range in the time picker:

```kusto
ABAPAuditLog
| where SourceSystem == "SecurityBridge HyperLogging"
| where ingestion_time() > ago(1h)
```

## Installation

1. In Microsoft Sentinel, open **Content hub**, search for **SecurityBridge App** and install the solution.
2. Open **Data connectors** > **SecurityBridge Solution for SAP** > **Open connector page**.
3. Click **Deploy push connector resources**. This creates the data collection endpoint, the data collection rule, the tables and a Microsoft Entra app registration with permission to send data.
4. Copy the values shown in steps 2 to 4 of the connector page into the SecurityBridge REST Push configuration:
   - authentication settings, used by all channels
   - URLs for the SIEM-REST channel (`ABAPAuditLog`, `SecurityBridge_CL`)
   - one URL per data source of the HyperLogging output channel

The client secret is shown only once, right after the deployment. Copy it before you leave the connector page.

For details on the SecurityBridge side, see the [REST Push Interface](https://abap-experts.atlassian.net/wiki/spaces/SB/pages/4099309579/REST+Push+Interface) documentation.

## Checking the data flow

The connector page shows, for each data type, when data was last received, and a chart of the records received. Both are based on the time the data arrived, so delayed HyperLogging batches are shown when they arrive. A data type without a timestamp has not received any data yet.

If no data arrives:

- Check in SecurityBridge that the REST Push channel is active and that its log shows no errors.
- Check the metrics of the data collection rule (`Microsoft-Sentinel-SecurityBridge-DCR-...`) in the Azure portal: **ApiCallReceived_Count** and **RowsReceived_Count** split by **InputStreamId** show whether SecurityBridge reaches Azure; **RowsDropped_Count** and **TransformationErrors_Count** show whether records were rejected.
- An HTTP 401 or 403 in SecurityBridge usually means an expired client secret, see below.

## Renewing the client secret

The client secret of the Entra app registration expires. When it expires, SecurityBridge can no longer get a token, and no data is sent. Renew it before the expiry date:

1. Find the application (client) ID on the connector page in step 2 (**client_id**).
2. In the Azure portal, open **Microsoft Entra ID** > **App registrations** > **All applications** and search for this application ID.
3. Check the expiry date under **Certificates & secrets** > **Client secrets**.
4. Click **New client secret**, enter a description and an expiry period, and click **Add**.
5. Copy the **Value** of the new secret right away. It is shown only once.
6. In SecurityBridge, replace **client_secret** in the authentication settings of the REST Push configuration with the new value, for all channels that send to Microsoft Sentinel.
7. Check on the connector page that data still arrives.
8. Delete the old secret in **Certificates & secrets**.

Alternatively, with the Azure CLI (adds a new secret and keeps the existing ones):

```bash
az ad app credential reset --id <application-id> --append --display-name "SecurityBridge" --years 1
```

The output contains the new secret in `password`. Continue with step 6.

The permissions of the app registration (**Monitoring Metrics Publisher** on the data collection rule) are not affected. Only the secret changes. The tenant ID, client ID and URLs stay the same. You need the **Application Administrator** or **Cloud Application Administrator** role, or ownership of the app registration.

## Support

SecurityBridge – <support@securitybridge.com> – <https://securitybridge.com/contact/>
