# Pantry: Get Public Basket Contents

Retrieves public basket contents from Pantry.

```
POST https://connect.mindcloud.co/v2/universal/apps/pantry/actions/get-public-basket-contents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pantry `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pantry/actions/get-public-basket-contents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "publicBasketId": "f71ad6b6da02ab6bff3af05ffe39870c"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pantry/actions/get-public-basket-contents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "publicBasketId": "f71ad6b6da02ab6bff3af05ffe39870c"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `publicBasketId` | string | yes | Public basket ID returned by Get Public Basket ID. Example: `f71ad6b6da02ab6bff3af05ffe39870c`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "derp": "string",
      "keysLength": 1,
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
| `testPayload` | boolean |  |

## Native endpoint

Through the native Pantry API, this operation is `GET /public/:publicBasketId` (base URL `https://getpantry.cloud/apiv1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-public-basket-contents.md) for the provider-specific parameters and requirements.

