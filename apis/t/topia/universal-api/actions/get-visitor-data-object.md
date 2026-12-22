# Topia: Get Visitor Data Object

Retrieves a visitor's data object from Topia.

```
POST https://connect.mindcloud.co/v2/universal/apps/topia/actions/get-visitor-data-object/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Topia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/topia/actions/get-visitor-data-object/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "urlSlug": "https://example.com",
    "visitorId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/topia/actions/get-visitor-data-object/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "urlSlug": "https://example.com",
      "visitorId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `urlSlug` | string | yes | Topia world URL slug. |
| `visitorId` | string | yes | Identifier for the visitor. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dataObject": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dataObject` | object |  |

## Native endpoint

Through the native Topia API, this operation is `GET /v1/world/:urlSlug/visitors/:visitorId/get-data-object` (base URL `https://api.topia.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-visitor-data-object.md) for the provider-specific parameters and requirements.

