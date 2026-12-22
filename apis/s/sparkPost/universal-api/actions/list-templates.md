# SparkPost: List Templates



```
POST https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/list-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SparkPost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/list-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/list-templates/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `draft` | boolean | no | Whether to list draft versions instead of published templates. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "hasDraft": true,
      "hasPublished": true,
      "id": "string",
      "lastUpdateTime": "string",
      "name": "Ava Chen",
      "published": true,
      "sharedWithSubaccounts": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `hasDraft` | boolean |  |
| `hasPublished` | boolean |  |
| `id` | string |  |
| `lastUpdateTime` | string |  |
| `name` | string |  |
| `published` | boolean |  |
| `sharedWithSubaccounts` | boolean |  |

## Native endpoint

Through the native SparkPost API, this operation is `GET /templates` (base URL `https://api.sparkpost.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-templates.md) for the provider-specific parameters and requirements.

