# Mailchimp: Get Campaign Report

Retrieves a campaign report from Mailchimp.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailChimp/actions/get-campaign-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mailchimp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailChimp/actions/get-campaign-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaign_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailChimp/actions/get-campaign-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaign_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaign_id` | string | yes | The unique ID for the campaign. |
| `exclude_fields` | string | no |  |
| `fields` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "abuseReports": 1,
      "bounces": {},
      "campaignTitle": "string",
      "clicks": {},
      "emailsSent": 1,
      "id": "string",
      "listId": "string",
      "listIsActive": true,
      "opens": {},
      "sendTime": "2026-05-07T12:00:00.000Z",
      "type": "string",
      "unsubscribed": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `abuseReports` | number |  |
| `bounces` | object |  |
| `campaignTitle` | string |  |
| `clicks` | object |  |
| `emailsSent` | number |  |
| `id` | string |  |
| `listId` | string |  |
| `listIsActive` | boolean |  |
| `opens` | object |  |
| `sendTime` | date |  |
| `type` | string |  |
| `unsubscribed` | number |  |

## Native endpoint

Through the native Mailchimp API, this operation is `GET reports/:campaign_id` (base URL `https://{{credentials.serverPrefix}}.api.mailchimp.com/3.0/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign-report.md) for the provider-specific parameters and requirements.

