# DataScope Forms: Bulk Update List Elements

Updates list elements in DataScope Forms by replacing the full list.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataScopeForms/actions/bulk-update-list-elements/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataScope Forms `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataScopeForms/actions/bulk-update-list-elements/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "list_objects[]": [
      {}
    ],
    "metadata_type": "string",
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataScopeForms/actions/bulk-update-list-elements/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "list_objects[]": [{}],
      "metadata_type": "string",
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `list_objects[]` | array<object> | yes | Array of list objects to create or update. Objects not present may be soft-deleted by DataScope. |
| `metadata_type` | string | yes | Internal code that identifies the list to replace. |
| `name` | string | yes | Name of the list to create or update. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "description": "string",
      "id": 1,
      "length": 1,
      "list_type": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string |  |
| `description` | string |  |
| `id` | number |  |
| `length` | number |  |
| `list_type` | string |  |
| `name` | string |  |

## Native endpoint

Through the native DataScope Forms API, this operation is `POST /external/metadata_objects/bulk_update` (base URL `https://www.mydatascope.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/bulk-update-list-elements.md) for the provider-specific parameters and requirements.

