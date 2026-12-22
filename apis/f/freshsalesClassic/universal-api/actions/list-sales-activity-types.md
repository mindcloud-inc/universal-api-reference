# Freshsales Classic: List Sales Activity Types

Retrieves sales activity types from Freshsales Classic.

```
POST https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/list-sales-activity-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Freshsales Classic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/list-sales-activity-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freshsalesClassic/actions/list-sales-activity-types/run', {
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
      "id": 1,
      "internalName": "Ava Chen",
      "isCheckedin": true,
      "isCheckedinMandatory": true,
      "isDefault": true,
      "isOutcomeMandatory": true,
      "name": "Ava Chen",
      "partial": true,
      "position": 1,
      "showInConversation": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | Unique ID of the sales activity type. |
| `internalName` | string | Freshsales internal name for the activity type. |
| `isCheckedin` | boolean | Whether the activity type supports check-in. |
| `isCheckedinMandatory` | boolean | Whether check-in is mandatory for the activity type. |
| `isDefault` | boolean | Whether the activity type is a default type. |
| `isOutcomeMandatory` | boolean | Whether an outcome is mandatory for the activity type. |
| `name` | string | Sales activity type name. |
| `partial` | boolean | Whether the response row is a partial representation. |
| `position` | number | Display order of the activity type. |
| `showInConversation` | boolean | Whether the activity type appears in conversation views. |

## Native endpoint

Through the native Freshsales Classic API, this operation is `GET /selector/sales_activity_types` (base URL `https://{{credentials.bundleAlias}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sales-activity-types.md) for the provider-specific parameters and requirements.

