# Canny: Retrieve Board

Retrieves a single board from Canny.

```
POST https://connect.mindcloud.co/v2/universal/apps/canny/actions/retrieve-board/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Canny `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/canny/actions/retrieve-board/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/canny/actions/retrieve-board/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "isPrivate": true,
      "name": "Ava Chen",
      "postCount": 1,
      "privateComments": true,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | date |  |
| `id` | string |  |
| `isPrivate` | boolean |  |
| `name` | string |  |
| `postCount` | number |  |
| `privateComments` | boolean |  |
| `url` | string |  |

## Native endpoint

Through the native Canny API, this operation is `POST /v1/boards/retrieve` (base URL `https://canny.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-board.md) for the provider-specific parameters and requirements.

