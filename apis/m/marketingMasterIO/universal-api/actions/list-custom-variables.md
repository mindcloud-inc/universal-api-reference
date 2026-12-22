# Marketing Master IO: List Custom Variables

Retrieves custom variables from Marketing Master IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/list-custom-variables/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Marketing Master IO `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/list-custom-variables/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/list-custom-variables/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "date_created": "2026-05-07T12:00:00.000Z",
      "google_sheet_data": {
        "column": "string",
        "sheet": "string",
        "sheet_id": "string"
      },
      "id": "string",
      "is_native": "string",
      "name": "Ava Chen",
      "user_id": "string",
      "variable_key": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date_created` | date |  |
| `google_sheet_data.column` | string |  |
| `google_sheet_data.sheet` | string |  |
| `google_sheet_data.sheet_id` | string |  |
| `id` | string |  |
| `is_native` | string |  |
| `name` | string |  |
| `user_id` | string |  |
| `variable_key` | string |  |

## Native endpoint

Through the native Marketing Master IO API, this operation is `GET /v1/messenger/custom_variables` (base URL `https://api.marketingmaster.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-custom-variables.md) for the provider-specific parameters and requirements.

