# Trint: List SCIM Groups

Retrieves SCIM groups from Trint.

```
POST https://connect.mindcloud.co/v2/universal/apps/trint/actions/list-scim-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Trint `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trint/actions/list-scim-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trint/actions/list-scim-groups/run', {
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
      "itemsPerPage": 1,
      "Resources": [
        {
          "displayName": "Ava Chen",
          "id": "string"
        }
      ],
      "schemas": [
        "string"
      ],
      "startIndex": 1,
      "totalResults": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `itemsPerPage` | number | Number of SCIM resources returned in this page. |
| `Resources` | array<object> | Matched SCIM resources. |
| `Resources[].displayName` | string | SCIM group display name. |
| `Resources[].id` | string | SCIM group identifier. |
| `schemas` | array<string> | SCIM schema identifiers for the response envelope. |
| `startIndex` | number | SCIM page start index. |
| `totalResults` | number | Total number of matched SCIM resources. |

## Native endpoint

Through the native Trint API, this operation is `GET https://scim.trint.com/v2/Groups` (base URL `https://api.trint.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-scim-groups.md) for the provider-specific parameters and requirements.

