# HelloLeads: List Lead Lists



```
POST https://connect.mindcloud.co/v2/universal/apps/helloLeads/actions/list-lead-lists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HelloLeads `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/helloLeads/actions/list-lead-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/helloLeads/actions/list-lead-lists/run', {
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
      "created": "string",
      "list_key": "string",
      "modified": "string",
      "name": "Ava Chen",
      "owner": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | string | Provider timestamp when the list was created. |
| `list_key` | string | HelloLeads list identifier used when creating leads into a specific list. |
| `modified` | string | Provider timestamp when the list was last modified. |
| `name` | string | HelloLeads list name. |
| `owner` | string | Owner name shown by HelloLeads for the list. |

## Native endpoint

Through the native HelloLeads API, this operation is `GET lists` (base URL `https://app.helloleads.io/index.php/private/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-lead-lists.md) for the provider-specific parameters and requirements.

