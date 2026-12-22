# Maildrip: Retrieve data of a campaign



```
POST https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/retrieve-data-of-a-campaign/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Maildrip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/retrieve-data-of-a-campaign/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/retrieve-data-of-a-campaign/run', {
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
| `campaignId` | string | yes | ID of the campaign to retrieve data from |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "interval": 1,
      "name": "Ava Chen",
      "status": true,
      "variables": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string | The unique identifier of the campaign |
| `interval` | number | The interval of the campaign |
| `name` | string | The name of the campaign |
| `status` | boolean | The status of the campaign |
| `variables` | array<string> | The variables of the campaign |

## Native endpoint

Through the native Maildrip API, this operation is `GET /api/v1/campaigns/{campaign_id}/get-data` (base URL `https://api.maildrip.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-data-of-a-campaign.md) for the provider-specific parameters and requirements.

