# Frappe: Get DocType Metadata V2

Retrieves metadata for a Frappe DocType.

```
POST https://connect.mindcloud.co/v2/universal/apps/frappe/actions/get-doctype-metadata-v2/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Frappe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/frappe/actions/get-doctype-metadata-v2/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/frappe/actions/get-doctype-metadata-v2/run', {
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
      "docs": [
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
| `docs` | array<object> | DocType metadata rows returned by Frappe. |

## Native endpoint

Through the native Frappe API, this operation is `GET /api/v2/doctype/{{arguments.doctype}}/meta` (base URL `{{credentials.siteUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-doctype-metadata-v2.md) for the provider-specific parameters and requirements.

