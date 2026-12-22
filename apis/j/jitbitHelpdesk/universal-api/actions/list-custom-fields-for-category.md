# Jitbit Helpdesk: List Custom Fields for Category



```
POST https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/list-custom-fields-for-category/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jitbit Helpdesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/list-custom-fields-for-category/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "categoryId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/list-custom-fields-for-category/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "categoryId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `categoryId` | number | yes | Jitbit category ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "fieldId": 1,
      "id": 1,
      "name": "Ava Chen",
      "type": "string",
      "valueType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fieldId` | number | Category custom field ID when present. |
| `id` | number | Field identifier when present. |
| `name` | string | Field name. |
| `type` | string | Field type. |
| `valueType` | string | Value type. |

## Native endpoint

Through the native Jitbit Helpdesk API, this operation is `GET /CustomFieldsForCategory` (base URL `{{credentials.helpdeskBaseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-custom-fields-for-category.md) for the provider-specific parameters and requirements.

