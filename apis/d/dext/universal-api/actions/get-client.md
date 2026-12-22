# Dext: Get Client

Retrieves detailed client information from Dext.

```
POST https://connect.mindcloud.co/v2/universal/apps/dext/actions/get-client/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dext `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dext/actions/get-client/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "clientId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dext/actions/get-client/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "clientId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `clientId` | string | yes | The Dext client identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alertLevel": "string",
      "bankReconciliation": {},
      "healthScore": 1,
      "hmrcStatus": "string",
      "id": "string",
      "metrics": {},
      "name": "Ava Chen",
      "practiceCode": "string",
      "providerName": "Ava Chen",
      "vatDetails": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alertLevel` | string |  |
| `bankReconciliation` | object |  |
| `healthScore` | number |  |
| `hmrcStatus` | string |  |
| `id` | string |  |
| `metrics` | object |  |
| `name` | string |  |
| `practiceCode` | string |  |
| `providerName` | string |  |
| `vatDetails` | object |  |

## Native endpoint

Through the native Dext API, this operation is `GET /clients/:client_id` (base URL `https://api.precision.dext.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-client.md) for the provider-specific parameters and requirements.

