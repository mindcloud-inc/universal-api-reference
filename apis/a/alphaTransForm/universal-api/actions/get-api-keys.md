# Alpha TransForm: Get API Keys

Retrieves API keys from Alpha TransForm.

```
POST https://connect.mindcloud.co/v2/universal/apps/alphaTransForm/actions/get-api-keys/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Alpha TransForm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alphaTransForm/actions/get-api-keys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/alphaTransForm/actions/get-api-keys/run', {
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
      "apikey": "string",
      "dateGranted": "string",
      "dateRevoked": "string",
      "revoked": "string",
      "scopes": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apikey` | string |  |
| `dateGranted` | string |  |
| `dateRevoked` | string |  |
| `revoked` | string |  |
| `scopes` | string |  |

## Native endpoint

Through the native Alpha TransForm API, this operation is `GET /GetAPIKeys` (base URL `https://transform.alphasoftware.com/transformAPIVersion1.a5svc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-api-keys.md) for the provider-specific parameters and requirements.

