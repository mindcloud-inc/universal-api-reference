# BigDataCloud: Get User Risk

Retrieves user risk details from BigDataCloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/bigDataCloud/actions/get-user-risk/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BigDataCloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bigDataCloud/actions/get-user-risk/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bigDataCloud/actions/get-user-risk/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ip` | string | no | If omitted, BigDataCloud uses the caller IP address. Example: `8.8.8.8`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "risk": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `risk` | string |  |

## Native endpoint

Through the native BigDataCloud API, this operation is `GET /data/user-risk` (base URL `https://api-bdc.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-risk.md) for the provider-specific parameters and requirements.

