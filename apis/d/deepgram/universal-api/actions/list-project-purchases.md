# Deepgram: List Project Purchases

Retrieves project purchases from Deepgram.

```
POST https://connect.mindcloud.co/v2/universal/apps/deepgram/actions/list-project-purchases/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deepgram `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepgram/actions/list-project-purchases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepgram/actions/list-project-purchases/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | Deepgram project identifier. |
| `limit` | number | no | Number of purchases to return per page. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "created": "string",
      "orderId": "string",
      "orderType": "string",
      "units": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `created` | string |  |
| `orderId` | string |  |
| `orderType` | string |  |
| `units` | string |  |

## Native endpoint

Through the native Deepgram API, this operation is `GET /v1/projects/:project_id/purchases` (base URL `https://api.deepgram.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-project-purchases.md) for the provider-specific parameters and requirements.

