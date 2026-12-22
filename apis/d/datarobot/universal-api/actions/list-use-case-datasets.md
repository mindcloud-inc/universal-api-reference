# Datarobot: List Use Case Datasets

Retrieves datasets for a use case from Datarobot.

```
POST https://connect.mindcloud.co/v2/universal/apps/datarobot/actions/list-use-case-datasets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datarobot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datarobot/actions/list-use-case-datasets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "useCaseId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datarobot/actions/list-use-case-datasets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "useCaseId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `useCaseId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "columnCount": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "dataPersisted": true,
      "datasetId": "string",
      "datasetSize": 1,
      "datasetSourceType": "string",
      "dataSourceType": "string",
      "dataType": "string",
      "description": "string",
      "modifiedAt": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "processingState": "string",
      "rowCount": 1,
      "versionId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `columnCount` | number |  |
| `createdAt` | date |  |
| `dataPersisted` | boolean |  |
| `datasetId` | string |  |
| `datasetSize` | number |  |
| `datasetSourceType` | string |  |
| `dataSourceType` | string |  |
| `dataType` | string |  |
| `description` | string |  |
| `modifiedAt` | date |  |
| `name` | string |  |
| `processingState` | string |  |
| `rowCount` | number |  |
| `versionId` | string |  |

## Native endpoint

Through the native Datarobot API, this operation is `GET /useCases/:useCaseId/datasets/` (base URL `https://app.datarobot.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-use-case-datasets.md) for the provider-specific parameters and requirements.

