# JetAPI: Lookup Phone Operator

Finds a phone operator in JetAPI by number.

```
POST https://connect.mindcloud.co/v2/universal/apps/jetAPI/actions/lookup-phone-operator/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JetAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jetAPI/actions/lookup-phone-operator/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "phone": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jetAPI/actions/lookup-phone-operator/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "phone": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `phone` | string | yes | Phone number in international format. Special characters are allowed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "formattedPhone": "string",
      "meta": {},
      "operator": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `formattedPhone` | string |  |
| `meta` | object |  |
| `operator` | object |  |

## Native endpoint

Through the native JetAPI API, this operation is `GET /api/v1/operators/search` (base URL `https://api.jetapi.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-phone-operator.md) for the provider-specific parameters and requirements.

