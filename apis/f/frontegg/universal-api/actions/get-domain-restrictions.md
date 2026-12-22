# Frontegg: Get Domain Restrictions

Retrieves domain restrictions for a Frontegg account.

```
POST https://connect.mindcloud.co/v2/universal/apps/frontegg/actions/get-domain-restrictions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Frontegg `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/frontegg/actions/get-domain-restrictions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/frontegg/actions/get-domain-restrictions/run', {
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
      "_links": {},
      "_metadata": {},
      "items": [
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
| `_links` | object |  |
| `_metadata` | object |  |
| `items` | array<object> |  |

## Native endpoint

Through the native Frontegg API, this operation is `GET /identity/resources/configurations/restrictions/v1/email-domain` (base URL `https://api.frontegg.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-domain-restrictions.md) for the provider-specific parameters and requirements.

