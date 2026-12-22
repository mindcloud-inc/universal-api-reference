# Pantry: Get Public Basket ID

Retrieves a public basket ID from Pantry.

```
POST https://connect.mindcloud.co/v2/universal/apps/pantry/actions/get-public-basket-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pantry `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pantry/actions/get-public-basket-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "basketName": "ProjectSettings"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pantry/actions/get-public-basket-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "basketName": "ProjectSettings"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `basketName` | string | yes | Name of the basket to expose publicly. Example: `ProjectSettings`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "publicBasketId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `publicBasketId` | string |  |

## Native endpoint

Through the native Pantry API, this operation is `GET /pantry/:pantryId/basket/:basketName/public` (base URL `https://getpantry.cloud/apiv1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-public-basket-id.md) for the provider-specific parameters and requirements.

