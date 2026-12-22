# Sendloop: List Campaigns by Status



```
POST https://connect.mindcloud.co/v2/universal/apps/sendloop/actions/list-campaigns-by-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sendloop `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendloop/actions/list-campaigns-by-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignStatus": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendloop/actions/list-campaigns-by-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignStatus": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignStatus` | string | yes | Target campaign status: Draft, Scheduled, Outbox, or Sent |
| `limit` | number | no | Number of records to return |
| `page` | number | no | Page number to return Default: `1`. |
| `orderByField` | string | no | Sort field: CampaignID, CampaignName, or SendTime |
| `orderBySort` | string | no | Sort direction: ASC or DESC |
| `targetListId` | number | no | If provided, only campaigns sent to this list are returned |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaignID": "string",
      "campaignMode": "string",
      "campaignName": "Ava Chen",
      "campaignStatus": "string",
      "currentStep": "string",
      "fetchURL": "https://example.com",
      "fromEmail": "ava@example.com",
      "fromName": "Ava Chen",
      "googleAnalyticsDomains": "string",
      "googleAnalyticsEnable": "string",
      "hTMLContent": "string",
      "newsletterTemplateType": "string",
      "plainContent": "string",
      "publicTinyContentLink": "https://example.com",
      "relNewsletterTemplateID": "string",
      "replyToEmail": "ava@example.com",
      "replyToName": "Ava Chen",
      "scheduleType": "string",
      "sendDate": "string",
      "sendProcessFinishedOn": "string",
      "sendProcessStartedOn": "string",
      "sendTime": "string",
      "sendTimeZone": "string",
      "subject": "string",
      "totalClicks": "string",
      "totalFailed": "string",
      "totalForwards": "string",
      "totalHardBounces": "string",
      "totalOpens": "string",
      "totalRecipients": "string",
      "totalSent": "string",
      "totalSoftBounces": "string",
      "totalUnsubscriptions": "string",
      "totalViewsOnBrowser": "string",
      "uniqueClicks": "string",
      "uniqueForwards": "string",
      "uniqueOpens": "string",
      "uniqueViewsOnBrowser": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaignID` | string |  |
| `campaignMode` | string |  |
| `campaignName` | string |  |
| `campaignStatus` | string |  |
| `currentStep` | string |  |
| `fetchURL` | string |  |
| `fromEmail` | string |  |
| `fromName` | string |  |
| `googleAnalyticsDomains` | string |  |
| `googleAnalyticsEnable` | string |  |
| `hTMLContent` | string |  |
| `newsletterTemplateType` | string |  |
| `plainContent` | string |  |
| `publicTinyContentLink` | string |  |
| `relNewsletterTemplateID` | string |  |
| `replyToEmail` | string |  |
| `replyToName` | string |  |
| `scheduleType` | string |  |
| `sendDate` | string |  |
| `sendProcessFinishedOn` | string |  |
| `sendProcessStartedOn` | string |  |
| `sendTime` | string |  |
| `sendTimeZone` | string |  |
| `subject` | string |  |
| `totalClicks` | string |  |
| `totalFailed` | string |  |
| `totalForwards` | string |  |
| `totalHardBounces` | string |  |
| `totalOpens` | string |  |
| `totalRecipients` | string |  |
| `totalSent` | string |  |
| `totalSoftBounces` | string |  |
| `totalUnsubscriptions` | string |  |
| `totalViewsOnBrowser` | string |  |
| `uniqueClicks` | string |  |
| `uniqueForwards` | string |  |
| `uniqueOpens` | string |  |
| `uniqueViewsOnBrowser` | string |  |

## Native endpoint

Through the native Sendloop API, this operation is `POST /campaign.getlistbystatus/json` (base URL `https://{{credentials.subdomain}}.sendloop.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-campaigns-by-status.md) for the provider-specific parameters and requirements.

