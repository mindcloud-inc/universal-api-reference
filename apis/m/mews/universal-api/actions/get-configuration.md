# Mews: Get Configuration

Retrieves enterprise configuration from Mews.

```
POST https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-configuration/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mews `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-configuration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-configuration/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "enterprise": {},
      "isIdentityDocumentNumberRequired": true,
      "nowUtc": "2026-05-07T12:00:00.000Z",
      "paymentCardStorage": {},
      "service": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `enterprise` | object | Enterprise configuration payload. |
| `isIdentityDocumentNumberRequired` | boolean | Whether identity document numbers are required. |
| `nowUtc` | date | Current server time in UTC. |
| `paymentCardStorage` | object | Payment card storage settings. |
| `service` | object | Service configuration payload when present. |

## Native endpoint

Through the native Mews API, this operation is `POST /configuration/get` (base URL `{{credentials.platformAddress}}/api/connector/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-configuration.md) for the provider-specific parameters and requirements.

