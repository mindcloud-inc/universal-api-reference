# CheckFlow: Share Checklist



```
POST https://connect.mindcloud.co/v2/universal/apps/checkFlow/actions/share-checklist/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CheckFlow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/checkFlow/actions/share-checklist/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "checklistId": "1234",
    "isShared": "true"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/checkFlow/actions/share-checklist/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "checklistId": "1234",
      "isShared": "true"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `checklistId` | number | yes | The ID of the checklist. Example: `1234`. |
| `isShared` | boolean | yes | Use true to create a share URL and false to remove it. Example: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "isShared": true,
      "key": "string",
      "name": "Ava Chen",
      "sharedKey": "string",
      "sharedUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `isShared` | boolean |  |
| `key` | string |  |
| `name` | string |  |
| `sharedKey` | string |  |
| `sharedUrl` | string |  |

## Native endpoint

Through the native CheckFlow API, this operation is `POST /api/checklist/share` (base URL `https://app.checkflow.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/share-checklist.md) for the provider-specific parameters and requirements.

