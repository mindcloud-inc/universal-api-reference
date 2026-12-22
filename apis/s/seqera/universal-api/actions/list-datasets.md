# Seqera: List Datasets

Retrieves datasets from a Seqera workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/seqera/actions/list-datasets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Seqera `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seqera/actions/list-datasets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seqera/actions/list-datasets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "datasets": [
        {
          "dateCreated": "2026-05-07T12:00:00.000Z",
          "deleted": true,
          "description": "string",
          "hidden": true,
          "id": "string",
          "lastUpdated": "2026-05-07T12:00:00.000Z",
          "mediaType": "string",
          "name": "Ava Chen",
          "organizationId": 1,
          "runsInfo": {
            "lastUsed": "2026-05-07T12:00:00.000Z",
            "runsCount": 1
          },
          "sourceType": "string",
          "version": 1,
          "workspaceId": 1
        }
      ],
      "totalSize": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `datasets` | array<object> | Workspace datasets. |
| `datasets[].dateCreated` | date | Dataset creation timestamp. |
| `datasets[].deleted` | boolean | Whether the dataset is deleted. |
| `datasets[].description` | string | Dataset description. |
| `datasets[].hidden` | boolean | Whether the dataset is hidden. |
| `datasets[].id` | string | Dataset ID. |
| `datasets[].lastUpdated` | date | Dataset update timestamp. |
| `datasets[].mediaType` | string | Dataset media type. |
| `datasets[].name` | string | Dataset name. |
| `datasets[].organizationId` | number | Organization ID. |
| `datasets[].runsInfo` | object | Run usage metadata. |
| `datasets[].runsInfo.lastUsed` | date | Last run usage timestamp. |
| `datasets[].runsInfo.runsCount` | number | Number of runs using the dataset. |
| `datasets[].sourceType` | string | Dataset source type. |
| `datasets[].version` | number | Dataset version. |
| `datasets[].workspaceId` | number | Workspace ID. |
| `totalSize` | number | Total number of datasets returned. |

## Native endpoint

Through the native Seqera API, this operation is `GET /workspaces/:workspaceId/datasets` (base URL `https://api.cloud.seqera.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-datasets.md) for the provider-specific parameters and requirements.

