# Moosend: Get Campaign Statistics

Retrieves campaign statistics from Moosend.

```
POST https://connect.mindcloud.co/v2/universal/apps/moosend/actions/get-campaign-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moosend `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moosend/actions/get-campaign-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moosend/actions/get-campaign-statistics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | string | yes | The ID of the campaign that you are fetching statistics for. |
| `type` | string | no | The type of activity used to get information and display statistics. Possible values are: Sent - when and to which recipients the campaign was sent. Opened - who opened the campaign. LinkClicked - who clicked on which links in the campaign. Unsubscribed - who unsubscribed from the campaign by clicking the unsubscribe link and when. Bounced - which email recipients failed to receive the campaign. If not specified, Sent value is used by default. Complained - which email recipients reported your campaign as spam through their email service. Activity - all types of activities for the campaign. |
| `date` | date | no | The specific year, month, and day the activity occurred. The date has a YYYY/MM/DD format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "context": "string",
      "contextDescription": "string",
      "contextName": "Ava Chen",
      "timestamp": "2026-05-07T12:00:00.000Z",
      "totalCount": 1,
      "uniqueCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `context` | string |  |
| `contextDescription` | string |  |
| `contextName` | string |  |
| `timestamp` | date |  |
| `totalCount` | number |  |
| `uniqueCount` | number |  |

## Native endpoint

Through the native Moosend API, this operation is `GET /campaigns/{{CampaignID}}/stats/{{Type}}.json` (base URL `https://api.moosend.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign-statistics.md) for the provider-specific parameters and requirements.

