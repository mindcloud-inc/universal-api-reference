# Pitchbox: List Campaigns



```
POST https://connect.mindcloud.co/v2/universal/apps/pitchbox/actions/list-campaigns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pitchbox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pitchbox/actions/list-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pitchbox/actions/list-campaigns/run', {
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
| `id` | string | no | Filter by campaign id. |
| `name` | string | no | Filter by campaign name. |
| `q` | string | no | Filter by response properties. |
| `status` | string | no | Filter by status: active, archived, or deleted. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "approvalWorkflow": true,
      "country": {
        "code": "string",
        "name": "Ava Chen"
      },
      "createdAt": "2026-05-07T12:00:00.000Z",
      "dataSource": "string",
      "disableDeduplication": true,
      "disableDeduplicationAllProjects": true,
      "domainContact": true,
      "domainMetrics": true,
      "id": 1,
      "name": "Ava Chen",
      "project": {
        "id": 1,
        "name": "Ava Chen",
        "status": "string"
      },
      "status": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `approvalWorkflow` | boolean |  |
| `country.code` | string |  |
| `country.name` | string |  |
| `createdAt` | date |  |
| `dataSource` | string |  |
| `disableDeduplication` | boolean |  |
| `disableDeduplicationAllProjects` | boolean |  |
| `domainContact` | boolean |  |
| `domainMetrics` | boolean |  |
| `id` | number |  |
| `name` | string |  |
| `project.id` | number |  |
| `project.name` | string |  |
| `project.status` | string |  |
| `status` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Pitchbox API, this operation is `GET /api/campaigns` (base URL `https://apiv2.pitchbox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-campaigns.md) for the provider-specific parameters and requirements.

