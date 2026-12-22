# Hyperise: Delete Business

Deletes an existing business from Hyperise.

```
POST https://connect.mindcloud.co/v2/universal/apps/hyperise/actions/delete-business/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hyperise `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyperise/actions/delete-business/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "businessId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hyperise/actions/delete-business/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "businessId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `businessId` | string | yes | The Hyperise business record ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "rawBody": "string",
      "statusCode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `rawBody` | string |  |
| `statusCode` | number |  |

## Native endpoint

Through the native Hyperise API, this operation is `DELETE /businesses/:businessId` (base URL `https://app.hyperise.io/api/v1/regular`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-business.md) for the provider-specific parameters and requirements.

