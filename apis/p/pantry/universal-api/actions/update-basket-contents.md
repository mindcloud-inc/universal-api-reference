# Pantry: Update Basket Contents

Updates basket contents in Pantry.

```
POST https://connect.mindcloud.co/v2/universal/apps/pantry/actions/update-basket-contents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pantry `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pantry/actions/update-basket-contents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "basketName": "ProjectSettings",
    "contents": "[object Object]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pantry/actions/update-basket-contents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "basketName": "ProjectSettings",
      "contents": "[object Object]"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `basketName` | string | yes | Name of the basket to update. Example: `ProjectSettings`. |
| `contents` | object | yes | JSON object to deep-merge into the existing basket. Example: `[object Object]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "derp": "string",
      "keysLength": 1,
      "Metadata": {},
      "newKey": "string",
      "testPayload": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `derp` | string |  |
| `keysLength` | number |  |
| `Metadata` | object |  |
| `newKey` | string |  |
| `testPayload` | boolean |  |

## Native endpoint

Through the native Pantry API, this operation is `PUT /pantry/:pantryId/basket/:basketName` (base URL `https://getpantry.cloud/apiv1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-basket-contents.md) for the provider-specific parameters and requirements.

