# Diffy: Get Diff

Retrieves a single diff from Diffy.

```
POST https://connect.mindcloud.co/v2/universal/apps/diffy/actions/get-diff/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Diffy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/diffy/actions/get-diff/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/diffy/actions/get-diff/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Diff ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archiveUrl": "https://example.com",
      "date": "string",
      "diffSharedUrl": "https://example.com",
      "name": "Ava Chen",
      "project": {},
      "reviewed": {},
      "state": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archiveUrl` | string | Archive URL for the diff. |
| `date` | string | Diff creation date. |
| `diffSharedUrl` | string | Shared diff URL. |
| `name` | string | Diff name. |
| `project` | object | Owning project summary. |
| `reviewed` | object | Review summary. |
| `state` | number | Diff state code. |

## Native endpoint

Through the native Diffy API, this operation is `GET /diffs/:id` (base URL `https://app.diffy.website/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-diff.md) for the provider-specific parameters and requirements.

