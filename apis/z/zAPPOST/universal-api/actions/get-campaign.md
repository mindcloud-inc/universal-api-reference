# ZAP POST: Get Campaign

Retrieves a specific campaign from ZAP POST.

```
POST https://connect.mindcloud.co/v2/universal/apps/zAPPOST/actions/get-campaign/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ZAP POST `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zAPPOST/actions/get-campaign/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zAPPOST/actions/get-campaign/run', {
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
| `campaignId` | string | yes | The campaign UUID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "fields": [
        {}
      ],
      "id": "string",
      "name": "Ava Chen",
      "paperStockId": "string",
      "paperStockName": "Ava Chen",
      "startDate": "2026-05-07T12:00:00.000Z",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Campaign description. |
| `fields` | array<object> | Campaign custom field definitions. |
| `id` | string | Campaign identifier. |
| `name` | string | Campaign name. |
| `paperStockId` | string | Paper stock identifier. |
| `paperStockName` | string | Paper stock label. |
| `startDate` | date | Campaign start date. |
| `status` | string | Campaign status label. |

## Native endpoint

Through the native ZAP POST API, this operation is `GET /api/v1/campaign/:campaignId` (base URL `https://api.zappost.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign.md) for the provider-specific parameters and requirements.

