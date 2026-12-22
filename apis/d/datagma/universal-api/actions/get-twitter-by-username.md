# Datagma: Get Twitter By Username

Retrieves Twitter profile data from Datagma by username.

```
POST https://connect.mindcloud.co/v2/universal/apps/datagma/actions/get-twitter-by-username/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datagma `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datagma/actions/get-twitter-by-username/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datagma/actions/get-twitter-by-username/run', {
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
| `username` | string | no | Twitter username used to look up a Twitter profile. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "other": {},
      "status": "string",
      "twitter": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `other` | object |  |
| `status` | string |  |
| `twitter` | object |  |

## Native endpoint

Through the native Datagma API, this operation is `GET /v1/twitter/by_username` (base URL `https://gateway.datagma.net/api/ingress`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-twitter-by-username.md) for the provider-specific parameters and requirements.

