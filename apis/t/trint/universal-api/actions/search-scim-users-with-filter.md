# Trint: Search SCIM Users with Filter

Finds SCIM users in Trint by filter.

```
POST https://connect.mindcloud.co/v2/universal/apps/trint/actions/search-scim-users-with-filter/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Trint `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trint/actions/search-scim-users-with-filter/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trint/actions/search-scim-users-with-filter/run', {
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
          "id": "string",
          "userName": "Ava Chen"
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
| `Resources[].id` | string | SCIM resource identifier. |
| `Resources[].userName` | string | SCIM username when the resource is a user. |
| `schemas` | array<string> | SCIM schema identifiers for the response envelope. |
| `startIndex` | number | SCIM page start index. |
| `totalResults` | number | Total number of matched SCIM resources. |

## Native endpoint

Through the native Trint API, this operation is `POST https://scim.trint.com/v2/Users/.search` (base URL `https://api.trint.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-scim-users-with-filter.md) for the provider-specific parameters and requirements.

