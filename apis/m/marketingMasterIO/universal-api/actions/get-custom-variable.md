# Marketing Master IO: Get Custom Variable

Retrieves a custom variable from Marketing Master IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/get-custom-variable/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Marketing Master IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/get-custom-variable/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variable_key": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/marketingMasterIO/actions/get-custom-variable/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variable_key": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variable_key` | string | yes |  |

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

Through the native Marketing Master IO API, this operation is `GET /v1/messenger/custom_variables/:variable_key` (base URL `https://api.marketingmaster.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-custom-variable.md) for the provider-specific parameters and requirements.

