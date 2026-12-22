# SparrowDesk: List Conversation Fields

Retrieves conversation fields from SparrowDesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/sparrowDesk/actions/list-conversation-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SparrowDesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sparrowDesk/actions/list-conversation-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sparrowDesk/actions/list-conversation-fields/run', {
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
      "createdAt": 1,
      "description": "string",
      "fieldOptions": [
        {}
      ],
      "id": 1,
      "internalName": "Ava Chen",
      "isActive": true,
      "isDefault": true,
      "isMandatoryOnClose": true,
      "name": "Ava Chen",
      "pages": {
        "perPage": 1
      },
      "totalCount": 1,
      "type": "string",
      "updatedAt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | number | Creation timestamp. |
| `description` | string | Field description. |
| `fieldOptions` | array<object> | Selectable field options. |
| `id` | number | Conversation field ID. |
| `internalName` | string | Internal field key. |
| `isActive` | boolean | Whether the field is active. |
| `isDefault` | boolean | Whether the field is a default field. |
| `isMandatoryOnClose` | boolean | Whether the field is required when closing a conversation. |
| `name` | string | Field label. |
| `pages.perPage` | number | Page size. |
| `totalCount` | number | Total number of conversation fields. |
| `type` | string | Field type. |
| `updatedAt` | number | Last update timestamp. |

## Native endpoint

Through the native SparrowDesk API, this operation is `GET /conversations/fields` (base URL `https://api.sparrowdesk.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-conversation-fields.md) for the provider-specific parameters and requirements.

