# Podio: Get Item Values v2

Retrieves item values from Podio.

```
POST https://connect.mindcloud.co/v2/universal/apps/podio/actions/get-item-values-v2/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Podio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/podio/actions/get-item-values-v2/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "itemId": "123456789"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/podio/actions/get-item-values-v2/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "itemId": "123456789"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `itemId` | number | yes | The id of the item. Example: `123456789`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status": {},
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status` | object |  |
| `title` | string |  |

## Native endpoint

Through the native Podio API, this operation is `GET /item/:item_id/value/v2` (base URL `https://api.podio.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-item-values-v2.md) for the provider-specific parameters and requirements.

