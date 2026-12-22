# Graphor: Get Build Status With Elements

Retrieves source build status and elements from Graphor.

```
POST https://connect.mindcloud.co/v2/universal/apps/graphor/actions/get-build-status-with-elements/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Graphor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/graphor/actions/get-build-status-with-elements/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "buildId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/graphor/actions/get-build-status-with-elements/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "buildId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `buildId` | string | yes | The build identifier returned by an ingestion or reprocess request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "buildId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "elements": [
        {}
      ],
      "error": "string",
      "fileId": "string",
      "fileName": "Ava Chen",
      "message": "string",
      "method": "string",
      "page": 1,
      "pageSize": 1,
      "status": "string",
      "success": true,
      "totalElements": 1,
      "totalPages": 1,
      "totalPagesElements": 1,
      "totalPartitions": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `buildId` | string |  |
| `createdAt` | date |  |
| `elements` | array<object> |  |
| `error` | string |  |
| `fileId` | string |  |
| `fileName` | string |  |
| `message` | string |  |
| `method` | string |  |
| `page` | number |  |
| `pageSize` | number |  |
| `status` | string |  |
| `success` | boolean |  |
| `totalElements` | number |  |
| `totalPages` | number |  |
| `totalPagesElements` | number |  |
| `totalPartitions` | number |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Graphor API, this operation is `GET /builds/{buildId}` (base URL `https://sources.graphorlm.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-build-status-with-elements.md) for the provider-specific parameters and requirements.

