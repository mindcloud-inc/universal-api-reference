# Bonusly: List SCIM Schemas

Retrieves SCIM schemas from Bonusly.

```
POST https://connect.mindcloud.co/v2/universal/apps/bonusly/actions/list-scim-schemas/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bonusly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bonusly/actions/list-scim-schemas/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bonusly/actions/list-scim-schemas/run', {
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
      "Resources": [
        {}
      ],
      "schemas": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Resources` | array<object> |  |
| `schemas` | array<string> |  |

## Native endpoint

Through the native Bonusly API, this operation is `GET https://bonus.ly/api/scim11/Schemas` (base URL `https://bonus.ly/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-scim-schemas.md) for the provider-specific parameters and requirements.

