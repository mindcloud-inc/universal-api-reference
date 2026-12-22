# Jitbit Helpdesk: List Categories



```
POST https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/list-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jitbit Helpdesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/list-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/list-categories/run', {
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
      "categoryId": 1,
      "disabled": true,
      "forTechsOnly": true,
      "name": "Ava Chen",
      "nameWithSection": "Ava Chen",
      "section": "string",
      "sectionId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `categoryId` | number | Category ID. |
| `disabled` | boolean | Whether the category is disabled. |
| `forTechsOnly` | boolean | Whether the category is visible only to technicians. |
| `name` | string | Category name. |
| `nameWithSection` | string | Category name including section path. |
| `section` | string | Section name when present. |
| `sectionId` | number | Section ID when present. |

## Native endpoint

Through the native Jitbit Helpdesk API, this operation is `GET /categories` (base URL `{{credentials.helpdeskBaseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-categories.md) for the provider-specific parameters and requirements.

