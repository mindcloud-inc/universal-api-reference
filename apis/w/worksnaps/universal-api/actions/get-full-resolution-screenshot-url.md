# Worksnaps: Get full resolution screenshot URL

Retrieves a full-resolution screenshot URL from Worksnaps.

```
POST https://connect.mindcloud.co/v2/universal/apps/worksnaps/actions/get-full-resolution-screenshot-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Worksnaps `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worksnaps/actions/get-full-resolution-screenshot-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/worksnaps/actions/get-full-resolution-screenshot-url/run', {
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
| `project_id` | string | no | ID of the target project |
| `time_entry_id` | string | no | ID of the target Time Entry |

## Response

```json
{
  "success": true,
  "data": [
    {
      "full_resolution_url": "https://example.com",
      "id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `full_resolution_url` | string | the URL of the full-resolution screen shot associated with the time entry |
| `id` | number | the ID of the time entry |

## Native endpoint

Through the native Worksnaps API, this operation is `GET /projects/{project_id}/time_entries/{time_entry_id}.xml?full_resolution_url=1` (base URL `https://api.worksnaps.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-full-resolution-screenshot-url.md) for the provider-specific parameters and requirements.

