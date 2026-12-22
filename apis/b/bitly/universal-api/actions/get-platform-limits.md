# Bitly: Get Platform Limits

Retrieves platform limits from your Bitly account.

```
POST https://connect.mindcloud.co/v2/universal/apps/bitly/actions/get-platform-limits/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bitly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bitly/actions/get-platform-limits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bitly/actions/get-platform-limits/run', {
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
| `path` | string | no | Filter platform limits to one API path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "platformLimits": [
        {
          "endpoint": "string",
          "methods": [
            {
              "count": 1,
              "limit": 1,
              "name": "Ava Chen"
            }
          ]
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `platformLimits[].endpoint` | string |  |
| `platformLimits[].methods[].count` | number |  |
| `platformLimits[].methods[].limit` | number |  |
| `platformLimits[].methods[].name` | string |  |

## Native endpoint

Through the native Bitly API, this operation is `GET /user/platform_limits` (base URL `https://api-ssl.bitly.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-platform-limits.md) for the provider-specific parameters and requirements.

