# Nexiopay: View echeck token details



```
POST https://connect.mindcloud.co/v2/universal/apps/nexiopay/actions/view-echeck-token-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nexiopay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nexiopay/actions/view-echeck-token-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "echeckToken": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nexiopay/actions/view-echeck-token-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "echeckToken": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `echeckToken` | string | yes | Saved echeck token to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bankName": "Ava Chen",
      "lastFour": "string",
      "merchantId": "string",
      "token": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bankName` | string | Bank name. |
| `lastFour` | string | Last four account digits. |
| `merchantId` | string | Nexio merchant ID. |
| `token` | string | Saved echeck token. |

## Native endpoint

Through the native Nexiopay API, this operation is `GET /pay/v3/vault/echeck/{echeckToken}` (base URL `https://api.nexiopaysandbox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-echeck-token-details.md) for the provider-specific parameters and requirements.

