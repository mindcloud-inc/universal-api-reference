# Lokalise: Delete Snapshot

Deletes a snapshot from a Lokalise project.

```
POST https://connect.mindcloud.co/v2/universal/apps/lokalise/actions/delete-snapshot/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lokalise `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lokalise/actions/delete-snapshot/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lokalise/actions/delete-snapshot/run', {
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
| `project_id` | string | no | Lokalise project identifier. |
| `snapshot_id` | string | no | Lokalise snapshot identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "project_id": "string",
      "project_uuid": "string",
      "snapshot_deleted": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `project_id` | string |  |
| `project_uuid` | string |  |
| `snapshot_deleted` | boolean |  |

## Native endpoint

Through the native Lokalise API, this operation is `DELETE /projects/:project_id/snapshots/:snapshot_id` (base URL `https://api.lokalise.com/api2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-snapshot.md) for the provider-specific parameters and requirements.

