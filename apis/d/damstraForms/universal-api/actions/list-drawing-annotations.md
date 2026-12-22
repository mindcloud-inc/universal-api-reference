# Damstra Forms: List Drawing Annotations

Retrieves drawing annotations from Damstra Forms.

```
POST https://connect.mindcloud.co/v2/universal/apps/damstraForms/actions/list-drawing-annotations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Damstra Forms `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/damstraForms/actions/list-drawing-annotations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/damstraForms/actions/list-drawing-annotations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | no | Only return results belonging to the project with the specified id. Default: `null (All projects)`. Example: `1`. |
| `updatedFrom` | string | no | Only return results updated after the specified value. It will try to make sense of whatever datetime format you provide, but the example shows the officially supported format. Example: `2016-12-31T13:50:00Z`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clientCreatedAt": "2026-05-07T12:00:00.000Z",
      "clientUpdatedAt": "2026-05-07T12:00:00.000Z",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "drawingId": 1,
      "id": 1,
      "name": "Ava Chen",
      "ownerId": 1,
      "projectId": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clientCreatedAt` | date | From Damstra Forms API example response. |
| `clientUpdatedAt` | date | From Damstra Forms API example response. |
| `createdAt` | date | From Damstra Forms API example response. |
| `drawingId` | number | From Damstra Forms API example response. |
| `id` | number | From Damstra Forms API example response. |
| `name` | string | From Damstra Forms API example response. |
| `ownerId` | number | From Damstra Forms API example response. |
| `projectId` | number | From Damstra Forms API example response. |
| `updatedAt` | date | From Damstra Forms API example response. |

## Native endpoint

Through the native Damstra Forms API, this operation is `GET /drawing_annotations` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-drawing-annotations.md) for the provider-specific parameters and requirements.

