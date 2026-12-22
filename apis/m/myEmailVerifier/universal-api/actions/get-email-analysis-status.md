# MyEmailVerifier: Get Email Analysis Status

Retrieves email analysis service status from MyEmailVerifier.

```
POST https://connect.mindcloud.co/v2/universal/apps/myEmailVerifier/actions/get-email-analysis-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MyEmailVerifier `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myEmailVerifier/actions/get-email-analysis-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/myEmailVerifier/actions/get-email-analysis-status/run', {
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
      "api_version": "string",
      "service_status": {},
      "status": "string",
      "user_info": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `api_version` | string | Public API version string. |
| `service_status` | object | Current service capabilities and availability. |
| `status` | string | Whether the status request succeeded. |
| `user_info` | object | Remaining credit and API key summary for the caller. |

## Native endpoint

Through the native MyEmailVerifier API, this operation is `GET /email-analysis/status/{{credentials.apiKey}}` (base URL `https://client.myemailverifier.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-email-analysis-status.md) for the provider-specific parameters and requirements.

