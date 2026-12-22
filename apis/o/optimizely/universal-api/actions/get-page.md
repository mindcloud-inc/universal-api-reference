# Optimizely: Get Page

Retrieves page details from the Optimizely API.

```
POST https://connect.mindcloud.co/v2/universal/apps/optimizely/actions/get-page/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Optimizely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/optimizely/actions/get-page/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pageId": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/optimizely/actions/get-page/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pageId": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pageId` | string | yes | The page id. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activationType": "string",
      "archived": true,
      "created": "string",
      "editUrl": "https://example.com",
      "id": 1,
      "key": "string",
      "lastModified": "string",
      "name": "Ava Chen",
      "pageType": "string",
      "projectId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activationType` | string |  |
| `archived` | boolean |  |
| `created` | string |  |
| `editUrl` | string |  |
| `id` | number |  |
| `key` | string |  |
| `lastModified` | string |  |
| `name` | string |  |
| `pageType` | string |  |
| `projectId` | number |  |

## Native endpoint

Through the native Optimizely API, this operation is `GET /pages/{pageId}` (base URL `https://api.optimizely.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-page.md) for the provider-specific parameters and requirements.

