# Tremendous: List Funding Sources

Retrieves funding sources from Tremendous.

```
POST https://connect.mindcloud.co/v2/universal/apps/tremendous/actions/list-funding-sources/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tremendous `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tremendous/actions/list-funding-sources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tremendous/actions/list-funding-sources/run', {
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
      "funding_sources": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `funding_sources` | array<object> |  |

## Native endpoint

Through the native Tremendous API, this operation is `GET /funding_sources` (base URL `https://testflight.tremendous.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-funding-sources.md) for the provider-specific parameters and requirements.

