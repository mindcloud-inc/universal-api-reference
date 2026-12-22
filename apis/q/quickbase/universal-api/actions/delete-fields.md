# Quickbase: Delete Field(s)

Deletes existing fields from a Quickbase table.

```
POST https://connect.mindcloud.co/v2/universal/apps/quickbase/actions/delete-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quickbase `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quickbase/actions/delete-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tableId": "string",
    "fieldIds[]": [
      1
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quickbase/actions/delete-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tableId": "string",
      "fieldIds[]": [1]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tableId` | string | yes | The Quickbase table that contains the fields to delete. |
| `fieldIds[]` | array<number> | yes | The list of Quickbase field IDs to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deletedFieldIds": [
        1
      ],
      "errors": [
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
| `deletedFieldIds` | array<number> | The Quickbase field IDs that were deleted. |
| `errors` | array<string> | Any field deletion errors returned by Quickbase. |

## Native endpoint

Through the native Quickbase API, this operation is `DELETE v1/fields` (base URL `https://api.quickbase.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-fields.md) for the provider-specific parameters and requirements.

