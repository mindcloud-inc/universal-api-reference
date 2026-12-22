# Woodpecker.co: Get Campaign Statistics

Retrieves statistics for a Woodpecker campaign.

```
POST https://connect.mindcloud.co/v2/universal/apps/woodpeckerco/actions/get-campaign-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Woodpecker.co `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/woodpeckerco/actions/get-campaign-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/woodpeckerco/actions/get-campaign-statistics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | number | yes | Campaign ID to fetch statistics for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bcc": "string",
      "cc": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "error": "string",
      "folderId": 1,
      "folderName": "Ava Chen",
      "fromEmail": "ava@example.com",
      "fromEmails": [
        "ava@example.com"
      ],
      "fromName": "Ava Chen",
      "fromNames": [
        "Ava Chen"
      ],
      "gdprUnsubscribe": true,
      "id": 1,
      "name": "Ava Chen",
      "perDay": 1,
      "status": "string",
      "timestamp": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bcc` | string |  |
| `cc` | string |  |
| `created` | date |  |
| `error` | string |  |
| `folderId` | number |  |
| `folderName` | string |  |
| `fromEmail` | string |  |
| `fromEmails` | array<string> |  |
| `fromName` | string |  |
| `fromNames` | array<string> |  |
| `gdprUnsubscribe` | boolean |  |
| `id` | number |  |
| `name` | string |  |
| `perDay` | number |  |
| `status` | string |  |
| `timestamp` | date |  |

## Native endpoint

Through the native Woodpecker.co API, this operation is `GET /rest/v1/campaign_list` (base URL `https://api.woodpecker.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign-statistics.md) for the provider-specific parameters and requirements.

